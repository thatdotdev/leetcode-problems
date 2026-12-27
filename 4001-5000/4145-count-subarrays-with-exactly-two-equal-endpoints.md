# 4145. Count Subarrays With Exactly Two Equal Endpoints - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4145. Count Subarrays With Exactly Two Equal Endpoints - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4145-count-subarrays-with-exactly-two-equal-endpoints) for a better experience!

LeetCode link: [4145. Count Subarrays With Exactly Two Equal Endpoints](https://leetcode.com/problems/count-subarrays-with-exactly-two-equal-endpoints), difficulty: **Medium**.

## LeetCode description of "4145. Count Subarrays With Exactly Two Equal Endpoints"

You are given an integer array `nums`.

A **subarray** is called **valid** if its first and last elements are **equal**, and that value occurs **exactly twice** in the subarray.

Return the number of **valid subarrays** in `nums`.

A **subarray** is a contiguous non-empty sequence of elements within an array.

### [Example 1]

**Input**: `nums = [1,2,1,2,1]`

**Output**: `3`

**Explanation**: 

<p>The subarrays <code>nums[0..2] = [**1**, 2, **1**]</code>, <code>nums[1..3] = [**2**, 1, **2**]</code>, and <code>nums[2..4] = [**1**, 2, **1**]</code> are the valid subarrays.</p>


### [Example 2]

**Input**: `nums = [2,2,2]`

**Output**: `2`

**Explanation**: 

<p>The subarrays <code>nums[0..1] = [**2**, **2**]</code> and <code>nums[1..2] = [**2**, **2**]</code> are the valid subarrays.</p>


### [Example 3]

**Input**: `nums = [1,2,3]`

**Output**: `0`

**Explanation**: `There are no valid subarrays.`

### [Constraints]

- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`

### [Hints]

<details>
  <summary>Hint 1</summary>
  Consider two consecutive occurrences of the same value in the array.

  
</details>

<details>
  <summary>Hint 2</summary>
  How many valid subarrays does a value that appears `f` times contribute?

  
</details>

<details>
  <summary>Hint 3</summary>
  Use a hash set to count the number of distinct values in the array.

  
</details>

## Intuition 1

Initially, I thought of solving this problem using Sliding Window. I planned to maintain a window and check whether its first and last elements were equal and whether that element occurred exactly twice.

However, tracking all possible windows would be unnecessary.

On observing the condition, I realized that we only need the immediately previous occurrence of the current element to form a valid subarray.

## Step-by-Step Solution

- Use a HashMap to store the latest index of each element.

- Traverse the array from left to right.

- If the current element already exists in the HashMap, increment the answer because we found a valid subarray ending at the current index.

- Update the latest index of the current element in the HashMap.

- Return the total count.

## Complexity

> - **Time Complexity**: `O()`.
- **Space Complexity**: `O()`.

- Time complexity: `O(n)`.
- Space complexity: `O(n)`.

## Java

```java
import java.util.HashMap;

class Solution {
    public int countSubarrays(int[] nums) {
        HashMap<Integer,Integer> map = new HashMap<>();
        long ans = 0;

        for(int i = 0; i < nums.length; i++) {
            if(map.containsKey(nums[i])) {
                ans++;
            }
            map.put(nums[i], i);
        }

        return (int)ans;
    }
}
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

## Intuition 2

My initial instinct was to use a brute-force approach, but I found that it led to a time-limit exceeded error.

Since the problem asks for a count, there is no need to actually identify the arrays that satisfy the conditions; it is sufficient to simply calculate the correct total.

## Step-by-Step Solution

At this point, we can observe the following:
- If a number appears 2 times, its contribution to the result is always +1.
- If a number appears 3 times, its contribution to the result is always +2.
- If a number appears 4 times, its contribution to the result is always +3.
- ... The pattern becomes clear.

Simply use a `Map` to store the frequency of each number, then iterate through the `Map`, adding up the frequencies—with 1 subtracted from each—to arrive at the final result.

## Complexity

> - **Time Complexity**: `O(n)`. Iterated through the array once.
- **Space Complexity**: `O(k)`. `k` is the number of keys in the map.

- Time complexity: `O(n)`.
- Space complexity: `O(k)`.

## Python

```python
class Solution:
    def countSubarrays(self, nums: list[int]) -> int:
        ans = 0
        num_to_count = defaultdict(int)

        for i in range(len(nums)):
            num_to_count[nums[i]] += 1
        
        for num in num_to_count:
            count = num_to_count[num]
            ans += count - 1

        return ans
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4145. Count Subarrays With Exactly Two Equal Endpoints - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4145-count-subarrays-with-exactly-two-equal-endpoints) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

