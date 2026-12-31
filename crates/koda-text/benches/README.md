# `koda-text` Benchmarks and Memory Validation

**English** | [Português](README.pt-BR.md)

A reproducible suite of benchmarks, tail latency distribution, real RSS measurement and zero heap allocation checks for the `koda-text` core.

## Structure

| File | Tool | Role |
| :--- | :--- | :--- |
| `benches/fixtures.rs` | `SplitMix64` PRNG (fixed seed) | Deterministic generator for vertical fixtures (10k–5M LF/CRLF lines), giant lines (10/50 MiB), Unicode stress (ASCII, Latin, CJK, ZWJ emoji), a 520 MiB Tier 2 file on disk, a trace of 100k scattered edits and 100 simultaneous cursors |
| `benches/engine_benchmarks.rs` | `divan` + `AllocProfiler` | Throughput, times (fastest/median/mean/slowest) and allocation count/bytes per operation across the 5 architectural axes |
| `benches/latency_and_rss.rs` | `hdrhistogram` + native RSS API | Individual samples recorded in nanoseconds (**p50, p95, p99, p99.9, max**, never averaging percentiles) and the real RSS of the process before/after opening and editing 520 MiB in Tier 2 |
| `tests/dhat_zero_alloc.rs` | `dhat` (`#[global_allocator]`) | Integration test that guarantees **0 blocks / 0 bytes** allocated on the heap with a warm cache for `Viewport2D` (`viewport_into`) and the `byte_to_point` / `byte_to_point_utf16` conversions |

## Commands

```bash
# Full benchmark suite (divan + HdrHistogram/RSS)
cargo bench --workspace

# Only the divan micro/macro benchmarks (with AllocProfiler)
cargo bench -p koda-text --bench engine_benchmarks

# Only the tail latency harness (HdrHistogram) and real RSS on 520 MiB
cargo bench -p koda-text --bench latency_and_rss

# Zero heap allocation check (dhat)
cargo test -p koda-text --test dhat_zero_alloc
```

The reference results (v0.1 baseline) are documented in [`docs/benchmarks/baseline-v0.1.md`](../../../docs/benchmarks/baseline-v0.1.md) (in Portuguese).
