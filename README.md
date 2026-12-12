# ratelimiter

A header-only, thread-safe, per-client rate limiter in C++17. It ships two admission policies behind one generic interface, a deterministic test suite, ThreadSanitizer and AddressSanitizer CI jobs, and a benchmark.

| Policy | Idea | Per-client synchronisation |
| --- | --- | --- |
| `TokenBucket` | Token bucket in its GCRA form: one atomic "theoretical arrival time" per client | Lock-free CAS loop |
| `SlidingWindowCounter` | Weighted count of the current and previous fixed window, O(1) memory | Per-client mutex |

## Design

**Lock-free token bucket.** A textbook token bucket stores `(tokens, last_refill)`, which has to change together. GCRA keeps one number, the time at which the bucket would be empty (`TAT`). A request at `now` is allowed when `max(TAT, now) + interval - now <= burst * interval`, and allowing it is a single `compare_exchange_weak` on one `std::atomic<int64_t>`. There are no locks and no torn reads on the hot path. The same arithmetic gives an exact `retry_after_ns` for rejected requests.

**Client registry.** `RateLimiter<Policy>` keeps clients in a sharded `unordered_map` (64 shards by default). A known client costs one shared lock on one shard, so threads on different shards never contend. New clients are inserted under a unique lock with a re-check to avoid double insertion. Entries are `shared_ptr`, so `evict_idle()` can run concurrently with `allow()`.

**Eviction is lossless.** `evict_idle()` only removes clients whose state equals a fresh client (a full bucket, or two empty windows), so eviction never changes a decision.

**Deterministic time.** Every policy takes the timestamp as an argument (`allow(client, now_ns)`), so tests control the clock instead of sleeping.

The per-client path is lock-free for `TokenBucket`. The registry lookup is not lock-free (it takes a shared lock and bumps a `shared_ptr` reference count), and I would call that out honestly rather than claim the whole limiter is lock-free.

## Usage

```cpp
#include "ratelimiter/rate_limiter.hpp"
using namespace ratelimiter;

TokenBucketLimiter limiter({/*rate_per_sec=*/100.0, /*burst=*/20});

Decision d = limiter.allow("client-42");
if (!d.allowed) {
    // d.retry_after_ns is how long the client should wait
}

limiter.evict_idle(now_ns());  // call periodically to bound memory
```

## Build, test, benchmark

```bash
cmake -S . -B build
cmake --build build -j
ctest --test-dir build --output-on-failure

./build/bench --threads 8 --clients 1000 --seconds 5
```

Sanitizer builds:

```bash
cmake -S . -B build-tsan -DRL_SANITIZE_THREAD=ON  && cmake --build build-tsan  && ./build-tsan/tests
cmake -S . -B build-asan -DRL_SANITIZE_ADDRESS=ON && cmake --build build-asan && ./build-asan/tests
```

## What the tests check

- Burst then deny, exact refill timing, accuracy of `retry_after_ns`, and the capacity cap after long idle periods.
- Boundary behaviour of the sliding window (no double burst across a window edge).
- **Concurrency correctness:** 8 threads send 40,000 requests to one key at a frozen instant. Exactly `burst` requests are admitted for the token bucket, and exactly `limit` for the sliding window. Any lost or double-counted update fails the test.
- Concurrent client creation while another thread evicts.
- Invalid configuration is rejected.

## Benchmark results

## Benchmark results

Measured with `./build/bench --threads 8 --clients 1000 --seconds 5` on [CHIP NAME], [CORES] cores, macOS, [COMPILER VERSION], Release build.

| Policy | Threads | Clients | ops/sec | p50 ns | p99 ns | p99.9 ns |
| --- | --- | --- | --- | --- | --- | --- |
| token_bucket (CAS) | 8 | 1000 | 16,432,656 | 125 | 11,416 | 26,375 |
| sliding_window (mutex) | 8 | 1000 | 15,510,148 | 166 | 11,208 | 24,208 |

Reading the results:
- With 1,000 clients spread over 64 shards, threads rarely touch the same client, so the lock-free and mutex policies perform within about 6% of each other.
- The p99 and p99.9 figures are far above the median. On a laptop with all cores busy, most of that tail is likely OS thread scheduling rather than the algorithm. I did not isolate this.
- The allowed ratio is low (about 6%) because the benchmark sends requests much faster than each client's limit, so it measures the decision path rather than a realistic traffic mix.
- Numbers vary between runs and machines. Rerun on your own hardware before comparing.

## Possible extensions

- A hot-path registry without shared reference counting (for example hazard pointers or an epoch scheme).
- A distributed variant that keeps the TAT in Redis.
- Weighted requests (`allow(client, cost)`), which GCRA supports by scaling the interval.
