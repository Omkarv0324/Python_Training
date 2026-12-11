# 08 · Functions & Modules — Solutions

## Part 1
```python
# Core
def area(width, height):
    return width * height
print(area(3, 4))
print(area(10, 2))

# Stretch
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"
print(greet("Ada"))
print(greet("Ada", "Hi"))

# Bonus
def is_even(n):
    return n % 2 == 0
for n in range(1, 11):
    print(n, is_even(n))
```

## Part 2
```python
# Core
def total(*args):
    return sum(args)
print(total(1, 2, 3, 4))

# Stretch
people = [("Ada", 36), ("Alan", 41), ("Grace", 29)]
print(sorted(people, key=lambda p: p[1]))

# Bonus
# myutils.py
def shout(s): return s.upper()
def whisper(s): return s.lower()
# other script:
# import myutils
# print(myutils.shout("hi"))
```
