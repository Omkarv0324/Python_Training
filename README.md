# Python Automation Training — Student Course Pack

Welcome! This course takes you from zero Python to writing scripts that automate real
work — renaming files, cleaning data, calling APIs, and organizing folders. No prior
programming experience is needed; if you've used another language, you'll move quickly.

- **Organized by topic:** 15 topics, each building on the previous ones. Topics 01–14 are
  the core course; topic 15 (and the advanced parts of 13) are optional extras.
- **Works on:** Windows, macOS, and Linux
- **Format:** Each session is a short lecture with live demos. You don't need to code
  during class — just follow along. Practice exercises are optional homework.

---

## How to Use This Pack

```
python-training/
├── README.md              # you are here
├── extra-practice.md      # more challenges + bonus topics to explore
└── NN-topic-name/
    ├── notes.md           # what the topic covers + key takeaways
    ├── cheatsheet.md      # one-page quick reference
    ├── exercises.md       # optional practice (core / stretch / bonus)
    ├── solutions.md       # answers — try the exercises first!
    └── demo-scripts/      # the scripts shown in class; run them yourself
```

For each topic:

1. Read `notes.md`.
2. Run the demo scripts yourself and tweak them — break things on purpose and see what
   happens.
3. (Optional) Try `exercises.md`, then compare with `solutions.md`.
4. Keep `cheatsheet.md` handy.

---

## Topics

### Core Data
| #  | Topic | Covers |
|----|-------|--------|
| 01 | [Getting Started](01-getting-started/notes.md) | REPL, scripts, `print()`, comments, variables |
| 02 | [Numbers & Types](02-numbers-and-types/notes.md) | math operators, types, type conversion |
| 03 | [Strings](03-strings/notes.md) | methods, slicing, f-strings, `input()` |
| 04 | [Lists & Tuples](04-lists-and-tuples/notes.md) | create, index, slice, methods, unpacking |
| 05 | [Dicts & Sets](05-dicts-and-sets/notes.md) | key–value data, membership, choosing a structure |

### Logic & Reusable Code
| #  | Topic | Covers |
|----|-------|--------|
| 06 | [Conditions](06-conditions/notes.md) | `if`/`elif`/`else`, comparison & logical operators, truthiness |
| 07 | [Loops & Comprehensions](07-loops-and-comprehensions/notes.md) | `for`, `range()`, `while`, `break`/`continue`, comprehensions |
| 08 | [Functions & Modules](08-functions-and-modules/notes.md) | params, returns, scope, `*args`/`**kwargs`, lambdas, importing |

### Applied Automation
| #  | Topic | Covers |
|----|-------|--------|
| 09 | [Files & Paths](09-files-and-paths/notes.md) | read/write/append, `with`, `pathlib`, `shutil` |
| 10 | [CSV & JSON](10-csv-and-json/notes.md) | `csv`, `json`, read → transform → write |
| 11 | [Errors & Logging](11-errors-and-logging/notes.md) | `try`/`except`/`finally`, `raise`, `logging` |
| 12 | [Packages, subprocess & APIs](12-packages-subprocess-apis/notes.md) | stdlib, `pip`, `venv`, `subprocess`, `requests` |
| 13 | [Classes & OOP](13-classes-and-oop/notes.md) | class basics; *advanced:* properties, inheritance, dunders, dataclasses |
| 14 | [Capstone: File Organizer](14-capstone-file-organizer/notes.md) | everything above in one useful script |

### Advanced (Optional)
| #  | Topic | Covers |
|----|-------|--------|
| 15 | [Concurrency](15-concurrency/notes.md) | threads, the GIL, `asyncio`, multiprocessing, choosing the right tool |

> Want more practice or ready to go further (testing, web scraping, Git)? See
> [`extra-practice.md`](extra-practice.md).

---

## Setup (do this before you start)

1. Install Python 3.12+ from https://python.org (on Windows, check **"Add Python to PATH"**
   during install).
2. Install VS Code and the official Python extension.
3. Open a terminal and check it worked: `python --version` (or `python3 --version`).
4. Download or clone this pack into a folder you'll use for the course.

To run a demo script:

```
python 01-getting-started/demo-scripts/hello.py     # Windows
python3 01-getting-started/demo-scripts/hello.py    # macOS / Linux
```

> **OS note:** Use `python` on Windows and `python3` on macOS/Linux. Everything else in
> the course works the same on every OS.
