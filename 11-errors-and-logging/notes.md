# 11 · Error Handling & Logging

**What you'll learn**
- Reading tracebacks (the bottom line is the actual error)
- `try` / `except` / `else` / `finally`
- Catching specific exceptions (`FileNotFoundError`, `ValueError`) vs bare `except`
- Raising your own errors with `raise`; validating input
- `logging` basics (levels, and why it beats `print` for automation)

**Try the demos:** `demo-scripts/errors_demo.py`, `demo-scripts/logging_demo.py`

**Why it matters:** Automation that runs unattended MUST handle the unexpected — a missing
file, a bad row, a flaky network. Good error handling + logging is the difference between
a script you can trust overnight and one that silently fails.

**Key takeaways**
- Catch specific exceptions; let unexpected ones surface.
- `finally` always runs — use it for cleanup.
- Prefer `logging` over `print` for anything that runs unattended.

**Next:** [12 · Packages, subprocess & APIs](../12-packages-subprocess-apis/notes.md)
