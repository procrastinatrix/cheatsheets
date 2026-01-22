# Dynamic Programming Reference Sheet

## Memoization vs Tabulation
Two approaches to DP: memoization is top-down recursive with caching, tabulation is bottom-up iterative building a table. Memoization only computes needed subproblems, tabulation computes all subproblems.

**Time: O(subproblems × time per subproblem) | Space: O(subproblems)**

```python
# Pattern: Memoization (top-down)
def fib_memo(n, memo={}):
    if n in memo:
        return memo[n]
    if n <= 1:
        return n
    
    memo[n] = fib_memo(n-1, memo) + fib_memo(n-2, memo)
    return memo[n]

# Pattern: Tabulation (bottom-up)
def fib_tab(n):
    if n <= 1:
        return n
    
    dp = [0] * (n + 1)
    dp[1] = 1
    
    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]
    
    return dp[n]
```

## 0/1 Knapsack
Choose items with weights and values to maximize value without exceeding capacity. Each item can be taken once (0) or not taken (1).

**Time: O(n × W) | Space: O(n × W)**

```python
# Pattern: 2D table approach
def knapsack(weights, values, capacity):
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]
    
    for i in range(1, n + 1):
        for w in range(capacity + 1):
            # Don't take item i-1
            dont_take = dp[i-1][w]
            
            # Take item i-1 if it fits
            if weights[i-1] <= w:
                take = dp[i-1][w - weights[i-1]] + values[i-1]
                dp[i][w] = max(dont_take, take)
            else:
                dp[i][w] = dont_take
    
    return dp[n][capacity]
```

## Longest Common Subsequence (LCS)
Find the longest sequence that appears in both strings in the same order (but not necessarily consecutive). Build a 2D table comparing characters.

**Time: O(m × n) | Space: O(m × n)**

```python
# Pattern: 2D DP table
def lcs(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                # Characters match, extend previous LCS
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                # Take max of excluding either character
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    
    return dp[m][n]
```

## Edit Distance (Levenshtein Distance)
Minimum number of operations (insert, delete, replace) to transform one string into another. Used for spell checking, DNA sequence alignment, diff tools.

**Time: O(m × n) | Space: O(m × n)**

```python
# Pattern: 2D DP with three operations
def edit_distance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    # Base cases: transforming to/from empty string
    for i in range(m + 1):
        dp[i][0] = i  # Delete all characters
    for j in range(n + 1):
        dp[0][j] = j  # Insert all characters
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                # Characters match, no operation needed
                dp[i][j] = dp[i-1][j-1]
            else:
                # Take minimum of three operations
                insert = dp[i][j-1] + 1
                delete = dp[i-1][j] + 1
                replace = dp[i-1][j-1] + 1
                dp[i][j] = min(insert, delete, replace)
    
    return dp[m][n]
```

## Coin Change
Find minimum coins needed to make a target amount, or count ways to make change. Classic unbounded knapsack variant.

**Time: O(amount × n) | Space: O(amount)**

```python
# Pattern: Minimum coins needed
def coin_change(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    
    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i:
                dp[i] = min(dp[i], dp[i - coin] + 1)
    
    return dp[amount] if dp[amount] != float('inf') else -1

# Pattern: Count ways to make change
def coin_change_ways(coins, amount):
    dp = [0] * (amount + 1)
    dp[0] = 1
    
    for coin in coins:
        for i in range(coin, amount + 1):
            dp[i] += dp[i - coin]
    
    return dp[amount]
```