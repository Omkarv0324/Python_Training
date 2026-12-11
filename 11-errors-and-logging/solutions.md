# 11 · Errors & Logging — Solutions

```python
# Core
def safe_int(text):
    try:
        return int(text)
    except ValueError:
        return 0

# Stretch
def safe_int(text):
    try:
        return int(text)
    except ValueError:
        return 0
    finally:
        print("done")

# Bonus
def set_price(p):
    if p < 0:
        raise ValueError("price cannot be negative")
    return p
try:
    set_price(-1)
except ValueError as e:
    print(e)
```
