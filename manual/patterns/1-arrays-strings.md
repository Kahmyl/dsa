# Arrays & Strings Playbook

## Core Mental Model

You are manipulating contiguous memory. Favor index math, pointer tricks, and incremental state rather than heavy data structures.

## Pattern Cards

### Sliding Window
- **Use when**: looking for longest/shortest contiguous segment meeting a condition.
- **Plan**:
  1. Initialize left/right pointers.
  2. Expand right, update window state (count, map, etc.).
  3. Shrink left while the constraint breaks.
- **Invariants**: window state matches `[left, right)` exactly.
- **Pitfalls**: forgetting to update result after shrinking; missing windows that end at array tail.

### Two Pointers (Same Direction)
- **Use when**: filtering or compacting in-place.
- **Plan**: fast pointer scans input, slow pointer tracks next write position.
- **Pitfalls**: overwriting needed data—process from correct end.

### Two Pointers (Opposite Ends)
- **Use when**: sorted arrays, palindromes, area/max pair problems.
- **Plan**: start at extremes and move pointer that helps objective.
- **Pitfalls**: when array unsorted—sort first or abort.

### Prefix Sums / Differences
- **Use when**: repeated range queries or sum-based constraints.
- **Plan**: build prefix array where `prefix[i] = sum(nums[:i])`.
- **Pitfalls**: off-by-one indexing, forgetting to initialize `prefix[0] = 0`.

### Partition / Dutch National Flag
- **Use when**: few distinct values need grouping.
- **Plan**: maintain low/mid/high pointers; swap to move elements into buckets.
- **Pitfalls**: infinite loops when mid pointer not advanced correctly.

### Hash Map + Window Hybrid
- **Use when**: need counts of characters or numbers inside window.
- **Plan**: map value → count; adjust as pointers move.
- **Pitfalls**: letting counts go negative; forgetting to remove zero-count entries if necessary.

## Intake Triggers

- “Substring” or “subarray” → windows or prefix sum.
- “Sorted array” → binary search, two pointers.
- “Rotation / shift” → modular index, reverse trick.
- “Anagram / permutation” → counts or fixed-size window.

## Example Drill Set

1. Longest Substring Without Repeating Characters (variable window).
2. Minimum Size Subarray Sum (window shrink decision).
3. Container With Most Water (two pointers).
4. Product of Array Except Self (prefix/suffix).
5. Circular Array Loop (fast/slow pointers on indexes).

Repeat these monthly to keep intuition for window maintenance and pointer invariants sharp.

## Example Walkthroughs

1. **Longest Substring Without Repeating Characters**
   - Window expands with `right`, counts stored in hash map.
   - When duplicate appears, shrink from `left` until uniqueness restored.
   - Complexity O(n); daily practice: narrate invariant (“window chars unique”) each iteration.
2. **Product of Array Except Self**
   - Prefix pass builds running product to the left of each index.
   - Suffix pass multiplies right-side product on the fly (O(1) extra besides output).
   - Key insight: no division needed, handles zeros gracefully.
3. **Rotate Array by k**
   - Reverse entire array, reverse first `k`, reverse remaining.
   - Example `[1,2,3,4,5,6,7], k=3`: reverse all → `[7,6,5,4,3,2,1]`, reverse first 3 → `[5,6,7,4,3,2,1]`, reverse tail → `[5,6,7,1,2,3,4]`.
4. **Minimum Window Substring**
   - Maintain required counts, track how many requirements satisfied.
   - When all met, attempt to shrink left pointer; record best window.
   - Complexity O(n); pitfalls include resetting counts when characters exit window.
