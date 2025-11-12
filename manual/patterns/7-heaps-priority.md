# Heaps & Priority Queues Playbook

## When to Reach for a Heap

- Need top/bottom k elements in a stream.
- Need to always process the smallest/largest pending task.
- Need to merge sorted streams efficiently.

## Core Operations

- Insert: O(log n)
- Extract top: O(log n)
- Peek: O(1)
- Build heap from array: O(n)

## Patterns

### Top-K Elements
- Maintain min-heap of size k for largest k elements (max-heap for smallest).
- After processing all items, heap contents are answer.

### Merge K Sorted Lists / Streams
- Push first element of each list with source index.
- Pop smallest, append to result, push next from same list.

### Sliding Window Median / Running Median
- Two heaps: max-heap for lower half, min-heap for upper half.
- Rebalance sizes after each insertion/removal.

### Greedy Scheduling
- Push tasks ordered by next finish/start; pop to make decisions (Meeting Rooms II, Task Scheduler with cooldown).

### Dijkstra
- Use min-heap keyed by current distance; skip outdated entries via lazy deletion.

## Implementation Tips

- Most languages have min-heap by default; invert values for max-heap.
- For custom ordering, store tuples `(priority, payload)`.
- When deleting arbitrary element (not top), consider indexed heaps or mark invalid entries and skip when popped.

## Practice Drills

1. Kth Largest Element in an Array (heap vs quick select).
2. Merge K Sorted Lists.
3. Top K Frequent Elements (heap + hashmap).
4. Find Median from Data Stream (two heaps).
5. Network Delay Time (heap + Dijkstra).

Heaps shine when you only need partial ordering. If you find yourself sorting every iteration, consider whether a heap would maintain the frontier more efficiently.

## Example Walkthroughs

1. **Kth Largest Element**
   - Build min-heap of size k.
   - For each number: push, and if size > k pop smallest.
   - Heap top after processing is kth largest; O(n log k).
2. **Task Scheduler**
   - Count frequencies; max-heap stores tasks by remaining count.
   - Use queue to track cooldown; each cycle picks next available task.
   - Demonstrates combining heap with time simulation.
3. **Meeting Rooms II**
   - Sort intervals by start; min-heap stores end times.
   - For each meeting, pop rooms whose end ≤ start, then push current end.
   - Heap size at peak equals rooms needed.
4. **Find Median from Data Stream**
   - Max-heap for lower half, min-heap for upper.
   - Insert number into appropriate heap, rebalance so size difference ≤ 1.
   - Median is top of larger heap or average of both.
