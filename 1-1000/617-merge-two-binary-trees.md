# 617. Merge Two Binary Trees - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [617. Merge Two Binary Trees - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/617-merge-two-binary-trees) for a better experience!

LeetCode link: [617. Merge Two Binary Trees](https://leetcode.com/problems/merge-two-binary-trees), difficulty: **Easy**.

## LeetCode description of "617. Merge Two Binary Trees"

You are given two binary trees `root1` and `root2`.

Imagine that when you put one of them to cover the other, some nodes of the two trees are overlapped while the others are not. You need to merge the two trees into a new binary tree. The merge rule is that if two nodes overlap, then sum node values up as the new value of the merged node. Otherwise, the NOT null node will be used as the node of the new tree.

Return *the merged tree*.

**Note:** The merging process must start from the root nodes of both trees.

### [Example 1]

![](../../images/examples/617_1.jpg)

**Input**: `root1 = [1,3,2,5], root2 = [2,1,3,null,4,null,7]`

**Output**: `[3,4,5,5,4,null,7]`

### [Example 2]

**Input**: `root1 = [1], root2 = [1,2]`

**Output**: `[2,2]`

### [Constraints]

- The number of nodes in both trees is in the range `[0, 2000]`.
- `-10^4 <= Node.val <= 10^4`

## Intuition



## Complexity

- Time complexity: `O(n)`.
- Space complexity: `O(n)`.

## Python

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

class Solution:
    def mergeTrees(self, root1: TreeNode | None, root2: TreeNode | None) -> TreeNode | None:
        if root1 is None:
            return root2
        
        if root2 is None:
            return root1
        
        root1.val += root2.val
        root1.left = self.mergeTrees(root1.left, root2.left)
        root1.right = self.mergeTrees(root1.right, root2.right)
        return root1
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [617. Merge Two Binary Trees - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/617-merge-two-binary-trees) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

