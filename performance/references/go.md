# Performance in Go

Read when the code being made faster is Go. Benchmark mechanics (`b.Loop()`, `benchstat`, `-count`) are in the go skill's testing.md. Checked on go1.27.1, darwin/arm64.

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
