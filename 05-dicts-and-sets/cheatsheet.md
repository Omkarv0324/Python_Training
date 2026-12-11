# 05 · Dicts & Sets — Cheat Sheet

## Dicts
```python
user = {"name": "Ada", "age": 36}
user["name"]; user.get("city", "n/a")
user["city"] = "London"
for k, v in user.items(): ...
```

## Sets
```python
unique = set([1, 1, 2])     # {1, 2}
"a" in unique
a | b, a & b, a - b         # union, intersection, difference
```

## Which one?
| Need                 | Use     |
|----------------------|---------|
| Ordered, changeable  | `list`  |
| Fixed group          | `tuple` |
| Labeled values       | `dict`  |
| Unique items         | `set`   |
