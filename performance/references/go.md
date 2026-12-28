# Performance in Go

Read when the code being made faster is Go. Benchmark mechanics (`b.Loop()`, `benchstat`, `-count`) are in the go skill's testing.md. Checked on go1.27.1 and go1.27.5, darwin/arm64.

## Commands
- `go test -run='^$' -bench=Name -benchmem -count=10 ./pkg` on base and branch, then `benchstat base.txt branch.txt`. Why: `-run='^$'` skips the tests; benchstat says when a difference is noise.
- `go test -run='^$' -bench=Name -cpuprofile cpu.out -memprofile mem.out ./pkg`, then `go tool pprof -top cpu.out` and `go tool pprof -sample_index=alloc_space -top mem.out`. Why: `alloc_space` counts every byte allocated, which is what the garbage collector pays for. It is the default for a `go test -memprofile` file (checked); a live heap profile may default to `inuse_space`, which shows only what is still held (not checked), so pass the flag.
- `go build -gcflags=-m ./pkg` prints escape decisions; "escapes to heap" on a hot line is an allocation to remove.

## Measured on go1.27.1 (Apple M4, scratch module)
- `bytes.IndexByte` over 1 MiB: about 10 µs; a `for range` byte loop: about 245 µs, so about 24x.
- `regexp.MustCompile` inside the call: about 2.0 µs and 43 allocations per match; compiled once: about 0.28 µs and none.
- Cloning a 32 KiB buffer 64 times: about 113 µs and 2 MiB; re-slicing it 64 times: about 24 ns and nothing.
- `fmt.Sprintf("%d", n)`: about 28 ns and 1 allocation; `strconv.AppendInt` into a reused buffer: about 6 ns and none.

## Traps
- `bytes.IndexAny(s, chars)` reads `chars` as UTF-8. A set holding `"\xC3\xA9"` is the one character é, so a lone `0xC3` byte is not found, and a raw byte `0xA9` inside UTF-8 text is missed. For raw bytes at or above `0x80`, call `bytes.IndexByte` once per byte.
- A sub-slice shares the backing array: keeping a small slice of a big buffer keeps the whole buffer alive, and appending to it can overwrite the original. Copy the small part out when you keep it.
- `fmt.Sprintf` in a hot loop allocates; append into a reused buffer with `strconv.Append*`.
- Secrets: keep `subtle.ConstantTimeCompare` (after the length check) on the fast path; jumping to candidates with `IndexByte` is fine, the final compare must stay constant time.

## Many regexes over the same text
- Parse each rule with `regexp/syntax.Parse(expr, syntax.Perl)` and `Simplify()`, then walk the tree for the literals every match must start with. Decline the rule (use the full regexp) when any branch can start with anything, such as `.*`, `^\s*` or a big class. Why: one unbounded branch makes the literal set incomplete.
- The parser merges an alternation of single characters into a character class, so `(?:a|b|...|z)` arrives as `[a-z]`, not as 26 literals.
- To run a rule only at a candidate position, compile `\A(?s:.)(?:` + rule + `)` and start one rune before the candidate, so `\b` and `^` see the real character on the left; at position 0 use `\A(?:` + rule + `)`.
- Under `(?i)`, `U+017F` (long s) matches `s` and `U+212A` (Kelvin sign) matches `k`. Lowercasing only ASCII misses them, so send any text holding either rune down the full regexp.
- `FindReaderIndex` with your own `io.RuneReader` that counts runes gives a work limit per run; when it runs out, fall back to `FindAllStringIndex`. Why: a run that reads far past the candidate costs more than the plain search.
- Try candidates in ascending order and skip those before the end of the last match. Why: that reproduces `FindAll`'s leftmost-first, non-overlapping results.
- Build each rule's fast form lazily with `sync.OnceValue`. Why: package start-up stays the same and rules that never run are never compiled. Count the first-call compile as one-time cost when reporting memory.
- Measured: a scan of a 39 MB folder against 434 rules went from about 18.9 s to 3.0 s (Apple M4, interleaved runs, 3 rounds). Before the change, 91% of CPU was in `regexp`'s `machine.step` and `machine.add`.

## More traps
- `slices.Compact` and `slices.Delete` zero the elements between the new and old length. Keep only the returned slice; calling `Compact` twice on the same backing array, or reading through an old header, picks up zero values.
- Merging k sorted streams: a `[N]int` array with a known small N keeps the cursors on the stack, where building and sorting a positions slice allocates for every input.
- `go test -bench ... -benchtime 1x` includes lazy setup in the per-op numbers; add a `-benchtime 20x` run to see the steady cost.
