# Trees & Graphs Playbook

## Tree Essentials

- Recursion mirrors tree structure; always articulate what each call returns.
- Traversals:
  - **Preorder**: root → left → right (good for serialization).
  - **Inorder**: left → root → right (BST properties).
  - **Postorder**: left → right → root (delete or compute subtree aggregates).

### Binary Tree Patterns
- **DFS (recursive)**: return values describing subtree state (height, sum, boolean flags).
- **DFS (iterative)**: use stack with `(node, state)` tuples.
- **BFS level order**: queue nodes, count depth/levels.
- **Binary Search Tree (BST)**: maintain ordering invariant to prune searches; use inorder traversal for sorted results.

### Common Tasks
- Path sums: pass running sum down, check leaf values.
- Lowest common ancestor: recursive function returning node when it appears in different subtrees.
- Serialize/deserialize: choose traversal order, include null markers.

## Graph Essentials

- Represent with adjacency list unless graph is dense.
- Track visited states explicitly to avoid infinite loops.
- Determine if graph directed vs undirected (impacts cycle detection).

### DFS vs BFS
- **DFS**: exploring entire component, detecting cycles (directed/undirected), topo sort.
- **BFS**: unweighted shortest path, level-based spread (rotting oranges, word ladder).

### Union-Find
- Use for components when edges processed offline.
- Operations: `find(node)` with path compression, `union(a, b)` with rank.

### Topological Sort
- **Use when**: dependencies (Course Schedule).
- **Approaches**: Kahn’s BFS (in-degree) or DFS-based ordering.

### Dijkstra / BFS Weighted
- Non-negative weights → Dijkstra.
- Small integer weights (0/1) → deque-based BFS (0-1 BFS).
- Negative weights (no cycles) → Bellman-Ford.

## Diagnostic Questions

- Is structure acyclic? (tree) or general graph?
- Are edges weighted?
- Do we need number of components, shortest path, or detection of property?
- Constraints on nodes/edges? (dense vs sparse)

## Practice Drills

1. Binary Tree Level Order Traversal (BFS basics).
2. Binary Tree Maximum Path Sum (DFS returning multiple values).
3. Number of Islands (DFS/BFS vs Union-Find).
4. Course Schedule II (topological sort).
5. Network Delay Time (Dijkstra).

Re-solve these when your recursion or graph reasoning feels fuzzy.

## Example Walkthroughs

1. **Binary Tree Maximum Path Sum**
   - DFS returns two values: `maxGain` for paths starting at node, and updates global best with `leftGain + rightGain + node.val`.
   - Base case returns 0 when child gain negative (ignore path).
   - Show sample tree to ensure understanding of rejecting negative contributions.
2. **Number of Islands**
   - Iterate grid; on seeing `1`, run DFS/BFS to mark entire component as visited (flip to `0`).
   - Count increments per DFS start.
   - Complexity O(rows * cols); emphasize visited check prevents revisiting.
3. **Course Schedule**
   - Build adjacency list & in-degree array.
   - Enqueue nodes with zero in-degree, pop, reduce neighbors’ in-degree; if new zero, enqueue.
   - Detect cycle by comparing processed count with total nodes.
4. **Network Delay Time**
   - Use min-heap (distance, node); start from source with distance 0.
   - Pop, skip if stale, relax outgoing edges; record max distance when done.
   - If any node unreachable, return -1.
