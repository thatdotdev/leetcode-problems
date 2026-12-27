# 4126. Count Valid K-Distance Strings - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4126. Count Valid K-Distance Strings - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4126-count-valid-k-distance-strings) for a better experience!

LeetCode link: [4126. Count Valid K-Distance Strings](https://leetcode.com/problems/count-valid-k-distance-strings), difficulty: **Medium**.

## LeetCode description of "4126. Count Valid K-Distance Strings"

You are given two integers `n` and `k`.

A string `s` of length `n` consisting of lowercase English letters is **valid** if `s[i]` and `s[i + k]` are **different** for every index `0 <= i < n - k`.

Return the **number** of valid strings of length `n`, **modulo** `10^9 + 7`.

### [Example 1]

**Input**: `n = 3, k = 1`

**Output**: `16250`

**Explanation**: 

<ul>
<li>At index 0, we can have 26 options, from <code>&#39;a&#39;</code> to <code>&#39;z&#39;</code>.</li>
<li>At index 1, we can have 25 options, from <code>&#39;a&#39;</code> to <code>&#39;z&#39;</code> except the character at index 0.</li>
<li>At index 2, we can have 25 options, from <code>&#39;a&#39;</code> to <code>&#39;z&#39;</code> except the character at index 1.</li>
<li>The total number of valid strings is <code>26 * 25 * 25 = 16250</code>.</li>
</ul>


### [Example 2]

**Input**: `n = 3, k = 2`

**Output**: `16900`

**Explanation**: 

<ul>
<li>At index 0, we can have 26 options, from <code>&#39;a&#39;</code> to <code>&#39;z&#39;</code>.</li>
<li>At index 1, we can have 26 options, from <code>&#39;a&#39;</code> to <code>&#39;z&#39;</code>.</li>
<li>At index 2, we can have 25 options since it must be different from the character at index 0.</li>
<li>The total number of valid strings is <code>26 * 26 * 25 = 16900</code>.</li>
</ul>


### [Constraints]

- `2 <= n <= 10^5`
- `1 <= k < n`

### [Hints]

<details>
  <summary>Hint 1</summary>
  Build the string from left to right. Which earlier character restricts the choice at index i?

  
</details>

<details>
  <summary>Hint 2</summary>
  The first k characters each have 26 choices. Every remaining character has 25 choices because it must differ from the character k positions earlier.

  
</details>

<details>
  <summary>Hint 3</summary>
  Compute 26^k * 25^(n - k) modulo 10^9 + 7.

  
</details>

## Intuition

The key observation is that each position has a different number of valid character choices depending on its index.

For the first k positions, we have 26 possible lowercase English letters.
For the remaining n - k positions, we have 25 possible choices, since one character is excluded based on the problem's validity condition.
Instead of generating all possible strings, we can directly calculate the total number of valid strings using the multiplication principle.

## Step-by-Step Solution

Initialize ans = 1.
Iterate through all n positions.
If the current index is less than k, multiply ans by 26.
Otherwise, multiply ans by 25.
Apply modulo (10^9+7) after every multiplication to prevent overflow.

## Complexity

> We iterate through all n positions exactly once, performing constant-time operations at each iteration.

- Time complexity: `O(n)`.
- Space complexity: `O(1)`.

## C++

```cpp
class Solution {
public:
    int countValidStrings(int n, int k) {
        long long ans = 1;
        long long MOD = 1e9 + 7;

        vector<int> alpha = {n, k};

        for (int i = 0; i < alpha[0]; i++) {
            if (i < alpha[1])
                ans = (ans * 26) % MOD;
            else
                ans = (ans * 25) % MOD;
        }

        return ans;
    }
};
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4126. Count Valid K-Distance Strings - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4126-count-valid-k-distance-strings) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

