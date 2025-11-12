# Searching & Sorting Playbook

## Binary Search Patterns

### 1. Standard Search
- **Use when**: sorted array, need index of target.
- **Pitfalls**: infinite loops due to integer overflow; compute `mid = left + (right - left) / 2`.

### 2. Boundary Binary Search
- Find first/last occurrence, smallest value ≥ target, etc.
- Maintain invariant: answer lies in [low, high]; shrink by testing mid validity.

### 3. Binary Search on Answer
- **Use when**: answer space is monotonic (e.g., minimum capacity, maximum distance).
- Steps:
  1. Define `check(x)` returning true if `x` feasible.
  2. Binary search on `x` until tight boundary found.

### 4. Rotated Sorted Arrays
- Compare `nums[mid]` with boundaries to determine sorted side.
- Decide which side target lies in.

## Sorting Strategies

### Compare-Based (O(n log n))
- Quick sort, merge sort, heap sort. Usually use built-in sort with custom comparator.

### Counting/Bucket/Radix (O(n + k))
- Use when values fall in small integer range.

### Custom Sorting Tricks
- Sort intervals by start then process merges.
- Sort by absolute difference, frequency, etc., to simplify greedy logic.

## Related Patterns

- **Two pointers + sorting**: sort first, then scan with pointers (e.g., 3Sum).
- **Greedy after sorting**: scheduling, meeting rooms, minimum platforms.
- **Merge intervals**: sort by start, then merge sequentially.

## Checklist When Considering Sort/Search

- Does sorting violate constraints (must keep original order)? Use stable sort or track original indices.
- Is comparison expensive? Precompute keys.
- Are duplicates meaningful? Plan tie-breakers.

## Practice Drills

1. Binary Search (classic).
2. Search in Rotated Sorted Array.
3. Find First and Last Position of Element in Sorted Array.
4. Merge Intervals.
5. K Closest Points to Origin (sort vs heap vs quick select).

Sorting and searching often serve as the “setup” phase that makes a simpler pattern possible—plan for them explicitly.

## Example Walkthroughs

1. **Binary Search Boundary (First Bad Version)**
   - Maintain `low=1`, `high=n`; while `low < high`, compute `mid`.
   - If `isBad(mid)` true, move `high = mid`; else `low = mid + 1`.
   - Result is `low`; ensures log n calls.
2. **Search in Rotated Sorted Array**
   - While loop comparing `nums[mid]` with `nums[left]` to find sorted half.
   - Decide which half target lies in; adjust pointers accordingly.
   - Handles duplicates by shrinking boundaries when equal.
3. **K Closest Points to Origin**
   - Option A: sort by `x² + y²` (O(n log n)).
   - Option B: quick select to partition by distance (average O(n)).
   - Option C: maintain max-heap of size k for streaming input (O(n log k)).
4. **Merge Intervals**
   - Sort by start; iterate, merging when `current.start ≤ prev.end`.
   - Example: `[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]`.
