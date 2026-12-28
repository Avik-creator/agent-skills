---
name: performance
description: Makes slow or memory-hungry code fast by measuring first - a benchmark with real-sized and worst-case input, a CPU and allocation profile, then removing the waste the profile shows (copies, per-call allocation, byte-by-byte loops, repeated searches, work repeated per call, work on the hot path) while a slow, obviously correct oracle proves the output did not change. Use when code is slow, allocates too much, times out on big input, when a scanner, linter or rule engine runs many patterns slowly, when the user asks to optimise, speed up, profile or benchmark something, asks "why is this slow", wants a before-and-after number, or a change claims a speedup, even if they never say "performance". Not for a slow SQL query - use database; not for production latency dashboards or alerts - use observability.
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
- Run base and branch with the same benchmark, the same toolchain and the same machine, several runs each, interleaved (base, branch, base, branch). Why: numbers from different setups can't be compared, and back-to-back batches pick up drift such as heat or a background job.
- Measure a single run and many runs apart. Why: one run includes one-time setup (lazy compiles, warm caches); many runs show the steady cost per call.
- Compare the branch with the previous commit as well as with main. Why: a big total win can hide a regression the last commit added.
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
- **Running every pattern over every byte**: when many patterns check the same text, work out from each pattern the literals every match must start with, search for those, and run the pattern only at those positions. Fall back to the full pattern whenever the shortcut can't be proven exact. Why: most patterns match nowhere, so nearly all their time is spent failing.
- **Collecting then sorting** what can be merged as it comes: walk several sorted streams with a small fixed buffer instead of building and sorting one big list. Why: the list is allocated again for every input.
- **One core doing all the work** on large items: split the work for each large item across cores, hand out the largest items first, and join results in their original order. Why: one big item otherwise sets the finish time while other cores sit idle.

### 4. Keep it correct and safe
- Fuzz the fast code against a slow oracle that is obviously right (for example, check every needle at every position). Why: fast code breaks at chunk boundaries, overlaps and non-ASCII input.
- Run the whole program on base and branch over a real corpus and byte-compare the output, after normalising fields that differ for unrelated reasons (commit hashes, timestamps). Why: it catches changes the unit tests never look at.
- Check what that corpus exercises. If its output touches 29 of 434 rules, add a per-rule test that builds inputs from each rule and fails when any rule gets no compared case. Why: an identical diff over rules that never fire proves nothing about them.
- Break each guard on purpose and watch a test go red. A change that survives is a missing test or an equivalent change; say which. Why: a test that never fails guards nothing.
- Keep security properties: a secret compared in constant time stays constant time; a fail-closed check stays fail-closed. Why: a faster equal check can leak a secret through timing.
- No cache, pool, worker or extra goroutine unless the profile shows the cost it removes. Why: each brings invalidation, contention or lifetime bugs.

### 5. Report
- Before and after for each benchmark case, with memory, and what changed in one line each.
- Anything still slow gets profiled again before being called acceptable.

## Example
**Input:** "Scrubbing a 16 MiB response takes 400 ms, make it faster."
**Output:** The allocation profile shows 9.1 GB allocated per body: every candidate byte cloned the 32 KiB pending buffer. Scanning in place, jumping between candidates with index-of-byte and reusing the read buffer takes clean bodies from 406 ms to 6.1 ms and 9.1 GB to 0.2 MB; the worst case drops from 11.9 s to 306 ms. A fuzz test against an every-position oracle still passes.

**Input:** "This scanner takes 18 s on a 39 MB folder."
**Output:** The CPU profile is 91% regex matching, spread flat over 434 rules that almost never match. Running each rule only where one of its required start literals appears, with the full rule as a fallback, takes it to 3.0 s in interleaved runs. The whole-program output is byte-identical, and a per-rule property test plus fuzzing compare the fast path with the original on all 431 rules it covers.

## Gotchas
- A micro-benchmark the compiler optimises away reports a fantasy number; keep results used (in Go, `b.Loop()` does this).
- Byte-set searches can read the set as text characters, not raw bytes; see the language reference.
- Comparing numbers across toolchain versions or on a loaded machine shows noise as a change.

## Replies
Lead with the before-and-after numbers and their basis. Talk to the user in simple English: short sentences, everyday words, and a technical term only where it is needed, explained the first time it appears.

## References
- [references/go.md](references/go.md) - read when the code is Go: benchmark and pprof commands, escape analysis, and Go-specific traps.
