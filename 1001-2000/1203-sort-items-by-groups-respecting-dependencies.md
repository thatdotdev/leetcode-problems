# 1203. Sort Items by Groups Respecting Dependencies - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [1203. Sort Items by Groups Respecting Dependencies - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/1203-sort-items-by-groups-respecting-dependencies) for a better experience!

LeetCode link: [1203. Sort Items by Groups Respecting Dependencies](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies), difficulty: **Hard**.

## LeetCode description of "1203. Sort Items by Groups Respecting Dependencies"

There are `n` items each belonging to zero or one of `m` groups where `group[i]` is the group that the `i`-th item belongs to and it's equal to `-1` if the `i`-th item belongs to no group. The items and the groups are zero indexed. A group can have no item belonging to it.

Return a sorted list of the items such that:

- The items that belong to the same group are next to each other in the sorted list.
- There are some relations between these items where `beforeItems[i]` is a list containing all the items that should come before the `i`-th item in the sorted array (to the left of the `i`-th item).

Return any solution if there is more than one solution and return an **empty list** if there is no solution.

### [Example 1]

![](../../images/examples/1203_1.png)

**Input**: `n = 8, m = 2, group = [-1,-1,1,0,0,1,0,-1], beforeItems = [[],[6],[5],[6],[3,6],[],[],[]]`

**Output**: `[6,3,4,1,5,2,0,7]`

### [Example 2]

**Input**: `n = 8, m = 2, group = [-1,-1,1,0,0,1,0,-1], beforeItems = [[],[6],[5],[6],[3],[],[4],[]]`

**Output**: `[]`

**Explanation**: 

<p>This is the same as example 1 except that 4 needs to be before 6 in the sorted list.</p>


### [Constraints]

- `1 <= m <= n <= 3 * 10^4`
- `group.length == beforeItems.length == n`
- `-1 <= group[i] <= m - 1`
- `0 <= beforeItems[i].length <= n - 1`
- `0 <= beforeItems[i][j] <= n - 1`
- `i != beforeItems[i][j]`
- `beforeItems[i]` does not contain duplicates elements.

### [Hints]

<details>
  <summary>Hint 1</summary>
  Think of it as a graph problem.

  
</details>

<details>
  <summary>Hint 2</summary>
  We need to find a topological order on the dependency graph.

  
</details>

<details>
  <summary>Hint 3</summary>
  Build two graphs, one for the groups and another for the items.

  
</details>

## Intuition

If items of the same group must sit side-by-side, every group behaves like a single "super-node" in a coarse graph:

- Whenever item u must come before item v and they belong to different groups (group[u] != group[v]), group[u] must appear completely before group[v] in the final array.
- Whenever group[u] == group[v], the constraint only restricts their relative positions inside that group's contiguous block.
- Giving each -1 item its own unique dummy group ID (m, m + 1, ...) removes special cases—every item now belongs to a well-defined group of size ≥1.

Running topological sort on all n items globally gives a valid relative order for items within every group. Bucketing that global item order by group ID and emitting the buckets in a valid topological order of the groups satisfies both contiguity and every item prerequisite simultaneously.

## Step-by-Step Solution

1. Normalize Ungrouped Items: Iterate through 0 .. n - 1; whenever group[i] == -1, assign group[i] = total_groups and increment total_groups (initialized to m).
2. Build Item & Group Graphs: For each item v and each prerequisite u in beforeItems[v]:
   - Add directed edge u -> v in item_adj and increment item_indeg[v].
   - If group[u] != group[v], add directed edge group[u] -> group[v] in group_adj and increment group_indeg[group[v]].
3. Run Kahn's Algorithm Twice:
   - Topologically sort the n items into item_order. If len(item_order) < n, there is a cycle—return [].
   - Topologically sort the total_groups groups into group_order. If len(group_order) < total_groups, there is a group-level cycle—return [].
4. Merge Orders: Distribute items from item_order into grouped_items[group[item]] (preserving their valid within-group relative order), then concatenate grouped_items[g] for g in group_order.

## Complexity

> Time Complexity: O(n+m+E) where E=∑len(beforeItems[i]) — building both graphs takes O(n+m+E), and each topological sort visits every vertex and directed edge once.

Space Complexity: O(n+m+E) — to store the adjacency lists, in-degree arrays, and grouped item buckets.

- Time complexity: `O(n+m+E)`.
- Space complexity: `O(n+m+E)`.

## Python

```python
from collections import deque

class Solution:
    def sortItems(self, n: int, m: int, group: list[int], beforeItems: list[list[int]]) -> list[int]:
        total_groups = m
        for i in range(n):
            if group[i] == -1:
                group[i] = total_groups
                total_groups += 1

        item_adj: list[list[int]] = [[] for _ in range(n)]
        item_indeg = [0] * n
        group_adj: list[list[int]] = [[] for _ in range(total_groups)]
        group_indeg = [0] * total_groups

        for v in range(n):
            for u in beforeItems[v]:
                item_adj[u].append(v)
                item_indeg[v] += 1
                if group[u] != group[v]:
                    group_adj[group[u]].append(group[v])
                    group_indeg[group[v]] += 1

        def topo_sort(adj: list[list[int]], indeg: list[int]) -> list[int]:
            q = deque(i for i, deg in enumerate(indeg) if deg == 0)
            order: list[int] = []
            while q:
                curr = q.popleft()
                order.append(curr)
                for nxt in adj[curr]:
                    indeg[nxt] -= 1
                    if indeg[nxt] == 0:
                        q.append(nxt)
            return order if len(order) == len(adj) else []

        item_order = topo_sort(item_adj, item_indeg)
        if not item_order:
            return []

        group_order = topo_sort(group_adj, group_indeg)
        if not group_order:
            return []

        grouped_items: list[list[int]] = [[] for _ in range(total_groups)]
        for item in item_order:
            grouped_items[group[item]].append(item)

        res: list[int] = []
        for g in group_order:
            res.extend(grouped_items[g])
        return res
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [1203. Sort Items by Groups Respecting Dependencies - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/1203-sort-items-by-groups-respecting-dependencies) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

