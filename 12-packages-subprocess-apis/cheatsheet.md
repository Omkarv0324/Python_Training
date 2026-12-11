# 12 · Packages, subprocess & APIs — Cheat Sheet

## Virtual environments
```
python -m venv .venv
.venv\Scripts\activate         # Windows
source .venv/bin/activate      # macOS/Linux
pip install requests
```

## subprocess
```python
import subprocess, sys
r = subprocess.run([sys.executable, "--version"],
                   capture_output=True, text=True)
r.returncode, r.stdout, r.stderr
```

## HTTP
```python
import requests
requests.get(url, timeout=5).json()
```
