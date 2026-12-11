# 09 · Files & Paths — Cheat Sheet

## Files
```python
with open("f.txt", "r") as f:      # modes: r, w, a
    content = f.read()

with open("f.txt") as f:
    for line in f: ...

with open("f.txt", "w") as f:      # overwrite
    f.write("line\n")
with open("f.txt", "a") as f:      # append
    f.write("more\n")
```

## pathlib (OS-independent)
```python
from pathlib import Path
p = Path("data") / "report.csv"    # use / to join
p.name  p.stem  p.suffix  p.parent
p.exists()  p.is_dir()
for item in Path(".").iterdir(): ...
Path("out").mkdir(exist_ok=True)
```

## Moving & copying
```python
import shutil
shutil.move("a.txt", "archive/a.txt")
shutil.copy("a.txt", "backup.txt")
```
