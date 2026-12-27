# 106. Construct Binary Tree from Inorder and Postorder Traversal - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [106. Construct Binary Tree from Inorder and Postorder Traversal - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/106-construct-binary-tree-from-inorder-and-postorder-traversal) for a better experience!

LeetCode link: [106. Construct Binary Tree from Inorder and Postorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal), difficulty: **Medium**.

## LeetCode description of "106. Construct Binary Tree from Inorder and Postorder Traversal"

Given two integer arrays `inorder` and `postorder` where `inorder` is the inorder traversal of a binary tree and `postorder` is the postorder traversal of the same tree, construct and return *the binary tree*.

### [Example 1]

![](../../images/examples/106_1.jpg)

**Input**: `inorder = [9,3,15,20,7], postorder = [9,15,7,20,3]`

**Output**: `[3,9,20,null,null,15,7]`

### [Example 2]

**Input**: `inorder = [-1], postorder = [-1]`

**Output**: `[-1]`

### [Constraints]

- `1 <= inorder.length <= 3000`
- `postorder.length == inorder.length`
- `-3000 <= inorder[i], postorder[i] <= 3000`
- `inorder` and `postorder` consist of **unique** values.
- Each value of `postorder` also appears in `inorder`.
- `inorder` is **guaranteed** to be the inorder traversal of the tree.
- `postorder` is **guaranteed** to be the postorder traversal of the tree.

## Intuition

<img src="/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MjEsInB1ciI6ImJsb2JfaWQifX0=--d1d1808be97dd65a91a7270f8fcf48d6ed083646/solution_img_1798112463005.webp" alt="A deep understanding of "inorder" is key. Diagram 1" style="max-width: 100%; border-radius: 8px; margin: 12px 0; display: block;" />

Many beginners are unclear about the meanings of pre-order, in-order, and post-order traversals. I can explain them concisely:
- Pre-order traversal means the root node is visited first.
- In-order traversal means the root node is visited in the middle.
- Post-order traversal means the root node is visited last.

It is impossible to reconstruct the tree using only the `postorder` (or `inorder`) traversal; however, if both are provided, the tree can be uniquely determined.

To construct the tree, one can:
  - First, construct the root node. 
  - Second, construct the left and right subtrees.

## Step-by-Step Solution

1. How do you determine the root node? The last element in the `postorder` traversal is the root node.
2. How do you construct the left and right subtrees? Taking the right subtree as an example, we know that the elements to the right of the root node in the `inorder` traversal can be used to construct the right subtree.
3. However, the `inorder` traversal alone is not enough; you must also rely on the order provided by the `postorder` traversal.
4. Therefore, when using a recursive approach, you can construct the subtrees by calling `buildTree`—provided that the `postorder` and `inorder` arrays are of the same size.

## Complexity

> - **Time Complexity**: `O(n)`. Traversed the tree for one time.
- **Space Complexity**: `O(n)`. Created `n` nodes.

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
    def buildTree(self, inorder: list[int], postorder: list[int]) -> TreeNode | None:
        if not postorder:
            return
        
        root_val = postorder[-1] # The last one is the root
        root = TreeNode(root_val)
        root_index = inorder.index(root_val)
        # The left side of both inorder and postorder is the left tree
        root.left = self.buildTree(
            inorder[:root_index],
            postorder[:root_index]
        )
        root.right = self.buildTree(
            inorder[root_index + 1:],
            postorder[root_index:len(postorder) - 1]
        )
        return root
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [106. Construct Binary Tree from Inorder and Postorder Traversal - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/106-construct-binary-tree-from-inorder-and-postorder-traversal) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

