# 12 · Packages, `pip`/`venv`, Standard Library, `subprocess` & HTTP APIs

**What you'll learn**
- Importing standard library modules; a quick tour: `datetime`, `random`, `pathlib`, `collections`
- Third-party packages: `pip install`, and why virtual environments (`venv`) matter
- Creating/activating a venv (commands for every OS below)
- Running external programs with `subprocess.run()`
- Fetching data over HTTP with `requests`; parsing a JSON API response

**Try the demos:** `demo-scripts/stdlib_tour.py`, `demo-scripts/subprocess_demo.py`,
`demo-scripts/api_demo.py` (works offline too — it falls back to sample data)

**Why it matters:** Real automations pull in libraries, call other tools, and talk to web
APIs. A `venv` keeps each project's dependencies separate and reproducible.

**Key takeaways**
- One venv per project: create, activate, then `pip install`.
- `subprocess.run([...], capture_output=True, text=True)` runs any command.
- `requests.get(url).json()` fetches and parses JSON in two steps.

**venv quick reference**
```
python -m venv .venv
# Windows:        .venv\Scripts\activate
# macOS / Linux:  source .venv/bin/activate
pip install requests
```

**Next:** [13 · Classes & OOP](../13-classes-and-oop/notes.md)
