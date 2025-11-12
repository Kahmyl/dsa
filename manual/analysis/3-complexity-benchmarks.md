# Complexity Benchmarks & Estimation

## Input Size vs Feasible Complexity

| Input Size (`n`) | Safe Time Complexity | Notes |
| ---------------- | -------------------- | ----- |
| `≤ 10^3` | O(n²)–O(n³) | brute force permutations ok |
| `≤ 10^4` | ≤ O(n²) | nested loops acceptable if simple |
| `≤ 10^5` | ≤ O(n log n) | prefer sorting, heap, balanced trees |
| `≤ 10^6` | O(n) | one or two passes max |
| Streaming / unbounded | O(1) per event | maintain rolling stats |

## Memory Budget Heuristics

- 1 integer ≈ 4 bytes; arrays of `10^5` ints ≈ 0.4 MB.
- Avoid adjacency matrix for dense graphs unless `n ≤ 2 * 10^3`.
- Use bitsets when storing boolean states for large ranges.

## Estimating Complexity

1. **Break into phases** (sort + scan = O(n log n) + O(n)).
2. **Count nested loops carefully** — does inner loop reset or shrink?
3. **Include data structure costs** — heap push/pop = O(log n), hash average O(1) but worst O(n).
4. **Space** — track auxiliary structures separately from input.

## Complexity Targets by Pattern

| Pattern | Typical Time | Typical Space |
| ------- | ------------ | ------------- |
| Sliding window | O(n) | O(1) or O(k) |
| Two pointers (sorted) | O(n) | O(1) |
| Prefix sums | O(n) + O(1)/query | O(n) |
| Binary search | O(log n) | O(1) |
| Heap | O(n log k) | O(k) |
| DFS/BFS | O(n + m) | O(n) |
| DP (1D) | O(n) | O(n) or O(1) optimized |
| DP (2D) | O(nm) | O(nm) |

## Optimization Playbook

- **Reduce dimension**: convert 2D DP to 1D if only previous row needed.
- **Use monotonic queues** to cut O(nk) to O(n).
- **Binary search on answer** when function is monotonic.
- **Precompute powers/factorials** if repeated queries demand it.

When planning, explicitly state the targeted complexity. If your design exceeds the benchmark for the given `n`, revisit the decision framework.

## Example Complexity Checks

1. **Two-Sum in Unsorted Array (`n = 2 * 10^5`)**
   - Brute force O(n²) → 4e10 ops (too big).
   - Hash map O(n) fits benchmark; memory O(n) acceptable.
2. **All-Pairs Shortest Path on Graph (`n = 300`)**
   - Floyd–Warshall O(n³) ≈ 27M ops → feasible.
   - Dijkstra from each node with heap would be O(n * m log n); compare based on density.
3. **Longest Increasing Subsequence (`n = 10^5`)**
   - DP O(n²) fails (1e10 ops).
   - Patience sorting O(n log n) passes; uses binary search from `patterns/6-searching-sorting.md`.
