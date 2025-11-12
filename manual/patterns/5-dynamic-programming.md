# Dynamic Programming Playbook

## Philosophies

- Break problems into overlapping subproblems with optimal substructure.
- Always define **state**, **transition**, **base cases**, and **answer extraction** before coding.

## Workflow

1. **State definition**: what parameters uniquely describe a subproblem?
2. **Recurrence/transition**: how does a state depend on smaller ones?
3. **Base cases**: minimal inputs with known answers.
4. **Order of evaluation**: top-down with memoization or bottom-up tabulation.
5. **Space optimization**: can dimensions collapse?

## Common DP Families

### 1D Sequence DP
- Examples: Fibonacci, Climbing Stairs, House Robber.
- Pattern: `dp[i]` depends on `dp[i-1], dp[i-2], ...`.
- Optimize by storing only needed previous values.

### 2D Grid DP
- Examples: Unique Paths, Minimum Path Sum.
- Use table where `dp[r][c]` accumulates result from neighbors.
- Watch for obstacles or modulo arithmetic.

### Knapsack / Subset
- `dp[i][w]` (items, capacity) or `dp[sum]` (Boolean possibility).
- For 1D optimization, iterate capacity backwards to avoid reuse.

### String DP
- Subsequence problems: table `dp[i][j] =` relation between prefixes.
- Substring problems: start indices `i`, length `L`.
- Keep track of direction (forward/backward) for loops to respect dependencies.

### Interval DP
- `dp[l][r]` where interval splits at `k`.
- Examples: Burst Balloons, Matrix Chain Multiplication.
- Complexity often O(n³); ensure `n` small.

### State Machine DP
- Maintain multiple states per index (e.g., stock with holding/not-holding).
- Write transitions as a table for clarity.

## Optimization Tricks

- **Rolling arrays**: when only previous row/col needed.
- **Bitmask DP**: subset enumeration; size up to 2^20 feasible.
- **Divide and conquer DP / Convex hull trick** for monotonic decision boundaries (advanced).

## Debugging Checklist

- Did you fill base cases properly?
- Are loop orders respecting dependencies?
- Did you initialize sentinel values correctly (inf, -inf)?
- Are you double-counting transitions?

## Practice Ladder

1. Climb Stairs → House Robber (1D DP).
2. Coin Change → Combination Sum IV (unbounded knapsack).
3. Longest Common Subsequence → Edit Distance (2D string).
4. Palindrome Partitioning II (interval DP).
5. Best Time to Buy and Sell Stock III (state machine).

DP mastery comes from writing the recurrence in plain language before any code. Force yourself to do that every time.

## Example Walkthroughs

1. **House Robber**
   - State: `dp[i] = max` money using first `i` houses.
   - Transition: `dp[i] = max(dp[i-1], dp[i-2] + nums[i-1])`.
   - Space optimization: keep two variables `prev1`, `prev2`.
2. **Coin Change (fewest coins)**
   - State: `dp[amount] = min coins to make amount`.
   - Initialize `dp[0]=0`, others `inf`; iterate coins, then amounts.
   - Complexity O(amount * numCoins).
3. **Longest Common Subsequence**
   - State: `dp[i][j]` = LCS length of prefixes `text1[:i]`, `text2[:j]`.
   - Transition: if chars equal, `dp[i][j] = 1 + dp[i-1][j-1]`; else max of removing one char.
   - Reconstruction optional by tracing arrows.
4. **Palindrome Partitioning II**
   - Precompute `isPal[i][j]` via DP.
   - `cuts[i] = min cuts for prefix s[:i]`; update by checking pal substrings ending at i-1.
   - Complexity O(n²); showcases interval DP.
