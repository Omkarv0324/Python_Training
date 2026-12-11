# 05 · Dicts & Sets

**What you'll learn**
- Dictionaries: `{key: value}`, lookup `d[key]`, `.get()`, add/update, `.keys()/.values()/.items()`
- Looping over a dict
- Sets: uniqueness, membership tests, `|` `&` `-` operations
- Choosing the right structure (list vs tuple vs dict vs set)

**Try the demos:** `demo-scripts/dict_basics.py`, `demo-scripts/set_basics.py`

**Why it matters:** Dicts model records (config settings, JSON responses). Sets remove
duplicates and answer "have I seen this before?" fast — great for processing logs or IDs.

**Key takeaways**
- Dict = labeled data: `user["email"]`; use `.get(key, default)` to avoid errors.
- Set = unique items + fast membership: `seen = set()`.
- Rule of thumb: ordered list → `list`; fixed group → `tuple`; labeled → `dict`; unique → `set`.

**Next:** [06 · Conditions](../06-conditions/notes.md)
