# Study & Logging System

Design a repeatable schedule so that every problem generates reusable knowledge.

## Weekly Rhythm

| Day | Focus | Deliverable |
| --- | ----- | ----------- |
| Mon | Pattern review + 2 easy warmups | Flashcards / summary notes |
| Tue | 1 medium from current pattern + 1 mixed-topic | Annotated solution |
| Wed | Deep-dive hard problem | Debrief template (see `/manual/practice/retrospective-template.md`) |
| Thu | Re-solve earlier problem from memory | Timing + delta notes |
| Fri | Mixed interview set (2 mediums) | Highlight weak signals |
| Sat | Systems thinking (graph, DP, etc.) + contest or mock | Lessons learned |
| Sun | Rest or light reading | Brain reset |

## Daily Intake Checklist (15 minutes max)

1. Skim the pattern cards relevant to today’s focus.
2. Pick target problems (difficulty + topic).
3. Define success metric (e.g., plan in ≤10 min, finish in ≤30 min).

## Logging Template

```
Problem:
Date / Time to plan / Time to code:
Constraints summary:
Identified pattern(s):
Plan outline:
Post-mortem (what misled me, what clicked):
Next time trigger words:
```

Store logs in a simple spreadsheet or Markdown table. Review weekly to see which triggers you miss repeatedly.

## Rotation Rules

- After 2–3 days on the same pattern, switch domains to avoid local optima.
- Every two weeks, dedicate one session to **pure theory refresh** (complexities, proofs, DS operations).

## Resources Stack

- Primary grind platform (LeetCode, HackerRank, etc.)
- Note-taking space (Notion, Obsidian, Markdown repo)
- Timer + spaced repetition cards for pattern cues

Consistency beats marathon sessions. Optimize for zero decision-making friction before each practice block.

## Example Week Snapshots

1. **Two-Pointer Focus Week**
   - Mon: Review `manual/patterns/1-arrays-strings.md` sliding window notes, solve LC 3 & 76, log triggers (“substring”, “unique”).
   - Wed: Hard problem “Minimum Window Subsequence”; retro captures missed invariant about order.
   - Fri: Mock interview mixing arrays + heaps, note that heap refresher needed → schedule for next week.
2. **Graph & BFS Week**
   - Tue: Solve “Rotting Oranges” and “Word Ladder” back-to-back, comparing BFS frontier management.
   - Thu: Re-solve “Number of Islands” in 20 minutes; log faster plan time.
   - Sat: Contest prep focusing on grid BFS with weighted edges after reviewing `manual/patterns/4-trees-graphs.md`.
3. **DP Refresh Week**
   - Mon: Flashcards for state definitions, then run through Climb Stairs + House Robber.
   - Wed: Hard interval DP (Palindrome Partitioning II) with full retro.
   - Sun: Light reading of convex hull trick to seed future practice.
