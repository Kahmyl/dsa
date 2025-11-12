# Problem Intake Framework

Use this script immediately after reading a prompt. Aim to articulate every bullet aloud or in notes before coding.

## 1. Clarify the Contract

- **Inputs**: types, ranges, sorts? (e.g., `n ≤ 10^5`, characters limited to lowercase?)
- **Outputs**: exact format? multiple answers allowed? ordering required?
- **Edge cases**: empty structures, single element, max constraints, repeated values.

## 2. Restate in Your Own Words

- Translate narrative to operations: “Given an array, find the longest prefix with …”
- If multiple operations exist, list them as verbs (`insert`, `query`, `delete`).

## 3. Identify Constraints & Target Complexity

- Memory budget? (O(1), O(n), adjacency list vs matrix)
- Time expectation by input size:
  - `n ≤ 10^4 →` O(n²) acceptable
  - `n ≤ 10^5 →` O(n log n) preferred
  - `n ≤ 10^6 →` O(n) or better

## 4. Baseline Thought

- What is the most literal brute-force solution?
- Write its time/space costs and why it fails (slow, too much memory, cannot stream).

## 5. Pattern Trigger Words

| Trigger | Possible Pattern |
| ------- | ---------------- |
| “continuous subarray / substring” | Sliding window, prefix sum |
| “k closest / top k” | Heap, quick select |
| “streaming / real-time” | Two pointers, heap, running stats |
| “min steps / levels” | BFS |
| “number of islands / connected” | DFS/BFS, Union-Find |
| “ways / count / sequences” | DP |
| “sorted / rotate / boundary” | Binary search |

## 6. State & Transition Sketch

- Define state variables (indices, counts, masks).
- Describe transitions or pointer movements without code—flowchart the logic.

## 7. Test Plan Before Code

- Minimum 3 cases: smallest, typical, adversarial.
- Predict expected outputs to validate invariants later.

Only once these boxes are checked do you earn the right to touch the keyboard. Intake discipline shortens debugging by forcing clarity upfront.

## Example Intake Walkthroughs

1. **“Find Minimum Size Subarray Sum ≥ target”**
   - Contract: positive integers, `n ≤ 10^5`, output length or 0.
   - Baseline: brute force O(n²) scanning all ranges; violates time.
   - Trigger words: “subarray”, “minimum length” → sliding window from `patterns/1-arrays-strings.md`.
   - Test plan: `[2,3,1,2,4,3], target 7 → 2`, `[1,1,1], target 4 → 0`, single element equal to target.
2. **“Clone Graph”**
   - Contract: adjacency list nodes, need deep copy.
   - Constraints: up to 100 nodes, can use O(n) extra.
   - Trigger words: “graph”, “clone”, “undirected” → BFS/DFS with hash map from `patterns/4-trees-graphs.md`.
   - Tests: single node self-loop, triangle, disconnected component.
3. **“Median of Two Sorted Arrays”**
   - Contract: two sorted arrays total length `≤ 2 * 10^4`, need median in O(log (m+n)) time.
   - Baseline: merge to new array (O(m+n)), but constraint pushes to binary search on partitions.
   - Trigger words: “median”, “sorted”, “O(log n)” → binary search on answer from `patterns/6-searching-sorting.md`.
   - Tests: both odd, even combined length, differing sizes where one empty.
