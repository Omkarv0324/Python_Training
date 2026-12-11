# 15 · Concurrency — Exercises

Optional practice. Give each one a real try before checking `solutions.md`.

## Part 1 — Threading
- **Core:** Use `ThreadPoolExecutor.map` to run a `sleep(0.5)` "fetch" over 8 URLs; confirm it's ~0.5s not 4s.
- **Stretch:** Increment a shared counter from 4 threads WITHOUT a lock, then WITH a `Lock`; compare results.
- **Bonus:** Use `submit` + `as_completed` and print results in completion order.

## Part 2 — asyncio
- **Core:** Write two `async def` coroutines that `await asyncio.sleep(...)`; run them with `asyncio.gather`.
- **Stretch:** Time the gather version vs awaiting them sequentially; explain the difference.
- **Bonus:** Write an async function that fetches N fake URLs concurrently and returns a list of results.

## Part 3 — Multiprocessing + choosing the tool
- **Core:** Use `ProcessPoolExecutor.map` to run a CPU-bound `sum(i*i ...)` over 4 inputs.
- **Stretch:** Time sequential vs process-parallel; report the speedup.
- **Bonus:** Write a one-paragraph "which tool?" guide: when you'd pick threads vs asyncio vs multiprocessing vs nothing.
