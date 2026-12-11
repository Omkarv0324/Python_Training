# 11 · Errors & Logging — Cheat Sheet

## try / except
```python
try:
    risky()
except FileNotFoundError:
    ...
except ValueError as e:
    print(e)
else:
    print("ok")        # no exception
finally:
    cleanup()          # always runs

raise ValueError("bad input")
```

## logging
```python
import logging
logging.basicConfig(level=logging.INFO)
log = logging.getLogger("app")
log.info("..."); log.warning("..."); log.exception("...")
```
