# Linked Lists Playbook

## Principles

- Manipulate pointers, not values.
- Dummy/sentinel nodes simplify head/tail edge cases.
- Fast/slow pointers reveal positional relationships without extra memory.

## Pattern Cards

### Fast & Slow (Floyd)
- **Use when**: detecting cycles, finding midpoint, locating kth node from end.
- **Steps**:
  1. Move `fast` by 2, `slow` by 1.
  2. Collision → cycle exists; reset pointer to head to find entry (move both 1 step).
- **Pitfalls**: forgetting null checks before advancing `fast->next`.

### Reversal
- **Variants**: full reversal, partial `[m, n]`, reverse in k-groups.
- **Steps**:
  1. Track `prev`, `curr`, `next`.
  2. Rewire in linear time.
- **Pitfalls**: losing segment boundaries; always store `next` before rewriting.

### Merge & Split
- **Use when**: merging sorted lists, partitioning around value.
- **Tips**: maintain two dummy heads (less/greater) and stitch at end.

### Pointer Rewiring Problems
- **Examples**: remove nth node from end, reorder list, flatten multilevel list.
- **Approach**:
  1. Run reconnaissance pass (length, breakpoints).
  2. Use stacks or recursion only if depth manageable; otherwise iterative with placeholders.

## Diagnostic Checklist

- Is the list singly or doubly linked?
- Are node values unique? (matters for hashing)
- Are you allowed extra memory?
- Do you need to preserve original ordering?

## Practice Drills

1. Reverse Linked List (baseline pointer fluency).
2. Remove Nth Node From End (two-pass vs one-pass).
3. Linked List Cycle II (cycle entry logic).
4. Reorder List (split + reverse + merge).
5. Merge K Sorted Lists (heap + linked list integration).

Cycle through these whenever pointer manipulation feels rusty.

## Example Walkthroughs

1. **Remove Nth Node From End**
   - Use dummy head; advance `fast` n steps, then move `fast` and `slow` until fast hits tail.
   - `slow` stops at node before target; rewire `slow.next = slow.next.next`.
   - Handles deleting head because dummy anchors list.
2. **Reverse Nodes in k-Group**
   - Count k nodes ahead; if not enough, stop.
   - Reverse chunk using standard pointer flip, stitch back with stored tail pointers.
   - Maintain `groupPrev` pointer to hook successive groups cleanly.
3. **Detect Cycle and Find Entry**
   - Fast/slow pointers meet inside cycle if exists.
   - Reset one pointer to head; advance both 1 step until they meet again → entry node.
   - Works because distance from head to entry equals distance from meeting point to entry along cycle.
