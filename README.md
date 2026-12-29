# Job Search Workflow

My personal job search system. An [n8n](https://n8n.io/) workflow on my homelab collects job postings from email alerts and a public jobs API. It filters them against my criteria with fixed rules plus local language models, rates how well each one matches my background, and sorts them into a Google Sheet. From there I pick the best matches, tailor each application with Claude, and track it through to the result.

The goal is a better signal-to-noise ratio: spend my time applying to the jobs that actually make sense for me, not wading through alert emails.

For the reasoning behind the design, see [TECHNICAL.md](TECHNICAL.md).

## The whole process at a glance

```mermaid
flowchart TD
    A[Job alert emails] --> N
    B[Himalayas API] --> N
    N[n8n intake and filters] -->|clear misses| R[Rejected]
    N -->|has description| RT[Two-model rating]
    N -->|no description| NI[Needs-Input]
    RT -->|both say low or wrong| R
    RT -->|high or mid| RR[Ready-for-Review]
    NI -->|filled in and rated| RR
    RR -->|best matches| RV[Reviewed]
    RV --> AP[Tailor and apply]
    AP --> C[Completed]
    AP --> TR[RatTracer]
    RV -.->|expired| R
```

There are three stages:

1. **Intake and rating (automated):** n8n gathers postings, filters them, rates the ones with descriptions, and writes everything to the spreadsheet.
2. **Triage (me, with Claude for the gaps):** I pick the best matches. Postings the server can't read get filled in and rated in a supervised session.
3. **Apply (with Claude):** the resume and cover letter are tailored to the posting, the application is sent, and it's tracked.

## Stage 1: Intake and rating (n8n)

The workflow is in [`automated-jobsearch-email-intake.json`](automated-jobsearch-email-intake.json).

### Sources

| Source | How it arrives | Job description |
|---|---|---|
| LinkedIn | Job alert emails (IMAP) | Fetched from the public, logged-out job page |
| Indeed | Job alert emails (IMAP) | Not fetched: goes to Needs-Input |
| Workopolis | Job alert emails (IMAP) | Not fetched: goes to Needs-Input |
| Monster | Job alert emails (IMAP) | Not fetched: goes to Needs-Input |
| CBC career services | Hand-written emails from my college's career office (IMAP), one job per line | Read from the employer's site where possible (Workday, BambooHR, or the standard `JobPosting` data many career sites include) |
| Himalayas | [Public remote jobs API](https://himalayas.app/docs/remote-jobs-api), once a day | Included in the API response |

Each email source has its own mailbox folder, filled by mail rules. Each IMAP trigger reads only unread messages.

A second, small workflow, [`restart-email-intake.json`](restart-email-intake.json), switches the intake workflow off and back on every six hours through n8n's API. That brings the IMAP triggers back if a dropped connection has switched them off, and they then pick up any unread mail that arrived in the meantime. See [TECHNICAL.md](TECHNICAL.md#keeping-the-email-triggers-running) for why it's needed.

### Pipeline steps

Every source has its own parser, and all of them feed the same chain:

1. **Parse:** pull each job out of the email (or API response) into a common shape: title, company, location, arrangement, salary, URL and a stable job ID.
2. **Skip jobs already seen:** compare against every job ID already in the spreadsheet (the `All IDs` tab), plus a backup list kept in the workflow's static data in case rows were deleted.
3. **Stage 1 keyword filter:** reject clear-cut misses from the title and company alone, such as SDET titles and non-software QA (food safety, manufacturing, construction and so on).
4. **Location and distance:** geocode the location with OpenStreetMap Nominatim (cached, at most one request per second) and measure the straight-line distance from home. CBC email lines sometimes end with the employer's name ("Toronto – McDonalds"), so every piece of the line is a location candidate and the first one Nominatim confirms as a real town or city is used.
5. **Fetch job description:** for LinkedIn jobs still in the running, read the description from the public job page, spaced three seconds apart.
6. **Stage 2 model checklist:** a local model (`qwen3:8b` through Ollama) answers fixed questions about the posting, returned as structured JSON: what the main work is, whether it's a software job, the role type, work arrangement, remote country restrictions, whether French is required, salary, and whether test automation or a testing certification is a must-have. The model answers the questions; it doesn't make the keep/reject decision.
7. **Apply filter rules:** plain code makes the decision from those answers (see below).
8. **Rate the match:** every kept job with a description is rated high, mid, low or wrong against my profile (see below).
9. **Route:** rejects go to the **Rejected** tab; rated keepers go to **Ready-for-Review**; jobs without a description go to **Needs-Input**.

### Filter rules

The rule of thumb is **flag, don't reject**, unless a job is clearly wrong for me.

| Situation | Result |
|---|---|
| SDET in the title | Reject (Stage 1) |
| Not a software or IT role | Reject |
| Role type outside my targets (with a description to judge from) | Reject |
| No description, and the title clearly names a developer role above junior (senior, staff, lead, principal…), unless it's a QA, test, automation, release, validation or verification title | Reject |
| No description, role type otherwise unclear | Keep, flagged `role unclear: check posting` |
| Test automation or a testing certification is a must-have (not just an asset) | Reject |
| Remote, restricted to countries that leave out Canada | Reject |
| Remote, employer outside Canada but open to Canadians | Keep, flagged `outside Canada` |
| Hybrid, in range | Keep, flagged `hybrid: check terms` |
| Hybrid, out of range | Keep, flagged `hybrid: outside range` |
| On-site, in range (150 km, or Kingston) | Keep |
| On-site, out of range, posted salary floor of $80k or more | Keep, flagged `relocation` |
| On-site, out of range, lower or no salary | Reject |
| French required | Keep, flagged `bilingual` |

Target role types: software and games QA, QA for banking or insurance software, government IT, junior developer, and AI training and evaluation work. No QA seniority level is filtered out.

### Match rating

Each kept job with a description is compared with a written profile of my background (experience, skills, eligibility, and a list of gaps):

1. **Fast pass:** `qwen3.5:9b` (thinking off) rates every job. High and mid are final.
2. **Second opinion:** jobs the fast pass calls low or wrong are rated again by `qwen3:8b` with thinking on.
3. **Decision:** a job goes to Rejected only when **both** models call it low or wrong. Anything else is kept, with the final rating in the `status` column.

| Rating | Meaning |
|---|---|
| high | No must-haves missing; at most a few nice-to-haves missing |
| mid | One or two must-haves missing, or many nice-to-haves missing |
| low | In my target field, but three or more must-haves missing, or a core one |
| wrong | Outside my target field |

The model's one-line fit summary and the must-haves I'm missing go in the `notes` column, so I can judge a job without opening it. If a rating call fails, the job is kept with a note rather than dropped.

## Stage 2: Triage

The spreadsheet has these tabs:

| Tab | What's in it |
|---|---|
| **Needs-Input** | Jobs without a description yet |
| **Ready-for-Review** | Rated high and mid matches, with fit notes |
| **Reviewed** | The best matches, picked to apply to |
| **Completed** | Jobs I've applied to |
| **Rejected** | Pipeline rejects, low and wrong matches, and closed postings, each with a reason |
| **All IDs** | A single formula listing every job ID from the other tabs, used by the duplicate check |

How a triage session goes:

1. **Fill in missing descriptions.** Indeed, Workopolis and Monster block server-side requests, so the Needs-Input tab works as a reading list. Claude in Chrome opens each posting in my own browser, copies the description into the sheet, and rates it on the same scale.
2. **Pick the best matches.** Using the ratings and fit notes, I move the jobs I want to apply to from Ready-for-Review to **Reviewed**.
3. **Skim the Rejected tab now and then.** Rating rejects carry the reason `Rating: low (both models agree)` or `wrong`, so any good job the models got wrong is easy to spot and move back.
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
- **Ollama**, reachable from n8n, with `qwen3:8b` and `qwen3.5:9b` pulled (`ollama pull qwen3:8b`, `ollama pull qwen3.5:9b`). Each needs about 6.5 GB of GPU memory; they run one at a time, so an 8 GB card is enough.
- **An IMAP mailbox** with one folder per alert source. The workflow expects `LinkedIn/LinkedIn Alerts`, `Indeed/Indeed Alerts`, `Workopolis/Workopolis Alerts`, `Monster/Monster Alerts` and `CBC/CBC Alerts`. Rename them in the IMAP nodes to match yours.
- **A Google service account** with access to your spreadsheet (share the sheet with the service account's email address).
- **An n8n API key** for the restart workflow (**Settings → n8n API**). Choose **Custom** scopes and grant only `workflow:activate` and `workflow:deactivate`. The key only ever travels inside the n8n container, to `localhost`, so it can be set never to expire; an expired key would make the restarts fail silently.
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
   | Build fast rating request | `OLLAMA_URL`, `FAST_MODEL` | Where Ollama runs (replace `YOUR_IP_HERE`) and the fast rating model |
   | Build fast rating request | `PROFILE` | **Your own profile.** The public copy has a template to fill in; the ratings are only as good as this |
   | Build fast rating request | `RULES` | Your target field and the rating definitions |
   | Build second opinion request | `SECOND_MODEL` | The model that double-checks low and wrong ratings |
   | Parse CBC career emails | `DEFAULT_PROVINCE` | Added to bare city names from the email |
   | Fetch Himalayas jobs | `QUERIES` | Search terms for remote jobs |
   | Skip jobs already seen | `PARSERS` | Names of the parser nodes (update it if you rename one) |

5. Activate the workflow, and note its ID (the last part of its address in the n8n editor, after `/workflow/`).
6. Import `restart-email-intake.json` as a second workflow. In both HTTP Request nodes:
   - replace `YOUR_WORKFLOW_ID` in the address with the intake workflow's ID (and change port `5678` if your n8n uses another);
   - under **Credential for Header Auth**, create a Header Auth credential with **Name** `X-N8N-API-KEY` and **Value** your API key (select the same credential in the second node).
7. Run the restart workflow once by hand, check that the intake workflow is still active afterwards, then activate the restart workflow. It runs at 0:15, 6:15, 12:15 and 18:15, clear of the 7:00 Himalayas run.

## Notes and limits

- **Personal use.** This is built for one person's job search, at low volume, with requests spaced out. If you adapt it, check each site's terms.
- **Rating accuracy.** On a test set of 40 jobs I had already rated (10 per rating), the two-model setup kept 19 of 20 good jobs and caught 15 of 20 poor ones. It's a filter, not a judge, which is why rejects need both models to agree and the Rejected tab keeps a reason for every job.
- **Bot protection.** Indeed, Workopolis and Monster pages aren't fetched by the server; those descriptions are filled in by hand (or with a supervised browser session).
- **Nominatim** asks for at most one request per second and an identifying User-Agent; the workflow does both and caches every place it looks up.
- **Himalayas** asks that applications go through their `applicationLink` and that they're credited with a link back; the `url` column does both.
- **Email templates change.** If a parser stops finding job cards, it writes a row with a `Parse error` reason instead of failing silently. Monster and Indeed both changed their alert emails in December 2026; their parsers now read both the old and the new layouts.
- **IMAP triggers can switch themselves off.** A dropped connection, followed by a failed reconnect (for example during a DNS outage), leaves n8n's IMAP triggers off until the workflow is restarted. The restart workflow limits that to at most six hours.

## Where it could go next

- **Automated expiry checks:** re-read listed postings on a schedule and move closed ones to Rejected, where the site allows it.
- **A duplicate-detection step** for the same job arriving from different boards under different IDs.
- **Rating Needs-Input jobs automatically** once their descriptions are filled in.
- **A dedicated fit-summary column** in place of the notes column.
