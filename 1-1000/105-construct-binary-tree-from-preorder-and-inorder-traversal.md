# 105. Construct Binary Tree from Preorder and Inorder Traversal - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [105. Construct Binary Tree from Preorder and Inorder Traversal - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/105-construct-binary-tree-from-preorder-and-inorder-traversal) for a better experience!

LeetCode link: [105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal), difficulty: **Medium**.

## LeetCode description of "105. Construct Binary Tree from Preorder and Inorder Traversal"

Given two integer arrays `preorder` and `inorder` where `preorder` is the preorder traversal of a binary tree and `inorder` is the inorder traversal of the same tree, construct and return *the binary tree*.

### [Example 1]

![](../../images/examples/105_1.jpg)

**Input**: `preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]`

**Output**: `[3,9,20,null,null,15,7]`

### [Example 2]

**Input**: `preorder = [-1], inorder = [-1]`

**Output**: `[-1]`

### [Constraints]

- `1 <= preorder.length <= 3000`
- `inorder.length == preorder.length`
- `-3000 <= preorder[i], inorder[i] <= 3000`
- `preorder` and `inorder` consist of **unique** values.
- Each value of `inorder` also appears in `preorder`.
- `preorder` is **guaranteed** to be the preorder traversal of the tree.
- `inorder` is **guaranteed** to be the inorder traversal of the tree.

## Intuition

<img src="/rails/active_storage/blobs/redirect/eyJfcmFpbHMiOnsiZGF0YSI6MTksInB1ciI6ImJsb2JfaWQifX0=--964ccb139a0afb7d270c2b937c775fa24db802c1/solution_img_1798104003848.webp" alt="A deep understanding of inorder is key. Diagram 1" style="max-width: 100%; border-radius: 8px; margin: 12px 0; display: block;" />

Many beginners are unclear about the meanings of pre-order, in-order, and post-order traversals. I can explain them concisely:
- Pre-order traversal means the root node is visited first.
- In-order traversal means the root node is visited in the middle.
- Post-order traversal means the root node is visited last.

It is impossible to reconstruct the tree using only the `preorder` (or `inorder`) traversal; however, if both are provided, the tree can be uniquely determined.

To construct the tree, one can:
  - First, construct the root node. 
  - Second, construct the left and right subtrees.

## Step-by-Step Solution

1. How do you determine the root node? The first element in the `preorder` traversal is the root node.
2. How do you construct the left and right subtrees? Taking the right subtree as an example, we know that the elements to the right of the root node in the `inorder` traversal can be used to construct the right subtree.
3. However, the `inorder` traversal alone is not enough; you must also rely on the order provided by the `preorder` traversal.
4. Therefore, when using a recursive approach, you can construct the subtrees by calling `buildTree`—provided that the `preorder` and `inorder` arrays are of the same size.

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
    def buildTree(self, preorder: list[int], inorder: list[int]) -> TreeNode | None:
        if not preorder:
            return None

        root_val = preorder[0]
        root = TreeNode(root_val)
        root_index = inorder.index(root_val)
        root.left = self.buildTree(
            preorder[1:1 + root_index],
            inorder[:root_index]
        )
        root.right = self.buildTree(
            preorder[root_index + 1:],
            inorder[root_index + 1:]
        )
        return root
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [105. Construct Binary Tree from Preorder and Inorder Traversal - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/105-construct-binary-tree-from-preorder-and-inorder-traversal) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

