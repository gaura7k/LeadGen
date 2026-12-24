---
name: leadgen
description: >-
  Bootstraps Sellbird if missing and collects targeted leads from natural-language
  requests (e.g. target type, optional count/limit, and location) into
  deduplicated CSV/Excel files under Data/<Country>/<State>/. Use when the user
  invokes /leadgen or asks to find, gather, or collect leads.
---

# LeadGen (`/leadgen`)

Bootstraps a workspace (even an **empty folder**), understands the user's natural-language lead request, runs **Sellbird** discovery, generates a tailored collection/enrichment script in the user's workspace, and exports a clean, deduplicated CSV (and optional Excel workbook) to `Data/<Country>/<State>/`.

## Natural-Language Inputs

The user can describe what they want in plain English — no rigid command syntax required:

```text
/leadgen top 15 <target> from <city>
/leadgen find 25 <target> in <area>, <state>
/leadgen collect <target> in <state>, <country>
/leadgen <target> near <city> with name, email, phone, and website
```

Extract these details from the user's request:
- **Target(s)** *(mandatory)* — business/organization type(s) to find (from the prompt, or fall back to `target` in `config.json` if already set)
- **Location** *(mandatory)* — **Country**, **State / Region**, and optional **Area / City**
  - If the user only gives a city/area name, infer its State/Region and Country when unambiguous.
- **Limit** *(optional)* — requested count (e.g. `top 15` → `--limit 15`; default `100` if omitted)
- **Fields / Format** *(optional)* — custom columns to extract or output format (CSV / Excel). If omitted, use the default schema below.

**If target or location is missing (or genuinely ambiguous), stop and ask the user for the missing mandatory details before running discovery.**

## Skill Bundle Layout

```text
.agents/skills/leadgen/
├── SKILL.md
└── templates/
    ├── config.json
    └── .env.example
```

## Workspace Paths (relative to project root)

| Item | Path |
| --- | --- |
| Target config | `config.json` (`target`: array of strings) |
| Environment file | `.env` (copied from template; optional keys) |
| Generated scripts | `scripts/` (created in workspace as needed) |
| Output root | `Data/<Country>/<State>/` |
| Output CSV | `Data/<Country>/<State>/<area_or_state>_leads.csv` |
| Sellbird repo | `sellbird/` |
| Sellbird Python (Windows) | `sellbird/.venv/Scripts/python.exe` |
| Sellbird Python (macOS/Linux) | `sellbird/.venv/bin/python` |
| Sellbird config | `sellbird/sellbird.local.yaml` |
| Sellbird database | `sellbird/data/sellbird.db` |

## Output Schema (Default — Customizable)

By default, generated CSV / Excel files use these headers:

```csv
Name,Phone Number,Email,Country,Address,Website
```

If the user asks for **different, fewer, or extra fields** (or custom filtering, sorting, or Excel formatting), generate the workspace script(s) to match their exact requested schema.

## Step 0: First-Time Setup (Empty Folder or Missing Prerequisites)

Run only the parts that are missing in the user's workspace:

1. **Check prerequisites**
   - Verify `git` and **Python 3.11+** are installed. If either is missing, tell the user how to install it and stop.

2. **Clone and install Sellbird** (if `sellbird/` does not exist)
   ```powershell
   git clone https://github.com/ethanplusai/sellbird.git sellbird
   ```
   Create a virtual environment and install dependencies:
   - **Windows (PowerShell):**
     ```powershell
     python -m venv sellbird/.venv
     sellbird/.venv/Scripts/python.exe -m pip install -e sellbird openpyxl
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv sellbird/.venv
     sellbird/.venv/bin/python -m pip install -e sellbird openpyxl
     ```

3. **Create workspace files and folders** (if missing)
   - Create `Data/` and `scripts/` directories.
   - If `config.json` does not exist, copy `.agents/skills/leadgen/templates/config.json` to `config.json`.
   - If `.env` does not exist, copy `.agents/skills/leadgen/templates/.env.example` to `.env` and tell the user:
     - Default discovery uses **free OpenStreetMap** — no API keys are required to start.
     - Optional discovery keys (`SERPER_API_KEY`, `TINYFISH_API_KEY`, `DATAFORSEO_LOGIN`/`DATAFORSEO_PASSWORD`, `SCAVIO_API_KEY`) are documented inside `.env`.
   - Ensure `.gitignore` contains `.env` (and optionally `sellbird/.env` and `sellbird/data/`).
   - If `sellbird/sellbird.local.yaml` does not exist, create it with safe collection-only defaults:
     ```yaml
     persona:
       name: "Lead Research"
       company: "LeadGen"
       role: "Research"
       email: "hello@example.com"
       linkedin: ""
       tone: "professional, concise"

     icp:
       industries: []
       company_size: ""
       titles: []
       geography: []
       hiring_signals: []

     channels:
       email:
         enabled: false
         provider: "gmail"
         max_daily_sends: 0
         require_approval: true
         send_to_risky: false
       linkedin:
         enabled: false
     ```

## Step 1: Resolve targets, location, limit & fields

- **Target (mandatory):** If the user named target type(s) in their prompt, use those (and optionally update `config.json` `target` if the user wants them saved as defaults). Otherwise, read `target` (array of strings) from `config.json`.
- **Location (mandatory):** Confirm **Country**, **State / Region**, and optional **Area / City**.
- **If either Target or Location is missing, stop and ask the user to provide them before continuing.**
- Do **not** invent or hardcode targets or locations.
- **Limit (optional):** If the user specified a count (e.g. "top 15"), use it as `--limit <N>` (otherwise default to `100`).
- **Fields / Format (optional):** Use the user's requested columns and output format (CSV by default; add Excel `.xlsx` if requested). Otherwise use the default schema.

## Step 2: Update Sellbird targeting (`sellbird/sellbird.local.yaml`)

- Set `icp.industries` to the resolved target list.
- Set `icp.geography` to `["<Area>, <State>, <Country>"]` (or `["<State>, <Country>"]` if no Area was given).
- Always keep `channels.email.enabled: false` and `channels.linkedin.enabled: false` (collection only — **never** send).

## Step 3: Run discovery & generate tailored scripts

1. **Discover leads with Sellbird** (run inside `sellbird/`):
   - Windows: `sellbird/.venv/Scripts/sellbird.exe discover --provider osm --city "<Area, State, Country>" --limit <N> --max-spend 1.0`
   - macOS/Linux: `sellbird/.venv/bin/sellbird discover --provider osm --city "<Area, State, Country>" --limit <N> --max-spend 1.0`
   - Uses free OpenStreetMap (`osm`) by default. If switching to a paid provider (`tinyfish`, `serper`, `dataforseo_serp`, `scavio_maps`, `scavio_search`), keep `--max-spend` conservative (default `1.00`).

2. **Generate `scripts/collect_leads.py` in the workspace** tailored to the user's requested fields and filters:
   - Read matching rows from `sellbird/data/sellbird.db` (`companies` table: `id, name, domain, website, location, phone`) filtered by the target location tokens.
   - Skip directory, aggregator, and social domains (e.g. `facebook.com`, `instagram.com`, `linkedin.com`, `youtube.com`, `twitter.com`, `x.com`, `wikipedia.org`, `yelp.com`, `yellowpages.com`, `justdial.com`, `sulekha.com`, `glassdoor.com`, `indeed.com`).
   - Enrich each company's homepage and up to 4 priority internal pages (`contact`, `about`, `team`, `leadership`, `management`, `director`, `admin`, `info`, `support`, `enquiry`/`inquiry`) using `httpx` and `sellbird.collectors.people` (`emails_on_page`, `menu_links`).
   - Extract the requested fields (by default: `Name`, `Phone Number`, `Email`, `Country`, `Address`, `Website`):
     - Filter out bogus emails (`example.com`, `sentry`, `wixpress`, `schema.org`, image extensions, `noreply`/`no-reply`).
     - Prefer primary business emails (`info`, `contact`, `hello`, `sales`, `office`, `enquiry`, `inquiry`, `admin`, `support`, `director`).
     - Extract clean international phone numbers (8–13 digits; ignore repeated digits and year ranges like `2024-2025`).
   - Create `Data/<Country>/<State>/` if missing and save to `Data/<Country>/<State>/<area_or_state>_leads.csv`.
   - Deduplicate against any existing rows in the target CSV (by `Name` + `Website`, case-insensitive) so previous leads are preserved.

3. **Run the generated script** using `sellbird/.venv`'s Python interpreter.

4. **Optional Excel export (`.xlsx`):**
   - If the user asks for Excel, generate `scripts/csv_to_excel.py` using `openpyxl` with:
     - Clean header styling, zebra striping, borders, frozen header row, auto-filter, auto-fit column widths, clickable hyperlinks for `Website` and `Email`, text format for `Phone Number`, and a `Summary` sheet with live formulas (`COUNTA`, `COUNTIF`).
   - Run it on the exported CSV to produce `<area_or_state>_leads.xlsx`.

## Step 4: Verify & report

- Confirm `Data/<Country>/<State>/<area_or_state>_leads.csv` exists and has the expected header row (default or user-requested fields).
- Report:
  - Output CSV path (and `.xlsx` path if generated)
  - Total rows & newly added rows
  - Count with Email and count with Phone Number (plus any other requested fields)
  - Any errors or unreachable sites

## Rules

- **Never** enable email or LinkedIn sending during lead collection.
- **Never** read, print, or commit `.env` secrets.
- **Never** hardcode country names, cities, or industry/target types in the skill.
- **Always** append/deduplicate when re-running for the same location.
