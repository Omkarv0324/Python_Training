# 09 · Files & Paths — Solutions

```python
# Core
with open("log.txt", "w") as f:
    f.write("a\nb\nc\n")
with open("log.txt") as f:
    print(f.read())

# Stretch
with open("log.txt", "a") as f:
    f.write("d\n")
with open("log.txt") as f:
    for line in f:
        print(line.rstrip())

# Bonus
from pathlib import Path
p = Path("data/report_2026.csv")
print(p.name, p.stem, p.suffix)   # report_2026.csv report_2026 .csv
```
