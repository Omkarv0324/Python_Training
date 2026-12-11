# 13 · Classes & OOP — Cheat Sheet

## Basics
```python
class Task:
    def __init__(self, title):
        self.title = title
        self.done = False
    def complete(self):
        self.done = True
    def __str__(self):
        return self.title

t = Task("write report"); t.complete()
```

## Deeper (advanced)
```python
class Account:
    currency = "USD"              # CLASS attribute (shared)

    def __init__(self, owner, balance=0):
        self.owner = owner        # INSTANCE attribute
        self._balance = balance   # _ = internal by convention

    @property                     # read like an attribute: a.balance
    def balance(self):
        return self._balance

    @balance.setter               # validate on assignment
    def balance(self, v):
        if v < 0: raise ValueError("no negative")
        self._balance = v

    @classmethod                  # alternative constructor
    def joint(cls, a, b):
        return cls(f"{a} & {b}")

    @staticmethod                 # related helper, no self/cls
    def valid(amount):
        return amount > 0
```

## Inheritance & polymorphism
```python
class Base:
    def run(self): return "base"

class Child(Base):
    def __init__(self, x):
        super().__init__()        # call parent __init__
        self.x = x
    def run(self):                # override
        return super().run() + " + child"

isinstance(obj, Base)             # True for subclasses
```

## Dunder (magic) methods
```python
def __repr__(self): ...   # debug:  repr(obj)
def __str__(self):  ...   # print:  str(obj)
def __eq__(self, other): ...   # ==
def __lt__(self, other): ...   # <  (enables sorting)
def __len__(self): ...         # len(obj)
def __add__(self, other): ...  # obj + other
```

## Dataclasses
```python
from dataclasses import dataclass, field

@dataclass(order=True)            # auto __init__/__repr__/__eq__/ordering
class Point:
    x: int
    y: int

@dataclass
class Bag:
    items: list = field(default_factory=list)   # mutable default
```
