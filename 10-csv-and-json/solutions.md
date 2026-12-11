# 10 · CSV & JSON — Solutions

```python
# Core
import csv
rows = [{"name": "Ada", "score": 92}, {"name": "Alan", "score": 88}, {"name": "Grace", "score": 95}]
with open("s.csv", "w", newline="") as f:
    w = csv.DictWriter(f, fieldnames=["name", "score"])
    w.writeheader(); w.writerows(rows)
with open("s.csv", newline="") as f:
    for row in csv.DictReader(f):
        print(row)

# Stretch
with open("s.csv", newline="") as f:
    for row in csv.DictReader(f):
        if int(row["score"]) >= 90:
            print(row["name"])

# Bonus
import json
with open("config.json", "w") as f:
    json.dump({"enabled": True, "level": "info"}, f, indent=2)
with open("config.json") as f:
    print(json.load(f)["level"])
```
