# Mindset & Operating Principles

Build the habit of **diagnosing before coding**. These principles reset your thinking whenever a new prompt lands in front of you.

## 1. Treat Every Problem Like a System

- **Inputs, constraints, outputs** — rewrite them in your own words.
- **Invariants** — identify what must remain true after each operation.
- **Resources** — budget time, memory, and operations before you touch the keyboard.

## 2. Pattern Recognition > Problem Memorization

- Train on **families** of problems. When you finish one question, log the pattern and trigger words.
- Build a **pattern dictionary** (see `/manual/patterns`) and constantly cross-reference it when reading new prompts.

## 3. Constraint-Driven Creativity

- Hard limits (`n ≤ 10^5`, `O(1)` extra space, streaming input) dictate feasible techniques.
- If the brute-force idea breaks the limits, list which constraint it violates; your optimized idea must remove that bottleneck.

## 4. Communicate the Thought Process

- Speak (or write) the plan before coding: baseline, optimization lever, complexity.
- Use whiteboard-style bullets: `State`, `Transition`, `Goal`.

## 5. Iterative Refinement Loop

1. **Baseline solution** (even if slow) to anchor correctness.
2. **Tighten** using the right pattern (two pointers, heap, DP, etc.).
3. **Prove** correctness with invariants and edge-case walkthroughs.

## 6. Metrics that Matter

- Track **time to first plan**, not time to final code.
- Log **number of distinct patterns** used each week.
- Review **post-solution insights**: what hint would have shortened the path?

## 7. Sustainable Practice

- Mix problem difficulties (Easy/Medium/Hard = 2/3/1 ratio) to balance speed and depth.
- Revisit old problems briefly instead of grinding brand-new ones only; you are testing recall of analysis, not code.

Use this page as a reset whenever you feel stuck—mindset drift is the biggest silent blocker for consistent progress.

## Example Mindset Drills

1. **Array Sliding Window Prompt**
   - Inputs: `n ≤ 10^5`, must return longest substring without repeats.
   - Mindset application: write invariants (`window contains unique chars`), set target complexity O(n), speak plan aloud before coding.
2. **Graph Traversal Prompt**
   - Inputs: grid `100 x 100`, count islands.
   - Mindset application: identify resources (DFS stack depth vs BFS queue), articulate invariant (`visited cells never revisited`), compare recursion vs iterative.
3. **DP Counting Prompt**
   - Inputs: `n ≤ 45`, count ways to climb stairs.
   - Mindset application: demand baseline (exponential recursion), then tighten (1D DP), log what “clicked” (state depends on last two steps) for future recall.
