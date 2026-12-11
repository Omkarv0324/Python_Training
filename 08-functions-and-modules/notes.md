# 08 · Functions & Modules

## Part 1 — Define, params, returns, defaults, scope

**What you'll learn**
- `def name(params):` and calling functions
- Arguments vs parameters; positional vs keyword
- `return` values (and functions that return `None`)
- Default parameter values
- Local vs global scope; why globals are risky
- Docstrings for functions

**Try the demos:** `demo-scripts/functions_basics.py`, `demo-scripts/scope.py`

**Why it matters:** Functions turn a working snippet into a reusable tool. Automation grows
by combining small, named, testable functions instead of copy-pasting code.

**Key takeaways**
- Define once, call many times: DRY (Don't Repeat Yourself).
- `return` hands a value back; without it you get `None`.
- Variables inside a function are local — they don't leak out.

---

## Part 2 — `*args`/`**kwargs`, lambdas & a reusable helper module

**What you'll learn**
- Flexible arguments: `*args` (extra positional), `**kwargs` (extra keyword)
- `lambda` one-line functions; using them with `sorted(key=...)`
- Putting functions in a `.py` file and importing them (`import helpers`)
- The `if __name__ == "__main__":` guard

**Try the demos:** `demo-scripts/args_kwargs.py`, `demo-scripts/lambdas.py`,
`demo-scripts/helpers.py`, `demo-scripts/use_helpers.py`
(run `use_helpers.py` from inside `demo-scripts/` so it can find `helpers.py`)

**Why it matters:** Real automation lives in reusable modules you import across scripts.
A small, well-named helper library pays off quickly.

**Key takeaways**
- `*args`/`**kwargs` accept any number of extra arguments.
- `lambda x: x*2` is a tiny inline function — handy for `sorted`/`map`/`filter`.
- Put reusable functions in a module and `import` it; guard runnable code with
  `if __name__ == "__main__":`.

**Next:** [09 · Files & Paths](../09-files-and-paths/notes.md)
