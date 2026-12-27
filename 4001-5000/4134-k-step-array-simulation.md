# 4134. K-Step Array Simulation - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4134. K-Step Array Simulation - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4134-k-step-array-simulation) for a better experience!

LeetCode link: [4134. K-Step Array Simulation](https://leetcode.com/problems/k-step-array-simulation), difficulty: **Easy**.

## LeetCode description of "4134. K-Step Array Simulation"

You are given an integer array `nums` of length `n` and an integer `k`.

Initially, `updated` is a copy of `nums`.

In each step, `updated` is modified using `nums`. For each index `i`, independently apply the following rules:

- If `i > 0` and `nums[i] > nums[i - 1]`, increment `updated[i]` by 1.
- If `i < n - 1` and `nums[i] <= nums[i + 1]`, decrement `updated[i]` by 1.

All updates are performed **simultaneously**, using only the values from the current array `nums` to determine the changes.

After computing the `updated` array for the current step, set `nums = updated` for the next step.

Return `nums` after **exactly** `k` steps.

### [Example 1]

**Input**: `nums = [3,1,2,4,2], k = 1`

**Output**: `[3,0,2,5,2]`

**Explanation**: 

<p>Initially, <code>updated = nums = [3, 1, 2, 4, 2]</code>. The Step 1 updates are as follows:</p>

<table style="border: 1px solid black; text-align: center;" class="leetcode-table">
    <tbody>
        <tr>
            <th style="border: 1px solid black;">i</th>
            <th style="border: 1px solid black;">nums[i]</th>
            <th style="border: 1px solid black;">nums[i] &gt; nums[i - 1]</th>
            <th style="border: 1px solid black;">nums[i] &lt;= nums[i + 1]</th>
            <th style="border: 1px solid black;">Change</th>
            <th style="border: 1px solid black;">updated[i]</th>
        </tr>
        <tr>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">No left neighbor</td>
            <td style="border: 1px solid black;">False</td>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">3</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">False</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">-1</td>
            <td style="border: 1px solid black;">0</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">(+1) + (-1) = 0</td>
            <td style="border: 1px solid black;">2</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">4</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">False</td>
            <td style="border: 1px solid black;">+1</td>
            <td style="border: 1px solid black;">5</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">4</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">False</td>
            <td style="border: 1px solid black;">No right neighbor</td>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">2</td>
        </tr>
    </tbody>
</table>

<p>After Step 1, <code>nums = updated = [3, 0, 2, 5, 2]</code>. Since <code>k = 1</code>, we return <code>[3, 0, 2, 5, 2]</code>.</p>


### [Example 2]

**Input**: `nums = [1,1,2,2], k = 2`

**Output**: `[-1,-1,2,2]`

**Explanation**: 

<p>Initially, <code>updated = nums = [1, 1, 2, 2]</code>. The Step 1 updates are as follows:</p>

<table style="border: 1px solid black; text-align: center;" class="leetcode-table">
    <tbody>
        <tr>
            <th style="border: 1px solid black;">i</th>
            <th style="border: 1px solid black;">nums[i]</th>
            <th style="border: 1px solid black;">nums[i] &gt; nums[i - 1]</th>
            <th style="border: 1px solid black;">nums[i] &lt;= nums[i + 1]</th>
            <th style="border: 1px solid black;">Change</th>
            <th style="border: 1px solid black;">updated[i]</th>
        </tr>
        <tr>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">No left neighbor</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">-1</td>
            <td style="border: 1px solid black;">0</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">False</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">-1</td>
            <td style="border: 1px solid black;">0</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">(+1) + (-1) = 0</td>
            <td style="border: 1px solid black;">2</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">False</td>
            <td style="border: 1px solid black;">No right neighbor</td>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">2</td>
        </tr>
    </tbody>
</table>

<p>After Step 1, <code>nums = updated = [0, 0, 2, 2]</code>. The Step 2 updates are as follows:</p>

<table style="border: 1px solid black; text-align: center;" class="leetcode-table">
    <tbody>
        <tr>
            <th style="border: 1px solid black;">i</th>
            <th style="border: 1px solid black;">nums[i]</th>
            <th style="border: 1px solid black;">nums[i] &gt; nums[i - 1]</th>
            <th style="border: 1px solid black;">nums[i] &lt;= nums[i + 1]</th>
            <th style="border: 1px solid black;">Change</th>
            <th style="border: 1px solid black;">updated[i]</th>
        </tr>
        <tr>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">No left neighbor</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">-1</td>
            <td style="border: 1px solid black;">-1</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">False</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">-1</td>
            <td style="border: 1px solid black;">-1</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">True</td>
            <td style="border: 1px solid black;">(+1) + (-1) = 0</td>
            <td style="border: 1px solid black;">2</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">False</td>
            <td style="border: 1px solid black;">No right neighbor</td>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">2</td>
        </tr>
    </tbody>
</table>

<p>After Step 2, <code>nums = updated = [-1, -1, 2, 2]</code>. Since <code>k = 2</code>, we return <code>[-1, -1, 2, 2]</code>.</p>


### [Constraints]

- `2 <= n == nums.length <= 100`
- `1 <= nums[i] <= 100`
- `1 <= k <= 100`

### [Hints]

<details>
  <summary>Hint 1</summary>
  The constraints allow you to simulate all k steps directly.

  
</details>

<details>
  <summary>Hint 2</summary>
  For each step, copy nums into updated. Check both conditions independently using nums, and apply their changes to updated.

  
</details>

<details>
  <summary>Hint 3</summary>
  Replace nums with updated only after processing every index.

  
</details>

## Intuition

- First, we need to understand what does the `k` steps mean. It means `k` rounds iteration!
- Second, we need to know what the `updates are performed simultaneously` mean. It means both of the two `if` condition should be applied! Not only one.

## Step-by-Step Solution

1. Do `k` times iteration.
2. Simply write code as what the problem describes.
3. Return `nums`.

## Complexity

> - **Time Complexity**: `O(n * k)`. Since we used two iterations.
- **Space Complexity**: `O(n)`. The `.copy()` is short lived variable. So space complexity is not `O(n * k)`.

- Time complexity: `O(n * k)`.
- Space complexity: `O(n)`.

## Python

```python
class Solution:
    def simulateArray(self, nums: list[int], k: int) -> list[int]:
        for _ in range(k):
            updated = nums.copy()

            for i in range(len(nums)):
                if i > 0 and nums[i] > nums[i - 1]:
                    updated[i] += 1
                # Don't use `else if` because all updates are performed simultaneously!
                if i < len(nums) - 1 and nums[i] <= nums[i + 1]:
                    updated[i] -= 1
            
            nums = updated
        
        return nums

```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4134. K-Step Array Simulation - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4134-k-step-array-simulation) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

