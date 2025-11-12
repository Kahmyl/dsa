# Stacks & Queues Playbook

## Stack Mental Models

- Use stacks to **remember context** (parentheses, recursion, monotonic order).
- Operate in O(1) push/pop; overall complexity often O(n) if each element pushed/popped once.

### Monotonic Stack
- **Use when**: need next/previous greater or smaller element.
- **Steps**:
  1. Decide increasing or decreasing order based on query.
  2. Iterate through array; pop while order violated; process answers.
- **Pitfalls**: forgetting to flush stack at end; not storing indexes when distances required.

### Stack-Based Validation
- **Use when**: parentheses/brackets matching, canonical path simplification.
- **Tips**: store expected closing char, not opening; simplifies comparison.

### Stack to Simulate Recursion
- Translate recursive DFS/inorder traversals when call stack depth is risky.

## Queue Mental Models

- Ideal for **level order**, BFS, or sliding window extremes (with deque).

### BFS Queue
- **Use when**: shortest path / min steps on unweighted graph/grid.
- **Checklist**:
  1. Enqueue starting positions.
  2. Track visited to avoid reprocessing.
  3. Process level by level to measure distance.

### Monotonic Deque
- Maintains min/max over sliding window in O(n).
- Push: pop from back while new value breaks monotonic property.
- Pop: remove front if it leaves window.

## Sample Problems

1. Valid Parentheses (basic stack).
2. Min Stack (stack with auxiliary min).
3. Daily Temperatures (monotonic stack).
4. Sliding Window Maximum (monotonic deque).
5. Rotting Oranges (BFS queue).

Master these patterns to handle any “evaluate later” or “process in arrival order” scenario efficiently.

## Example Walkthroughs

1. **Daily Temperatures**
   - Iterate temps; maintain decreasing stack of `(temp, index)`.
   - When new temp higher than stack top, pop until stack monotonic, compute waiting days.
   - Ensures each index pushed/popped once → O(n).
2. **Simplify Path**
   - Split string by `/`; push directory names, pop on `..`, ignore `.` or empty.
   - Stack holds canonical path components; join with `/` at end.
3. **Rotting Oranges**
   - Use BFS queue with `(row, col, minute)`; enqueue all rotten oranges initially.
   - Each minute, infect neighbors; track minutes as levels.
   - After BFS, check if any fresh remain; if so return -1.
4. **Sliding Window Maximum**
   - Monotonic deque storing indices; maintain decreasing values.
   - Remove indices out of current window; front always holds max.
   - Complexity O(n) even though each element may enter and leave deque once.
