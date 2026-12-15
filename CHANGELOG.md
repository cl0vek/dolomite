# Changelog

## 0.1.0

First version.

- Hashing: xxHash64 (`hash_bytes`, `hash_i64`, identical to the reference
  XXH64) and the SplitMix64 finalizer (`mix64`); `exp` and `ln`, which
  Cave's `std` lacks.
- Membership filters: `Bloom` (optimal sizing, enhanced double hashing,
  union, intersection, fill-based count and rate estimates),
  `CountingBloom` (8-bit saturating counters, removal, merge), `Cuckoo`
  (4 to 16-bit fingerprints, removal, a kept-aside victim so a full filter
  loses nothing) and `Xor` (static, 8 or 16-bit, built with retries).
- Sketches: `Hll` (HyperLogLog, p 4 to 18, sparse representation, Ertl's
  improved estimator with the alpha_m correction, merge), `MinHash`
  (Jaccard similarity, merge), `CountMin` (plain or conservative update,
  merge), `TopK` (Space-Saving heavy hitters with error bounds and a
  "certainly in the top n" test) and `Kll` (quantiles and ranks, merge).
- Sampling: `Reservoir` (Algorithm L) and `WeightedReservoir` (A-ExpJ),
  each storing items itself or telling the caller which slot to use.
- Consistent hashing: `jump_hash`, rendezvous hashing (plain, weighted and
  ranked) and `HashRing` with virtual nodes.
- Rate limiting as plain state with the time passed in: `TokenBucket`,
  `Gcra`, `SlidingLog` and `SlidingWindow`, all returning a `Decision` with
  the remaining allowance and the wait before a retry.
- Decaying values: `Ewma`, `DecayAvg`, `DecayCounter` and `LoadAvg` (the
  Linux kernel's fixed-point load average).
- A versioned, checksummed byte encoding for every structure, with decoders
  that check consistency and never stop the program; memory accounting.
- Examples: `card` (approximate distinct count and top lines of standard
  input) and `bloomtool` (build, query, inspect and combine filter files).
