# 108. Convert Sorted Array to Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [108. Convert Sorted Array to Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/108-convert-sorted-array-to-binary-search-tree) for a better experience!

LeetCode link: [108. Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree), difficulty: **Easy**.

## LeetCode description of "108. Convert Sorted Array to Binary Search Tree"

Given an integer array `nums` where the elements are sorted in **ascending order**, convert *it to a* **height-balanced** *binary search tree*.

A `height-balanced binary tree` is a binary tree in which the depth of the two subtrees of every node never differs by more than one.

### [Example 1]

![](../../images/examples/108_1.jpg)

**Input**: `nums = [-10,-3,0,5,9]`

**Output**: `[0,-3,9,-10,null,5]`

**Explanation**: 

<p>[0,-10,5,null,-3,null,9] is also accepted:</p>

<p><img src="https://raw.githubusercontent.com/leetcode-python-java/leetcode-python-java/main/images/examples/108_3.jpg" alt=""></p>


### [Example 2]

![](../../images/examples/108_2.jpg)

**Input**: `nums = [1,3]`

**Output**: `[3,1]`

**Explanation**: 

<p>[1,null,3] and [3,1] are both height-balanced BSTs.</p>


### [Constraints]

- `1 <= nums.length <= 10^4`
- `-10^4 <= nums[i] <= 10^4`
- `nums` is sorted in a **strictly increasing** order.

## Intuition

- Intuitively, one might start by taking the middle element of the array—let’s call it `num` at index `mid_index`—and setting it as the root.
- If we then try to set the element at `mid_index - 1` as the `root.left`, a problem arises: this design would cause the binary tree to extend infinitely to the left.
- Similarly, on the right side, the tree would extend infinitely to the right.
- This would result in an unbalanced tree. How can we maintain balance? See below.

## Step-by-Step Solution

The answer is: always use the `mid_index` of the current array as the `root`.
- When considering the left side of the root, use the `mid_index` of the left subarray as `root.left`. This ensures that, at any given step, half the numbers are greater than the root and half are smaller.
- Similarly, when considering the right side of the root, use the `mid_index` of the right subarray as `root.right`.
- Achieving balance is simply a matter of selecting the middle element.

This can be easily implemented using recursion.

## Complexity

> - **Time Complexity**: `O(N)`. Traversed each node once.
- **Space Complexity**: `O(log N)`. The space complexity of recursive calls is primarily determined by the maximum depth of the recursion stack (i.e., the maximum height (H) of the recursion tree). So for balanced tree, the space complexity is `O(log N)`.

- Time complexity: `O(N)`.
- Space complexity: `O(log N)`.

## Python

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

class Solution:
    def sortedArrayToBST(self, nums: list[int]) -> TreeNode | None:
        if not nums:
            return None
        
        mid = len(nums) // 2
        node = TreeNode(nums[mid])
        node.left = self.sortedArrayToBST(nums[:mid])
        node.right = self.sortedArrayToBST(nums[mid + 1:])
        
        return node
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [108. Convert Sorted Array to Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/108-convert-sorted-array-to-binary-search-tree) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

