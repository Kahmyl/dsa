# Practice Iteration System

## Session Blueprint (60 minutes)

1. **Warm-up (5 min)**: scan relevant pattern card.
2. **Problem intake (10 min)**: run checklist, sketch plan.
3. **Implementation (25 min)**: code with timers; pause if plan breaks.
4. **Validation (10 min)**: run sample tests + discuss complexity.
5. **Retro (10 min)**: fill quick log, capture misreads or surprises.

## Difficulty Mixing

- `2 Easy → 2 Medium → 1 Hard` per mini-cycle.
- After each hard problem, revisit a medium from last week to test retention.

## Feedback Loops

- Track **time to first bug** and **number of compile/runtime errors**. Goal: reduce both by improving upfront planning.
- Every Friday, select one solved problem and re-implement from scratch in half the time—tests true understanding.

## Accountability

- Keep a visible tracker (wall chart, digital board) with checkboxes for each pattern/week.
- Share weekly recap with mentor/peer to create external commitment.

## Stretch Activities

- Mock interview once per month (live or recorded).
- Participate in timed contest to stress-test decision making.
- Teach one concept weekly (blog post, Loom video). Teaching reveals gaps.

Consistency across iterations matters more than occasional marathon days. Use this system to make progress measurable.

## Example Session Logs

1. **Array Medium (Minimum Size Subarray Sum)**
   - Warm-up: skim sliding window notes.
   - Intake: target O(n), tests `[2,3,1,2,4,3]`, `[1,1,1]`.
   - Implementation: took 18 minutes, one off-by-one bug when shrinking window.
   - Retro: identified need to verbalize when to update result after shrink.
2. **Graph Hard (Word Ladder)**
   - Warm-up: review BFS queue pattern.
   - Plan: BFS with level separation + visited sets; estimated 15 min planning (actual 12).
   - Implementation: 30 minutes; added optimization with precomputed wildcard map.
   - Retro: highlight that storing parent pointers upfront simplified path reconstruction.
3. **DP Medium (Coin Change)**
   - Warm-up: revisit state definitions.
   - Implementation: bottom-up array; bug due to initializing `dp` with zeros rather than `inf`.
   - Retro: wrote guardrail “never default dp to 0 unless zero solutions valid.”
