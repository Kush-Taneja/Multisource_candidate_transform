# Multi-Source Candidate Data Transformer

Deterministic Python engine for consolidating candidate data from recruiter CSVs, ATS JSON exports, GitHub profiles, and resume files into a validated, runtime-configurable JSON output. The system keeps a stable internal canonical profile, resolves identity and field conflicts, assigns confidence scores from source reliability and source agreement, then projects the canonical record into whatever submission or downstream schema is requested at runtime.

## Architecture

```text
CSV / ATS JSON / GitHub / Resumes
              |
              v
       Source Extractors
              |
              v
          RawRecord[]
              |
              v
   Identity Resolution + MergeEngine
              |
              v
       CanonicalProfile
              |
              v
 Runtime Projection Config
              |
              v
 Dynamic JSON Schema Validation
              |
              v
        Final Output JSON
```

## Repository Layout

```text
run.py                         CLI entry point
app.py                         Optional Gradio UI
requirements.txt               Python dependencies
src/models.py                  Pydantic canonical profile models
src/extractors/                CSV, JSON, GitHub, and resume extractors
src/normalizers.py             Phone, country, date, and skill normalization
src/merger.py                  Identity grouping, merge policy, provenance
src/confidence.py              Source reliability and agreement scoring
src/projection.py              Runtime field filtering and remapping
src/validator.py               Config-derived JSON Schema validation
examples/                      Sample inputs, configs, and expected outputs
tests/                         Pytest coverage for core behavior
```

## Prerequisites

- Python 3.12 or newer
- `pip`
- Internet access only if using the GitHub extractor or installing packages

## Installation

```bash
git clone <your-repository-url>
cd multisource_candidate_transformer-main
python -m venv .venv
```

Activate the environment:

```bash
# macOS/Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Usage Guide (CLI)

Run the transformer with the included sample candidate and default runtime config:

```bash
python run.py \
  --csv examples/candidate_1_ideal/input.csv \
  --json examples/candidate_1_ideal/input.json \
  --config examples/config.json \
  --out output.json
```

Windows PowerShell equivalent:

```powershell
python run.py `
  --csv examples/candidate_1_ideal/input.csv `
  --json examples/candidate_1_ideal/input.json `
  --config examples/config.json `
  --out output.json
```

Inspect the output:

```bash
cat output.json
```

The default config emits:

- `name` from canonical `full_name`
- `primary_email` from `emails[0]`
- `primary_phone` from `phones[0]`
- `all_skills` from `skills[].name`
- `overall_confidence`
- `provenance`

### Custom Runtime Configuration

The included `examples/custom_config.json` filters fields, remaps output keys, and omits missing values:

```json
{
  "fields": [
    { "path": "candidate_name", "from": "full_name", "type": "string", "required": true },
    { "path": "email", "from": "emails[0]", "type": "string" },
    { "path": "skills", "from": "skills[].name", "type": "string[]" },
    { "path": "current_title", "from": "headline", "type": "string" }
  ],
  "include_confidence": true,
  "include_provenance": false,
  "on_missing": "omit"
}
```

Run it with the same inputs:

```bash
python run.py \
  --csv examples/candidate_1_ideal/input.csv \
  --json examples/candidate_1_ideal/input.json \
  --config examples/custom_config.json \
  --out custom_output.json
```

Windows PowerShell:

```powershell
python run.py `
  --csv examples/candidate_1_ideal/input.csv `
  --json examples/candidate_1_ideal/input.json `
  --config examples/custom_config.json `
  --out custom_output.json
```

### Additional Inputs

GitHub profiles can be supplied through a text file with one username or GitHub URL per line:

```bash
python run.py \
  --github examples/github_users.txt \
  --config examples/config.json \
  --out github_output.json
```

Resume parsing supports `.pdf` and `.docx` files from a directory:

```bash
python run.py \
  --resumes examples/resumes \
  --config examples/config.json \
  --out resume_output.json
```

Inputs can be combined in one run:

```bash
python run.py \
  --csv examples/candidate_2_conflict/input.csv \
  --json examples/candidate_2_conflict/input.json \
  --github examples/github_users.txt \
  --resumes examples/resumes \
  --config examples/config.json \
  --out merged_output.json
```

## Runtime Config Contract

The projection config is intentionally separate from the canonical data model.

- `fields`: ordered list of fields to emit.
- `path`: output key name.
- `from`: canonical source path. If omitted, `path` is used as the source path.
- `type`: validation type. Supported values are `string`, `string[]`, and `number`.
- `required`: adds the field to the generated JSON Schema `required` list.
- `include_confidence`: includes `overall_confidence`.
- `include_provenance`: includes extraction and merge provenance.
- `on_missing`: one of `null`, `omit`, or `error`.

Supported path patterns include direct fields such as `full_name`, indexed arrays such as `emails[0]`, and list mapping such as `skills[].name`.

## Running Tests

```bash
pytest tests/
```

Current verification status: `13 passed`.

## Optional Web UI

Launch the manual exploration UI:

```bash
python app.py
```

The UI starts on port `7860` and allows CSV, JSON, GitHub text, resume uploads, and runtime config uploads.

## Assumptions & Descoping

- Identity resolution prioritizes email; if email is unavailable, it falls back to normalized name plus phone. If neither strong key exists, a UUID is generated.
- Source reliability is encoded as static priority and confidence tables: `ats_json`, `resume`, `github`, `csv`, then `notes` for merge priority; ATS has the strongest base confidence.
- The JSON extractor assumes an ATS file is either a list of candidate dictionaries or a single candidate dictionary.
- CSV headers are normalized by trimming, lowercasing, and replacing spaces with underscores.
- Phone numbers are normalized to E.164 with `phonenumbers` and a default `US` region.
- Country normalization is intentionally limited to a small lookup table plus existing two-letter country codes.
- Date normalization targets `YYYY-MM`, while `present`, `current`, and `now` become `Present`.
- Resume parsing is deliberately heuristic and section-based; it is not a semantic resume parser.
- GitHub extraction uses the public GitHub API and degrades gracefully on 403, 404, and network failures.
- Advanced fuzzy person matching, large-scale country normalization, authenticated ATS connectors, LLM-based resume parsing, persistent storage, and distributed batch orchestration are out of scope for this implementation.
