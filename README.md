# Job Search Workflow

My personal job search system. An [n8n](https://n8n.io/) workflow on my homelab collects job postings from email alerts and a public jobs API. It filters them against my criteria with fixed rules plus a small local language model, then sorts them into a Google Sheet. From there I triage the matches with Claude, tailor each application, and track it through to the result.

The goal is a better signal-to-noise ratio: spend my time applying to the jobs that actually make sense for me, not wading through alert emails.

For the reasoning behind the design, see [TECHNICAL.md](TECHNICAL.md).

## The whole process at a glance

```mermaid
flowchart TD
    A[Job alert emails<br/>LinkedIn, Indeed, Workopolis,<br/>Monster, CBC career services] --> N
    B[Himalayas remote jobs API<br/>daily at 7 am] --> N
    N[n8n workflow<br/>parse, dedupe, filter, rate] --> R[Rejected tab]
    N --> RR[Ready-for-Review tab<br/>has a description]
    N --> NI[Needs-Input tab<br/>no description yet]
    NI -->|description filled in<br/>with Claude in Chrome| T
    RR --> T[Triage with Claude<br/>high / mid / low / wrong]
    T -->|low, wrong| R
    T -->|high, mid: stay in| RR
    RR -->|best matches picked| RV[Reviewed tab]
    RV --> AP[Tailor resume and cover letter<br/>with Claude, then apply]
    AP --> C[Completed tab]
    AP --> RT[RatTracer job tracker]
    RV -.->|periodic expiry check| R
```

There are three stages:

1. **Intake (automated):** n8n gathers and filters postings and writes them to the spreadsheet.
2. **Triage (with Claude):** each surviving job gets a match rating, and the best ones move forward.
3. **Apply (with Claude):** the resume and cover letter are tailored to the posting, the application is sent, and it's tracked.

## Stage 1: Intake (n8n)

The workflow is in [`automated-jobsearch-email-intake.json`](automated-jobsearch-email-intake.json).

### Sources

| Source | How it arrives | Job description |
|---|---|---|
| LinkedIn | Job alert emails (IMAP) | Fetched from the public, logged-out job page |
| Indeed | Job alert emails (IMAP) | Not fetched: goes to Needs-Input |
| Workopolis | Job alert emails (IMAP) | Not fetched: goes to Needs-Input |
| Monster | Job alert emails (IMAP) | Not fetched: goes to Needs-Input |
| CBC career services | Hand-written emails from my college's career office (IMAP) | Read from the employer's site where possible (Workday, BambooHR, or the standard `JobPosting` data many career sites include) |
| Himalayas | [Public remote jobs API](https://himalayas.app/docs/remote-jobs-api), once a day | Included in the API response |

Each email source has its own mailbox folder, filled by mail rules. Each IMAP trigger reads only unread messages.

### Pipeline steps

Every source has its own parser, and all of them feed the same chain:

1. **Parse:** pull each job card out of the email (or API response) into a common shape: title, company, location, arrangement, salary, URL and a stable job ID.
2. **Skip jobs already seen:** compare against every job ID already in the spreadsheet (the `All IDs` tab), plus a backup list kept in the workflow's static data in case rows were deleted.
3. **Stage 1 keyword filter:** reject clear-cut misses from the title and company alone, such as SDET roles and non-software QA (food safety, manufacturing, construction and so on).
4. **Location and distance:** geocode the location with OpenStreetMap Nominatim (cached, at most one request per second) and measure the straight-line distance from home.
5. **Fetch job description:** for LinkedIn jobs still in the running, read the description from the public job page, spaced three seconds apart.
6. **Stage 2 model checklist:** a local model (`qwen3:8b` through Ollama) answers fixed questions about the posting, returned as structured JSON: what the main work is, whether it's a software job, the role type, work arrangement, remote country restrictions, whether French is required, and salary. The model answers the questions; it doesn't make the keep/reject decision.
7. **Apply filter rules:** plain code makes the decision from those answers (see below).
8. **Route:** rejects go to the **Rejected** tab; keepers go to **Ready-for-Review** if they have a description, or **Needs-Input** if not.

### Filter rules

The rule of thumb is **flag, don't reject**, unless a job is clearly wrong for me.

| Situation | Result |
|---|---|
| Not a software or IT role | Reject |
| Role type outside my targets (with a description to judge from) | Reject |
| Role type unclear because there's no description | Keep, flagged `role unclear: check posting` |
| Remote, restricted to countries that leave out Canada | Reject |
| Remote, employer outside Canada but open to Canadians | Keep, flagged `outside Canada` |
| Hybrid, in range | Keep, flagged `hybrid: check terms` |
| Hybrid, out of range | Keep, flagged `hybrid: outside range` |
| On-site, in range (150 km, or Kingston) | Keep |
| On-site, out of range, posted salary floor of $80k or more | Keep, flagged `relocation` |
| On-site, out of range, lower or no salary | Reject |
| French required | Keep, flagged `bilingual` |

Target role types: software and games QA, QA for banking or insurance software, government IT, junior developer, and AI training and evaluation work. No seniority level is filtered out.

## Stage 2: Triage

The spreadsheet has these tabs:

| Tab | What's in it |
|---|---|
| **Needs-Input** | Jobs without a description yet |
| **Ready-for-Review** | Jobs with a description, waiting to be rated, and rated mid/high matches |
| **Reviewed** | The best matches, picked to apply to |
| **Completed** | Jobs I've applied to |
| **Rejected** | Pipeline rejects, low and wrong matches, and closed postings |
| **All IDs** | A single formula listing every job ID from the other tabs, used by the duplicate check |

How a triage session goes:

1. **Fill in missing descriptions.** Indeed, Workopolis and Monster block server-side requests, so the Needs-Input tab works as a reading list. Claude in Chrome opens each posting in my own browser and copies the description into the sheet.
2. **Rate each job.** Claude rates each posting against my criteria in a chat session, using the status column:

   | Rating | Meaning | Where it goes |
   |---|---|---|
   | high | Meets basically all of the requirements; at most a few nice-to-haves missing | Stays in the flow |
   | mid | Meets most requirements but misses a few, or misses many nice-to-haves | Stays in the flow |
   | low | In my target field but doesn't reach mid | Rejected |
   | wrong | Not a match at all, or shouldn't have been picked up | Rejected |

   The exact criteria shift as my search evolves.
3. **Pick the best matches.** I move the jobs I want to apply to from Ready-for-Review to **Reviewed**.
4. **Clear out expired postings.** Every so often, Claude in Chrome checks whether any listed jobs have closed and moves them to Rejected with the status `closed`.

## Stage 3: Apply

For each job in Reviewed:

1. **Tailor the resume and cover letter with Claude.** We compare the posting to my resume, find the gaps, and adjust the wording and keywords to fit.
2. **File it.** Each application gets its own Google Drive folder named `Company - Role - Date`, holding the tailored resume, the cover letter, and a PDF of the posting.
3. **Apply,** then move the row to the **Completed** tab.
4. **Track it** in [RatTracer](https://github.com/StandardGrace/job-tracker), my own job application tracker (a Kanban-style board built on the MEAN stack).
5. **If the employer says no,** the application's folder moves into a `Negative` folder.

## Setting it up yourself

You'll need:

- **n8n** (self-hosted). The Code nodes use `this.helpers.httpRequest`, so they need outbound network access.
- **Ollama** with `qwen3:8b` pulled (`ollama pull qwen3:8b`), reachable from n8n.
- **An IMAP mailbox** with one folder per alert source. The workflow expects `LinkedIn/LinkedIn Alerts`, `Indeed/Indeed Alerts`, `Workopolis/Workopolis Alerts`, `Monster/Monster Alerts` and `CBC/CBC Alerts`. Rename them in the IMAP nodes to match yours.
- **A Google service account** with access to your spreadsheet (share the sheet with the service account's email address).
- **A Google Sheet** with the tabs `Ready-for-Review`, `Needs-Input`, `Reviewed`, `Completed` and `Rejected`, each with this header row:

  ```
  result, date_found, job_id, title, company, location, arrangement, distance_km, flags, reason, salary, role_type, bilingual, linkedin_tags, url, status, description, notes
  ```

  Plus an `All IDs` tab with `job_id` in A1 and this formula in A2:

  ```
  =TOCOL({'Ready-for-Review'!C2:C;'Needs-Input'!C2:C;Reviewed!C2:C;Completed!C2:C;Rejected!C2:C},1)
  ```

Then:

1. Import `automated-jobsearch-email-intake.json` into n8n.
2. Attach your IMAP credential to the five IMAP nodes and your Google service account credential to the four Google Sheets nodes.
3. Replace `YOUR_SPREADSHEET_ID` in the Google Sheets nodes with your sheet's ID.
4. Adjust the settings at the top of these Code nodes:

   | Node | Setting | What it is |
   |---|---|---|
   | Location and distance | `HOME`, `MAX_KM` | Your home coordinates and commuting radius |
   | Stage 2 model checklist | `OLLAMA_URL`, `MODEL` | Where Ollama runs (replace `YOUR_IP_HERE`) and which model to use |
   | Stage 2 model checklist | `SYSTEM` prompt | Your target role types |
   | Apply filter rules | `RELOCATION_MIN` | The salary floor that makes an out-of-range on-site job worth flagging |
   | Fetch Himalayas jobs | `QUERIES` | Search terms for remote jobs |
   | Skip jobs already seen | `PARSERS` | Names of the parser nodes (update it if you rename one) |

5. Activate the workflow.

## Notes and limits

- **Personal use.** This is built for one person's job search, at low volume, with requests spaced out. If you adapt it, check each site's terms.
- **Bot protection.** Indeed, Workopolis and Monster pages aren't fetched by the server; those descriptions are filled in by hand (or with a supervised browser session).
- **Nominatim** asks for at most one request per second and an identifying User-Agent; the workflow does both and caches every place it looks up.
- **Himalayas** asks that applications go through their `applicationLink` and that they're credited with a link back; the `url` column does both.
- **Email templates change.** If a parser stops finding job cards, it writes a row with a `Parse error` reason instead of failing silently.

## Where it could go next

The process still has room for honing. The main candidate is bringing more AI into the initial pipeline, so less of the triage depends on a manual session.
