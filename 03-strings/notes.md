# 03 · Strings — Methods, Slicing, f-strings, `input()`

**What you'll learn**
- Quotes (single/double), concatenation, `len()`
- Indexing & slicing: `s[0]`, `s[-1]`, `s[1:4]`, `s[::-1]`
- Core methods: `.upper() .lower() .title() .strip() .replace() .split() .startswith()`
- f-strings & number formatting: `f"{price:.2f}"`, alignment
- `input()` returns a string; the `int(input(...))` pattern

**Try the demos:** `demo-scripts/greeter.py`, `demo-scripts/text_clean.py`,
`demo-scripts/file_namer.py`, `demo-scripts/log_formatter.py`

**Why it matters:** Most automation is text wrangling — cleaning names, reformatting logs,
generating consistent filenames. String methods do most of that work.

**Key takeaways**
- Slicing extracts parts: `s[start:stop]` (stop is excluded).
- String methods return NEW strings; chain them: `s.strip().lower()`.
- f-strings are the modern way to format: `f"Total: {total:.2f}"`.

**Next:** [04 · Lists & Tuples](../04-lists-and-tuples/notes.md)
