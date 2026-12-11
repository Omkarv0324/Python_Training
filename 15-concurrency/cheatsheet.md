# 15 · Concurrency — Cheat Sheet

## Pick the right tool
| Workload                    | Tool                         |
|-----------------------------|------------------------------|
| I/O-bound, moderate scale   | `ThreadPoolExecutor`         |
| I/O-bound, huge scale       | `asyncio`                    |
| CPU-bound                   | `ProcessPoolExecutor`        |
| Already fast / sequential   | no concurrency               |

> **GIL:** threads don't run Python bytecode in parallel — great for *waiting* (I/O),
> useless for *computing* (CPU). Use processes for CPU-bound work.

## Threads
```python
from concurrent.futures import ThreadPoolExecutor, as_completed

with ThreadPoolExecutor(max_workers=8) as pool:
    results = list(pool.map(fetch, urls))        # ordered
    futures = [pool.submit(fetch, u) for u in urls]
    for f in as_completed(futures):              # as they finish
        print(f.result())

import threading
lock = threading.Lock()
with lock:                 # protect shared mutable state
    shared += 1
```

## asyncio
```python
import asyncio

async def fetch(x):
    await asyncio.sleep(1)         # non-blocking wait
    return x

async def main():
    results = await asyncio.gather(fetch(1), fetch(2), fetch(3))

asyncio.run(main())
# NEVER use blocking time.sleep / heavy CPU inside async code.
```

## Multiprocessing
```python
from concurrent.futures import ProcessPoolExecutor

def heavy(n): return sum(i*i for i in range(n))

if __name__ == "__main__":         # REQUIRED guard (Windows/macOS spawn)
    with ProcessPoolExecutor() as pool:
        results = list(pool.map(heavy, inputs))
```
