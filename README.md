# LeadGen Skill (`/leadgen`)

A lightweight, installable **Agent Skill** that bootstraps **Sellbird** in any project (even an **empty folder**) and collects deduplicated, enriched leads from plain-English requests into CSV or Excel files under `Data/<Country>/<State>/`.

## What It Does

- Works from **natural-language prompts** — just say what leads you want, where, and how many.
- **No rigid schema** — extracts the default fields (`Name`, `Phone Number`, `Email`, `Country`, `Address`, `Website`) or any custom columns/format you request.
- **Zero-config start** — clones and sets up [Sellbird](https://github.com/ethanplusai/sellbird) automatically on first run and uses **free OpenStreetMap** discovery by default (no API key required).
- **Safe by design** — collection only; email and LinkedIn sending stay disabled.
- **Deduplicated output** — re-running for the same location preserves existing leads.

## Prerequisites

- **Git**
- **Python 3.11+**
- **Node.js** (for `npx`)
- An AI coding agent that supports Agent Skills

## Step-by-Step Setup & Usage

### Step 1: Create or open a project folder

You can start from a completely **empty folder**:

```powershell
mkdir my-leads
cd my-leads
```

### Step 2: Install the skill

```powershell
npx skills add gauravk310/LeadGen --skill leadgen
```

> You can also install manually by copying `.agents/skills/leadgen/` into your project.

### Step 3: Run `/leadgen` with your request

Describe what you want in plain English. **Target** and **Location** are mandatory; **Limit**, **Fields**, and **Format** are optional:

```text
/leadgen top 15 <target> from <city>
/leadgen find 25 <target> in <area>, <state>
/leadgen collect <target> in <state>, <country> as Excel
/leadgen <target> in <city> with name, email, phone, and website
```

If you omit either the **target** or **location**, the agent will ask you for it before running discovery.

### Step 4: Automatic first-run bootstrap

On your first run in a fresh folder, the skill automatically:

1. Checks that `git` and Python 3.11+ are available.
2. Clones `https://github.com/ethanplusai/sellbird.git` into `sellbird/`.
3. Creates a Python virtual environment (`sellbird/.venv`) and installs `sellbird` and `openpyxl`.
4. Creates `Data/`, `scripts/`, `config.json`, `.env` (from template), `.gitignore`, and a collection-only `sellbird/sellbird.local.yaml`.
5. Runs Sellbird discovery for your requested target, location, and limit.
6. Generates a tailored `scripts/collect_leads.py` (and `scripts/csv_to_excel.py` if you requested Excel) to enrich websites, deduplicate rows, and export your leads.

### Step 5: Check your output

Leads are saved automatically to:

```text
Data/<Country>/<State>/<area_or_state>_leads.csv
```

*(Plus `.xlsx` if you asked for Excel.)*

Default CSV columns:

```csv
Name,Phone Number,Email,Country,Address,Website
```

## Optional: Discovery API Keys (`.env`)

Default discovery uses **OpenStreetMap** — no API key is needed. For broader coverage, you can add optional keys to `.env`:

| Variable | Provider |
| --- | --- |
| `SERPER_API_KEY` | [Serper.dev](https://serper.dev) (Google Search API) |
| `TINYFISH_API_KEY` | [TinyFish](https://agent.tinyfish.ai/api-keys) (free-tier web search) |
| `SCAVIO_API_KEY` | [Scavio](https://scavio.dev) (Google Maps + Search) |
| `DATAFORSEO_LOGIN` / `DATAFORSEO_PASSWORD` | [DataForSEO](https://app.dataforseo.com) (local business & SERP data) |

> Never commit your `.env` file to Git.

## Repository Structure

```text
LeadGen/
├── .agents/
│   └── skills/
│       └── leadgen/
│           ├── SKILL.md
│           └── templates/
│               ├── config.json
│               └── .env.example
├── .gitignore
└── README.md
```
