# 4116. Assign Umbrella on Rainy Days - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4116. Assign Umbrella on Rainy Days - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4116-assign-umbrella-on-rainy-days) for a better experience!

LeetCode link: [4116. Assign Umbrella on Rainy Days](https://leetcode.com/problems/assign-umbrella-on-rainy-days), difficulty: **Easy**.

## LeetCode description of "4116. Assign Umbrella on Rainy Days"

You are given a **binary array** `rain` of length `n`, where `rain[i] == 1` means it rains on day `i`, and `rain[i] == 0` means it does not.

Alice and Bob share a **single umbrella** over these `n` days. On each day `i`:

- Alice needs the umbrella on day `i` if `rain[i] == rain[i + 1] == 1` for `0 <= i < n - 1`.
- Bob needs the umbrella if `rain[i] == 1`.
- **At most one** of them can receive the umbrella.
- If only one person needs it, that person receives it.
- If **both** need it, it goes to whoever has received it **fewer** times so far. If they are **tied**, it goes to Alice.
- If neither needs it, no one receives it.

A person's count **increases** only on a day they receive the umbrella. Initially, both counts are 0.

Return a string array `answer` of length `n`, where `answer[i]` is `"Alice"`, `"Bob"`, or `"None"`, denoting who receives the umbrella on day `i`.

A **binary array** is an array that contains only 0 and 1.

### [Example 1]

**Input**: `rain = [1,1,0,1,1]`

**Output**: `["Alice","Bob","None","Alice","Bob"]`

**Explanation**: 

<ul>
<li>Day 0: <code>rain[0] == 1</code> and <code>rain[1] == 1</code>, so both need it. Counts are tied, so Alice receives it.</li>
<li>Day 1: <code>rain[1] == 1</code>, so Bob needs it, but <code>rain[2] == 0</code>, so Alice does not need it. Therefore Bob receives it.</li>
<li>Day 2: No rain, so no one receives it.</li>
<li>Day 3: <code>rain[3] == 1</code> and <code>rain[4] == 1</code>, so both need it. Counts are tied at 1, so Alice receives it.</li>
<li>Day 4: Last day, so only Bob needs it, and he receives it.</li>
<li>Therefore, <code>answer = [&quot;Alice&quot;, &quot;Bob&quot;, &quot;None&quot;, &quot;Alice&quot;, &quot;Bob&quot;]</code>.</li>
</ul>


### [Example 2]

**Input**: `rain = [0,1,0,1]`

**Output**: `["None","Bob","None","Bob"]`

**Explanation**: 

<ul>
<li>It never rains on two consecutive days, so Alice never needs the umbrella.</li>
<li>Bob receives it on days 1 and 3, and no one receives it on days 0 and 2.</li>
<li>Therefore, <code>answer = [&quot;None&quot;, &quot;Bob&quot;, &quot;None&quot;, &quot;Bob&quot;]</code>.</li>
</ul>


### [Constraints]

- `1 <= n == rain.length <= 100`
- `rain[i]` is either 0 or 1.

### [Hints]

<details>
  <summary>Hint 1</summary>
  Simulate the days from left to right, keeping the number of times each person has received the umbrella.

  
</details>

<details>
  <summary>Hint 2</summary>
  If it does not rain, neither person receives it. Otherwise, Bob needs it, and Alice also needs it only if the next day exists and is rainy.

  
</details>

<details>
  <summary>Hint 3</summary>
  When both need it, compare their counts and give ties to Alice. Increment only the recipient's count.

  
</details>

## Intuition

The `result` can be generated in a single pass, with the recipient of the umbrella determined at each step based on specific conditions.

## Step-by-Step Solution

1. Define `alice_count` and `bob_count` to track the number of times an umbrella has been given to Alice and Bob, respectively.
2. Iterate through the array `rain`.
  - If it is not raining, the value is `None`.
  - If `i < len(rain) - 1`, `rain[i] == rain[i + 1] == 1`, and `alice_count <= bob_count`, then assign the umbrella to `Alice`.
  - In all other cases, assign the umbrella to `Bob`.
3. Output the `result`.

## Complexity

> - **Time Complexity**: `O(n)`. We iterate the array `rain` once.
- **Space Complexity**: `O(n)`. We created an array called `result`.

- Time complexity: `O(n)`.
- Space complexity: `O(n)`.

## Python

```python
class Solution:
    def assignUmbrella(self, rain: list[int]) -> list[str]:
        alice_count = 0
        bob_count = 0
        result = []

        for i in range(len(rain)):
            if rain[i] == 0:
                result.append('None')
                continue

            if i < len(rain) - 1 and rain[i] == rain[i + 1] == 1 and alice_count <= bob_count:
                result.append('Alice')
                alice_count += 1
                continue
            
            result.append('Bob')
            bob_count += 1
        
        return result
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4116. Assign Umbrella on Rainy Days - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4116-assign-umbrella-on-rainy-days) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

