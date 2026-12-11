# 10 · CSV & JSON — Cheat Sheet

## CSV
```python
import csv
with open("f.csv", newline="") as f:
    for row in csv.DictReader(f):   # row is a dict
        print(row["name"])

with open("f.csv", "w", newline="") as f:
    w = csv.DictWriter(f, fieldnames=["name", "score"])
    w.writeheader(); w.writerows(rows)
```

## JSON
```python
import json
json.dump(obj, f, indent=2)        # write to file
data = json.load(f)                # read from file
json.dumps(obj)  /  json.loads(s)  # string <-> object
```
