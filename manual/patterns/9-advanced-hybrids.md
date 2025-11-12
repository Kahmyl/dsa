# Advanced & Hybrid Patterns

## Backtracking

- **Use when**: need all combinations/permutations under constraints.
- **Checklist**:
  1. Choose order: decision tree per index or per candidate.
  2. Maintain state (path, used set, remaining sum).
  3. Backtrack by undoing changes after recursive call.
- **Optimizations**: sort candidates for pruning, skip duplicates, use bitmask for subset visited states.

## Graph + DP Hybrids

- When shortest/longest paths require memoized recursion on DAGs.
- Example: Longest Increasing Path in Matrix (DFS + memo).
- Steps:
  1. Use DFS to explore neighbors.
  2. Cache results per node to avoid recomputation.

## Binary Search + DP

- Determine minimal feasible value by binary searching result, using DP to check feasibility (e.g., split array largest sum, LIS length via patience sorting).

## Union-Find + Greedy

- Sort edges by weight; union components to build MST (Kruskal).
- Works whenever you need to add edges while preventing cycles.

## Prefix Structure + Hashing

- Combine prefix sums with hash maps to count subarrays meeting criteria.
- Works for modulus constraints, target sums, balanced parentheses conversions.

## Meet-in-the-Middle

- Split input into halves, enumerate both sides, combine results (subset sum, pair sums).
- Useful when 2^n too big but 2^(n/2) manageable.

## Segment Trees / Fenwick Trees

- Support range queries and point updates in O(log n).
- Use when many updates interleaved with queries (dynamic prefix sums, order statistics).

## When to Reach for Hybrids

- Constraints blend features (e.g., “count paths with weights and mod constraints”).
- Pure pattern insufficient—compose two smaller ones.
- Always articulate each component’s responsibility to avoid tangled logic.

## Drill Ideas

1. N-Queens (backtracking + pruning).
2. Word Ladder II (BFS + path reconstruction).
3. Maximum Sum of Two Non-Overlapping Subarrays (prefix + DP).
4. Minimum Effort Path (binary search on answer + BFS).
5. Accounts Merge (Union-Find + sorting).

Use this section when a problem resists single-pattern thinking—often the solution blends structures.

## Example Walkthroughs

1. **N-Queens**
   - Backtracking with columns, diagonals tracked via bitmasks.
   - At each row, iterate over available columns (`(~(cols | diag1 | diag2)) & allOnes`).
   - Demonstrates pruning + bit DP.
2. **Minimum Effort Path**
   - Binary search answer (max allowed edge cost) between 0 and max height diff.
   - For each mid, run BFS/DFS to test connectivity using edges ≤ mid.
   - Combines search-on-answer with graph traversal.
3. **Accounts Merge**
   - Use Union-Find to connect emails belonging to same user.
   - After unions, aggregate emails per root and output sorted lists.
   - Requires sorting + disjoint set + hash maps.
4. **Word Ladder II**
   - BFS to build distance map (graph layer by layer).
   - Backtrack/DFS from end to start using distances to reconstruct shortest paths.
   - Example shows hybrid BFS + backtracking to enumerate results.
