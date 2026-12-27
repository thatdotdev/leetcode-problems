# 4125. Find the Mirror Exception - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4125. Find the Mirror Exception - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4125-find-the-mirror-exception) for a better experience!

LeetCode link: [4125. Find the Mirror Exception](https://leetcode.com/problems/find-the-mirror-exception), difficulty: **Easy**.

## LeetCode description of "4125. Find the Mirror Exception"

You are given an integer array `nums`.

An integer in `nums` is a **Mirror Exception** if reversing its digits (ignoring leading zeros) produces an integer that is not in `nums`.

Return the **value** of the Mirror Exception, or -1 if none exists.

It is guaranteed that **at most** one **distinct** value in `nums` is a Mirror Exception, even if it appears multiple times.

### [Example 1]

**Input**: `nums = [19,18,18,18,91]`

**Output**: `18`

**Explanation**: 

<ul>
<li>The distinct integers in <code>nums</code> are 18, 19, and 91.</li>
<li>The reverse of 19 is 91, which is present in <code>nums</code>.</li>
<li>The reverse of 91 is 19, which is present in <code>nums</code>.</li>
<li>The reverse of 18 is 81, which is not present in <code>nums</code>.</li>
<li>Therefore, 18 is the Mirror Exception.</li>
</ul>


### [Example 2]

**Input**: `nums = [7]`

**Output**: `-1`

**Explanation**: 

<ul>
<li>The reverse of 7 is 7 itself, which is present in <code>nums</code>.</li>
<li>Therefore, no Mirror Exception exists, and we return -1.</li>
</ul>


### [Constraints]

- `1 <= nums.length <= 100`
- `1 <= nums[i] <= 100`
- It is guaranteed that **at most** one **distinct** value in nums is a Mirror Exception.

### [Hints]

<details>
  <summary>Hint 1</summary>
  Store the values in nums in a set so you can check whether a reversed integer is present.

  
</details>

<details>
  <summary>Hint 2</summary>
  Reverse each integer's digits numerically. Return the original integer if its reverse is absent; otherwise, return -1 after checking all values.

  
</details>

## Intuition

Two steps are required: 

  1. Reverse a number; 
  1. Check whether this number exists in `nums`. If it does not, proceed to the next one.

## Step-by-Step Solution

This process requires two steps: first, reverse a given number; second, check whether this reversed number exists in `nums`. If it does not, proceed to the next number.

1. Iterate through the `nums`.
2. Reverse the current number.
3. If the reversed number is not present in `nums`, return immediately; otherwise, continue to the next iteration.

Performance optimization: Checking for the existence of an element in a `set` is significantly more efficient than searching through an `array`. Furthermore, using a `set` automatically removes duplicates, which may reduce the number of elements to process without affecting the final result.

## Complexity

> - Iterated through the `nums`, so time complexity is O(n).
- A new set has been created, so space complexity is O(n).

- Time complexity: `O(n)`.
- Space complexity: `O(n)`.

## Python

```python
class Solution:
    def findMirrorException(self, nums: list[int]) -> int:
        nums = set(nums)

        for num in nums:
            reversed_num = int(str(num)[::-1])
            if reversed_num not in nums:
                return num

        return -1
```

## Ruby

```ruby
# @param {Integer[]} nums
# @return {Integer}
def find_mirror_exception(nums)
  nums = Set.new(nums)

  nums.each do |num|
    reversed_num = num.to_s.reverse.to_i

    unless nums.include?(reversed_num)
      return num
    end
  end

  -1
end
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4125. Find the Mirror Exception - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4125-find-the-mirror-exception) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

