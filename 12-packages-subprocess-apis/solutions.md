# 12 · Packages, subprocess & APIs — Solutions

```python
# Core
import datetime
print(datetime.date.today().strftime("%Y-%m-%d"))

# Stretch
import subprocess, sys
r = subprocess.run([sys.executable, "--version"], capture_output=True, text=True)
print(r.stdout.strip())

# Bonus
import json
data = json.loads('{"id": 1, "title": "demo"}')
print(data["id"], data["title"])
```
