---
name: performance
description: Makes slow or memory-hungry code fast by measuring first - a benchmark with real-sized and worst-case input, a CPU and allocation profile, then removing the waste the profile shows (copies, per-call allocation, byte-by-byte loops, repeated searches, work repeated per call, work on the hot path) while a slow, obviously correct oracle proves the output did not change. Use when code is slow, allocates too much, times out on big input, when the user asks to optimise, speed up, profile or benchmark something, asks "why is this slow", wants a before-and-after number, or a change claims a speedup, even if they never say "performance". Not for a slow SQL query - use database; not for production latency dashboards or alerts - use observability.
---

# Performance

Find where the time and memory really go, remove that waste, and prove the output is unchanged. A guess at the bottleneck is usually wrong, and a speedup without a number is a claim, not a result.

## Quick start
1. Write a benchmark with real-sized input and a worst case.
2. Profile it; read the top lines for CPU and for allocated bytes.
3. Fix only what the top lines show, then re-run the same benchmark on the base and the branch.
4. Keep a slow, obviously correct version as an oracle and fuzz the fast code against it.
5. Report before and after: time, memory, input size, machine.

## Workflow

### 1. Measure the right thing
- Benchmark the real input size and shape, plus a worst case built to hit the slow path (every byte a candidate, every key colliding). Why: clean, small input hides quadratic behaviour.
- Run base and branch with the same benchmark, the same toolchain and the same machine, several runs each. Why: numbers from different setups can't be compared.
- Write down the basis of every number (input size, unit, runs). Why: a number on the wrong basis is worse than none.

### 2. Profile before changing code
- Take a CPU profile and an allocation profile, and read allocated bytes as well as CPU. Why: in garbage-collected languages, allocating and collecting often costs more than the work itself.
- Pick the top line. Leave everything else alone. Why: a change off the profile adds risk for no gain.

### 3. Remove the waste
Look for these, in this order; they are where the big multiples come from:
- **Copying on each step**: cloning a buffer, converting bytes to strings, copying a slice in a loop. Work in place on slices or views of the data.
- **Allocating per call or per read** what could be reused: a fresh buffer each read, a new map each request. Reuse one owned by the struct.
- **Byte-by-byte loops** where the standard library has a search (index-of-byte, index-of-substring). Those are tuned with SIMD instructions, which check many bytes per CPU step; use them to jump to the next candidate.
- **Searching the same region again**: remember where the next match of each needle is instead of rescanning. Why: rescanning turns a linear pass quadratic.
- **Building output piece by piece**: append whole runs at once; size the output up front when the size is known.
- **Fixed work done per call**: compiling patterns, building tables or templates. Build once at construction.
- **Work on the hot path that can move**: to write time, refresh time, a background job or startup.

### 4. Keep it correct and safe
- Fuzz the fast code against a slow oracle that is obviously right (for example, check every needle at every position). Why: fast code breaks at chunk boundaries, overlaps and non-ASCII input.
- Keep security properties: a secret compared in constant time stays constant time; a fail-closed check stays fail-closed. Why: a faster equal check can leak a secret through timing.
- No cache, pool, worker or extra goroutine unless the profile shows the cost it removes. Why: each brings invalidation, contention or lifetime bugs.

### 5. Report
- Before and after for each benchmark case, with memory, and what changed in one line each.
- Anything still slow gets profiled again before being called acceptable.

## Example
**Input:** "Scrubbing a 16 MiB response takes 400 ms, make it faster."
**Output:** The allocation profile shows 9.1 GB allocated per body: every candidate byte cloned the 32 KiB pending buffer. Scanning in place, jumping between candidates with index-of-byte and reusing the read buffer takes clean bodies from 406 ms to 6.1 ms and 9.1 GB to 0.2 MB; the worst case drops from 11.9 s to 306 ms. A fuzz test against an every-position oracle still passes.

## Gotchas
- A micro-benchmark the compiler optimises away reports a fantasy number; keep results used (in Go, `b.Loop()` does this).
- Byte-set searches can read the set as text characters, not raw bytes; see the language reference.
- Comparing numbers across toolchain versions or on a loaded machine shows noise as a change.

## Replies
Lead with the before-and-after numbers and their basis. Talk to the user in simple English: short sentences, everyday words, and a technical term only where it is needed, explained the first time it appears.

## References
- [references/go.md](references/go.md) - read when the code is Go: benchmark and pprof commands, escape analysis, and Go-specific traps.
