# 13 · Classes & Object-Oriented Programming

Part 1 is a gentle intro. Parts 2 and 3 are **advanced** — feel free to do the capstone
(topic 14) first and come back to them later.

## Part 1 — Class basics

**What you'll learn**
- What a `class` is, `__init__`, `self`, methods — just enough to structure a project

**Try the demo:** `demo-scripts/oop_intro.py`

**Key takeaways**
- A class bundles data + behavior; `self` refers to the instance.
- `__init__` sets up a new object's starting data.

---

## Part 2 (advanced) — State, methods, properties

**What you'll learn**
- Instance attributes vs **class attributes** (shared across instances)
- `@property` — computed/validated attributes that look like plain fields
- `@staticmethod` and `@classmethod` (and the `cls` parameter)
- Encapsulation convention: `_private` / name-mangled `__very_private`

**Try the demos:** `demo-scripts/class_vs_instance.py`, `demo-scripts/bank_account.py`

**Why it matters:** Classes model "things with state + behavior" — a bank account, a
download job, a config object. Properties let you add validation without breaking code
that already uses `obj.balance`.

**Key takeaways**
- Instance attributes are per-object; class attributes are shared by all instances.
- `@property` turns a method into a read-only/validated attribute.
- Use `@classmethod` for alternative constructors; `@staticmethod` for related helpers.

---

## Part 3 (advanced) — Inheritance, polymorphism, dunders & dataclasses

**What you'll learn**
- Inheritance: subclassing, overriding, `super().__init__(...)`
- Polymorphism: same method name, different behavior per class
- Dunder (magic) methods: `__repr__`, `__str__`, `__eq__`, `__len__`, `__lt__`
- `@dataclass` — auto `__init__`/`__repr__`/`__eq__`, `field(default_factory=...)`, `order=True`
- When a dataclass beats a hand-written class (and when it doesn't)

**Try the demos:** `demo-scripts/inheritance.py`, `demo-scripts/dunders.py`,
`demo-scripts/dataclasses_demo.py`

**Why it matters:** Inheritance models "is-a" relationships (a `RetryTask` is a `Task`).
Dunders make your objects behave like built-ins (sortable, comparable, printable).
Dataclasses remove boilerplate for the record-like objects automation is full of.

**Key takeaways**
- `super().__init__()` runs the parent's setup; override methods to specialize.
- Implement `__repr__` for debugging and `__eq__`/`__lt__` to compare/sort objects.
- Reach for `@dataclass` for data-holding classes — less code, fewer bugs.

**Next:** [14 · Capstone: File Organizer](../14-capstone-file-organizer/notes.md)
