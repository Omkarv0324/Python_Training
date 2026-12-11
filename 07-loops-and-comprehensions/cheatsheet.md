# 07 · Loops & Comprehensions — Cheat Sheet

## for loops
```python
for item in [1, 2, 3]:
    print(item)

for i in range(5):           # 0..4
    print(i)
range(2, 11, 2)              # 2,4,6,8,10

for i, v in enumerate(items, start=1):
    print(i, v)
```

## while loops
```python
n = 3
while n > 0:
    print(n)
    n -= 1          # change something or loop forever!

break      # exit the loop now
continue   # skip to next iteration
```

## Comprehensions
```python
[x * 2 for x in nums]
[x for x in nums if x % 2 == 0]
{name: len(name) for name in names}
```
