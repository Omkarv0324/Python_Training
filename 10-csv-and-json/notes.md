# 10 · Structured Data — CSV & JSON

**What you'll learn**
- CSV with the `csv` module: `csv.reader`, `csv.DictReader`, `csv.DictWriter`
- JSON with the `json` module: `json.load/loads`, `json.dump/dumps`
- When to use which (CSV = tables/spreadsheets, JSON = nested/API data)
- Round-tripping: read → transform → write

**Try the demos:** `demo-scripts/csv_demo.py`, `demo-scripts/json_demo.py`

**Why it matters:** Reports, exports, configs, and API responses are almost always CSV or
JSON. Being comfortable with both makes Python a data-automation workhorse.

**Key takeaways**
- `csv.DictReader` gives each row as a dict keyed by header — very readable.
- `json.dump(obj, f, indent=2)` writes pretty JSON; `json.load(f)` reads it back.
- CSV values are strings — convert numbers yourself.

**Next:** [11 · Errors & Logging](../11-errors-and-logging/notes.md)
