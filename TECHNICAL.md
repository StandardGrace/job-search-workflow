# Technical notes

How the workflow is built and why. For what it does and how to set it up, see the [README](README.md).

## Stack

| Part | Used for |
|---|---|
| **n8n** (self-hosted on my homelab) | Runs the whole intake pipeline: IMAP triggers, a daily schedule, Code nodes and Google Sheets nodes |
| **Ollama** with `qwen3:8b` (same network) | Answers a fixed checklist about each posting |
| **OpenStreetMap Nominatim** | Turns job locations into coordinates for the distance check |
| **Google Sheets** (service account) | The working list: every job lands on a tab and moves between tabs as it's triaged |
| **Google Drive** | One folder per application, holding the tailored documents |
| **Claude** (chat, and Claude in Chrome) | The supervised parts: filling in descriptions, rating matches, tailoring applications |
| **[RatTracer](https://github.com/StandardGrace/job-tracker)** | My own tracker for applications after they're sent |

Nearly all the logic lives in Code nodes (JavaScript), using n8n's built-in `this.helpers.httpRequest` for web calls. That keeps each step's rules readable in one place and easy to change as the search criteria shift.

## Design decisions

### Email alerts as the main intake

The job boards already do the searching and send the results by email. Reading those emails means no scraping of the boards' search pages, no accounts at risk of being blocked, and no fighting their bot protection.

The trade-off is timing: daily alerts can arrive later than I'd like for applying early. I started with email anyway, and the design leaves room for other intake sources. The Himalayas API and the CBC career services emails were added that way: each source gets its own parser, and all of them feed the same chain.

### Fixed rules plus a narrow model step, not an AI agent

The pipeline runs unattended, so it has to be dependable. An agent that decides its own steps adds flakiness and a black box, and unreliable automation is slower than doing the work by hand. Small local models are also weak at multi-step tool use and at nuanced writing. A large local model tried on resume tailoring was both slow and poor.

So the work is split by what each part is good at:

- **Plain code** does everything that can be written as a rule: parsing, duplicate checks, distance, salary maths, and the final keep/flag/reject decision.
- **The local model** does one narrow job: read a posting and answer a fixed set of questions. It never decides whether a job is kept.
- **A larger model with me watching** (Claude in chat) does the judgement calls: rating matches and tailoring applications.

### Keeping the model's answers reliable

The Stage 2 call to Ollama is set up to make a small model as predictable as possible:

- **`qwen3:8b`** was chosen after trying a few local models; it gave the best results most consistently.
- **A JSON schema** is passed in Ollama's `format` field, so the reply always parses and every field is one of the allowed values (`yes`/`no`, a fixed list of role types, and so on).
- **Temperature 0 and thinking off**, for consistent, quick answers.
- **"main_work" comes first.** The model has to name what the job actually builds, tests or checks (a web app, banking software, pipe manufacturing) before it classifies anything. This catches "Quality Analyst" postings that are really about manufacturing or construction.
- **Explicit tie-breaks.** A software tester at a roofing or insurance company still counts as a software job. With no description and an ambiguous title, the model answers "yes", so a person checks it instead of it being silently dropped.
- **Input is capped** at 12,000 characters of description, within an 8,192-token context.

If the call fails, the job isn't lost: it's kept and flagged `model check failed`.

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

### Stable job IDs and two layers of duplicate checking

The same job often shows up in several alert emails, sometimes from different boards. Each parser builds an ID that stays the same every time the job appears:

| Source | ID built from |
|---|---|
| LinkedIn | The job number in the link |
| Indeed and Workopolis | A hash of title, company and location. Workopolis runs on Indeed, so both use the same hash and a job arriving from both is caught |
| Monster | The real posting ID, decoded from the base64 data inside Monster's click-tracking link |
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

### Failures stay visible

Nothing fails silently:

- A parser that finds no job cards (usually a changed email template) writes a row with a `Parse error` reason instead of returning nothing.
- Geocoding, description and model failures are written to the row's `notes` column and flagged.
- The Himalayas step only stops the run if requests fail and no jobs come back at all.

### Sheet details

- Rows are appended with automatic column mapping, so the Code node's output field names are the column headers.
- Indeed, Workopolis and Monster links are very long, so they're written as `=HYPERLINK(...)` formulas with short link text.
- Descriptions are trimmed to 45,000 characters to stay under Google Sheets' 50,000-character cell limit.

## Known limitations and next steps

- **Alert timing.** Email alerts can arrive later than ideal for applying early.
- **Manual triage.** Rating matches and filling in Needs-Input descriptions still take a supervised session. Bringing more AI into the initial pipeline is the main candidate for improvement.
- **Template drift.** Each email parser depends on that board's current email layout, so a redesign means updating the parser.
