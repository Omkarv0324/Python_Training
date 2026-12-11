# 14 · Capstone — A File Organizer

**What you'll learn**
- How a complete automation script is put together: a **file organizer** that sorts a
  folder into subfolders by file type, with logging and error handling
- Project structure & writing a good `README`
- Where to go next: testing with `pytest`, web scraping, Git — all in `../extra-practice.md`

**Try the demo:** `demo-scripts/capstone_file_organizer.py`

```
python capstone_file_organizer.py                  # safe: builds and sorts a demo folder
python capstone_file_organizer.py /path/to/folder  # sort a real folder
```

**Why it matters:** This is a genuinely useful tool you can run on your own Downloads
folder. It combines files, loops, functions, dicts, error handling, and logging in one script.

**Key takeaways**
- The full automation shape: read a folder → decide → act → log.
- Small functions + a config dict (`CATEGORIES`) make the script easy to extend.
- You now have the foundation to learn testing, scraping, and Git on your own.

**Next (advanced):** [15 · Concurrency](../15-concurrency/notes.md)
