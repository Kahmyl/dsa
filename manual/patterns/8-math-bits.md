# Math & Bit Manipulation Playbook

## Bit Basics

- `x & 1` → least significant bit.
- `x & (x - 1)` → drops lowest set bit.
- Shifts: `x << k` multiplies by `2^k`, `x >> k` divides (floor).

### Common Patterns

1. **Bitmask Enumeration**
   - Use when exploring subsets (`0 .. (1<<n)-1`).
   - Store states as integers; check membership with `(mask >> i) & 1`.
2. **Counting Bits / DP**
   - Build table where `dp[i] = dp[i >> 1] + (i & 1)`.
3. **Trie of Bits**
   - For maximum XOR pair, store bits from MSB to LSB.
4. **Bit DP**
   - Digit DP style for counting numbers with constraints.

## Math Techniques

### Prefix Modulo
- Track `(prefixSum % k)`; repeated remainders indicate divisible subarray.

### GCD / LCM
- `gcd(a, b)` via Euclid.
- LCM using `a / gcd(a, b) * b`.

### Prime Utilities
- Sieve of Eratosthenes up to `10^6` manageable.
- Factorization using primes ≤ sqrt(n).

### Combinatorics
- Precompute factorials and modular inverses for `nCk`.

## Triggers & Examples

- “Power of two?” → `n & (n - 1) == 0`.
- “Unique element when others appear twice/thrice” → XOR or bit count.
- “Number of set bits threshold” → DP on bits.
- “Count subarrays divisible by K” → prefix modulo hash map.

## Practice Drills

1. Single Number / Single Number II (bit counts).
2. Counting Bits (DP + bit tricks).
3. Maximum Product of Word Lengths (bitmask for letters).
4. Subarray Sum Divisible by K (prefix modulo).
5. Count Primes (sieve).

Whenever math constraints appear, check if modulo, gcd, or bit-level representation simplifies the problem before reaching for heavier structures.

## Example Walkthroughs

1. **Single Number II**
   - Count bits position-wise; every bit sum mod 3 leaves bits of unique element.
   - Reconstruct result by setting bits where remainder ≠ 0.
2. **Maximum Product of Word Lengths**
   - Precompute 26-bit mask for each word.
   - Compare pairs; if `(mask[i] & mask[j]) == 0`, update product `len[i] * len[j]`.
   - Saves repeated set comparisons.
3. **Subarray Sum Divisible by K**
   - Track prefix sums mod k in hash map (remainder → count).
   - For each prefix, add counts of same remainder to answer.
   - Handles negative numbers by normalizing remainder.
4. **Count Primes**
   - Sieve of Eratosthenes: boolean array up to n, mark multiples starting at `i*i`.
   - Complexity O(n log log n); example with n=20 demonstrates crossing out composites.
