# 07 · Loops & Comprehensions

## Part 1 — `for` loops & `range()`

**What you'll learn**
- `for item in sequence:` over lists, strings, dicts
- `range(stop)`, `range(start, stop)`, `range(start, stop, step)`
- `enumerate()` for index + value
- The accumulator pattern (building up a sum/total/list)
- Looping over `dict.items()`

**Try the demos:** `demo-scripts/for_loops.py`, `demo-scripts/accumulate.py`

**Why it matters:** Batch processing is the heart of automation — loop over every file,
row, or record and do the same thing to each.

**Key takeaways**
- `for x in things:` runs the body once per item.
- `range(n)` gives 0..n-1; add a step for counting by 2s, backwards, etc.
- `enumerate(things)` gives `(index, value)` pairs.

---

## Part 2 — `while` loops, `break`/`continue`, comprehensions

**What you'll learn**
- `while condition:` and how to avoid infinite loops
- `break` (stop early) and `continue` (skip to the next iteration)
- The "keep asking until the input is valid" pattern
- List comprehensions: `[x*2 for x in items]`
- Filtered comprehensions: `[x for x in items if ...]`; dict comprehensions

**Try the demos:** `demo-scripts/while_loops.py`, `demo-scripts/comprehensions.py`

**Why it matters:** `while` loops retry until something succeeds (checking an API, waiting
for a file). Comprehensions transform or filter a whole collection in one readable line.

**Key takeaways**
- `while` repeats until its condition is false — always change something inside.
- `break` exits the loop; `continue` skips to the next iteration.
- `[expr for x in seq if cond]` is a compact transform + filter.

**Next:** [08 · Functions & Modules](../08-functions-and-modules/notes.md)
