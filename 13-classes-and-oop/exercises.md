# 13 · Classes & OOP — Exercises

Optional practice. Give each one a real try before checking `solutions.md`.

## Part 1 — Class basics
- **Core:** Write a `Dog` class with `name` and a `bark()` method that prints "Woof".
- **Stretch:** Add `__str__` to `Dog` so `print(dog)` shows a friendly string.

## Part 2 (advanced) — Properties & class methods
- **Core:** Write a `Temperature` class storing `celsius`; add a `@property` `fahrenheit` that computes `c * 9/5 + 32`.
- **Stretch:** Add a class attribute `unit = "metric"` and a `@classmethod` `from_fahrenheit(cls, f)` alternative constructor.
- **Bonus:** Make the `celsius` setter reject values below absolute zero (-273.15) by raising `ValueError`.

## Part 3 (advanced) — Inheritance, dunders, dataclasses
- **Core:** Make a `Shape` base class with `area()`; subclass `Rectangle` and `Circle` that override it.
- **Stretch:** Add `__repr__` and `__eq__` to a `Vector(x, y)` class; verify two equal vectors compare `True`.
- **Bonus:** Rewrite `Vector` as a `@dataclass(order=True)` and sort a list of vectors.
