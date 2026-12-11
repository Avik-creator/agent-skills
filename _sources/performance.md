# Sources

Written 2026-12-11 from the author's own work. No third-party text was copied.

| Upstream | License | Taken |
|---|---|---|
| Author's working rules | n/a | Measure before optimising, state each number with its basis, profile any slow number before calling it acceptable, no cache, queue or worker without a measured reason |
| A streaming credential scrubber speedup in a private Go service (2026-12-11) | n/a | The method and the worked example: the allocation profile found a 32 KiB clone per candidate byte (9.1 GB per 16 MiB body); scanning in place, jumping with `bytes.IndexByte`, appending whole runs and reusing the read buffer took 406 ms to 6.1 ms; a fuzz test against an every-position oracle caught the `bytes.IndexAny` UTF-8 trap in a first draft |

## Verification
Every number and trap in `references/go.md` was run on go1.27.1, darwin/arm64 (Apple M4), in a scratch module with `-benchmem -count=3`:
- `bytes.IndexByte` against a byte loop over 1 MiB; `regexp.MustCompile` per call against once; `bytes.Clone` against re-slicing; `fmt.Sprintf` against `strconv.AppendInt`.
- `bytes.IndexAny(s, "\xC3\xA9")` returned -1 on a body holding a lone `0xC3`; `bytes.IndexAny(u, "\xA9x")` returned -1 on `"aéb"` while `bytes.IndexByte(u, 0xA9)` returned 2.
- `go tool pprof -top` on a `go test -memprofile` file printed `Type: alloc_space`. The default for a live heap profile was not checked, and the reference says so.

## Refresh
Re-run the scratch benchmarks on the newest Go and update the numbers and the "Checked on" line in `references/go.md`.
