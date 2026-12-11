# 15 · Concurrency (Advanced) — Threads, asyncio & Multiprocessing

**Before you start:** make sure you're comfortable with functions (08), errors (11), and
classes (13).

## Part 1 — Concurrency concepts + threading

**What you'll learn**
- **Why concurrency:** overlap waiting (network, disk) to finish sooner
- The key distinction: **I/O-bound** vs **CPU-bound** work
- The **GIL** (Global Interpreter Lock) in plain terms: threads don't run Python code truly
  in parallel, but they DO help when waiting on I/O
- `threading.Thread` basics; the danger of shared mutable state (race conditions) + `Lock`
- `concurrent.futures.ThreadPoolExecutor` — the modern, simpler API (`map`, `submit`)

**Try the demos:** `demo-scripts/threading_basics.py`, `demo-scripts/threadpool.py`,
`demo-scripts/race_condition.py`

**Why it matters:** Downloading 50 files or calling 50 API endpoints: threads let the
waiting overlap, turning minutes into seconds.

**Key takeaways**
- Threads shine for **I/O-bound** work (network/disk), not CPU-heavy math (GIL).
- Prefer `ThreadPoolExecutor` over raw `Thread` — cleaner and safer.
- Shared mutable state needs a `Lock`, or you get race conditions.

---

## Part 2 — Async with `asyncio`

**What you'll learn**
- `async def`, `await`, coroutines, and the event loop
- `asyncio.run(main())`, `asyncio.gather(...)` to run many coroutines concurrently
- `asyncio.sleep` vs blocking `time.sleep` (why blocking breaks async)
- Threads vs async: both tackle I/O-bound work — async = one thread, many awaited tasks
- Async HTTP libraries (`aiohttp`/`httpx`) — mentioned; the demos don't need a network

**Try the demos:** `demo-scripts/asyncio_basics.py`, `demo-scripts/asyncio_gather.py`

**Why it matters:** Async scales to thousands of concurrent I/O tasks with low overhead —
ideal for high-volume API calls, chat bots, or live data feeds.

**Key takeaways**
- `await` yields control while waiting, letting other coroutines run.
- `asyncio.gather(*tasks)` runs coroutines concurrently and collects results.
- Never call blocking functions (`time.sleep`, heavy CPU) inside async code.

---

## Part 3 — Multiprocessing + choosing the right tool

**What you'll learn**
- `multiprocessing` / `ProcessPoolExecutor`: real parallelism across CPU cores (bypasses the GIL)
- Process overhead and why data is pickled between processes
- **How to choose:**
  - I/O-bound, moderate scale → **threads** (`ThreadPoolExecutor`)
  - I/O-bound, huge scale → **asyncio**
  - CPU-bound → **multiprocessing** (`ProcessPoolExecutor`)
  - Simple/sequential is fast enough → don't add concurrency at all
- Pitfalls: race conditions, deadlocks, over-parallelizing, harder debugging

**Try the demos:** `demo-scripts/multiprocessing_demo.py`, `demo-scripts/cpu_vs_io.py`

**Why it matters:** Resizing 10,000 images or crunching numbers benefits from
multiprocessing. Run `cpu_vs_io.py` to see *measured* timings that show why the tool must
match the workload.

**Key takeaways**
- The GIL means threads DON'T speed up CPU-bound work — use processes for that.
- `ProcessPoolExecutor` mirrors `ThreadPoolExecutor` — same API, real parallelism.
- Match the tool to the workload: threads/async for I/O, processes for CPU, nothing if it's
  already fast enough.
