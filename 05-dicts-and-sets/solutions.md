# 05 · Dicts & Sets — Solutions

```python
# Core
book = {"title": "Dune", "author": "Herbert", "year": 1965}
for key, value in book.items():
    print(f"{key}: {value}")

# Stretch
print(book.get("pages", "unknown"))

# Bonus
nums = [1, 1, 2, 3, 3, 3, 4]
print(set(nums))
```
