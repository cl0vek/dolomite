# Dolomite

Dolomite is a set of probabilistic and streaming data structures for Cave:
structures that answer questions about a large or endless stream of items
in a small, fixed amount of memory, trading a measured, bounded error for
that memory. It has membership filters, distinct counting, similarity,
frequency and quantile sketches, random sampling, consistent hashing, rate
limiters and decaying averages. It is written entirely in Cave, depends on
nothing but `std`, and carries its own 64-bit hash (xxHash64).

| Structure | Answers | Memory |
| --- | --- | --- |
| `Bloom` | is x in the set? (false positives, no false negatives) | about 9.6 bits per item at 1% |
| `CountingBloom` | the same, with removal | 8 bits per Bloom bit |
| `Cuckoo` | the same, with removal and a hard capacity | 2 bytes per slot, 95% full |
| `Xor` | the same for a fixed set, built once | 1.23 bytes per item at 0.39% |
| `Hll` | how many distinct items? (HyperLogLog) | 2^p bytes, sparse while small |
| `MinHash` | how similar are two sets? (Jaccard) | 8 bytes per hash function |
| `CountMin` | how often did x occur? (never under) | width x depth x 8 bytes |
| `TopK` | which items are most frequent? (Space-Saving) | a few dozen bytes per counter |
| `Kll` | what is the median, the 99th percentile, the rank of x? | about 3k values |
| `Reservoir`, `WeightedReservoir` | a uniform or weighted random sample of k items | k items |
| `jump_hash`, `rendezvous_*`, `HashRing` | which node owns key x, moving few keys when nodes change | none, none, 12 bytes per point |
| `TokenBucket`, `Gcra`, `SlidingLog`, `SlidingWindow` | may this request go ahead, and if not, when? | a few numbers (the log: one per request) |
| `Ewma`, `DecayAvg`, `DecayCounter`, `LoadAvg` | the recent average, rate or load | a few numbers |

Every structure can be saved to bytes and loaded back; the encoding carries
a version and a checksum, and loading damaged or foreign bytes gives an
error, never a wrong structure or a stopped program. The accuracy claims
below were checked by experiment; the tables are in
[Accuracy](#accuracy-measured).

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:dolomite=../dolomite/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

or pass the root to the compiler directly: `cave run main.cave --dep
dolomite=../dolomite/src`.

Dolomite was developed and tested with `cave 0.1.0-beta.1 (commit
d50b35b9f8dd)` on Linux.

The conventions, which hold for every structure:

- **Functions are named by structure**: `bloom_`, `cbloom_`, `cuckoo_`,
  `xor_`, `hll_`, `minhash_`, `cms_`, `topk_`, `kll_`, `reservoir_`,
  `wreservoir_`, `ring_`, `token_bucket_`, `gcra_`, `sliding_log_`,
  `sliding_window_`, `ewma_`, `decay_avg_`, `decay_counter_`, `load_avg_`.
  Import a type to name it in a binding or signature: `use dolomite::Hll`.
- **Constructors return `Result<T, DoloError>`** and refuse arguments out of
  range with `InvalidArgument`. Nothing else returns an error or stops the
  program: an operation that cannot apply (merging sketches of different
  sizes, a NaN value, a negative count) returns `false` and changes nothing.
- **Items are byte strings or `i64`.** Each operation on items comes in a
  `&[u8]` form (`bloom_add`) and an `_i64` form (`bloom_add_i64`); the
  filters and sketches also have a `_hash` form that takes a 64-bit hash
  you computed yourself. Items are hashed with xxHash64 under the
  structure's `seed`. Use one seed for everything you want to merge or
  compare, and a secret random seed where an adversary chooses the items.
- **Randomized structures are deterministic.** A seed also drives the
  random choices of the KLL sketch, the reservoirs and the cuckoo filter, so
  the same calls give the same results on every run.
- **Saving**: `X_to_bytes(&x) -> bytes` and `X_from_bytes(&[u8]) ->
  Result<X, DoloError>` for every structure; see
  [Saving and loading](#saving-and-loading).
- **Memory**: `X_memory_bytes(&x)` gives the bytes of storage held by every
  structure whose storage depends on its parameters or contents (payload
  bytes, without Cave's per-sequence headers).
- **Fields are public**, because Cave has no private fields: reading them is
  fine (`bloom.bits`, `topk.keys[slot]`), writing them can break the
  structure.
- **There is no clock.** Rate limiters and time-decayed averages take the
  time as an `i64` argument `now`, in any unit you like.

The examples print floating-point numbers with this helper, since `print`
takes integers, booleans and text:

```
fn show(x: f64, places: i32) {
    var b: bytes = seq_new()
    std::append_f64_fixed(&mut b, x, places)
    print(&b)
}
```

## Membership: Bloom, counting Bloom, cuckoo and XOR filters

All four answer "is x in the set?" with either "definitely not" or
"probably": an item that was added is always found, and an item that was
not is reported present with a small probability, the false-positive rate.

A **Bloom filter** sets k bits per item. `bloom_new(n, p, seed)` sizes it
for n items at rate p with the optimal bit count (-n ln p / (ln 2)^2) and
hash count; the k positions come from one xxHash64 per item by enhanced
double hashing. Filters of the same size, hash count and seed can be
combined with `bloom_union` (OR) and `bloom_intersect` (AND).

```cave
use std::Result
use dolomite::DoloError

fn show(x: f64, places: i32) {
    var b: bytes = seq_new()
    std::append_f64_fixed(&mut b, x, places)
    print(&b)
}

fn run() -> Result<i32, DoloError> {
    // Sized for 1000 items at a 1% false-positive rate.
    var seen = dolomite::bloom_new(1000, 0.01, 0)?
    print(seen.bits)
    print(seen.k)

    let alice = std::bytes_from_str("alice")
    let bob = std::bytes_from_str("bob")
    let a = dolomite::bloom_add(&mut seen, &alice)
    for i in 0..999 {
        let added = dolomite::bloom_add_i64(&mut seen, i as i64)
    }
    print(dolomite::bloom_contains(&seen, &alice))
    print(dolomite::bloom_contains(&seen, &bob))
    print(dolomite::bloom_contains_i64(&seen, 998))

    // How full it is now, and the false-positive rate that implies.
    print(dolomite::bloom_bit_count(&seen))
    show(dolomite::bloom_current_fpp(&seen), 4)

    // Save and load; the encoding is checked on the way back in.
    let saved = dolomite::bloom_to_bytes(&seen)
    print(len(saved))
    let back = dolomite::bloom_from_bytes(&saved)?
    print(dolomite::bloom_contains(&back, &alice))
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
9586
7
true
false
true
4934
0.0096
1240
true
```

A **counting Bloom filter** keeps an 8-bit counter instead of each bit, so
items can be removed; a counter that reaches 255 stays there, which keeps
every answer safe. A **cuckoo filter** keeps a 4-to-16-bit fingerprint per
item in one of two candidate buckets of four slots; it supports removal, and
holds up to about 95% of its slots. When an insert finds no room after 500
relocations the filter is full: the displaced fingerprint is kept aside so
no item is lost, and further inserts return `false` until something is
removed.

```cave
use std::Result
use dolomite::DoloError

fn run() -> Result<i32, DoloError> {
    // Counting Bloom filter: one byte per position, so items can be removed.
    var live = dolomite::cbloom_new(1000, 0.01, 0)?
    let job = std::bytes_from_str("job-17")
    dolomite::cbloom_add(&mut live, &job)
    dolomite::cbloom_add(&mut live, &job)
    print(dolomite::cbloom_count(&live, &job))
    print(dolomite::cbloom_remove(&mut live, &job))
    print(dolomite::cbloom_contains(&live, &job))
    print(dolomite::cbloom_remove(&mut live, &job))
    print(dolomite::cbloom_contains(&live, &job))

    // Cuckoo filter: fingerprints in buckets; removal, and a hard capacity.
    var c = dolomite::cuckoo_new(1000, 12, 0)?
    print(dolomite::cuckoo_slot_count(&c))
    var n: i64 = 0
    while dolomite::cuckoo_insert_i64(&mut c, n) {
        n += 1
    }
    print(n)
    print(dolomite::cuckoo_is_full(&c))
    print(dolomite::cuckoo_insert_i64(&mut c, -1))
    print(dolomite::cuckoo_remove_i64(&mut c, 5))
    print(dolomite::cuckoo_contains_i64(&c, 5))
    print(dolomite::cuckoo_insert_i64(&mut c, -1))
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
2
true
true
true
false
2048
2005
true
false
true
false
true
```

An **XOR filter** (Graf and Lemire) is built once from the whole set and
is then read-only. It is the smallest of the four: 1.23 fingerprints per
item, 9.84 bits per item for a 0.39% rate with 8-bit fingerprints, where a
Bloom filter needs 11.5 bits for the same rate. Construction peels a random
3-hypergraph and retries with a new hash seed when peeling fails; each
attempt succeeds with probability above 0.85, and after 100 failures
`xor_build` returns `BuildFailed`, which has never been observed.

```cave
use std::Result
use dolomite::DoloError

fn run() -> Result<i32, DoloError> {
    // An XOR filter is built once from the whole set, then only queried.
    var words: [bytes] = seq_new()
    push(words, std::bytes_from_str("granite"))
    push(words, std::bytes_from_str("basalt"))
    push(words, std::bytes_from_str("dolomite"))
    let f = dolomite::xor_build_bytes(&words, 8, 0)?
    print(dolomite::xor_contains(&f, &words[2]))
    let other = std::bytes_from_str("quartz")
    print(dolomite::xor_contains(&f, &other))
    print(dolomite::xor_len(&f))

    var keys: [i64] = seq_new()
    for i in 0..100000 {
        push(keys, (i as i64) * 7)
    }
    let big = dolomite::xor_build(&keys, 8, 0)?
    print(dolomite::xor_memory_bytes(&big))
    var fp = 0
    for i in 0..100000 {
        if dolomite::xor_contains_i64(&big, (i as i64) * 7 + 1) {
            fp += 1
        }
    }
    print(fp)
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
true
false
3
123030
454
```

Which to choose:

| | Bloom | counting Bloom | cuckoo | XOR |
| --- | --- | --- | --- | --- |
| add after building | yes | yes | yes, until full | no |
| remove | no | yes | yes | no |
| merge | union, intersection | sum | no | no |
| bits per item at about 0.4% | 11.5 | 92 | 16.8 (12-bit fingerprints: 0.18%) | 9.84 |
| fills up | no, degrades gradually | no, degrades gradually | yes, inserts start failing | fixed set |

A cuckoo slot takes two bytes whatever the fingerprint width, so at the
same memory a Bloom filter has fewer false positives unless the
fingerprints are 15 or 16 bits; choose the cuckoo filter for removal, not
for space.

## Distinct counts: HyperLogLog

`Hll` estimates how many distinct items it has seen, with relative standard
error about 1.04 / sqrt(2^p) in 2^p bytes: 0.81% in 16 KiB at p = 14.
Sketches with the same p and seed merge into the sketch of the union, so
counts can be taken per shard or per day and combined.

```cave
use std::Result
use dolomite::DoloError

fn run() -> Result<i32, DoloError> {
    // 2^14 registers: about 0.8% standard error in at most 16 KiB.
    var monday = dolomite::hll_new(14, 0)?
    var tuesday = dolomite::hll_new(14, 0)?
    for i in 0..300000 {
        dolomite::hll_add_i64(&mut monday, i as i64)
    }
    for i in 200000..700000 {
        dolomite::hll_add_i64(&mut tuesday, i as i64)
    }
    print(dolomite::hll_count(&monday))
    print(dolomite::hll_count(&tuesday))
    print(dolomite::hll_memory_bytes(&monday))

    // The union: distinct visitors over both days (700,000).
    let both = dolomite::hll_merge(&mut monday, &tuesday)
    print(dolomite::hll_count(&monday))

    // Small counts stay sparse and nearly exact.
    var few = dolomite::hll_new(14, 0)?
    for i in 0..1000 {
        dolomite::hll_add_i64(&mut few, i as i64)
    }
    print(dolomite::hll_is_sparse(&few))
    print(dolomite::hll_count(&few))
    print(dolomite::hll_memory_bytes(&few))
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
296807
506208
16384
705440
true
1000
4000
```

Like HyperLogLog++, the sketch starts **sparse**: a sorted list of
(register, rank) pairs at precision 25, four bytes each, which is nearly
exact for small counts. It turns into 2^p one-byte registers when the list
would pass a quarter of that size.

The **estimator** is Ertl's improved estimator ("New cardinality estimation
algorithms for HyperLogLog sketches", 2017), not HyperLogLog++'s. HLL++
corrects the bias of the classic estimator at small and middle counts with
empirical tables of a few hundred interpolation points per precision.
Ertl's estimator removes that bias analytically, from the register
histogram, so it needs no tables or switch-over thresholds, and it stays unbiased
from the smallest counts to the largest a 64-bit hash can tell apart. Dolomite divides it by
Flajolet's finite-m correction 1 + 1.079 / m, which removes a residual
bias of about 1.08 / m (7% at p = 4, 0.4% at p = 8, nothing visible at
p >= 10). The [measurements](#hyperloglog) show no bias above the noise at
any count.

## Similarity: MinHash

`MinHash` summarises a set by the smallest hash under each of k hash
functions. Two signatures agree in each position with probability equal to
the sets' Jaccard similarity |A ∩ B| / |A ∪ B|, so the share of agreeing
positions estimates it with standard error sqrt(J (1 - J) / k). The k
functions are derived from one xxHash64 per item by the SplitMix64
finalizer.

```cave
use std::Result
use dolomite::DoloError

fn show(x: f64, places: i32) {
    var b: bytes = seq_new()
    std::append_f64_fixed(&mut b, x, places)
    print(&b)
}

fn run() -> Result<i32, DoloError> {
    // Two sets sharing 600 of their 1000 items each: Jaccard 600 / 1400.
    var a = dolomite::minhash_new(256, 0)?
    var b = dolomite::minhash_new(256, 0)?
    for i in 0..1000 {
        dolomite::minhash_add_i64(&mut a, i as i64)
        dolomite::minhash_add_i64(&mut b, (i + 400) as i64)
    }
    show(600.0 / 1400.0, 3)
    show(dolomite::minhash_jaccard(&a, &b)?, 3)

    // Signatures with different k or seed cannot be compared.
    let c = dolomite::minhash_new(128, 0)?
    match dolomite::minhash_jaccard(&a, &c) {
        Ok(j) => { show(j, 3) }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
        }
    }
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
0.429
0.473
sketches are not compatible
```

## Frequencies: Count-Min and Space-Saving

A **Count-Min sketch** answers "how often did x occur?" for any x. Its
estimate is never below the truth, and exceeds it by more than epsilon
times the total count with probability at most delta; `cms_new(epsilon,
delta, ...)` picks the width e / epsilon and depth ln(1 / delta). With
**conservative update** an add raises only the counters it must, which
keeps the guarantee and shrinks the overestimate (in the measurements below
at epsilon 0.001, the 100 heaviest items' mean overestimate dropped from
53-79 to 0). Counts can be
any non-negative amount; sketches of the same shape and seed merge.

**Space-Saving** (`TopK`) finds the most frequent items. It monitors at most
`capacity` items; a new item takes over the slot of the least counted one
and inherits its count as an error bound. Every item occurring more than
total / capacity times is monitored, each count is an upper bound on the
truth, and `topk_is_guaranteed` tells you when an item is certainly in the
true top n.

```cave
use std::Result
use dolomite::DoloError

fn run() -> Result<i32, DoloError> {
    // Count-Min: estimates exceed the truth by at most 0.1% of the total
    // with probability 99%.
    var cms = dolomite::cms_new(0.001, 0.01, true, 0)?
    print(cms.width)
    print(cms.depth)
    // Item i occurs 1000 / (i + 1) times.
    for i in 0..1000 {
        let ok = dolomite::cms_add_i64(&mut cms, i as i64, (1000 / (i + 1)) as i64)
    }
    print(dolomite::cms_total(&cms))
    print(dolomite::cms_estimate_i64(&cms, 0))
    print(dolomite::cms_estimate_i64(&cms, 9))
    print(dolomite::cms_estimate_i64(&cms, 5000))

    // Space-Saving: the most frequent items in bounded memory. Page i is
    // visited about 6000 / (i + 1) times, interleaved, over 2000 pages:
    // 50,103 visits, counted with only 100 counters.
    var top = dolomite::topk_new(100, 0)?
    for round in 0..6000 {
        for i in 0..2000 {
            if round % (i + 1) == 0 {
                var page: bytes = seq_new()
                std::append_str(&mut page, "/page/")
                std::append_i64_decimal(&mut page, i as i64)
                let ok = dolomite::topk_add(&mut top, &page, 1)
            }
        }
    }
    print(dolomite::topk_total(&top))
    let best = dolomite::topk_top(&top, 4)
    for s in best {
        var line: bytes = seq_new()
        let key = &top.keys[s]
        for c in key {
            push(line, c)
        }
        std::append_str(&mut line, " ")
        std::append_i64_decimal(&mut line, top.counts[s])
        if dolomite::topk_is_guaranteed(&top, s, 4) {
            std::append_str(&mut line, " (certainly in the top 4)")
        }
        print(&line)
    }
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
2719
5
7069
1000
100
0
50103
/page/0 6019 (certainly in the top 4)
/page/1 3019 (certainly in the top 4)
/page/2 2019 (certainly in the top 4)
/page/3 1519 (certainly in the top 4)
```

## Quantiles: KLL

`Kll` answers "what value is at fraction q?" (median, 99th percentile) and
"what fraction is at most x?" for a stream of `f64` values, keeping about
3k values whatever the stream's length. It is Karnin, Lang and Liberty's
sketch in the compactor-stack form of Liberty's reference code. The error is
in rank: a reported 99th percentile is a value whose true rank is close to
0.99. Over a million values with k = 200, 99% of rank queries were off by
less than 0.7% and none by more than 1.3%
([measurements](#kll-quantiles)). The minimum and maximum are exact. Sketches
with the same k merge.

```cave
use std::Result
use dolomite::DoloError

fn show(x: f64, places: i32) {
    var b: bytes = seq_new()
    std::append_f64_fixed(&mut b, x, places)
    print(&b)
}

fn run() -> Result<i32, DoloError> {
    // Latencies 1..1,000,000 in a scrambled order.
    var lat = dolomite::kll_new(200, 0)?
    for i in 0..1000000 {
        let v = ((i as i64) * 7919) % 1000000 + 1
        let ok = dolomite::kll_add(&mut lat, v as f64)
    }
    print(dolomite::kll_len(&lat))
    print(dolomite::kll_retained(&lat))
    var qs: [f64] = seq_new()
    push(qs, 0.5)
    push(qs, 0.9)
    push(qs, 0.99)
    let got = dolomite::kll_quantiles(&lat, &qs)
    for v in got {
        show(v, 0)
    }
    show(dolomite::kll_rank(&lat, 250000.0), 4)
    show(dolomite::kll_max(&lat), 0)
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
1000000
612
500247
900691
991745
0.2488
1000000
```

## Sampling: reservoirs

`Reservoir` keeps a uniform random sample of k items from a stream of
unknown length: every item seen so far is in it with probability k / seen.
It uses Li's Algorithm L, which draws how many items to skip rather than one
random number per item. `WeightedReservoir` keeps a sample without
replacement where an item's chance grows with its weight (Efraimidis and
Spirakis's A-ExpJ, with the keys held as logarithms so extreme weights do
not underflow).

Both can keep copies of byte-string or `i64` items for you
(`reservoir_offer`), or tell you where to put an item of your own type
(`reservoir_slot` returns a position to overwrite, or -1 to drop it):

```cave
use std::Result
use dolomite::DoloError

struct Order {
    id: i64,
    amount: f64,
}

fn run() -> Result<i32, DoloError> {
    // Five byte-string lines sampled uniformly from a stream of 100,000.
    var r = dolomite::reservoir_new(5, 42)?
    for i in 0..100000 {
        var line: bytes = seq_new()
        std::append_str(&mut line, "line ")
        std::append_i64_decimal(&mut line, i as i64)
        let kept = dolomite::reservoir_offer(&mut r, &line)
    }
    print(dolomite::reservoir_seen(&r))
    for i in 0..dolomite::reservoir_len(&r) {
        let item = &r.items[i]
        print(item)
    }

    // A sample of your own type: ask for a slot, store the item there.
    var picks = dolomite::reservoir_new(3, 7)?
    var sample: [Order] = seq_new()
    for i in 0..1000 {
        let o = Order { id: i as i64, amount: (i % 97) as f64 }
        let slot = dolomite::reservoir_slot(&mut picks)
        if slot == len(sample) {
            push(sample, o)
        } else if slot >= 0 {
            sample[slot] = o
        }
    }
    for o in &sample {
        print(o.id)
    }

    // Weighted: item i has weight i + 1, so later items are likelier.
    var w = dolomite::wreservoir_new(4, 1)?
    for i in 0..1000 {
        let kept = dolomite::wreservoir_offer_i64(&mut w, i as i64, (i + 1) as f64)
    }
    for i in 0..dolomite::wreservoir_len(&w) {
        print(dolomite::wreservoir_item_i64(&w, i))
    }
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
100000
line 11547
line 81575
line 30282
line 82183
line 15506
589
420
480
682
217
933
499
```

## Placement: consistent hashing

Three ways to map keys to nodes so that few keys move when the nodes
change:

- `jump_hash(key, n)` (Lamping and Veach) maps a key to a bucket 0..n-1
  with no state at all, bit for bit the paper's C function. Going from n to
  n + 1 buckets moves only the 1 / (n + 1) of keys that land in the new
  bucket. Buckets can only be added or removed at the end.
- `rendezvous_pick` (highest random weight) picks, from a list of named
  nodes, the one whose hash with the key scores highest; `rendezvous_rank`
  gives the order for placing replicas, `rendezvous_pick_weighted` gives
  each node a share of keys proportional to its weight. O(nodes) per lookup.
- `HashRing` places each node at `vnodes` points on a ring; a key belongs to
  the next point. Nodes are added and removed by name, and lookups are
  O(log points).

```cave
use std::Result
use dolomite::DoloError

fn run() -> Result<i32, DoloError> {
    // Jump hash: buckets 0..n-1, no state at all.
    let user: i64 = 123456789
    print(dolomite::jump_hash(user, 10))
    print(dolomite::jump_hash(user, 11))

    // Rendezvous hashing over named nodes.
    var nodes: [bytes] = seq_new()
    push(nodes, std::bytes_from_str("cache-a"))
    push(nodes, std::bytes_from_str("cache-b"))
    push(nodes, std::bytes_from_str("cache-c"))
    let key = std::bytes_from_str("session:9f3e")
    let i = dolomite::rendezvous_pick(&nodes, &key, 0)
    print(&nodes[i])
    // Three replicas, in preference order.
    let order = dolomite::rendezvous_rank(&nodes, &key, 0, 3)
    for j in order {
        print(&nodes[j])
    }

    // A ring with 160 virtual nodes per node.
    var ring = dolomite::ring_new(160, 0)?
    let a = dolomite::ring_add(&mut ring, &nodes[0])
    let b = dolomite::ring_add(&mut ring, &nodes[1])
    let c = dolomite::ring_add(&mut ring, &nodes[2])
    let owner = dolomite::ring_lookup(&ring, &key)
    print(&ring.nodes[owner])
    // Ids follow the order nodes were added, so `nodes[owner]` names it too.
    let gone = dolomite::ring_remove(&mut ring, &nodes[owner])
    print(&ring.nodes[dolomite::ring_lookup(&ring, &key)])
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
7
7
cache-a
cache-a
cache-c
cache-b
cache-c
cache-b
```

## Rate limiting

The limiters are plain state, a few numbers you can keep anywhere and save
between requests. Each `take` function gets the request's size n and the
current time, and returns a `Decision`: `allowed`, `remaining` (how many
more single requests would be allowed right now) and `retry_after` (when
refused, how long until the same request can succeed; -1 when it never can,
because n is larger than the limiter's capacity). All arithmetic is exact
integer arithmetic. A time earlier than one already seen counts as the
latest time seen, so a clock that steps back never grants extra requests.

- `TokenBucket`: `capacity` tokens, refilled at `rate` per `period`,
  continuously; created full at the given time.
- `Gcra`: the generic cell rate algorithm, one request per `interval` with
  bursts of `burst`, stored as a single timestamp. Its decisions are exactly
  those of a token bucket with capacity `burst` and one token per `interval`
  (tested on random request sequences).
- `SlidingLog`: at most `limit` requests in any `window`, exactly, by
  remembering each allowed request's time.
- `SlidingWindow`: about `limit` per `window` in constant memory: the count
  of the current fixed window plus the previous window's count weighted by
  the part of it the sliding window still covers. Its `retry_after` is a
  lower bound: when the wait crosses into a new fixed window, the request
  may need to wait again.

```cave
use std::Result
use dolomite::DoloError
use dolomite::Decision

fn report(d: Decision) {
    var line: bytes = seq_new()
    if d.allowed {
        std::append_str(&mut line, "allowed, remaining ")
        std::append_i64_decimal(&mut line, d.remaining)
    } else {
        std::append_str(&mut line, "refused, retry after ")
        std::append_i64_decimal(&mut line, d.retry_after)
    }
    print(&line)
}

fn run() -> Result<i32, DoloError> {
    // Time is whatever unit you pass; here milliseconds.
    // 5 requests per second, bursts of up to 10.
    var bucket = dolomite::token_bucket_new(10, 5, 1000, 0)?
    report(dolomite::token_bucket_take(&mut bucket, 8, 0))
    report(dolomite::token_bucket_take(&mut bucket, 3, 0))
    report(dolomite::token_bucket_take(&mut bucket, 3, 200))
    print(dolomite::token_bucket_available(&bucket, 5000))

    // GCRA: the same policy (one per 200 ms, burst 10) in one timestamp.
    var g = dolomite::gcra_new(200, 10)?
    report(dolomite::gcra_take(&mut g, 8, 0))
    report(dolomite::gcra_take(&mut g, 3, 0))
    report(dolomite::gcra_take(&mut g, 3, 200))

    // At most 3 per minute, exactly (a log of the last 3 times).
    var log = dolomite::sliding_log_new(3, 60000)?
    report(dolomite::sliding_log_take(&mut log, 1, 0))
    report(dolomite::sliding_log_take(&mut log, 1, 10000))
    report(dolomite::sliding_log_take(&mut log, 1, 20000))
    report(dolomite::sliding_log_take(&mut log, 1, 30000))

    // About 100 per minute in constant memory.
    var win = dolomite::sliding_window_new(100, 60000)?
    report(dolomite::sliding_window_take(&mut win, 100, 59000))
    report(dolomite::sliding_window_take(&mut win, 10, 61000))
    report(dolomite::sliding_window_take(&mut win, 10, 90000))

    // The state is a few numbers, ready to store between requests.
    let saved = dolomite::gcra_to_bytes(&g)
    print(len(saved))
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
allowed, remaining 2
refused, retry after 200
allowed, remaining 0
10
allowed, remaining 2
refused, retry after 200
allowed, remaining 0
allowed, remaining 2
allowed, remaining 1
allowed, remaining 0
refused, retry after 30000
allowed, remaining 0
refused, retry after 5000
allowed, remaining 40
45
```

## Decaying averages and load averages

- `Ewma`: the exponentially weighted moving average of evenly spaced
  samples, with smoothing factor alpha, or `ewma_new_span(n)` for alpha =
  2 / (n + 1).
- `DecayAvg`: a moving average of samples at irregular times; a sample dt
  after the previous one moves the average 1 - e^(-dt / tau) of the way.
- `DecayCounter`: a total in which each addition halves in weight every
  `half_life`; `decay_counter_rate` turns it into an events-per-time-unit
  rate.
- `LoadAvg`: the Linux kernel's load average, in the kernel's own
  fixed-point arithmetic (output identical to the kernel's formula, see
  [below](#load-average)).

```cave
use std::Result
use dolomite::DoloError

fn show(x: f64, places: i32) {
    var b: bytes = seq_new()
    std::append_f64_fixed(&mut b, x, places)
    print(&b)
}

fn run() -> Result<i32, DoloError> {
    // An average of evenly spaced samples, like a 9-sample moving average.
    var e = dolomite::ewma_new_span(9.0)?
    for i in 0..20 {
        let ok = dolomite::ewma_add(&mut e, (i % 4) as f64)
    }
    show(dolomite::ewma_value(&e), 3)

    // Samples at irregular times (seconds), time constant one minute.
    var resp = dolomite::decay_avg_new(60.0)?
    let a = dolomite::decay_avg_add(&mut resp, 120.0, 0)
    let b = dolomite::decay_avg_add(&mut resp, 80.0, 5)
    let c = dolomite::decay_avg_add(&mut resp, 80.0, 300)
    show(dolomite::decay_avg_value(&resp), 2)

    // Events with a half-life of 10 s: a recent-activity score and rate.
    var hits = dolomite::decay_counter_new(10.0)?
    for t in 0..10 {
        let ok = dolomite::decay_counter_add(&mut hits, 1.0, t as i64)
    }
    show(dolomite::decay_counter_value(&hits, 9), 3)
    show(dolomite::decay_counter_value(&hits, 19), 3)
    show(dolomite::decay_counter_rate(&hits, 9), 3)

    // Linux's 1-minute load average: one sample of runnable tasks every 5 s.
    var load = dolomite::load_avg_new(5, 60)?
    print(load.exp_fixed)
    for i in 0..12 {
        dolomite::load_avg_sample(&mut load, 4)
    }
    print(dolomite::load_avg_hundredths(&load))
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
1.755
80.27
7.466
3.733
0.518
1884
253
```

## Saving and loading

Every encoding has the same frame:

| Bytes | Content |
| --- | --- |
| 2 | `D` `L` |
| 1 | the structure's kind letter (`encoded_kind` reads it) |
| 1 | format version, 1 for every structure in this release |
| ... | the payload, little-endian |
| 8 | xxHash64 (seed 0) of everything before it |

Decoding checks the frame, the checksum, and then the payload's own
consistency: sizes within the constructors' limits, counts that add up,
registers no larger than possible, sorted lists sorted, fingerprints that
fit their width. Every check failure is an error: `Truncated`, `BadMagic`,
`WrongKind`, `UnsupportedVersion`, `BadChecksum` or `Corrupt`. The tests
decode thousands of randomly damaged encodings of every structure, with the
checksum repaired so the structural checks are reached, and use whatever
decodes; none stops the program.

```cave
use std::Result
use dolomite::DoloError

fn run() -> Result<i32, DoloError> {
    var h = dolomite::hll_new(12, 0)?
    for i in 0..5000 {
        dolomite::hll_add_i64(&mut h, i as i64)
    }
    var data = dolomite::hll_to_bytes(&h)
    print(len(data))
    print(dolomite::encoded_kind(&data))

    // A damaged copy is refused, never misread.
    data[20] = data[20] ^ 1
    match dolomite::hll_from_bytes(&data) {
        Ok(back) => { print(dolomite::hll_count(&back)) }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            print(dolomite::error_code(e))
        }
    }

    // So is a different structure's encoding.
    let other = dolomite::bloom_to_bytes(&dolomite::bloom_new(10, 0.1, 0)?)
    match dolomite::hll_from_bytes(&other) {
        Ok(back) => { print(dolomite::hll_count(&back)) }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
        }
    }
    return Result::Ok(0)
}

fn main() -> i32 {
    match run() {
        Ok(x) => { return 0 }
        Err(e) => {
            let m = dolomite::error_message(e)
            print(&m)
            return 1
        }
    }
}
```

```text
4118
72
checksum mismatch
7
data holds a different structure
```

The kind letters: `B` Bloom, `C` CountingBloom, `K` Cuckoo, `X` Xor, `H`
Hll, `M` MinHash, `S` CountMin, `T` TopK, `Q` Kll, `R` Reservoir, `W`
WeightedReservoir, `G` HashRing, `b` TokenBucket, `g` Gcra, `l` SlidingLog,
`w` SlidingWindow, `e` Ewma, `a` DecayAvg, `d` DecayCounter, `L` LoadAvg.

The checksum detects accidental damage, not tampering: anyone can compute
it. A decoded structure is consistent, so using it never stops the program,
but a forged one can hold any counts the forger chose.

## Accuracy (measured)

Each claim was checked by a program run on this release (`cave build
--release`); the programs are kept with the project's cross-check scripts.
Items were distinct integer keys unless stated.

### Filters

False-positive rates measured with keys never added; "theory" is
(1 - e^(-kn/m))^k for Bloom filters, 1 - (1 - 1/(2^f - 1))^(8 x load) for
cuckoo filters, and 2^-f for XOR filters. No filter missed any item it
held (0 false negatives in every row).

| Filter | Parameters | Items | Queries | False positives | Measured rate | Theory | Target / bound |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Bloom | p = 1%: m = 958,506 bits, k = 7 | 100,000 | 10,000,000 | 99,995 | 1.000% | 1.004% | 1% |
| Bloom | p = 1%: m = 9,585,059, k = 7 | 1,000,000 | 10,000,000 | 100,704 | 1.007% | 1.004% | 1% |
| Bloom | p = 0.1%: m = 14,377,588, k = 10 | 1,000,000 | 10,000,000 | 10,088 | 0.1009% | 0.1000% | 0.1% |
| Bloom | p = 0.01%: m = 95,850,584, k = 13 | 5,000,000 | 20,000,000 | 1,997 | 0.0100% | 0.0100% | 0.01% |
| Bloom | p = 5%: m = 62,352,243, k = 4 | 10,000,000 | 10,000,000 | 502,448 | 5.024% | 5.027% | 5% |
| Counting Bloom | p = 1%, after 2,000,000 adds and 1,000,000 removes | 1,000,000 | 10,000,000 | 100,345 | 1.003% | 1.004% | 1% |
| Counting Bloom | p = 0.1%, the same | 1,000,000 | 10,000,000 | 10,005 | 0.1001% | 0.1000% | 0.1% |
| Cuckoo | f = 8, 1,048,576 slots, filled until full (95.0%) | 996,147 | 10,000,000 | 295,099 | 2.951% | 2.942% | 3.125% (8 / 2^f) |
| Cuckoo | f = 12, the same | 996,147 | 10,000,000 | 18,392 | 0.1839% | 0.1854% | 0.1953% |
| Cuckoo | f = 16, the same | 996,147 | 20,000,000 | 2,249 | 0.0112% | 0.0116% | 0.0122% |
| Cuckoo | f = 8, half full | 524,288 | 10,000,000 | 155,560 | 1.556% | 1.559% | 3.125% |
| XOR | f = 8, 9.84 bits per item | 1,000,000 | 10,000,000 | 39,253 | 0.3925% | 0.3906% | |
| XOR | f = 16, 19.68 bits per item | 1,000,000 | 20,000,000 | 336 | 0.00168% | 0.00153% | |
| XOR | f = 8 | 5,000,000 | 10,000,000 | 39,050 | 0.3905% | 0.3906% | |

Every measured rate is within two standard deviations of theory. A cuckoo
filter of 1,000,000 slots requested fills to 95.0% before an insert fails.

### HyperLogLog

Relative error (estimate - n) / n over 300 independent runs per row (a new
seed and new keys each run), as root mean square, for each precision p.
The theoretical standard error is 1.04 / sqrt(2^p).

| p | registers | 1.04/sqrt(m) | n = 1,000 | n = 10,000 | n = 100,000 | n = 1,000,000 | largest bias (any n) | runs within 2 x 1.04/sqrt(m) (all n >= 10,000) |
|---|---|---|---|---|---|---|---|---|
| 4 | 16 | 26.00% | 25.86% | 27.22% | 27.49% | 28.69% | +2.72% (n = 50,000) | 95.0% |
| 6 | 64 | 13.00% | 13.87% | 13.27% | 12.56% | 13.31% | -1.24% (n = 100) | 96.3% |
| 8 | 256 | 6.50% | 5.68% | 6.32% | 6.26% | 6.26% | -0.49% (n = 50,000) | 95.7% |
| 10 | 1,024 | 3.25% | 2.53% | 3.24% | 3.12% | 3.14% | +0.22% (n = 500,000) | 96.0% |
| 12 | 4,096 | 1.62% | 0.00% | 1.42% | 1.54% | 1.63% | +0.10% (n = 500,000) | 96.8% |
| 14 | 16,384 | 0.81% | 0.00% | 0.56% | 0.75% | 0.75% | +0.04% (n = 500,000) | 98.1% |
| 16 | 65,536 | 0.41% | 0.00% | 0.01% | 0.32% | 0.39% | -0.04% (n = 200,000) | 98.1% |
| 18 | 262,144 | 0.20% | 0.00% | 0.01% | 0.14% | 0.17% | -0.02% (n = 200,000) | 99.0% |

300 seeds per row

At p = 14 the sketch is exact-sparse up to about 4,000 items (error 0.00%
above), and the error settles at the theoretical level from about 2^p x 5
items on. At p = 4 (16 registers) the error is about 10% above
1.04 / sqrt(m), which is an asymptotic formula; Flajolet et al. give
1.106 / sqrt(m) for m = 16. Over larger counts at p = 14 (400 runs up to
20,000,000, and 40 runs up to 100,000,000):

| n | runs | mean error | RMSE | RMSE / 0.81% | within 2 x 0.81% | largest error |
| --- | --- | --- | --- | --- | --- | --- |
| 1,000,000 | 400 | -0.004% | 0.854% | 1.05 | 94.2% | 2.77% |
| 2,000,000 | 400 | +0.010% | 0.845% | 1.04 | 95.8% | 2.58% |
| 5,000,000 | 400 | +0.011% | 0.823% | 1.01 | 94.5% | 2.30% |
| 10,000,000 | 400 | -0.021% | 0.770% | 0.95 | 95.8% | 2.66% |
| 20,000,000 | 400 | +0.004% | 0.827% | 1.02 | 94.2% | 2.63% |
| 100,000,000 | 40 | -0.017% | 0.690% | 0.85 | 100.0% | 1.57% |

### KLL quantiles

Normalized rank error |estimated rank - true rank| of 999 evenly spaced
values, over 100 runs per row of 1,000,000 values, in four orders: random,
ascending, descending, and "zoom-in" (alternately the smallest and largest
remaining value, a hard case for some sketches).

| k | input order | runs x queries | mean error | 99th percentile | largest | retained values | 1.4 / k | 2.7 / k |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 50 | random order | 100 x 999 | 0.881% | 2.772% | 4.183% | 170 | 2.80% | 5.40% |
| 50 | ascending | 100 x 999 | 0.497% | 1.585% | 2.322% | 170 | 2.80% | 5.40% |
| 50 | descending | 100 x 999 | 0.470% | 1.464% | 1.630% | 170 | 2.80% | 5.40% |
| 50 | zoom-in | 100 x 999 | 0.729% | 2.414% | 3.333% | 170 | 2.80% | 5.40% |
| 100 | random order | 100 x 999 | 0.438% | 1.392% | 2.192% | 317 | 1.40% | 2.70% |
| 100 | ascending | 100 x 999 | 0.243% | 0.846% | 1.162% | 317 | 1.40% | 2.70% |
| 100 | descending | 100 x 999 | 0.225% | 0.728% | 0.818% | 317 | 1.40% | 2.70% |
| 100 | zoom-in | 100 x 999 | 0.347% | 1.138% | 1.597% | 317 | 1.40% | 2.70% |
| 200 | random order | 100 x 999 | 0.220% | 0.697% | 1.280% | 612 | 0.70% | 1.35% |
| 200 | ascending | 100 x 999 | 0.137% | 0.489% | 0.682% | 612 | 0.70% | 1.35% |
| 200 | descending | 100 x 999 | 0.113% | 0.365% | 0.408% | 612 | 0.70% | 1.35% |
| 200 | zoom-in | 100 x 999 | 0.188% | 0.593% | 0.885% | 612 | 0.70% | 1.35% |
| 400 | random order | 100 x 999 | 0.112% | 0.351% | 0.552% | 1205 | 0.35% | 0.68% |
| 400 | ascending | 100 x 999 | 0.053% | 0.186% | 0.275% | 1205 | 0.35% | 0.68% |
| 400 | descending | 100 x 999 | 0.050% | 0.177% | 0.204% | 1205 | 0.35% | 0.68% |
| 400 | zoom-in | 100 x 999 | 0.080% | 0.275% | 0.369% | 1205 | 0.35% | 0.68% |

The error does not depend on the input order beyond a factor of two
(random order is the hardest here) and halves when k doubles. As a rule:
99% of queries within 1.4 / k, all within 2.7 / k, using about 3k retained
values.

### Count-Min

1,000,000 updates drawn from a Zipf distribution (exponent 1.1) over
100,000 keys; the estimate of every one of the 100,000 keys and of 100,000
absent keys compared with the truth. "Bound" is epsilon x total, which an
estimate may exceed with probability delta. No estimate was ever below the
truth.

| epsilon | delta | width x depth | update | estimates over the bound | (allowed: delta) | mean overestimate | largest | bound | mean overestimate, 100 heaviest keys |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.01 | 0.05 | 272 x 3 | plain | 0.0245% | 4.98% | 1361.15 | 64,128 | 9,994 | 1323.32 |
| 0.01 | 0.05 | 272 x 3 | conservative | 0.0135% | 4.98% | 848.90 | 63,009 | 9,994 | 9.20 |
| 0.01 | 0.001 | 272 x 7 | plain | 0.0030% | 0.09% | 1099.19 | 41,704 | 9,994 | 1123.31 |
| 0.01 | 0.001 | 272 x 7 | conservative | 0.0015% | 0.09% | 595.91 | 40,466 | 9,994 | 0.36 |
| 0.001 | 0.05 | 2,719 x 3 | plain | 0.0065% | 4.98% | 75.08 | 12,036 | 1,000 | 79.41 |
| 0.001 | 0.05 | 2,719 x 3 | conservative | 0.0035% | 4.98% | 47.18 | 11,931 | 1,000 | 0.00 |
| 0.001 | 0.001 | 2,719 x 7 | plain | 0.0005% | 0.09% | 54.13 | 11,996 | 1,000 | 53.03 |
| 0.001 | 0.001 | 2,719 x 7 | conservative | 0.0005% | 0.09% | 30.39 | 11,931 | 1,000 | 0.00 |
| 0.0001 | 0.05 | 27,183 x 3 | plain | 0.0025% | 4.98% | 2.57 | 171 | 100 | 3.14 |
| 0.0001 | 0.05 | 27,183 x 3 | conservative | 0.0020% | 4.98% | 1.72 | 155 | 100 | 0.00 |
| 0.0001 | 0.001 | 27,183 x 7 | plain | 0.0000% | 0.09% | 0.92 | 17 | 100 | 0.76 |
| 0.0001 | 0.001 | 27,183 x 7 | conservative | 0.0000% | 0.09% | 0.57 | 13 | 100 | 0.00 |

Conservative update roughly halves the mean overestimate and removes it
almost entirely for the heavy items, which are the ones usually asked
about.

### MinHash

Root mean square error of the Jaccard estimate over 400 pairs of
2,000-item sets each, against the theoretical sqrt(J (1 - J) / k):

| k | true J | RMSE | theory |
| --- | --- | --- | --- |
| 64 | 0.100 | 0.0382 | 0.0375 |
| 64 | 0.500 | 0.0622 | 0.0625 |
| 64 | 0.899 | 0.0390 | 0.0376 |
| 256 | 0.100 | 0.0193 | 0.0187 |
| 256 | 0.500 | 0.0301 | 0.0312 |
| 256 | 0.899 | 0.0189 | 0.0188 |

### Sampling

- `Reservoir`, k = 10 from 1,000 items, 20,000 runs: each item should be
  sampled 200 times. The chi-square statistic over the 1,000 items was
  941.3 with 999 degrees of freedom (expected 999 ± 45): uniform.
- `WeightedReservoir`, k = 1 from 10 items of weights 1..10, 200,000 runs:
  item i should be picked with probability i / 55.

| weight | measured | expected |
| --- | --- | --- |
| 1 | 0.0182 | 0.0182 |
| 2 | 0.0360 | 0.0364 |
| 3 | 0.0548 | 0.0545 |
| 4 | 0.0727 | 0.0727 |
| 5 | 0.0909 | 0.0909 |
| 6 | 0.1087 | 0.1091 |
| 7 | 0.1275 | 0.1273 |
| 8 | 0.1452 | 0.1455 |
| 9 | 0.1633 | 0.1636 |
| 10 | 0.1827 | 0.1818 |

The chi-square statistic was 2.40 with 9 degrees of freedom
(expected 9 ± 4.2).

### Consistent hashing

`jump_hash` was compared with the C function from Lamping and Veach's paper
on 2,000,000 (key, bucket count) pairs with bucket counts up to 2^31 - 1:
all identical. Moving 1,000,000 random keys from n to n + 1 buckets:

| n | keys moved | expected 1,000,000 / (n + 1) | moved anywhere but the new bucket | smallest of the n + 1 buckets | largest |
| --- | --- | --- | --- | --- | --- |
| 1 | 499,303 | 500,000 | 0 | 499,303 | 500,697 |
| 2 | 333,250 | 333,333 | 0 | 333,250 | 333,377 |
| 3 | 249,682 | 250,000 | 0 | 249,682 | 250,520 |
| 5 | 166,619 | 166,667 | 0 | 166,216 | 167,370 |
| 10 | 91,189 | 90,909 | 0 | 90,396 | 91,449 |
| 31 | 31,633 | 31,250 | 0 | 30,848 | 31,633 |
| 100 | 9,837 | 9,901 | 0 | 9,638 | 10,115 |
| 1,000 | 980 | 999 | 0 | 896 | 1,089 |
| 10,000 | 107 | 100 | 0 | 65 | 140 |
| 100,000 | 7 | 10 | 0 | 0 | 27 |

`HashRing` with 10 nodes, 200,000 keys, then an 11th node added:

| vnodes | largest node / mean | smallest node / mean | keys moved (ideal 1/11 = 9.1%) | moved anywhere but the new node |
| --- | --- | --- | --- | --- |
| 1 | 2.76 | 0.05 | 20.7% | 0 |
| 16 | 1.36 | 0.53 | 9.3% | 0 |
| 160 | 1.13 | 0.80 | 9.0% | 0 |

### Rate limiters

Each limiter was compared with an independent Python simulation written
from the textbook definitions in exact rational arithmetic (token bucket
with fractional tokens, GCRA in its virtual-scheduling form with
tau = (burst - 1) x interval, a sliding log as a queue of times, the sliding
window counter with a fractional estimate). 2,000 random traces with random
parameters, mixed request sizes (including 0 and sizes over capacity), and
a clock that sometimes stands still or steps back. Every decision,
`remaining` and `retry_after` was compared; for `SlidingWindow` the
reference finds the exact wait by scanning forward, and dolomite's
`retry_after` must lie between 1 and it.

| limiter | traces | requests | allowed | decisions differing from reference | refused with exact retry_after | refused with lower-bound retry_after |
|---|---|---|---|---|---|---|
| TokenBucket | 500 | 100437 | 54301 | 0 | (all compared exactly) | - |
| Gcra | 500 | 101484 | 16762 | 0 | (all compared exactly) | - |
| SlidingLog | 500 | 104784 | 44545 | 0 | (all compared exactly) | - |
| SlidingWindow | 500 | 99565 | 42091 | 0 | 43636 | 10867 |

### Load average

`LoadAvg` and the kernel's `calc_load` (from `kernel/sched/loadavg.c`, in
C) were fed the same 20,000 samples (idle, steady, bursty and heavy phases)
for the 1-, 5- and 15-minute averages: all 60,000 printed values (in
`/proc/loadavg` form) identical. `load_avg_new(5, 60)`, `(5, 300)` and
`(5, 900)` give the kernel's constants 1884, 2014 and 2037.

### Hash and math functions

`hash_bytes` was compared with the reference `XXH64` of libxxhash on 1,240
inputs (lengths 0 to 300 with several seeds, including every tail length):
all identical. `exp` and `ln` (which Cave's `std` lacks) were compared with
Python's `math` module on 200,000 arguments across their ranges: `exp`
within 1 unit in the last place, `ln` within 3.

## API

Every public item, with its documentation from the source.

### Errors, hashing and math

| Item | What it does |
| --- | --- |
| `enum DoloError` | What went wrong in a constructor, a build or a decode. |
| `fn error_message(e: DoloError) -> str` | A short English description of an error, such as "checksum mismatch". |
| `fn error_code(e: DoloError) -> i32` | A stable numeric code for an error (1 to 9), for tests and logs: InvalidArgument 1, Incompatible 2, Truncated 3, BadMagic 4, WrongKind 5, UnsupportedVersion 6, BadChecksum 7, Corrupt 8, BuildFailed 9. |
| `fn hash_bytes(data: &[u8], seed: i64) -> i64` | The xxHash64 of `data` with `seed`, the same 64 bits as the reference XXH64 (as a signed `i64`). |
| `fn hash_i64(x: i64, seed: i64) -> i64` | The xxHash64 of the 8 little-endian bytes of `x` with `seed`: equal to `hash_bytes` of those bytes, without building them. |
| `fn mix64(x: i64) -> i64` | The SplitMix64 finalizer: a bijection on 64-bit values that spreads every input bit over the output. Used to derive further hash values from one. |
| `fn ln(x: f64) -> f64` | The natural logarithm of `x` (Cave's `std` has none). Within 3 units in the last place; `ln(0.0)` is `-inf`, a negative `x` or NaN gives NaN, `ln(inf)` is `inf`. |
| `fn exp(x: f64) -> f64` | `e` raised to `x` (Cave's `std` has none). Within 1 unit in the last place for normal results; underflows to 0 below about -745 and overflows to `inf` above about 709.78; NaN gives NaN. |
| `fn encoded_kind(data: &[u8]) -> u8` | The structure an encoding holds, from its third byte: 'B' Bloom, 'C' CountingBloom, 'K' Cuckoo, 'X' Xor, 'H' Hll, 'M' MinHash, 'S' CountMin, 'T' TopK, 'Q' Kll, 'R' Reservoir, 'W' WeightedReservoir, 'G' HashRing, 'b' TokenBucket, 'g' Gcra, 'l' SlidingLog, 'w' SlidingWindow, 'e' Ewma, 'a' DecayAvg, 'd' DecayCounter, 'L' LoadAvg. Returns 0 when `data` does not start like a Dolomite encoding. |

### Bloom

| Item | What it does |
| --- | --- |
| `struct Bloom` | A Bloom filter: a set of items that answers "possibly present" or "definitely absent". `words` holds the `bits` bits; `k` positions are set per item, chosen by enhanced double hashing from one xxHash64 of the item. `items` counts the adds that set at least one new bit. |
| `fn bloom_optimal_bits(n: i64, p: f64) -> i64` | The number of bits that gives false-positive rate `p` for `n` items with the best number of hashes: ceil(-n ln p / (ln 2)^2). Returns 0 when `n < 1` or `p` is not strictly between 0 and 1. |
| `fn bloom_optimal_hashes(bits: i64, n: i64) -> i32` | The number of hash functions that minimises the false-positive rate of a filter of `bits` bits holding `n` items: round(bits / n * ln 2), at least 1 and at most 32. |
| `fn bloom_fpp(bits: i64, k: i32, n: i64) -> f64` | The false-positive rate theory predicts for a filter of `bits` bits and `k` hashes after `n` distinct items: (1 - e^(-k n / bits))^k. |
| `fn bloom_new(n: i64, p: f64, seed: i64) -> Result<Bloom, DoloError>` | A Bloom filter sized for `n` items at false-positive rate `p`, with the optimal number of hashes. `InvalidArgument` when `n < 1`, `p` is not strictly between 0 and 1, or the filter would need more than 2^34 bits (2 GiB). |
| `fn bloom_with_size(bits: i64, k: i32, seed: i64) -> Result<Bloom, DoloError>` | A Bloom filter of exactly `bits` bits (1 to 2^34) and `k` hashes (1 to 32). `InvalidArgument` otherwise. |
| `fn bloom_add_hash(b: &mut Bloom, h: i64) -> bool` | Add an item given by its 64-bit hash (for callers that hash items themselves). Returns `true` when at least one bit was newly set, `false` when the item was already (possibly) present. |
| `fn bloom_contains_hash(b: &Bloom, h: i64) -> bool` | Whether an item given by its 64-bit hash may be present. |
| `fn bloom_add(b: &mut Bloom, item: &[u8]) -> bool` | Add a byte-string item. Returns `true` when at least one bit was newly set (the item was certainly new). |
| `fn bloom_add_i64(b: &mut Bloom, item: i64) -> bool` | Add an `i64` item. Returns `true` when at least one bit was newly set. |
| `fn bloom_contains(b: &Bloom, item: &[u8]) -> bool` | Whether a byte-string item may be present: `false` means it was never added; `true` is wrong with about the false-positive rate. |
| `fn bloom_contains_i64(b: &Bloom, item: i64) -> bool` | Whether an `i64` item may be present. |
| `fn bloom_len(b: &Bloom) -> i64` | The number of adds that set a new bit: the distinct items added, minus the few that were false positives when added. |
| `fn bloom_bit_count(b: &Bloom) -> i64` | The number of bits set. |
| `fn bloom_estimate_count(b: &Bloom) -> f64` | An estimate of the number of distinct items from the share of bits set (Swamidass and Baldi): -(bits / k) ln(1 - set / bits). Useful after a union, or when items were counted elsewhere. `inf` when every bit is set. |
| `fn bloom_current_fpp(b: &Bloom) -> f64` | The false-positive rate of the filter as it is now: (set bits / bits)^k, the chance that `k` random positions are all set. |
| `fn bloom_compatible(a: &Bloom, b: &Bloom) -> bool` | Whether two filters have the same size, hashes and seed, so that union and intersection are meaningful. |
| `fn bloom_union(a: &mut Bloom, b: &Bloom) -> bool` | Make `a` the union of `a` and `b` (bitwise OR): it then may contain every item of either. Returns `false`, changing nothing, when they are not compatible. The item count becomes `bloom_estimate_count`, rounded. |
| `fn bloom_intersect(a: &mut Bloom, b: &Bloom) -> bool` | Make `a` the intersection of `a` and `b` (bitwise AND). Every item in both is still reported present; the false-positive rate can be higher than a filter built from the intersection alone. Returns `false`, changing nothing, when they are not compatible. |
| `fn bloom_clear(b: &mut Bloom)` | Remove every item, keeping the size, hashes and seed. |
| `fn bloom_memory_bytes(b: &Bloom) -> i64` | The bytes of storage the filter holds: bits / 8, rounded up to whole 64-bit words. |
| `fn bloom_to_bytes(b: &Bloom) -> bytes` | Encode the filter (kind 'B', version 1). |
| `fn bloom_from_bytes(data: &[u8]) -> Result<Bloom, DoloError>` | Decode a filter written by `bloom_to_bytes`. Checks the frame, the checksum, the sizes and that no bit beyond the size is set. |

### CountingBloom

| Item | What it does |
| --- | --- |
| `struct CountingBloom` | A counting Bloom filter: a Bloom filter with an 8-bit counter in place of each bit, so items can be removed. A counter that reaches 255 sticks there (it is never decremented again), which keeps every answer safe at the cost of a little accuracy. |
| `fn cbloom_new(n: i64, p: f64, seed: i64) -> Result<CountingBloom, DoloError>` | A counting Bloom filter sized for `n` items at false-positive rate `p` (one counter per bit of the equivalent Bloom filter). `InvalidArgument` for bad arguments or more than 2^30 counters. |
| `fn cbloom_with_size(counters: i64, k: i32, seed: i64) -> Result<CountingBloom, DoloError>` | A counting Bloom filter with exactly `counters` counters (1 to 2^30) and `k` hashes (1 to 32). |
| `fn cbloom_add_hash(b: &mut CountingBloom, h: i64)` | Add an item by its 64-bit hash: every one of its counters goes up by one (255 stays 255). |
| `fn cbloom_remove_hash(b: &mut CountingBloom, h: i64) -> bool` | Remove an item by its 64-bit hash. Returns `false`, changing nothing, when the item is certainly absent (one of its counters is 0). Remove only items that were added: removing an absent item that happens to look present lowers other items' counters and can make them look absent. |
| `fn cbloom_add(b: &mut CountingBloom, item: &[u8])` | Add a byte-string item. |
| `fn cbloom_add_i64(b: &mut CountingBloom, item: i64)` | Add an `i64` item. |
| `fn cbloom_remove(b: &mut CountingBloom, item: &[u8]) -> bool` | Remove a byte-string item; see `cbloom_remove_hash`. |
| `fn cbloom_remove_i64(b: &mut CountingBloom, item: i64) -> bool` | Remove an `i64` item; see `cbloom_remove_hash`. |
| `fn cbloom_contains(b: &CountingBloom, item: &[u8]) -> bool` | Whether a byte-string item may be present. |
| `fn cbloom_contains_i64(b: &CountingBloom, item: i64) -> bool` | Whether an `i64` item may be present. |
| `fn cbloom_count(b: &CountingBloom, item: &[u8]) -> i32` | An upper bound on how many times a byte-string item is present (the smallest of its counters, at most 255). 0 means absent. |
| `fn cbloom_count_i64(b: &CountingBloom, item: i64) -> i32` | An upper bound on how many times an `i64` item is present (at most 255). |
| `fn cbloom_len(b: &CountingBloom) -> i64` | Adds minus successful removes. |
| `fn cbloom_compatible(a: &CountingBloom, b: &CountingBloom) -> bool` | Whether two counting filters have the same size, hashes and seed. |
| `fn cbloom_merge(a: &mut CountingBloom, b: &CountingBloom) -> bool` | Add `b`'s counters into `a` (saturating at 255), as if `a` had also been given `b`'s items. Returns `false`, changing nothing, when they are not compatible. |
| `fn cbloom_clear(b: &mut CountingBloom)` | Remove every item. |
| `fn cbloom_memory_bytes(b: &CountingBloom) -> i64` | The bytes of storage the filter holds: one per counter. |
| `fn cbloom_to_bytes(b: &CountingBloom) -> bytes` | Encode the filter (kind 'C', version 1). |
| `fn cbloom_from_bytes(data: &[u8]) -> Result<CountingBloom, DoloError>` | Decode a filter written by `cbloom_to_bytes`. |

### Cuckoo

| Item | What it does |
| --- | --- |
| `struct Cuckoo` | A cuckoo filter (Fan et al., 2014): a set of item fingerprints in buckets of four, two candidate buckets per item (partial-key cuckoo hashing). Unlike a Bloom filter it supports removal. Every slot takes two bytes whatever `fp_bits` is, about 16.8 bits per item at 95% load, so it beats a Bloom filter of the same memory on false positives only with 15- or 16-bit fingerprints; choose it for removal, not for space. `slots` holds `buckets * 4` fingerprints of `fp_bits` bits, two bytes each, 0 meaning empty. When an insert cannot find room after `max_kicks` relocations the last displaced fingerprint is kept aside (`victim_fp`, `victim_bucket`) and the filter is full: no item is ever lost, but further inserts return `false`. |
| `fn cuckoo_new(capacity: i64, fp_bits: i32, seed: i64) -> Result<Cuckoo, DoloError>` | A cuckoo filter with room for about `capacity` items (at most 2^29) and fingerprints of `fp_bits` bits (4 to 16). The bucket count is a power of two; it is doubled when the filter would otherwise have to be more than 96% full to hold `capacity` items. The false-positive rate is at most 8 / 2^fp_bits (0.012% for 16 bits). `InvalidArgument` otherwise. |
| `fn cuckoo_insert_hash(c: &mut Cuckoo, h: i64) -> bool` | Insert an item by its 64-bit hash. Returns `false`, changing nothing, when the filter is full. Inserting the same item twice stores it twice (a cuckoo filter is a multiset of fingerprints, at most 8 copies fit). |
| `fn cuckoo_contains_hash(c: &Cuckoo, h: i64) -> bool` | Whether an item given by its 64-bit hash may be present. |
| `fn cuckoo_remove_hash(c: &mut Cuckoo, h: i64) -> bool` | Remove one copy of an item by its 64-bit hash. Returns `false` when no matching fingerprint is found. Remove only items that were inserted: removing another item with the same fingerprint and buckets would remove that one. A removal from a full filter re-inserts the kept-aside fingerprint, which may make room again. |
| `fn cuckoo_insert(c: &mut Cuckoo, item: &[u8]) -> bool` | Insert a byte-string item; see `cuckoo_insert_hash`. |
| `fn cuckoo_insert_i64(c: &mut Cuckoo, item: i64) -> bool` | Insert an `i64` item; see `cuckoo_insert_hash`. |
| `fn cuckoo_contains(c: &Cuckoo, item: &[u8]) -> bool` | Whether a byte-string item may be present. |
| `fn cuckoo_contains_i64(c: &Cuckoo, item: i64) -> bool` | Whether an `i64` item may be present. |
| `fn cuckoo_remove(c: &mut Cuckoo, item: &[u8]) -> bool` | Remove one copy of a byte-string item; see `cuckoo_remove_hash`. |
| `fn cuckoo_remove_i64(c: &mut Cuckoo, item: i64) -> bool` | Remove one copy of an `i64` item; see `cuckoo_remove_hash`. |
| `fn cuckoo_len(c: &Cuckoo) -> i64` | The number of items stored. |
| `fn cuckoo_slot_count(c: &Cuckoo) -> i64` | The number of fingerprint slots (4 per bucket). |
| `fn cuckoo_load_factor(c: &Cuckoo) -> f64` | Items stored over slots. |
| `fn cuckoo_is_full(c: &Cuckoo) -> bool` | Whether the filter is full: an insert failed to find room and one fingerprint is kept aside. Inserts return `false` until something is removed. |
| `fn cuckoo_clear(c: &mut Cuckoo)` | Remove every item. |
| `fn cuckoo_memory_bytes(c: &Cuckoo) -> i64` | The bytes of storage the filter holds: two per slot. |
| `fn cuckoo_to_bytes(c: &Cuckoo) -> bytes` | Encode the filter (kind 'K', version 1). |
| `fn cuckoo_from_bytes(data: &[u8]) -> Result<Cuckoo, DoloError>` | Decode a filter written by `cuckoo_to_bytes`. Checks the sizes, that every fingerprint fits in `fp_bits`, and that the item count equals the number of stored fingerprints. |

### Xor

| Item | What it does |
| --- | --- |
| `struct Xor` | A static XOR filter (Graf and Lemire, 2020): built once from a set of keys, then read-only. About 1.23 slots of `fp_bits` (8 or 16) bits per key, false-positive rate 2^-fp_bits (0.39% or 0.0015%). `seed` hashes byte-string items to keys; `hash_seed` is the seed the construction settled on. |
| `fn xor_build(keys: &[i64], fp_bits: i32, seed: i64) -> Result<Xor, DoloError>` | Build an XOR filter from `i64` keys (duplicates are allowed and count once) with `fp_bits` 8 or 16. Construction peels a random 3-hypergraph; when peeling fails it retries with a new hash seed, up to 100 times, which in practice never runs out (each attempt succeeds with probability above 0.85 for more than a few thousand keys, and the key count is padded by 32 slots so that small sets succeed too). `BuildFailed` if every attempt fails; `InvalidArgument` for another `fp_bits` or more than 2^28 keys. Time and memory are linear in the number of keys. |
| `fn xor_build_bytes(items: &[bytes], fp_bits: i32, seed: i64) -> Result<Xor, DoloError>` | Build an XOR filter from byte-string items: each is hashed with `hash_bytes(item, seed)` and the hashes are passed to `xor_build`. |
| `fn xor_contains_i64(f: &Xor, key: i64) -> bool` | Whether `key` may be one of the keys the filter was built from: always `true` for those, `true` for others with probability 2^-fp_bits. |
| `fn xor_contains(f: &Xor, item: &[u8]) -> bool` | Whether a byte-string item may be one the filter was built from (with `xor_build_bytes` and the same seed). |
| `fn xor_len(f: &Xor) -> i64` | The number of distinct keys the filter was built from. |
| `fn xor_memory_bytes(f: &Xor) -> i64` | The bytes of storage: one or two per slot, about 1.23 slots per key plus 32. |
| `fn xor_to_bytes(f: &Xor) -> bytes` | Encode the filter (kind 'X', version 1). |
| `fn xor_from_bytes(data: &[u8]) -> Result<Xor, DoloError>` | Decode a filter written by `xor_to_bytes`. |

### Hll

| Item | What it does |
| --- | --- |
| `struct Hll` | A HyperLogLog distinct-count sketch with 2^p registers (p from 4 to 18) over 64-bit xxHash64 values. It starts sparse, as HyperLogLog++ does: a sorted list of (register, rank) pairs at precision 25 (`sparse`, with recent additions in `pending`), which is exact-ish for small counts and costs nothing for registers never touched. When the list would outgrow the dense form (2^p / 4 entries) it is converted to `registers`, one byte per register. The estimate is Ertl's improved estimator (2017) with Flajolet's finite-m constant alpha_m, which is close to unbiased over the whole range of counts without HyperLogLog++'s empirical bias tables; its relative standard error is about 1.04 / sqrt(2^p). |
| `fn hll_standard_error(p: i32) -> f64` | The relative standard error HyperLogLog theory gives for precision `p`: 1.04 / sqrt(2^p) (0.81% for p = 14). |
| `fn hll_new(p: i32, seed: i64) -> Result<Hll, DoloError>` | An empty sketch with 2^p registers. `InvalidArgument` unless 4 <= p <= 18. |
| `fn hll_add_hash(h: &mut Hll, x: i64)` | Add an item given by its 64-bit hash. The hash must be uniformly distributed (any good 64-bit hash is). |
| `fn hll_add(h: &mut Hll, item: &[u8])` | Add a byte-string item. |
| `fn hll_add_i64(h: &mut Hll, item: i64)` | Add an `i64` item. |
| `fn hll_estimate(h: &Hll) -> f64` | The estimated number of distinct items added. |
| `fn hll_count(h: &Hll) -> i64` | `hll_estimate` rounded to the nearest integer. |
| `fn hll_is_sparse(h: &Hll) -> bool` | Whether the sketch is still in its sparse form. |
| `fn hll_compatible(a: &Hll, b: &Hll) -> bool` | Whether two sketches have the same precision and seed, so that they can be merged. |
| `fn hll_merge(a: &mut Hll, b: &Hll) -> bool` | Make `a` count the union of what `a` and `b` counted. Returns `false`, changing nothing, when they are not compatible. |
| `fn hll_clear(h: &mut Hll)` | Forget every item, returning to the empty sparse form. |
| `fn hll_memory_bytes(h: &Hll) -> i64` | The bytes of storage held: one per register when dense, four per sparse entry otherwise. |
| `fn hll_to_bytes(h: &Hll) -> bytes` | Encode the sketch (kind 'H', version 1): the registers, or the sparse entries (sorted, one per register). |
| `fn hll_from_bytes(data: &[u8]) -> Result<Hll, DoloError>` | Decode a sketch written by `hll_to_bytes`. Checks every register against its largest possible rank and that sparse entries are sorted, distinct and in range. |

### MinHash

| Item | What it does |
| --- | --- |
| `struct MinHash` | A MinHash signature of a set: for each of `k` hash functions, the smallest hash value (unsigned) over the set's items. Two signatures agree in each position with probability equal to the Jaccard similarity of the sets. The k hash functions are derived from one xxHash64 per item with the SplitMix64 finalizer, so adding an item costs one hash of the item plus k cheap mixes. |
| `fn minhash_new(k: i32, seed: i64) -> Result<MinHash, DoloError>` | An empty signature with `k` hash functions (1 to 65536). The estimate's standard error is sqrt(J (1 - J) / k): at most 0.5 / sqrt(k), 1.6% for k = 1024. `InvalidArgument` otherwise. |
| `fn minhash_add_hash(m: &mut MinHash, h: i64)` | Add an item given by its 64-bit hash. |
| `fn minhash_add(m: &mut MinHash, item: &[u8])` | Add a byte-string item. |
| `fn minhash_add_i64(m: &mut MinHash, item: i64)` | Add an `i64` item. |
| `fn minhash_k(m: &MinHash) -> i32` | The number of hash functions. |
| `fn minhash_compatible(a: &MinHash, b: &MinHash) -> bool` | Whether two signatures have the same `k` and seed. |
| `fn minhash_jaccard(a: &MinHash, b: &MinHash) -> Result<f64, DoloError>` | The estimated Jaccard similarity \|A ∩ B\| / \|A ∪ B\| of the two sets: the share of positions where the signatures agree. Two empty signatures agree everywhere and give 1.0. `Incompatible` when `k` or the seed differ. |
| `fn minhash_merge(a: &mut MinHash, b: &MinHash) -> bool` | Make `a` the signature of the union of the two sets (the position-wise minimum). Returns `false`, changing nothing, when they are not compatible. |
| `fn minhash_memory_bytes(m: &MinHash) -> i64` | The bytes of storage: 8 per hash function. |
| `fn minhash_to_bytes(m: &MinHash) -> bytes` | Encode the signature (kind 'M', version 1). |
| `fn minhash_from_bytes(data: &[u8]) -> Result<MinHash, DoloError>` | Decode a signature written by `minhash_to_bytes`. |

### CountMin

| Item | What it does |
| --- | --- |
| `struct CountMin` | A Count-Min sketch (Cormode and Muthukrishnan, 2005): `depth` rows of `width` counters; an item adds to one counter per row and its estimate is the smallest of them. Estimates never fall below the true count, and exceed it by more than epsilon * total with probability at most delta, where epsilon = e / width and delta = e^-depth. With `conservative` set, an add raises each of the item's counters only as far as needed (Estan and Varghese), which keeps every guarantee and usually shrinks the overestimate a lot; it cannot be undone, so there is no removal either way. Counters saturate at the `i64` maximum instead of wrapping. |
| `fn cms_new(epsilon: f64, delta: f64, conservative: bool, seed: i64) -> Result<CountMin, DoloError>` | A sketch whose estimates exceed the truth by at most `epsilon` times the total count with probability at least 1 - `delta`: width ceil(e / epsilon), depth ceil(ln(1 / delta)). Both must be strictly between 0 and 1, and width times depth at most 2^28 counters; `InvalidArgument` otherwise. |
| `fn cms_with_size(width: i64, depth: i32, conservative: bool, seed: i64) -> Result<CountMin, DoloError>` | A sketch with exactly `width` counters per row and `depth` rows (1 to 64); width times depth at most 2^28. |
| `fn cms_add_hash(c: &mut CountMin, h: i64, count: i64) -> bool` | Add `count` occurrences of an item given by its 64-bit hash. Returns `false`, changing nothing, when `count` is negative. |
| `fn cms_add(c: &mut CountMin, item: &[u8], count: i64) -> bool` | Add `count` occurrences of a byte-string item; see `cms_add_hash`. |
| `fn cms_add_i64(c: &mut CountMin, item: i64, count: i64) -> bool` | Add `count` occurrences of an `i64` item; see `cms_add_hash`. |
| `fn cms_estimate(c: &CountMin, item: &[u8]) -> i64` | The estimated count of a byte-string item: never below the true count. |
| `fn cms_estimate_i64(c: &CountMin, item: i64) -> i64` | The estimated count of an `i64` item. |
| `fn cms_estimate_hash(c: &CountMin, h: i64) -> i64` | The estimated count of an item given by its 64-bit hash. |
| `fn cms_total(c: &CountMin) -> i64` | The total of all counts added. |
| `fn cms_epsilon(c: &CountMin) -> f64` | epsilon = e / width: the overestimate bound as a share of the total. |
| `fn cms_delta(c: &CountMin) -> f64` | delta = e^-depth: the probability that an estimate exceeds the bound. |
| `fn cms_compatible(a: &CountMin, b: &CountMin) -> bool` | Whether two sketches have the same width, depth and seed. |
| `fn cms_merge(a: &mut CountMin, b: &CountMin) -> bool` | Add `b`'s counters into `a`, so that `a` counts both streams. The result is still never below the truth (for conservative sketches too). Returns `false`, changing nothing, when they are not compatible. |
| `fn cms_clear(c: &mut CountMin)` | Reset every counter to 0. |
| `fn cms_memory_bytes(c: &CountMin) -> i64` | The bytes of storage: 8 per counter. |
| `fn cms_to_bytes(c: &CountMin) -> bytes` | Encode the sketch (kind 'S', version 1). |
| `fn cms_from_bytes(data: &[u8]) -> Result<CountMin, DoloError>` | Decode a sketch written by `cms_to_bytes`. Checks that no counter is negative or above the total. |

### TopK

| Item | What it does |
| --- | --- |
| `struct TopK` | The Space-Saving heavy-hitters summary (Metwally, Agrawal and El Abbadi, 2005): at most `capacity` monitored items with counts. A new item, when the summary is full, takes over the slot of the item with the smallest count and inherits that count as its error. Slot `i` holds `keys[i]`, `counts[i]` (never below the item's true count) and `errors[i]` (`counts[i] - errors[i]` is never above it). Every item whose true count exceeds total / capacity is monitored. A hash table finds an item's slot and a min-heap finds the smallest count, so an add is O(log capacity). |
| `fn topk_new(capacity: i32, seed: i64) -> Result<TopK, DoloError>` | An empty summary that monitors at most `capacity` items (1 to 2^24). `InvalidArgument` otherwise. |
| `fn topk_add(t: &mut TopK, item: &[u8], count: i64) -> bool` | Count `count` occurrences (at least 1) of a byte-string item. Returns `false`, changing nothing, when `count` is below 1. |
| `fn topk_add_i64(t: &mut TopK, item: i64, count: i64) -> bool` | Count `count` occurrences of an `i64` item, stored as its 8 little-endian bytes (read it back with `topk_key_i64`). |
| `fn topk_index(t: &TopK, item: &[u8]) -> i32` | The slot of a byte-string item, or -1 when it is not monitored. |
| `fn topk_index_i64(t: &TopK, item: i64) -> i32` | The slot of an `i64` item, or -1 when it is not monitored. |
| `fn topk_count(t: &TopK, item: &[u8]) -> i64` | The counted occurrences of a byte-string item: an upper bound on its true count when it is monitored, and 0 when it is not (its true count is then at most `topk_min_count`). |
| `fn topk_key_i64(t: &TopK, slot: i32) -> i64` | The `i64` item in slot `slot` (stored by `topk_add_i64`), or 0 when the slot is out of range or does not hold 8 bytes. |
| `fn topk_len(t: &TopK) -> i32` | The number of monitored items. |
| `fn topk_total(t: &TopK) -> i64` | The total of all counts added. |
| `fn topk_min_count(t: &TopK) -> i64` | The smallest monitored count when the summary is full (an upper bound on the true count of every unmonitored item), else 0. |
| `fn topk_top(t: &TopK, n: i32) -> [i32]` | The slots of the `n` largest counts, largest first (ties in slot order). `n` larger than the number monitored gives them all. |
| `fn topk_is_guaranteed(t: &TopK, slot: i32, n: i32) -> bool` | Whether slot `slot` is certainly among the true top `n`: its guaranteed count (`counts - errors`) is at least the count of the item ranked `n + 1`. Out-of-range arguments give `false`. |
| `fn topk_memory_bytes(t: &TopK) -> i64` | The bytes of storage: keys, three 8-byte and two 4-byte numbers per slot, and 4 bytes per hash-table position. |
| `fn topk_to_bytes(t: &TopK) -> bytes` | Encode the summary (kind 'T', version 1): the keys, counts and errors in slot order. |
| `fn topk_from_bytes(data: &[u8]) -> Result<TopK, DoloError>` | Decode a summary written by `topk_to_bytes`, rebuilding its table and heap. Checks that 0 <= error <= count, that the keys are distinct, and that there are at most `capacity` of them. |

### Kll

| Item | What it does |
| --- | --- |
| `struct Kll` | The KLL quantile sketch (Karnin, Lang and Liberty, 2016), in the compactor-stack form of Liberty's reference `kll.py`: level h holds items of weight 2^h, its capacity shrinks by 2/3 per level below the top, and a full level is sorted and every other item (from a random offset) moves up a level. It keeps O(k) items, answers rank and quantile queries for any value or fraction, and merges with another sketch of the same `k`. The normalized rank error does not grow with the number of items; measured over 10^6 items (see the README), 99% of rank queries were off by less than 1.4 / k and none by more than 2.7 / k (0.70% and 1.3% for k = 200). It keeps about 3k items. NaN values are refused. |
| `fn kll_new(k: i32, seed: i64) -> Result<Kll, DoloError>` | An empty sketch with accuracy parameter `k` (8 to 65535; 200 is a common choice). `InvalidArgument` otherwise. |
| `fn kll_add(s: &mut Kll, x: f64) -> bool` | Add a value. Returns `false`, changing nothing, for NaN. |
| `fn kll_len(s: &Kll) -> i64` | The number of values added. |
| `fn kll_retained(s: &Kll) -> i32` | The number of values the sketch keeps. |
| `fn kll_min(s: &Kll) -> f64` | The smallest value added (exact), or NaN when empty. |
| `fn kll_max(s: &Kll) -> f64` | The largest value added (exact), or NaN when empty. |
| `fn kll_rank(s: &Kll, x: f64) -> f64` | The estimated share of values less than or equal to `x`, from 0 to 1 (0 when empty). |
| `fn kll_quantiles(s: &Kll, qs: &[f64]) -> [f64]` | The estimated `q`-quantiles for each fraction in `qs`, in the same order: the smallest retained value whose estimated rank reaches `q`. A fraction at or below 0 gives the minimum, at or above 1 the maximum; NaN when the sketch is empty or `q` is NaN. |
| `fn kll_quantile(s: &Kll, q: f64) -> f64` | The estimated `q`-quantile (0.5 for the median); see `kll_quantiles`, which is faster for several fractions. |
| `fn kll_merge(a: &mut Kll, b: &Kll) -> bool` | Add every value summarised by `b` to `a`. Returns `false`, changing nothing, when their `k` differ. |
| `fn kll_memory_bytes(s: &Kll) -> i64` | The bytes of storage: 8 per retained value. |
| `fn kll_to_bytes(s: &Kll) -> bytes` | Encode the sketch (kind 'Q', version 1). |
| `fn kll_from_bytes(data: &[u8]) -> Result<Kll, DoloError>` | Decode a sketch written by `kll_to_bytes`. Checks that the level weights add up to the count, that no value is NaN or outside [min, max], and that the sketch is within its size bound. |

### Reservoir

| Item | What it does |
| --- | --- |
| `struct Reservoir` | A uniform random sample of `k` items from a stream of unknown length, by Li's Algorithm L (1994): after the first `k` items it draws how many items to skip, so the work is O(k (1 + log(n / k))) random numbers rather than one per item. Each of the `seen` items is in the sample with probability k / seen. Use `reservoir_offer` to let the reservoir keep copies of byte-string items in `items`, or `reservoir_slot` to keep your own sample of any type. |
| `fn reservoir_new(k: i32, seed: i64) -> Result<Reservoir, DoloError>` | An empty reservoir for a sample of `k` items (1 to 2^24). `InvalidArgument` otherwise. |
| `fn reservoir_slot(r: &mut Reservoir) -> i32` | Decide what to do with the next item of the stream: the sample position (0 to k - 1) it should be stored at, replacing whatever is there, or -1 to drop it. The first `k` items go to positions 0, 1, ..., k - 1 in order. To keep a sample of your own type, call this once per item and store the item at the returned position. |
| `fn reservoir_offer(r: &mut Reservoir, item: &[u8]) -> bool` | Offer a byte-string item: a copy is stored in `items` when it is sampled. Returns whether it was. |
| `fn reservoir_offer_i64(r: &mut Reservoir, item: i64) -> bool` | Offer an `i64` item, stored as its 8 little-endian bytes (read it back with `reservoir_item_i64`). |
| `fn reservoir_item_i64(r: &Reservoir, i: i32) -> i64` | The `i64` item at sample position `i`, or 0 when `i` is out of range or does not hold 8 bytes. |
| `fn reservoir_seen(r: &Reservoir) -> i64` | The number of items offered so far. |
| `fn reservoir_len(r: &Reservoir) -> i32` | The number of items held in `items` (at most k). |
| `fn reservoir_memory_bytes(r: &Reservoir) -> i64` | The bytes of storage: the sampled items. |
| `fn reservoir_to_bytes(r: &Reservoir) -> bytes` | Encode the reservoir and its sample (kind 'R', version 1). |
| `fn reservoir_from_bytes(data: &[u8]) -> Result<Reservoir, DoloError>` | Decode a reservoir written by `reservoir_to_bytes`. |

### WeightedReservoir

| Item | What it does |
| --- | --- |
| `struct WeightedReservoir` | A weighted random sample of `k` items without replacement, by Efraimidis and Spirakis's A-ExpJ (2006): each item gets the key u^(1 / weight) and the sample is the `k` largest keys, but after the reservoir fills, the algorithm draws how much weight to skip, so it needs O(k log(n / k)) random numbers rather than one per item. Keys are kept as logarithms (`ln(u) / weight`, in `keys`) so that very small and very large weights do not underflow. Use `wreservoir_offer` to keep copies of byte-string items, or `wreservoir_slot` for your own storage. |
| `fn wreservoir_new(k: i32, seed: i64) -> Result<WeightedReservoir, DoloError>` | An empty weighted reservoir for `k` items (1 to 2^24). `InvalidArgument` otherwise. |
| `fn wreservoir_slot(r: &mut WeightedReservoir, weight: f64) -> i32` | Decide what to do with the next item, of weight `weight` (a positive finite number): the sample position it should be stored at, replacing whatever is there, or -1 to drop it. Items with a weight that is not positive and finite are dropped and not counted. Keep weights within a factor of about 10^300 of each other. |
| `fn wreservoir_offer(r: &mut WeightedReservoir, item: &[u8], weight: f64) -> bool` | Offer a byte-string item with `weight`; a copy is stored in `items` when it is sampled. Returns whether it was. |
| `fn wreservoir_offer_i64(r: &mut WeightedReservoir, item: i64, weight: f64) -> bool` | Offer an `i64` item with `weight`, stored as its 8 little-endian bytes (read it back with `wreservoir_item_i64`). |
| `fn wreservoir_item_i64(r: &WeightedReservoir, i: i32) -> i64` | The `i64` item at sample position `i`, or 0 when out of range or not 8 bytes. |
| `fn wreservoir_seen(r: &WeightedReservoir) -> i64` | The number of items with a valid weight offered so far. |
| `fn wreservoir_total_weight(r: &WeightedReservoir) -> f64` | The total weight of the items offered so far. |
| `fn wreservoir_len(r: &WeightedReservoir) -> i32` | The number of items held in `items` (at most k). |
| `fn wreservoir_memory_bytes(r: &WeightedReservoir) -> i64` | The bytes of storage: the sampled items, and 16 bytes of key and heap data per position. |
| `fn wreservoir_to_bytes(r: &WeightedReservoir) -> bytes` | Encode the reservoir and its sample (kind 'W', version 1). |
| `fn wreservoir_from_bytes(data: &[u8]) -> Result<WeightedReservoir, DoloError>` | Decode a reservoir written by `wreservoir_to_bytes`, rebuilding its heap. Checks that every key is a logarithm (not positive, not NaN) and the counts are consistent. |

### Consistent hashing

| Item | What it does |
| --- | --- |
| `fn jump_hash(key: i64, buckets: i32) -> i32` | Jump consistent hash (Lamping and Veach, 2014): the bucket, 0 to `buckets` - 1, for a 64-bit key. Bit-for-bit the reference C function. Growing from n to n + 1 buckets moves only the keys that land in the new bucket (1 / (n + 1) of them) and moves none between old buckets. No memory, O(ln buckets) time. Returns -1 when `buckets` < 1. |
| `fn jump_hash_bytes(item: &[u8], buckets: i32, seed: i64) -> i32` | `jump_hash` of a byte string, hashed with `hash_bytes(item, seed)`. |
| `fn rendezvous_pick(nodes: &[bytes], key: &[u8], seed: i64) -> i32` | Rendezvous (highest random weight) hashing: the index in `nodes` of the node with the highest score for `key`, where a node's score is a hash of the key and the node's name. Removing a node moves only the keys it had; adding one takes about 1 / n of the keys from the others. O(number of nodes) per lookup. Returns -1 when `nodes` is empty. |
| `fn rendezvous_pick_weighted(nodes: &[bytes], weights: &[f64], key: &[u8], seed: i64) -> i32` | Weighted rendezvous hashing (the logarithmic method): node `i` wins a share of keys proportional to `weights[i]`, with score -weights[i] / ln(u) for a uniform u from the key-and-node hash. Nodes with a weight that is not positive and finite never win. Returns -1 when no node can win or the two sequences differ in length. |
| `fn rendezvous_rank(nodes: &[bytes], key: &[u8], seed: i64, n: i32) -> [i32]` | The indices of the `n` nodes with the highest rendezvous scores for `key`, best first: the preference list for placing `n` replicas. `n` larger than the node count gives every node. |
| `struct HashRing` | A consistent-hash ring with virtual nodes (Karger et al., 1997): each node is placed at `vnodes` points on a 64-bit ring, and a key belongs to the first point at or after its hash. Adding or removing a node moves only the keys of that node's arcs; more virtual nodes give a more even split (the load's spread is about 1 / sqrt(vnodes)). Node ids are positions in `nodes` and stay fixed: a removed node keeps its id (`alive` false) and gets it back if added again. `points` (sorted as unsigned values, stored with the top bit flipped) and `owners` are the ring. |
| `fn ring_new(vnodes: i32, seed: i64) -> Result<HashRing, DoloError>` | An empty ring with `vnodes` points per node (1 to 65536). `InvalidArgument` otherwise. |
| `fn ring_node_id(r: &HashRing, node: &[u8]) -> i32` | The id of the node named `node`, alive or removed, or -1. |
| `fn ring_add(r: &mut HashRing, node: &[u8]) -> i32` | Add a node by name and return its id, or -1 when a node of that name is already on the ring or the ring would exceed 2^28 points (nodes ever added times `vnodes`). O(total points) plus sorting. |
| `fn ring_remove(r: &mut HashRing, node: &[u8]) -> bool` | Remove a node by name. Returns `false` when no live node has that name. Its keys move to the nodes after its points; no other key moves. |
| `fn ring_lookup_hash(r: &HashRing, h: i64) -> i32` | The id of the node that owns a 64-bit key hash, or -1 when the ring has no live node. O(log points). |
| `fn ring_lookup(r: &HashRing, key: &[u8]) -> i32` | The id of the node that owns a byte-string key (hashed with the ring's seed), or -1. |
| `fn ring_lookup_i64(r: &HashRing, key: i64) -> i32` | The id of the node that owns an `i64` key, or -1. |
| `fn ring_len(r: &HashRing) -> i32` | The number of live nodes. |
| `fn ring_memory_bytes(r: &HashRing) -> i64` | The bytes of storage: node names, and 12 bytes per ring point. |
| `fn ring_to_bytes(r: &HashRing) -> bytes` | Encode the ring (kind 'G', version 1): the node names and which are live. The points are recomputed when decoding. |
| `fn ring_from_bytes(data: &[u8]) -> Result<HashRing, DoloError>` | Decode a ring written by `ring_to_bytes`. Checks that node names are distinct. |

### Rate limiting

| Item | What it does |
| --- | --- |
| `struct Decision` | The answer to a rate-limited request: whether it is allowed; how many more requests of size 1 would be allowed right now afterwards; and when it is refused, how long to wait before the same request can succeed (0 when allowed, -1 when it never can, because it is larger than the limiter's capacity). For `SlidingWindow`, `retry_after` is a lower bound. |
| `struct TokenBucket` | A token bucket: holds at most `capacity` tokens, gains `rate` tokens every `period` time units (continuously, in exact integer arithmetic), and a request of n tokens is allowed when n are there. Allows bursts of up to `capacity` and a long-run rate of rate / period. `level` counts tokens in units of 1 / period. |
| `fn token_bucket_new(capacity: i64, rate: i64, period: i64, now: i64) -> Result<TokenBucket, DoloError>` | A full bucket of `capacity` tokens refilled at `rate` tokens per `period`, as of time `now`. All three must be at least 1 and capacity times period at most 2^62; `InvalidArgument` otherwise. |
| `fn token_bucket_take(b: &mut TokenBucket, n: i64, now: i64) -> Decision` | Take `n` tokens at time `now` if they are there. |
| `fn token_bucket_available(b: &TokenBucket, now: i64) -> i64` | The whole tokens available at time `now`, without changing the bucket. |
| `fn token_bucket_to_bytes(b: &TokenBucket) -> bytes` | Encode the bucket (kind 'b', version 1). |
| `fn token_bucket_from_bytes(data: &[u8]) -> Result<TokenBucket, DoloError>` | Decode a bucket written by `token_bucket_to_bytes`. |
| `struct Gcra` | The generic cell rate algorithm (GCRA, the leaky bucket as a meter): one request per `interval` time units in the long run, with bursts of up to `burst` requests. It stores a single time, the theoretical arrival time `tat`. Its decisions are identical to those of a `TokenBucket` with capacity `burst`, one token per `interval`, created at the time of the first request. The clock starts at the first request, which finds a full burst available. |
| `fn gcra_new(interval: i64, burst: i64) -> Result<Gcra, DoloError>` | A limiter allowing one request per `interval` with bursts of `burst`. Both at least 1, and interval times burst at most 2^61; `InvalidArgument` otherwise. |
| `fn gcra_take(g: &mut Gcra, n: i64, now: i64) -> Decision` | Admit `n` requests (cells) at time `now` if the limit allows. |
| `fn gcra_to_bytes(g: &Gcra) -> bytes` | Encode the limiter (kind 'g', version 1). |
| `fn gcra_from_bytes(data: &[u8]) -> Result<Gcra, DoloError>` | Decode a limiter written by `gcra_to_bytes`. |
| `struct SlidingLog` | A sliding-window log: remembers the time of every allowed request in the last `window` time units and allows at most `limit` of them. Exact, at the cost of memory proportional to `limit`. A request at time t counts against every window that contains t, that is, until time t + window. |
| `fn sliding_log_new(limit: i64, window: i64) -> Result<SlidingLog, DoloError>` | A log allowing `limit` requests (1 to 2^24) per `window` (at least 1) time units. `InvalidArgument` otherwise. |
| `fn sliding_log_take(s: &mut SlidingLog, n: i64, now: i64) -> Decision` | Admit `n` requests at time `now` if fewer than `limit` - n + 1 were allowed in the window ending at `now`. |
| `fn sliding_log_memory_bytes(s: &SlidingLog) -> i64` | The bytes of storage: 8 per remembered request. |
| `fn sliding_log_to_bytes(s: &SlidingLog) -> bytes` | Encode the log (kind 'l', version 1): only the stamps still inside the window of the last request. |
| `fn sliding_log_from_bytes(data: &[u8]) -> Result<SlidingLog, DoloError>` | Decode a log written by `sliding_log_to_bytes`. Checks that the stamps are in order, not after the last request, and no more than `limit`. |
| `struct SlidingWindow` | A sliding-window counter: counts requests in fixed windows of `window` time units and estimates the count over the last `window` as the current window's count plus the previous window's count weighted by how much of it the sliding window still covers. Constant memory; the estimate assumes the previous window's requests were spread evenly. Allows a request when the estimate plus the request stays within `limit`. |
| `fn sliding_window_new(limit: i64, window: i64) -> Result<SlidingWindow, DoloError>` | A counter allowing about `limit` requests per `window` time units. Both at least 1, limit times window at most 2^62; `InvalidArgument` otherwise. |
| `fn sliding_window_take(s: &mut SlidingWindow, n: i64, now: i64) -> Decision` | Admit `n` requests at time `now` if the sliding estimate allows. |
| `fn sliding_window_to_bytes(s: &SlidingWindow) -> bytes` | Encode the counter (kind 'w', version 1). |
| `fn sliding_window_from_bytes(data: &[u8]) -> Result<SlidingWindow, DoloError>` | Decode a counter written by `sliding_window_to_bytes`. |

### Decaying averages

| Item | What it does |
| --- | --- |
| `struct Ewma` | An exponentially weighted moving average over evenly spaced samples: value = value + alpha (x - value), starting from the first sample. |
| `fn ewma_new(alpha: f64) -> Result<Ewma, DoloError>` | An average with smoothing factor `alpha` (0 < alpha <= 1; larger follows the data faster). `InvalidArgument` otherwise. |
| `fn ewma_new_span(span: f64) -> Result<Ewma, DoloError>` | An average whose weights have the centre of mass of an N-sample simple moving average: alpha = 2 / (span + 1), as pandas' `span`. `span` at least 1. |
| `fn ewma_add(e: &mut Ewma, x: f64) -> bool` | Add a sample. Returns `false`, changing nothing, for NaN or an infinity. |
| `fn ewma_value(e: &Ewma) -> f64` | The current average (0 before the first sample). |
| `fn ewma_to_bytes(e: &Ewma) -> bytes` | Encode the average (kind 'e', version 1). |
| `fn ewma_from_bytes(data: &[u8]) -> Result<Ewma, DoloError>` | Decode an average written by `ewma_to_bytes`. |
| `struct DecayAvg` | A time-decayed moving average for samples at irregular times: a sample `dt` time units after the previous one moves the average by alpha = 1 - e^(-dt / tau) of the way towards it. `tau` is the time constant (the average forgets 63% of its past every tau time units); a half-life h is tau = h / ln 2. A sample at the same time as the previous one has weight 0. |
| `fn decay_avg_new(tau: f64) -> Result<DecayAvg, DoloError>` | An average with time constant `tau` (positive and finite). `InvalidArgument` otherwise. |
| `fn decay_avg_add(a: &mut DecayAvg, x: f64, now: i64) -> bool` | Add sample `x` taken at time `now`. A `now` before the previous sample's counts as the same time. Returns `false`, changing nothing, for NaN or an infinity. |
| `fn decay_avg_value(a: &DecayAvg) -> f64` | The current average (0 before the first sample). |
| `fn decay_avg_to_bytes(a: &DecayAvg) -> bytes` | Encode the average (kind 'a', version 1). |
| `fn decay_avg_from_bytes(data: &[u8]) -> Result<DecayAvg, DoloError>` | Decode an average written by `decay_avg_to_bytes`. |
| `struct DecayCounter` | An exponentially decaying counter: every amount added loses half its weight per `half_life` time units. The value at time t is the sum over additions of amount * 2^(-(t - time added) / half_life). `value / tau` (tau = half_life / ln 2) is an exponentially weighted event rate per time unit. |
| `fn decay_counter_new(half_life: f64) -> Result<DecayCounter, DoloError>` | A counter whose additions halve every `half_life` time units (positive and finite). `InvalidArgument` otherwise. |
| `fn decay_counter_add(c: &mut DecayCounter, amount: f64, now: i64) -> bool` | Add `amount` at time `now`. A `now` before the latest time seen counts as that time. Returns `false`, changing nothing, for NaN or an infinity. |
| `fn decay_counter_value(c: &DecayCounter, now: i64) -> f64` | The decayed total at time `now`, without changing the counter. |
| `fn decay_counter_rate(c: &DecayCounter, now: i64) -> f64` | The exponentially weighted rate at time `now`: the decayed total over tau, in events per time unit. |
| `fn decay_counter_to_bytes(c: &DecayCounter) -> bytes` | Encode the counter (kind 'd', version 1). |
| `fn decay_counter_from_bytes(data: &[u8]) -> Result<DecayCounter, DoloError>` | Decode a counter written by `decay_counter_to_bytes`. |
| `struct LoadAvg` | A load average computed exactly as the Linux kernel's `calc_load` does: fixed point with 11 fractional bits, updated once per sampling interval with load = (load * e + active * (2048 - e)) / 2048, rounding up while the load rises. `e` is 2048 / exp(interval / period) rounded; Linux samples every 5 seconds with e = 1884, 2014 and 2037 for its 1-, 5- and 15-minute averages. |
| `fn load_avg_new(interval: i64, period: i64) -> Result<LoadAvg, DoloError>` | A load average for samples every `interval` time units decaying with time constant `period` (both positive, interval less than 100 times period): `load_avg_new(5, 60)` is Linux's 1-minute average, with e = 1884. `InvalidArgument` otherwise. |
| `fn load_avg_new_fixed(exp_fixed: i64) -> Result<LoadAvg, DoloError>` | A load average with the fixed-point decay factor `exp_fixed` given directly (0 to 2048: 1884, 2014 and 2037 are Linux's EXP_1, EXP_5 and EXP_15). `InvalidArgument` otherwise. |
| `fn load_avg_sample(l: &mut LoadAvg, active: i64)` | Fold in one sample: `active` runnable tasks (negative counts as 0; at most 2^40). |
| `fn load_avg_value(l: &LoadAvg) -> f64` | The load average as a number (the fixed-point value over 2048). |
| `fn load_avg_hundredths(l: &LoadAvg) -> i64` | The load average in hundredths, rounded as `/proc/loadavg` prints it: `load_avg_hundredths` 123 is printed as 1.23. |
| `fn load_avg_to_bytes(l: &LoadAvg) -> bytes` | Encode the load average (kind 'L', version 1). |
| `fn load_avg_from_bytes(data: &[u8]) -> Result<LoadAvg, DoloError>` | Decode a load average written by `load_avg_to_bytes`. |

## Errors

`DoloError` has nine cases; `error_message(e)` gives a short English
description and `error_code(e)` a stable number.

| Case | Code | Meaning |
| --- | --- | --- |
| `InvalidArgument` | 1 | a constructor argument out of range |
| `Incompatible` | 2 | `minhash_jaccard` on signatures of different k or seed |
| `Truncated` | 3 | the encoding ends early |
| `BadMagic` | 4 | the bytes are not a Dolomite encoding |
| `WrongKind` | 5 | an encoding of a different structure |
| `UnsupportedVersion` | 6 | a format version this release cannot read |
| `BadChecksum` | 7 | the checksum does not match: the bytes were damaged |
| `Corrupt` | 8 | the checksum matches but the contents are inconsistent |
| `BuildFailed` | 9 | `xor_build` failed 100 times (never observed) |

Match on it with the bare case names; `==` is not available on enums in
Cave, and patterns do not nest, so match the error in its own `match`:

```cave
fn main() -> i32 {
    match dolomite::hll_new(30, 0) {
        Ok(h) => { print(dolomite::hll_count(&h)) }
        Err(e) => {
            print(dolomite::error_code(e))
            match e {
                InvalidArgument => { print("p must be 4 to 18") }
                _ => { print("unexpected") }
            }
        }
    }
    return 0
}
```

```text
1
p must be 4 to 18
```

Operations other than constructors and decoders do not fail: they return
`false`, -1 or 0 as their rows above say, or saturate.

## Limits

- **Sizes.** Bloom filters up to 2^34 bits (2 GiB), counting Bloom filters
  up to 2^30 counters, cuckoo filters up to 2^29 items, XOR filters up to
  2^28 keys, Count-Min sketches up to 2^28 counters, `TopK`, reservoirs and
  sliding logs up to 2^24 entries, rings up to 2^28 points. Larger
  structures are refused with `InvalidArgument`.
- **Not secure against adversaries.** xxHash64 is fast and well mixed but
  not a keyed cryptographic hash. If an adversary picks the items and knows
  the seed, they can pick items that collide and drive false-positive rates
  or overestimates up. Use a secret random seed; Dolomite never reads one
  itself (Cave has no randomness source in `std`).
- **The checksum is not a signature.** See [Saving and loading](#saving-and-loading).
- **No concurrency.** Structures are plain values; share them between
  threads only with your own locking, or keep one per thread and merge.
- **`TopK` does not merge.** Merging Space-Saving summaries loses their
  guarantees unless done carefully; it is left out. `Cuckoo`, `Xor`,
  reservoirs and rings do not merge either.
- **No removal from Count-Min**, Bloom filters or HyperLogLog, by their
  nature.
- **Cuckoo filters stop accepting items when full** (about 95% load), and
  repeating an item stores it again (at most 8 copies fit).
- **Removing from a counting Bloom or cuckoo filter** an item that was
  never added can remove another item that shares its positions or
  fingerprint. Only remove what you added.
- **The `SlidingWindow` limiter is an estimate**: it assumes the previous
  window's requests were evenly spread, so it can allow somewhat more or
  fewer than `limit` in a particular window; use `SlidingLog` for an exact
  limit. Its `retry_after` is a lower bound.
- **Times are `i64`** and should stay within ±2^62 so that differences do
  not overflow.
- **`f64` values**: `Kll` refuses NaN; `Ewma`, `DecayAvg` and
  `DecayCounter` refuse NaN and infinities; weights must be positive and
  finite.
- **The KLL error is measured, not proven here.** The tables above give
  the measured rank errors; the sketch's theoretical bound holds with high
  probability, not always.
- **Version 1 encodings only.** Each later release will read the formats of
  earlier ones or say otherwise in its changelog.

## Performance

Per operation, measured on one machine (AMD Ryzen 9 8945HX, Linux, the
generated C compiled by GCC 16 at `-O2` through `cave build --release`),
the best of three runs of 1,000,000 operations for the filters and
10,000,000 for the rest, on an otherwise busy machine. A sanity check,
not a benchmark suite.

| Operation | Time |
| --- | --- |
| `hash_bytes`, 16-byte item | 14 ns |
| `bloom_add_i64` / `bloom_contains_i64`, 1% filter of 1,000,000 | 65 ns / 33 ns |
| `cuckoo_insert_i64` / `cuckoo_contains_i64`, 12-bit, 1,000,000 | 50 ns / 22 ns |
| `xor_build`, per key / `xor_contains_i64`, 1,000,000 keys | 330 ns / 33 ns |
| `hll_add_i64`, p = 14 | 11 ns |
| `minhash_add_i64`, k = 128 | 260 ns |
| `cms_add_i64`, width 2,719, depth 5: plain / conservative | 28 ns / 55 ns |
| `topk_add_i64`, capacity 100, 100,000 distinct keys | 110 ns |
| `kll_add`, k = 200 | 190 ns |
| `reservoir_offer_i64` / `wreservoir_offer_i64`, k = 100 | 18 ns / 19 ns |
| `jump_hash`, 1,000 buckets | 36 ns |
| `ring_lookup_i64`, 10 nodes x 160 vnodes | 39 ns |
| `token_bucket_take` | 7 ns |

A plain `quarry build` is unoptimised and several times slower.

## Examples

- `examples/card`: reads lines from standard input and prints the
  approximate number of distinct lines (HyperLogLog) and the most frequent
  ones (Space-Saving), in about 20 KB whatever the input size:
  `card [TOP] [P]`.
- `examples/bloomtool`: builds a Bloom filter file from lines of input,
  adds to it, queries it, prints its statistics and unions two filters:
  `bloomtool build FILE N P`, `add FILE`, `query FILE`, `missing FILE`,
  `info FILE`, `union OUT A B`.

```sh
quarry build --compiler /path/to/cave --manifest examples/card/quarry.manifest
./examples/card/quarry-out 5 < access.log
```

On 1,000,000 lines of user names drawn from a Zipf distribution over 50,000
names:

```text
$ ./examples/card/quarry-out 5 < access.log
lines            1000000
distinct (est.)  42539  (standard error 0.81%)
sketch memory    19176 bytes

top lines: count, possible overcount, * if certainly among the top
   139044  +0      * user00000
    65020  +0      * user00001
    41643  +0      * user00002
    29968  +1      * user00003
    23845  +3      * user00004
```

and the exact answers from `sort`:

```text
$ sort access.log | uniq | wc -l
42263
$ sort access.log | uniq -c | sort -rn | head -5
 139044 user00000
  65020 user00001
  41643 user00002
  29968 user00003
  23843 user00004
```

The estimate is 0.65% high (the standard error at p = 14 is 0.81%); the
top five and their counts match, the counts being upper bounds within the
printed overcount.

A `bloomtool` session (`query` printed the 50,000 names that are in the
set and 506 false positives, 1.01% of the 50,000 that are not):

```text
$ seq 1 100000 | sed 's/^/user/' > known.txt
$ bloomtool build users.bloom 100000 0.01 < known.txt
$ bloomtool info users.bloom
bits               958506
hash functions     7
items added        99845
bits set           496572
items (from fill)  99952
false positives    1.0016% (from fill)
memory             119816 bytes
$ seq 50001 150000 | sed 's/^/user/' | bloomtool query users.bloom | wc -l
50506
$ printf 'alice\nuser7\n' | bloomtool missing users.bloom
alice
$ head -c 1000 users.bloom > cut.bloom; bloomtool info cut.bloom
bloomtool: checksum mismatch
```

## Tests

```sh
cave test tests/dolomite_test.cave --dep dolomite=src
```

291 tests. They check xxHash64 against the published sanity
vectors and string hashes, `jump_hash` against vectors from the paper's C
code, `exp` and `ln` against known values, the edge cases and guarantees of
each structure (no false negatives, never-under estimates, exact small
counts, merge equals combined stream, removal, fullness, rank bounds,
uniformity, minimal remapping, limiter decisions and wait times, the
GCRA-token bucket equivalence, Linux load-average values), and for every
structure the round trip through bytes and the rejection of truncated,
mistyped, damaged and inconsistent encodings; the `test_fuzz_*` tests
decode 300 randomly damaged encodings of each structure, with the checksum
repaired, and use whatever decodes.

## License

MIT or Apache-2.0, at your option.
