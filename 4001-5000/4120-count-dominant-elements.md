# 4120. Count Dominant Elements - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4120. Count Dominant Elements - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4120-count-dominant-elements) for a better experience!

LeetCode link: [4120. Count Dominant Elements](https://leetcode.com/problems/count-dominant-elements), difficulty: **Easy**.

## LeetCode description of "4120. Count Dominant Elements"

You are given an integer array `nums`.

An element in `nums` is called **dominant** if it is **greater than or equal to** the average of its immediate neighbors.

The immediate neighbors of `nums[i]` are `nums[i - 1]` and `nums[i + 1]`, when those indices exist.

A single element with no neighbors is considered **dominant**.

Return the number of **dominant** elements in `nums`.

### [Example 1]

**Input**: `nums = [1,10,2]`

**Output**: `1`

**Explanation**: 

<ul>
<li>For <code>nums[0] = 1</code>, its only neighbor is 10. Since <code>1 &lt; 10</code>, it is not dominant.</li>
<li>For <code>nums[1] = 10</code>, its neighbors are 1 and 2. Their average is <code>(1 + 2) / 2 = 1.5</code>. Since <code>10 &gt; 1.5</code>, it is dominant.</li>
<li>For <code>nums[2] = 2</code>, its only neighbor is 10. Since <code>2 &lt; 10</code>, it is not dominant.</li>
</ul>

<p>Therefore, the answer is 1.</p>


### [Example 2]

**Input**: `nums = [6,4,2]`

**Output**: `2`

**Explanation**: 

<ul>
<li>For <code>nums[0] = 6</code>, its only neighbor is 4. Since <code>6 &gt; 4</code>, it is dominant.</li>
<li>For <code>nums[1] = 4</code>, its neighbors are 6 and 2. Their average is <code>(6 + 2) / 2 = 4</code>. Since <code>4 = 4</code>, it is dominant.</li>
<li>For <code>nums[2] = 2</code>, its only neighbor is 4. Since <code>2 &lt; 4</code>, it is not dominant.</li>
</ul>

<p>Therefore, the answer is 2.</p>


### [Example 3]

**Input**: `nums = [7]`

**Output**: `1`

**Explanation**: 

<ul>
<li>For <code>nums[0] = 7</code>, it has no neighbors, so it is dominant.</li>
</ul>

<p>Therefore, the answer is 1.</p>


### [Constraints]

- `1 <= nums.length <= 100`
- `1 <= nums[i] <= 100`

### [Hints]

<details>
  <summary>Hint 1</summary>
  Check each element independently using only its existing immediate neighbors.

  
</details>

<details>
  <summary>Hint 2</summary>
  Let `sum` be the sum of those neighbors and `count` their number. Avoid division by checking whether `nums[i] * count >= sum`.

  
</details>

<details>
  <summary>Hint 3</summary>
  If there are no neighbors, the element is dominant. Count all elements that satisfy the condition.

  
</details>

## Intuition

The difficult part is handling boundary conditions.

## Step-by-Step Solution

- Insert `nums[0]` at the beginning of `nums` and `nums[n - 1]` at the end of `nums`; this resolves the boundary issues.
- When iterating, start from `index = 1` and end at `index = n - 1`.
- `if nums[i] * 2 >= nums[i - 1] + nums[i + 1] { count += 1 }`.

## Complexity

> - **Time Complexity**: `O(n)`. Just 1 round of iteration.
- **Space Complexity**: `O(n)`. Created a new `nums`.

- Time complexity: `O(n)`.
- Space complexity: `O(n)`.

## Python

```python
class Solution:
    def countDominantElements(self, nums: list[int]) -> int:
        count = 0
        nums = [nums[0]] + nums + [nums[-1]]

        for i in range(1, len(nums) - 1):
            if nums[i] * 2 >= nums[i - 1] + nums[i + 1]:
                count += 1

        return count
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4120. Count Dominant Elements - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4120-count-dominant-elements) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

