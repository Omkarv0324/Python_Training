# 03 · Strings — Cheat Sheet

## Strings
```python
s = "hello world"
len(s)                  # 11
s[0], s[-1]             # 'h', 'd'
s[0:5]                  # 'hello'  (slicing)
s[::-1]                 # reverse
s.upper() s.lower() s.title() s.strip()
s.replace("world", "there")
s.split(" ")            # ['hello', 'world']
f"{name} is {count}"    # f-string
f"{price:.2f}"          # 2 decimals
```

## Input
```python
x = input("Name: ")         # always a string
n = int(input("Age: "))     # convert for math
```
