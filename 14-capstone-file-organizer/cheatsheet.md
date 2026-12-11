# 14 · Capstone — Cheat Sheet

## The automation shape
```
read a folder  →  decide (per file)  →  act (move/rename/write)  →  log
```

## Building blocks used
```python
from pathlib import Path
import shutil, logging, sys

CATEGORIES = {"images": {".jpg", ".png"}}       # config as a dict
for item in Path(folder).iterdir():             # read
    if item.is_dir(): continue
    dest = Path(folder) / "images"              # decide
    dest.mkdir(exist_ok=True)
    shutil.move(str(item), str(dest / item.name))   # act
    log.info("Moved %s", item.name)             # log

target = sys.argv[1] if len(sys.argv) > 1 else "."   # command-line argument
```

## Safety habits
- Test on a copy or a demo folder first.
- Wrap per-file work in `try`/`except` so one bad file doesn't stop the run.
- Log every action so you can see (and undo) what happened.
