# Data dictionary and metadata

## Dataset metadata

| Item | Value |
|---|---|
| Title | The African AI Ownership Ledger |
| Version | 0.1 |
| Release date | 4 December 2026 |
| Coverage | 17 cases: AI ventures, public AI projects, AI-relevant data assets and compute projects that operate in, are built in, or use data from Africa |
| Unit of observation | One case per row |
| Files | `data/ledger.csv` (UTF-8, comma-separated, RFC 4180 quoting, header row) and `data/ledger.json` (UTF-8, an array of objects with the same field names) |
| Licence | CC BY 4.0 (data and text); MIT (code) |
| Attribution | "The African AI Ownership Ledger, Destiny Innosuccess Ogwuche" |
| Sources | Public sources only (company releases, model cards, papers, government releases, press). Each row lists its sources. |
| Personal data | None beyond the names of public companies and projects. See `PRIVACY.md`. |
| Update policy | Rows carry an `as_of` date. Corrections keep the case ID and are recorded in the git history. |

## How to access the data

- Download `data/ledger.csv` or `data/ledger.json` directly from this repository, or clone it with `git clone https://github.com/AmbitfulAI/african-ai-ownership-ledger`.
- Open the CSV in any spreadsheet program, or read it with any programming language (for example `pandas.read_csv` in Python or `read.csv` in R).
- View the dashboard at https://ambitfulai.github.io/african-ai-ownership-ledger/ or open `index.html` locally in any browser. It has no external dependencies.

## Fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable case identifier, `AOL-001` onward. Never reused. |
| `name` | string | Name of the venture, project, model or asset. |
| `country` | string | Country or countries where the case was founded, operates or is built. |
| `incorporation_or_hq` | string | Where the controlling entity is incorporated or headquartered, as stated in public sources. |
| `type` | string | Kind of case, for example model developer, application, data asset, compute infrastructure. |
| `what_it_builds` | string | Short description of the product, model or asset. |
| `data_origin` | string | Where the training or operating data comes from and who controls it. |
| `base_model` | string | The base model or API the product is built on, if any. |
| `model_weights` | string | Who holds the model weights (open, proprietary, local, foreign). |
| `compute` | string | Where training and inference run, and who owns that infrastructure, if disclosed. |
| `owners_and_funders` | string | Owners, acquirers and main funders, as publicly reported. |
| `layer_data` | category | Score for the data layer: Local, Local (open), Local, foreign-controlled, Mixed, Foreign, Not disclosed, Not assessed, Not applicable. |
| `layer_model` | category | Score for the model layer: Local, Local (open), Local (claimed), Mixed, Foreign, Not disclosed, Not applicable. |
| `layer_compute` | category | Score for the compute layer: Local, Mixed, Foreign, Not disclosed, Not applicable. |
| `layer_company` | category | Score for the company layer: Local, Community, Foreign. |
| `category` | category | One of: Owned here; Local team, foreign core; Built here, owned abroad; Commons; Infrastructure. Definitions are in `METHOD.md`. |
| `evidence` | category | A (primary or official source, or several independent reports), A (self-disclosed), or B (single press report or unconfirmed company claim). |
| `as_of` | date (YYYY-MM-DD) | Date the row was last checked. |
| `sources` | string | Public source links, separated by semicolons. |
| `notes` | string | Short interpretation and caveats. |

"Not disclosed" means the information is not public; it is recorded rather than guessed. Gaps in disclosure are themselves a finding.
