# Technical notes

How the workflow is built and why. For what it does and how to set it up, see the [README](README.md).

## Stack

| Part | Used for |
|---|---|
| **n8n** (self-hosted on my homelab) | Runs the whole intake pipeline: IMAP triggers, a daily schedule, Code nodes, loops, HTTP requests and Google Sheets nodes. Its own API is used by a small second workflow that restarts the intake workflow every six hours |
| **Ollama** (same network, 8 GB GPU) | `qwen3:8b` answers a fixed checklist about each posting and gives the second opinion on ratings; `qwen3.5:9b` does the fast rating pass |
| **OpenStreetMap Nominatim** | Turns job locations into coordinates for the distance check |
| **Google Sheets** (service account) | The working list: every job lands on a tab and moves between tabs as it's triaged |
| **Google Drive** | One folder per application, holding the tailored documents |
| **Claude** (chat, and Claude in Chrome) | The supervised parts: filling in descriptions the server can't read, and tailoring applications |
| **[RatTracer](https://github.com/StandardGrace/job-tracker)** | My own tracker for applications after they're sent |

Most of the logic lives in Code nodes (JavaScript), using n8n's built-in `this.helpers.httpRequest` for web calls. That keeps each step's rules readable in one place and easy to change as the search criteria shift. The rating step is the exception: its model calls go through plain HTTP Request nodes inside a loop (see below).

## Design decisions

### Email alerts as the main intake

The job boards already do the searching and send the results by email. Reading those emails means no scraping of the boards' search pages, no accounts at risk of being blocked, and no fighting their bot protection.

The trade-off is timing: daily alerts can arrive later than I'd like for applying early. I started with email anyway, and the design leaves room for other intake sources. The Himalayas API and the CBC career services emails were added that way: each source gets its own parser, and all of them feed the same chain.

### Keeping the email triggers running

**What went wrong.** In late December 2026 the email intake stopped for days while the 7:00 Himalayas run kept working. Unread alerts piled up in every folder. The n8n container's log showed what happened:

1. All five IMAP triggers lost their connection at once (`IMAP connection closed unexpectedly`).
2. n8n deactivated each failed trigger and tried to start it again.
3. That one restart failed, because the server couldn't look up Gmail's address at that moment (`getaddrinfo EAI_AGAIN imap.gmail.com`, a temporary DNS failure).
4. The triggers then stayed off until I switched the workflow off and on by hand.

The IMAP nodes' **Force Reconnect** option (set to 60 minutes) didn't help, because it only reconnects a trigger that is still running, and these had been switched off. The schedule trigger was unaffected because it holds no connection open; every run starts fresh.

**Options considered.**

| Option | For | Against |
|---|---|---|
| Replace the IMAP triggers with a schedule plus Gmail nodes that read unread mail in each label | No connection held open; an email could be marked read only after it's processed | Needs a Gmail OAuth2 credential and Google Cloud setup. Google only accepts `https://` or `localhost` redirect addresses, and logins for OAuth apps left in "Testing" mode expire after 7 days |
| **Keep the IMAP triggers and restart the workflow on a schedule through n8n's API** | Uses the existing IMAP login; the only new thing is an n8n API key; switching the workflow off and on is exactly what fixed it by hand | A trigger that dies can stay off until the next restart; emails are still marked read when fetched |

**Decision.** The restart workflow. A delay of a few hours is fine for job alerts; what isn't fine is days of silence that only show up as a full inbox. It runs every six hours, at a quarter past, so it never lands on the 7:00 Himalayas run: switch the intake workflow off, wait 10 seconds, switch it back on. Turning a workflow back on makes the IMAP triggers connect fresh and look at the unread mail, so anything that arrived while they were down is processed then.

**Details.**

- The API key is scoped to `workflow:activate` and `workflow:deactivate` only, and is sent only to `localhost`, inside the n8n container.
- It never expires on purpose: an expired key would bring back the silent failure this is meant to fix.
- If a restart itself fails (say, during another network outage), the intake stays off until the next one, at most six hours later.

### Fixed rules plus narrow model steps, not an AI agent

The pipeline runs unattended, so it has to be dependable. An agent that decides its own steps adds flakiness and a black box, and unreliable automation is slower than doing the work by hand. Small local models are also weak at multi-step tool use and at nuanced writing. A large local model tried on resume tailoring was both slow and poor.

So the work is split by what each part is good at:

- **Plain code** does everything that can be written as a rule: parsing, duplicate checks, distance, salary maths, and every keep/flag/reject decision.
- **Local models** do narrow, well-defined jobs: answer a fixed checklist about a posting, and rate a posting against my profile. Their answers come back as structured JSON, and code decides what happens next.
- **Claude with me watching** does the work that needs a browser or good writing: reading postings the server can't fetch, and tailoring applications.

### Keeping the model's answers reliable

Both model steps are set up to make small models as predictable as possible:

- **A JSON schema** is passed in Ollama's `format` field, so the reply always parses and every field is one of the allowed values (`yes`/`no`, a fixed list of role types, a fixed list of ratings, and so on).
- **Temperature 0**, for consistent answers.
- **Order matters.** In the checklist, the model has to name what the job actually builds, tests or checks (a web app, banking software, pipe manufacturing) before it classifies anything, which catches "Quality Analyst" postings that are really about manufacturing. In the rating, it lists the requirements I meet, the must-haves I'm missing and the assets I'm missing before it picks a rating.
- **Explicit tie-breaks.** A software tester at a roofing or insurance company still counts as a software job. With no description and an ambiguous title, the checklist answers "yes", so a person checks it instead of it being silently dropped.
- **Input is capped** at 10,000 to 12,000 characters of description, within an 8,192-token context.

If a model call fails, the job isn't lost: it's kept with a note or flag explaining what failed.

### Rating matches with two local models

Rating used to be a manual chat session. Moving it into the pipeline meant finding a setup that could be trusted to send jobs to Rejected on its own.

**How it was chosen.** A separate test workflow re-rated 40 jobs I had already rated (10 each of high, mid, low and wrong) with each candidate setup, and counted how often it agreed. What matters most is the keep/reject split: good jobs wrongly thrown out are the costly mistake.

| Setup (final prompt) | Good jobs kept | Poor jobs caught | Seconds per job |
|---|---|---|---|
| `qwen3.5:9b`, thinking off | 18 of 20 | 17 of 20 | 16 |
| `qwen3:8b`, thinking on | 16 of 20 | 17 of 19 | 58 |
| `gemma4:12b` | 15 of 20 | 16 of 20 | 106 |
| `qwen3.5:9b`, thinking on | — | — | 187 (about half the answers were cut off) |
| **`qwen3.5:9b` fast pass, `qwen3:8b` thinking checks its low and wrong calls** | **19 of 20** | **15 of 20** | about 55 |

The combinations were worked out from the same runs, so they compare like for like. The one good job every setup rejected was a backend developer role asking for production ownership and cloud architecture experience.

**Decisions that came out of the tests:**

- **Fast pass, then a second opinion only where it matters.** The fast model is accurate enough for high and mid. Its low and wrong calls, about half of all jobs, get a slower thinking model's opinion, and a job is rejected only when both agree. That trades a couple of extra poor jobs getting through for fewer good ones lost.
- **The profile has to be specific.** The first round of tests failed jobs for things like "Canadian citizenship not confirmed" and invented qualifications the profile didn't claim. The profile now spells out eligibility (citizenship, clearance history), and has a **Gaps** section listing what I don't have, which decides high versus mid versus low as much as the skills do.
- **Tighter prompt rules.** Something only counts as missing if the posting asks for it. The model must never credit me with anything the profile doesn't say. More experience than asked is not a reason to mark down. Industry experience is an asset unless the posting says it's required. And must-haves and assets go in separate lists, with a clear definition of each.
- **The model's own rating, not one worked out in code.** I also tried computing the rating from the number of missing must-haves. It helped some models, but the fast model lists too many minor items as must-haves, so its counted rating lost far more good jobs.
- **No thinking mode for the fast pass.** `qwen3.5:9b` with thinking on was slow and often ran out of room mid-answer.

**How it runs:**

- **Two passes.** Both models need about 6.5 GB, so they can't share an 8 GB card. The fast pass rates every job first, then the second-opinion pass runs, so Ollama loads each model once per run instead of swapping for every job.
- **One job at a time, through HTTP Request nodes.** n8n stops any single Code node that runs longer than its task time limit (5 minutes by default). Rating dozens of jobs inside one Code node would hit that, so each job goes through a Loop Over Items node, with the model call in an HTTP Request node and small Code nodes on either side.
- **Capped thinking.** The second-opinion model has a token limit, because thinking models occasionally run away (one test job took 13 minutes). A cut-off answer counts as a failure, and failures keep the job.
- **One prompt, two models.** The second-opinion request reuses the fast pass's messages, so the profile and rating rules live in one place.

### Two narrow reject rules

Two rules reject jobs that "flag, don't reject" would otherwise keep, because they were clearly never going to fit:

- **Senior developer titles with no description.** Indeed, Workopolis and Monster postings arrive without descriptions, and the checklist's tie-break keeps any unclear role for a person to check. In practice most of those turned out to be senior, staff or lead developer roles, outside my junior-developer target. With no description, a title that names both a level above junior and a developer role is now rejected. Any title with a QA, test, automation, release, validation or verification word is protected from this rule, and so is any job the checklist placed in a target role type (government IT, for example).
- **SDET only as a hard requirement.** Postings that merely list test automation or certifications as assets are fine. The checklist asks whether hands-on test automation, or a testing certification, is a must-have; only a "yes" with a description to back it is rejected. Titles containing "SDET" are still rejected by the Stage 1 keyword pass.

### Flag, don't reject

A wrongly rejected job disappears without my ever seeing it, so the rules only reject what is clearly wrong. Everything that might still work is kept with a flag:

- **Hybrid roles** need a conversation about the terms, so they're flagged rather than judged on location alone.
- **French required** isn't always a dealbreaker, so it's flagged.
- **On-site roles out of commuting range** are kept when the posted salary floor is $80k or more, since that pay could justify a second apartment.
- **Remote roles** are rejected only when the allowed countries leave Canada out.

Salary comparisons convert everything to a yearly figure (hourly at 40 hours × 52 weeks) and treat "80–90 / year" as $80k–$90k.

### Real distance instead of a list of place names

A list of acceptable towns would need constant upkeep and would miss anywhere not on it. Instead, each location is geocoded with Nominatim and measured as a straight line from home, with a 150 km limit. Kingston is allowed explicitly as my hard limit for daily travel.

- Lookups are **cached** in the workflow's static data, so each place is looked up only once.
- Requests are spaced at **just over one per second** with an identifying User-Agent, per Nominatim's usage policy.
- A location that only resolves to a province or country is marked **"too broad to measure"** rather than guessed.

**Location candidates for hand-written emails.** The CBC career services emails are typed by a person, one job per line, and the format varies: "Title - City", "Title - City – Employer", "Title - Hybrid - City", or "Title - Second part of title – City". Text alone can't tell a city from a company name, so every piece after the title becomes a location candidate (and "Toronto or London" becomes two). The distance step geocodes the candidates in order and uses the first one Nominatim classifies as a real place (city, town, village, suburb and so on), which also becomes the job's location in the sheet. Work-arrangement words are recognized wherever they appear in the line.

### Stable job IDs and two layers of duplicate checking

The same job often shows up in several alert emails, sometimes from different boards. Each parser builds an ID that stays the same every time the job appears:

| Source | ID built from |
|---|---|
| LinkedIn | The job number in the link |
| Indeed and Workopolis | A hash of title, company and location. Workopolis runs on Indeed, so both use the same hash and a job arriving from both is caught. Indeed's one-job match emails use the same hash, so they match the digest emails too |
| Monster | The real posting ID, decoded from the base64 data inside Monster's click-tracking link (old and current tracker addresses) |
| CBC career services | A hash of the posting's address, after following short links (tinyurl and similar) and removing tracking parameters |
| Himalayas | The company and job slugs from the posting address |

Duplicates are caught at three points: within a single run, against every ID already in the sheet (the `All IDs` tab collects them with one `TOCOL` formula), and against the last 5,000 IDs kept in the workflow's static data, which covers rows I've deleted from the sheet.

### Getting job descriptions

| Source | Approach |
|---|---|
| LinkedIn | The public, logged-out job page. No account is involved, and requests are three seconds apart |
| Indeed, Workopolis, Monster | Not fetched. These sites block server-side requests, so the jobs go to Needs-Input and the descriptions are filled in during a supervised Claude in Chrome session in my own browser, at human speed |
| CBC career services | Read from the employer's career site: Workday and BambooHR through their own job data addresses, and other sites through the standard schema.org `JobPosting` block many career pages include. Postings that say they're closed or filled are rejected automatically |
| Himalayas | Included in the API response |

I also tested finding Indeed postings on the employers' own career sites through a search engine. Only 1 to 4 of 13 could be found, since staffing agencies and small companies rarely have their own listings, so the no-description title rule turned out to be the better fix.

### Email layouts change

Every email parser depends on how that board lays out its alerts, and boards redesign them without notice. In December 2026 two did:

- **Monster** moved its click tracker from `click.mg.monster.com` to `trk.mg.alerts-monster.com`, wrapped each job card in one big link with the title link inside it, and replaced the company and location `<span>`s with `<strong>Company</strong><br />Location`. The old parser found no job cards at all. The parser now reads each 18px title link's opening tag on its own (so the outer link can't hide it), accepts both tracker addresses, and reads company and location from either layout.
- **Indeed** started sending one-job match emails (subject "Title @ Company"). The title is a `dm-title` link through `cts.indeed.com`, followed by "Company · Location", the pay, and job-detail tags such as Full-time and Remote. The parser keeps its digest-email code unchanged and falls back to this layout only when none of the old title links are found. The work-arrangement tag fills the arrangement column and the other tags go in flags. The short, cut-off description preview in these emails is left out on purpose, so the job still goes to Needs-Input instead of being rated on part of a description.

How these were fixed: each parser was run outside n8n against the real emails that failed, the cause was found from the HTML, and the fixed parser was checked against the same emails before going back into the workflow (25 of 25 Monster jobs, the Indeed job with all its fields). An email from another board run through each parser still gives the "No job cards found" error, so the safety net still works.

### Failures stay visible

Nothing fails silently:

- A parser that finds no job cards (usually a changed email template) writes a row with a `Parse error` reason instead of returning nothing.
- Geocoding, description, checklist and rating failures are written to the row's `notes` column, and the job is kept.
- Every rejected job carries a reason, including which rule or rating rejected it.
- The Himalayas step only stops the run if requests fail and no jobs come back at all.

The one failure that used to be silent was an IMAP trigger switching itself off: nothing runs, so nothing is written. The six-hourly restart (see [Keeping the email triggers running](#keeping-the-email-triggers-running)) caps that gap at six hours.

### Sheet details

- Rows are appended with automatic column mapping, so the Code node's output field names are the column headers. The rating step strips its working fields before writing.
- Indeed, Workopolis and Monster links are very long, so they're written as `=HYPERLINK(...)` formulas with short link text.
- Descriptions are trimmed to 45,000 characters to stay under Google Sheets' 50,000-character cell limit.

## Known limitations and next steps

- **Alert timing.** Email alerts can arrive later than ideal for applying early.
- **Small test set.** The rating setup was chosen on 40 jobs. The Rejected tab's reasons are there so mistakes can be spotted and the prompt or profile adjusted.
- **The profile needs upkeep.** Ratings are only as good as the profile; new skills, certifications or experience need adding as they happen.
- **Needs-Input still takes a supervised session,** both to read the postings and to rate them.
- **Template drift.** Each email parser depends on that board's current email layout, so a redesign means updating the parser (see [Email layouts change](#email-layouts-change)).
- **Up to six hours of delay** when the IMAP triggers drop, until the next scheduled restart.
- **Emails are marked read when fetched,** not after they're processed, so a run that fails partway can leave an email read but not fully processed. Polling Gmail directly would fix this, at the cost of the OAuth setup described above.
