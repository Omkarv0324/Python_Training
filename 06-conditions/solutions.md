# 06 · Conditions — Solutions

```python
# Core
n = int(input("Number: "))
if n > 0:
    print("positive")
elif n < 0:
    print("negative")
else:
    print("zero")

# Stretch
score = int(input("Score: "))
if score >= 90:
    print("A")
elif score >= 80:
    print("B")
elif score >= 70:
    print("C")
elif score >= 60:
    print("D")
else:
    print("F")

# Bonus
age, has_ticket = 20, True
if age >= 18 and has_ticket:
    print("entry allowed")
```
