# Retrospective Template

Use this immediately after solving a problem (even if partial). Keep answers short but honest.

```
Problem:
Date:

1. Intake
   - Constraints I wrote down:
   - Target complexity I aimed for:
   - Pattern(s) I suspected:

2. Plan Quality
   - Time to first valid plan:
   - Missing considerations (edge cases, data representation):

3. Implementation
   - Bugs encountered (type + fix):
   - Tests used before submitting:

4. Post-Mortem
   - What signal made the correct pattern obvious?
   - What signal misled me?
   - If I got stuck, what broke the block?

5. Next-Time Triggers
   - Keywords or constraints that should instantly remind me of this pattern:

6. Difficulty & Confidence
   - Self-rated difficulty 1–5:
   - Confidence to explain solution 1–5:
```

Review a handful of retros weekly to spot recurring bottlenecks (e.g., slow plan formation, weak edge-case detection). This meta-awareness keeps your learning compound.

## Example Filled Retro (Minimum Window Substring)

```
Problem: Minimum Window Substring
Date: 2024-05-12

1. Intake
   - Constraints I wrote down: source up to 10^5 chars, t up to 10^4, ASCII letters
   - Target complexity I aimed for: O(n)
   - Pattern(s) I suspected: sliding window + hashmap

2. Plan Quality
   - Time to first valid plan: 7 minutes
   - Missing considerations: forgot to note requirement to include duplicates from t

3. Implementation
   - Bugs encountered: missed decrement when removing left char; fixed by checking `need[c] > 0`
   - Tests used before submitting: official examples + custom `s="aa", t="aa"`

4. Post-Mortem
   - Signal that clicked: realizing “minimum window containing all chars” screams variable window
   - Misleading signal: attempted to use prefix sums initially
   - Block breaker: writing invariants (“window contains all chars with required counts”) on paper

5. Next-Time Triggers
   - Keywords: “minimum covering substring”, “contain all characters”, “anagram window”

6. Difficulty & Confidence
   - Difficulty: 3/5
   - Confidence: 4/5
```
