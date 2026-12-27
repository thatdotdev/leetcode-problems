# 538. Convert BST to Greater Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [538. Convert BST to Greater Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/538-convert-bst-to-greater-tree) for a better experience!

LeetCode link: [538. Convert BST to Greater Tree](https://leetcode.com/problems/convert-bst-to-greater-tree), difficulty: **Medium**.

## LeetCode description of "538. Convert BST to Greater Tree"

Given the `root` of a Binary Search Tree (BST), convert it to a Greater Tree such that every key of the original BST is changed to the original key plus the sum of all keys greater than the original key in BST.

As a reminder, a *binary search tree* is a tree that satisfies these constraints:

- The left subtree of a node contains only nodes with keys **less than** the node's key.
- The right subtree of a node contains only nodes with keys **greater than** the node's key.
- Both the left and right subtrees must also be binary search trees.

**Note:** This question is the same as 1038: [https://leetcode.com/problems/binary-search-tree-to-greater-sum-tree/](https://leetcode.com/problems/binary-search-tree-to-greater-sum-tree/)

### [Example 1]

![](../../images/examples/538_1.png)

**Input**: `root = [4,1,6,0,2,5,7,null,null,null,3,null,null,null,8]`

**Output**: `[30,36,21,36,35,26,15,null,null,null,33,null,null,null,8]`

### [Example 2]

**Input**: `root = [0,null,1]`

**Output**: `[1,null,1]`

### [Constraints]

- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-10^4 <= Node.val <= 10^4`
- All the values in the tree are **unique**.
- `root` is guaranteed to be a valid binary search tree.

## Intuition

- You can traverse a binary tree in any order you want, not limited to just the three: `preorder`, `inorder`, and `postorder`!
- The first thing to determine is which node serves as the starting node. Give it some thought; the answer can be found below.

## Step-by-Step Solution

1. The solution begins at the rightmost node; since it holds the maximum value, it remains unchanged.
2. Next is its parent node, which holds the second-largest value.
3. Therefore, the code structure is as follows:

    ```ruby
    def convertBST(root)
        increment = 0
        traverse(root)
        return root
    end

    def traverse(node)
        if node is None
            return None
        end
        
        # The processing order is: right -> node -> left. Getting the order right ensures the correct result.
        traverse(node.right) 
        node.val += increment # We will focus on this 'increment' variable; it must be cumulative. For now, let's assume it starts at 0.
        # Line A.
        traverse(node.left)
    end
    ```
4. After running the code above, you will find that `node.val` remains unchanged, even though the logic flow works correctly. By simply adding `increment = node.val` at `Line A`, the requirements of the problem are met.

## Complexity

> - **Time Complexity**: `O(N)`. We traversed each node once. 
- **Space Complexity**: `O(H)`. The space complexity of recursive calls is primarily determined by the maximum depth of the recursion stack (i.e., the maximum height (H) of the recursion tree), typically expressed as `O(H)`.

- Time complexity: `O(N)`.
- Space complexity: `O(H)`.

## Python

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

class Solution:
    def convertBST(self, root: Optional[TreeNode]) -> Optional[TreeNode]:
        self.increment = 0
        self.traverse(root)
        return root

    def traverse(self, node):
        if node is None:
            return None
        
        # The processing order is: right -> node -> left. Getting the order right ensures the correct result.
        self.traverse(node.right)

        node.val += self.increment # We will focus on this 'increment' variable; it must be cumulative. For now, let's assume it starts at 0.
        self.increment = node.val # key line
        
        self.traverse(node.left)

```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [538. Convert BST to Greater Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/538-convert-bst-to-greater-tree) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

