# 07 · Loops & Comprehensions — Solutions

## Part 1
```python
# Core
for i in range(1, 11):
    print(i)

# Stretch
total = 0
for i in range(1, 101):
    total += i
print(total)   # 5050

# Bonus
tasks = ["email", "standup", "code", "review"]
for i, t in enumerate(tasks, start=1):
    print(i, t)
```

## Part 2
```python
# Core
n = 5
while n > 0:
    print(n)
    n -= 1
print("Go!")

# Stretch
print([n * n for n in range(1, 11)])

# Bonus
nums = [1, 2, 3, 4, 5, 6]
print([n for n in nums if n % 2 == 0])
```
