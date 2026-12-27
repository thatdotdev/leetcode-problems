# 4137. Sort Array Using Prefix Reversals II - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4137. Sort Array Using Prefix Reversals II - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4137-sort-array-using-prefix-reversals-ii) for a better experience!

LeetCode link: [4137. Sort Array Using Prefix Reversals II](https://leetcode.com/problems/sort-array-using-prefix-reversals-ii), difficulty: **Hard**.

## LeetCode description of "4137. Sort Array Using Prefix Reversals II"

You are given an integer array `nums` of length `n`, where `nums` is a **permutation** of the integers in the range `[0, n - 1]`.

You are also given two integer arrays `pre` and `cost` of the same length.

In one operation, choose an index `i`, reverse the prefix of `nums` of length `pre[i]`, and pay `cost[i]`. You may perform any number of operations.

For example, reversing the first 3 elements of `[3, 0, 2, 1]` results in `[2, 0, 3, 1]`.

Return the **minimum total cost** required to sort the array in **ascending** order. If it is **impossible** to sort the array, return -1.

### [Example 1]

**Input**: `nums = [3,2,0,1], pre = [2,3,4], cost = [2,3,7]`

**Output**: `9`

**Explanation**: 

<ul>
<li>Reverse <code>pre[2] = 4</code> elements with <code>cost[2] = 7</code> to get <code>nums = [1, 0, 2, 3]</code>.</li>
<li>Reverse <code>pre[0] = 2</code> elements with <code>cost[0] = 2</code> to get <code>nums = [0, 1, 2, 3]</code>.</li>
<li>The total cost is <code>7 + 2 = 9</code>.</li>
</ul>


### [Example 2]

**Input**: `nums = [2,1,0], pre = [2,1], cost = [5,8]`

**Output**: `-1`

**Explanation**: 

<p>It is impossible to sort the array using the given prefix lengths, so the answer is -1.</p>


### [Example 3]

**Input**: `nums = [0,1,3,2], pre = [2,3,4], cost = [1,1,9]`

**Output**: `12`

**Explanation**: 

<ul>
<li>Reverse <code>pre[1] = 3</code> elements with <code>cost[1] = 1</code> to get <code>nums = [3, 1, 0, 2]</code>.</li>
<li>Reverse <code>pre[2] = 4</code> elements with <code>cost[2] = 9</code> to get <code>nums = [2, 0, 1, 3]</code>.</li>
<li>Reverse <code>pre[1] = 3</code> elements with <code>cost[1] = 1</code> to get <code>nums = [1, 0, 2, 3]</code>.</li>
<li>Reverse <code>pre[0] = 2</code> elements with <code>cost[0] = 1</code> to get <code>nums = [0, 1, 2, 3]</code>.</li>
<li>The total cost is <code>1 + 9 + 1 + 1 = 12</code>.</li>
</ul>


### [Constraints]

- `1 <= n == nums.length <= 8`
- `0 <= nums[i] <= n - 1`
- `1 <= pre.length == cost.length <= n`
- `1 <= pre[i] <= n`
- `1 <= cost[i] <= 10^5`
- `nums` is a permutation of integers from 0 to `n - 1`.
- `pre` consists of **unique** integers.

### [Hints]

<details>
  <summary>Hint 1</summary>
  Since n is at most 8, there are at most 8! = 40320 different permutations.

  
</details>

<details>
  <summary>Hint 2</summary>
  Treat each permutation as a graph vertex. Reversing its first pre[i] elements gives a neighboring vertex connected by an edge of weight cost[i].

  
</details>

<details>
  <summary>Hint 3</summary>
  The edge weights are positive but may differ. Use Dijkstra's algorithm to find the minimum cost from nums to the sorted permutation.

  
</details>

<details>
  <summary>Hint 4</summary>
  Encode each permutation as a string or integer and store its smallest known cost. If the sorted permutation is unreachable, return -1.

  
</details>

## Intuition

We can think of each possible permutation as a number (of at most 8 digits). Each prefix traversal yields another number with a certain cost. These transitions can be modeled as edges in a graph where the nodes are numbers representing the possible permutations.

The problem then reduces to finding the shortest path in the graph starting from the number representing the initial permutation to the number representing the sorted version (012...).

This is a classical problem that can be solved using Dijkstra's algorithm.

## Step-by-Step Solution

1. Construct the numbers representing the current permutation and target (sorted) permutation. To avoid issues from leading zeros when reversing prefixes, we can increment all digits by one.

2. Define a general function to reverse prefix of a number (straightforward implementation in code).

3. Run Dijkstra starting from our initial number to until we visit the target. If we never visited it, return -1.

## Complexity

> - **Time Complexity**: `O(N! * N^2 * log(N))`.

We have a maximum of N! numbers. Reversing a prefix takes O(N) time. Heap operations take O(log(N!)) time in the worst case and we do at most N! of them. Since log(N!) = O(NlogN), the time complexity is

O(N! ∗ N ∗ (N + log(N!)) = O(N! * N^2 * log(N))

- **Space Complexity**: `O(N!)`.
Taking the primitive int as constant size, we store a maximum of N! elements in the priority queue and visited map.

- Time complexity: `O(N! * N^2 * log(N))`.
- Space complexity: `O(N!)`.

## C++

```cpp
class Solution {
public:
    int sortArray(vector<int>& nums, vector<int>& pre, vector<int>& cost) {
        int n = nums.size();
        int start = 0;
        int target = 0;
        for (int i = 0; i < n; ++i) {
            start *= 10;
            start += nums[i] + 1;
            target *= 10;
            target += i + 1;
        }
        vector<int> cst(n, INT_MAX);
        for (int i = 0; i < pre.size(); ++i) {
            cst[pre[i] - 1] = cost[i];
        }

        auto rev = [](int num, int p) {
            string s = to_string(num);
            reverse(s.begin(), s.begin() + p + 1);
            return stoi(s);
        };

        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<>> pq;
        pq.emplace(0, start);

        unordered_map<int, int> vis;
        vis[start] = 0;
        while (!pq.empty()) {
            auto [curr_cost, curr] = pq.top(); pq.pop();
            if (curr == target) {
                return curr_cost;
            }
            if (vis[curr] < curr_cost) {
                continue;
            }
            for (int i = 0; i < n; ++i) {
                if (cst[i] == INT_MAX) {
                    continue;
                }
                int next = rev(curr, i);
                int next_cost = curr_cost + cst[i];
                if (vis.count(next) == 0 || vis[next] > next_cost) {
                    pq.emplace(next_cost, next);
                    vis[next] = next_cost;
                }
            }
        }
        return -1;
    }
};
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4137. Sort Array Using Prefix Reversals II - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4137-sort-array-using-prefix-reversals-ii) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

