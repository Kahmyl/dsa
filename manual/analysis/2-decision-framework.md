# Decision Framework & Flow

## High-Level Flowchart

1. **Data Type Detection**
   - Array / string → consider sliding window, prefix sums, sorting, hash maps.
   - Linked structure → fast/slow pointers, reversal, dummy nodes.
   - Tree / graph → DFS/BFS, recursion, topological order, Union-Find.
   - Constraints on ordering / ranked output → heaps or binary search.
2. **Operation Style**
   - Static query? preprocess (prefix, sorting, segment tree).
   - Streaming updates? maintain rolling state (two pointers, queue, heap).
   - Search for optimal value? binary search over answer + feasibility check.
3. **Resource Targets**
   - Memory-limited → in-place tricks (index encoding, pointer reversal).
   - Time-limited → pick best asymptotic pattern.
4. **Proof & Validation**
   - Establish invariant or recurrence.
   - Walk through edge cases verifying invariant holds.

## Pattern Chooser Table

| Situation | Ask Yourself | Likely Pattern |
| --------- | ------------ | -------------- |
| Need to find range sum quickly | Can I preprocess once and query often? | Prefix sums, Fenwick tree |
| Need smallest/largest k items | Can I maintain a boundary structure? | Heap, quick select |
| Need shortest steps/levels | Are weights uniform? | BFS for unweighted, Dijkstra for weighted |
| Need number of ways | Subproblems overlap? | DP (tabulation or memoization) |
| Need to reorder while scanning once | Can two pointers partition? | Two pointers, Dutch flag |
| Need to detect cycles | Can fast/slow pointers work? | Floyd’s cycle detection |

## Complexity Guardrails

- **O(n log n)** is usually ceiling for `n = 10^5`.
- **O(n²)** acceptable for `n ≤ 10^4`.
- **O(log n)** often implies binary search, heap operations, or balanced trees.
- **O(1)** extra space often means mutate input, encode state in-place, or use rolling variables.

## Conversion Techniques

- **Unsorted → Sorted**: sort once, leverage pointers or binary search.
- **Array → Graph**: convert neighbors to adjacency when relationships matter more than positions.
- **Brute force → DP**: define state dimension(s), write recurrence, optimize storage.
- **Recursive → Iterative**: use explicit stack when call depth is risky.

## When Stuck

1. Re-run the intake checklist: did you misread a constraint?
2. Swap representations: indexes ↔ coordinates, adjacency list ↔ matrix.
3. Try extreme test cases to expose invariant.
4. If still blocked after 15 minutes, review pattern cards for similar triggers.

Keep this page open while solving. The more often you map situations to patterns, the faster it becomes automatic.

## Example Decision Flows

1. **“K Closest Points to Origin”**
   - Data type: array of coordinates.
   - Operation: select top-k → need boundary structure.
   - Decision: use max-heap of size k (`patterns/7-heaps-priority.md`) or quick select if inplace allowed.
   - Complexity guardrail: `n ≤ 10^5 → O(n log k)` acceptable.
2. **“Course Schedule II”**
   - Data type: directed graph prerequisites.
   - Operation: produce ordering respecting dependencies.
   - Decision: topological sort via Kahn’s BFS; requires in-degree tracking.
   - Proof: schedule valid if processed nodes count equals numCourses.
3. **“Split Array Largest Sum”**
   - Data type: array with partition constraint.
   - Goal: minimize largest subarray sum for m splits.
   - Decision: binary search answer (range = [max(nums), sum(nums)]) + greedy feasibility check.
   - Validation: check monotonic property (if capacity works, larger capacity also works).
