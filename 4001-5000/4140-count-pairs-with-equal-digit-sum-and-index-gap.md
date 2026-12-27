# 4140. Count Pairs With Equal Digit Sum and Index Gap - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4140. Count Pairs With Equal Digit Sum and Index Gap - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4140-count-pairs-with-equal-digit-sum-and-index-gap) for a better experience!

LeetCode link: [4140. Count Pairs With Equal Digit Sum and Index Gap](https://leetcode.com/problems/count-pairs-with-equal-digit-sum-and-index-gap), difficulty: **Medium**.

## LeetCode description of "4140. Count Pairs With Equal Digit Sum and Index Gap"

You are given an integer array `nums` of length `n` and an integer `d`.

A pair of indices `(i, j)` is **valid** if:

- `0 <= i < j < n`
- `j - i >= d`
- The sum of digits of `nums[i]` equals the sum of digits of `nums[j]`.

Return the **number** of valid pairs.

### [Example 1]

**Input**: `nums = [12,21,30,3], d = 1`

**Output**: `6`

**Explanation**: 

<p>The digit sums of the elements in <code>nums</code> are <code>[3, 3, 3, 3]</code>.</p>

<p>A pair of indices <code>(i, j)</code> is valid if both elements have the same digit sum and <code>j - i &gt;= 1</code>.</p>

<p>The valid pairs are:</p>

<ul>
<li>For <code>i = 0</code>: <code>(0, 1)</code>, <code>(0, 2)</code>, <code>(0, 3)</code></li>
<li>For <code>i = 1</code>: <code>(1, 2)</code>, <code>(1, 3)</code></li>
<li>For <code>i = 2</code>: <code>(2, 3)</code></li>
</ul>

<p>Therefore, the answer is 6.</p>


### [Example 2]

**Input**: `nums = [13,23,5,31], d = 2`

**Output**: `1`

**Explanation**: 

<p>The digit sums of the elements in <code>nums</code> are <code>[4, 5, 5, 4]</code>.</p>

<p>A pair of indices <code>(i, j)</code> is valid if both elements have the same digit sum and <code>j - i &gt;= 2</code>.</p>

<p>The only valid pair is <code>(0, 3)</code>. Therefore, the answer is 1.</p>


### [Example 3]

**Input**: `nums = [5], d = 1`

**Output**: `0`

**Explanation**: 

<p>Since the array contains only one element, no pair of indices <code>(i, j)</code> can satisfy <code>0 &lt;= i &lt; j &lt; n</code>.</p>

<p>Therefore, the answer is 0.</p>


### [Constraints]

- `1 <= n == nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`
- `1 <= d <= n`

### [Hints]

<details>
  <summary>Hint 1</summary>
  Precompute the sum of digits of each element.

  
</details>

<details>
  <summary>Hint 2</summary>
  Iterate over the right endpoint `j` of each pair while maintaining a frequency table of digit sums for indices `i <= j - d`.

  
</details>

<details>
  <summary>Hint 3</summary>
  Before processing each `j >= d`, insert the digit sum of `nums[j - d]` into the frequency table. Then add the frequency of the digit sum of `nums[j]` to the answer.

  
</details>

## Intuition

- First, transform the array into a format that allows for the direct calculation of frequencies. This step is not particularly difficult.
- If you increment `ans` by 1 for each occurrence, the final time complexity will be too high!
- Consider whether, instead of adding 1 to `ans` each time, you could add the total number of occurrences of a given value all at once.

## Step-by-Step Solution

1. Precompute the sum of digits of each element. E.g.: convert `[13,23,5,31]` to `[4,5,5,4]`.
2. Use a Map named `num_to_count`, key is the `num`, value is the `count`.
3. Iterate through `nums`, with start index set to `d`.
    - Since we defined the `num_to_count`, and during the iteration, we need to increment it by 1 each time. (For how to do it, please refer the code)
    - Since we defined `num_to_count`, we have to use it. (For how to do it, please refer the code)

## Complexity

> - **Time Complexity**: `O(n)`. Just one iteration.
- **Space Complexity**: `O(n)`. If all the numbers are duplicates, it is `O(1)`; if none of the numbers are duplicates, it is `O(n)`.

- Time complexity: `O(n)`.
- Space complexity: `O(n)`.

## Python

```python
from collections import defaultdict

class Solution:
    def countPairs(self, nums: List[int], d: int) -> int:
        # Step 1: Convert [13,23,5,31] to [4,5,5,4]
        for i in range(len(nums)):
            num = 0
            for c in str(nums[i]):
                num += int(c)
            nums[i] = num
        # Now, nums is [4,5,5,4].
        # Step 2: Use a Map, key is the `num`, value is the `count`.
        num_to_count = defaultdict(int)
        ans = 0
        # Starting from `d`.
        for i in range(d, len(nums)):
            # nums is [4,5,5,4].
            # Let us take first item for example: the `i - d` is 0, the `nums[i - d]` is 4.
            num = nums[i - d]
            # For the first index `i` (which is `d`), `num` (which is 4) appeared, its `count` needs to plus 1.
            num_to_count[num] += 1
            # Since we defined `num_to_count`, we have to use it. This is the time to use it.
            ans += num_to_count[nums[i]]
        
        return ans

```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4140. Count Pairs With Equal Digit Sum and Index Gap - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4140-count-pairs-with-equal-digit-sum-and-index-gap) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

