# 09 · Files & Paths

**What you'll learn**
- Reading text: `open()`, `.read()`, `.readlines()`, looping over a file
- Writing & appending: modes `"w"` vs `"a"`
- The `with open(...) as f:` context manager (closes files automatically)
- OS-independent paths with `pathlib.Path` (`/` operator, `.exists()`, `.suffix`, `.name`)
- Listing/creating folders and moving files (`Path.iterdir()`, `os`, `shutil`)

**Try the demos:** `demo-scripts/read_write.py`, `demo-scripts/paths_demo.py`

**Why it matters:** Reading inputs and writing outputs is at the core of nearly every
automation. `pathlib` lets your scripts run unchanged on Windows, macOS, and Linux.

**Key takeaways**
- Always use `with open(path) as f:` — it closes the file for you.
- Modes: `"r"` read, `"w"` overwrite, `"a"` append.
- Use `pathlib.Path` for paths — never hand-build strings with `\` or `/`.

**Next:** [10 · CSV & JSON](../10-csv-and-json/notes.md)
