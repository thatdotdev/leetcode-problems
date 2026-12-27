# 4144. Sum of Subarray Extremum Ratios I - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4144. Sum of Subarray Extremum Ratios I - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4144-sum-of-subarray-extremum-ratios-i) for a better experience!

LeetCode link: [4144. Sum of Subarray Extremum Ratios I](https://leetcode.com/problems/sum-of-subarray-extremum-ratios-i), difficulty: **Easy**.

## LeetCode description of "4144. Sum of Subarray Extremum Ratios I"

You are given an integer array `nums`.

For a **subarray**, let:

- `mx` be the **maximum** value of the subarray.
- `mn` be the **minimum** value of the subarray.

The **extremum ratio** of a subarray is defined as `mx / mn`, where the division is performed **exactly** without rounding. For example, `3 / 2 = 1.5` and `7 / 4 = 1.75`.

Return the sum of the **extremum ratios** of all subarrays of `nums`.

Answers within `10^-5` of the actual answer will be accepted. Standard 64-bit floating-point types, such as `double` in C++ and Java, `Number` in JavaScript, and `float` in Python, provide sufficient precision to meet this tolerance.

### [Example 1]

**Input**: `nums = [1,3,2]`

**Output**: `10.50000`

**Explanation**: 

<table style="border: 1px solid black; text-align: center;" class="leetcode-table">
    <tbody>
        <tr>
            <th style="border: 1px solid black;">Subarray</th>
            <th style="border: 1px solid black;">Values</th>
            <th style="border: 1px solid black;">Maximum Value</th>
            <th style="border: 1px solid black;">Minimum Value</th>
            <th style="border: 1px solid black;">Extremum Ratio</th>
        </tr>
        <tr>
            <td style="border: 1px solid black;">nums[0..0]</td>
            <td style="border: 1px solid black;">[1]</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">1 / 1 = 1</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">nums[0..1]</td>
            <td style="border: 1px solid black;">[1, 3]</td>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">3 / 1 = 3</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">nums[0..2]</td>
            <td style="border: 1px solid black;">[1, 3, 2]</td>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">3 / 1 = 3</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">nums[1..1]</td>
            <td style="border: 1px solid black;">[3]</td>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">3 / 3 = 1</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">nums[1..2]</td>
            <td style="border: 1px solid black;">[3, 2]</td>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">3 / 2 = 1.5</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">nums[2..2]</td>
            <td style="border: 1px solid black;">[2]</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">2 / 2 = 1</td>
        </tr>
    </tbody>
</table>

<p>The sum of the extremum ratios of all 6 subarrays is <code>1 + 3 + 3 + 1 + 1.5 + 1 = 10.5</code>.</p>


### [Example 2]

**Input**: `nums = [3,7]`

**Output**: `4.33333`

**Explanation**: 

<table style="border: 1px solid black; text-align: center;" class="leetcode-table">
    <tbody>
        <tr>
            <th style="border: 1px solid black;">Subarray</th>
            <th style="border: 1px solid black;">Values</th>
            <th style="border: 1px solid black;">Maximum Value</th>
            <th style="border: 1px solid black;">Minimum Value</th>
            <th style="border: 1px solid black;">Extremum Ratio</th>
        </tr>
        <tr>
            <td style="border: 1px solid black;">nums[0..0]</td>
            <td style="border: 1px solid black;">[3]</td>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">3 / 3 = 1</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">nums[0..1]</td>
            <td style="border: 1px solid black;">[3, 7]</td>
            <td style="border: 1px solid black;">7</td>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">7 / 3 ≈ 2.33333</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">nums[1..1]</td>
            <td style="border: 1px solid black;">[7]</td>
            <td style="border: 1px solid black;">7</td>
            <td style="border: 1px solid black;">7</td>
            <td style="border: 1px solid black;">7 / 7 = 1</td>
        </tr>
    </tbody>
</table>

<p>The sum of the extremum ratios of all 3 subarrays is <code>1 + 7 / 3 + 1 ≈ 4.33333</code>.</p>


### [Example 3]

**Input**: `nums = [6,6,6,6,6]`

**Output**: `15.00000`

**Explanation**: 

<ul>
<li>All 15 subarrays have a maximum value of 6 and a minimum value of 6. Thus, each subarray has an extremum ratio of <code>6 / 6 = 1</code>.</li>
<li>Therefore, the sum of the extremum ratios of all subarrays is 15.</li>
</ul>


### [Constraints]

- `1 <= nums.length <= 100`
- `1 <= nums[i] <= 100`

### [Hints]

<details>
  <summary>Hint 1</summary>
  Enumerate every possible starting index of a subarray.

  
</details>

<details>
  <summary>Hint 2</summary>
  Extend its ending index one position at a time while maintaining the minimum and maximum values.

  
</details>

<details>
  <summary>Hint 3</summary>
  Add the floating-point ratio of the maximum to the minimum to the answer for each subarray.

  
</details>

## Intuition

- As the example clearly shows, a brute-force approach is feasible.
- Using a nested loop, each iteration of the outer loop handles all scenarios for a given `nums[i]`.

## Step-by-Step Solution

- In the outer loop, reset `mx` and `mn` in each iteration.
- In the inner loop:
  - Compare with the current `nums[j]` to calculate the updated `mx` and `mn`.
  - Add the result of `mx / mn` to `ans`.

## Complexity

> - **Time Complexity**: `O(n * n)`. Nested loop.
- **Space Complexity**: `O(1)`. Used 3 (constant) arguments.

- Time complexity: `O(n * n)`.
- Space complexity: `O(1)`.

## Python

```python
class Solution:
    def extremumRatioSum(self, nums: list[int]) -> float:
        ans = 0

        for i in range(len(nums)):
            mx = nums[i]
            mn = nums[i]

            for j in range(i, len(nums)):
                mx = max(nums[j], mx)
                mn = min(nums[j], mn)
                ans += mx / mn

        return ans
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4144. Sum of Subarray Extremum Ratios I - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4144-sum-of-subarray-extremum-ratios-i) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

