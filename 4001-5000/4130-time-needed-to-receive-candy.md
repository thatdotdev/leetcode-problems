# 4130. Time Needed to Receive Candy - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4130. Time Needed to Receive Candy - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4130-time-needed-to-receive-candy) for a better experience!

LeetCode link: [4130. Time Needed to Receive Candy](https://leetcode.com/problems/time-needed-to-receive-candy), difficulty: **Medium**.

## LeetCode description of "4130. Time Needed to Receive Candy"

You are given two integers, `numAdults` and `numChildren`.

A candy store has two queues. The adults' queue holds `numAdults` adults, while the children's queue holds `numChildren` children followed by another child named Bob, for a total of `numChildren + 1` children.

Every **5 minutes**, starting at time 0, the store opens a bag of 12 candies and **immediately** hands them out, one candy per person, to the people at the **front** of the queues.

The candies in each bag are split as follows:

- 8 candies go to the children's queue and 4 go to the adults' queue.
- If either queue has **fewer** people than its share, its **unused** candies go to the other queue.

Each person leaves the queue after receiving a candy. Any candies left after both queues are empty remain **unused**.

Return the time, in minutes, at which Bob receives his candy.

### [Example 1]

**Input**: `numAdults = 9, numChildren = 15`

**Output**: `5`

**Explanation**: 

<ul>
<li>At <code>time = 0</code>, 4 adults and 8 children receive candies from the first bag.</li>
<li>After the distribution, 5 adults remain in the adults&#39; queue, and 7 children remain ahead of Bob, making him the 8th child in the children&#39;s queue.</li>
<li>At <code>time = 5</code>, the second bag is opened, and Bob receives a candy. Therefore, the answer is 5.</li>
</ul>


### [Example 2]

**Input**: `numAdults = 6, numChildren = 16`

**Output**: `5`

**Explanation**: 

<ul>
<li>At <code>time = 0</code>, 4 adults and 8 children receive candies from the first bag.</li>
<li>After the distribution, 2 adults remain in the adults&#39; queue, and 8 children remain ahead of Bob, making him the 9th child in the children&#39;s queue.</li>
<li>At <code>time = 5</code>, the second bag is opened. The remaining 2 adults receive candies, leaving 10 candies for the children&#39;s queue. Since Bob is the 9th child in the queue, he receives a candy. Therefore, the answer is 5.</li>
</ul>


### [Example 3]

**Input**: `numAdults = 7, numChildren = 3`

**Output**: `0`

**Explanation**: 

<ul>
<li>At <code>time = 0</code>, the first bag is opened. There are 7 adults and 4 children (including Bob), for a total of 11 people.</li>
<li>The children&#39;s queue uses 4 of its 8 candies. Its 4 unused candies go to the adults&#39; queue, giving it 8 candies, enough for all 7 adults.</li>
<li>Everyone receives a candy, including Bob. Therefore, the answer is 0.</li>
</ul>


### [Constraints]

- `0 <= numAdults, numChildren <= 100`​​​​​​​

### [Hints]

<details>
  <summary>Hint 1</summary>
  Simulate the candy distribution one bag at a time. Include Bob in the children's count.

  
</details>

<details>
  <summary>Hint 2</summary>
  Give each queue its allocated candies, then transfer any unused candies to the other queue.

  
</details>

<details>
  <summary>Hint 3</summary>
  Bob receives his candy when the children's queue becomes empty. The first bag is distributed at time 0.

  
</details>

## Intuition

For this problem, you simply need to follow the given requirements, incorporate all the provided conditions, and work through it step by step.

## Step-by-Step Solution

1. Initialize the result `ans` to 0. Set `numChildren += 1`. This ensures that when `numChildren <= 0`, the function can return `ans`.
2. The condition for the `while` loop should be `while numChildren > 8`.
3. The initial version of the code is easy to write as follows:

```python
class Solution:
    def candyDistribution(self, numAdults: int, numChildren: int) -> int:
        ans = 0
        numChildren += 1

        while numChildren > 8:
            numChildren -= 8

            if numAdults >= 4:
                numAdults -= 4
            else:
                numChildren -= (4 - numAdults)
                numAdults = 0

            ans += 5
        
        return ans
```

4. At this point, testing showed that two out of the three test cases passed; a minor tweak to the one that failed should do the trick.

## Complexity

> - **Time Complexity**: `O(n)`. Iterated `numChildren / 8` times.
- **Space Complexity**: `O(1)`. Only one newly created variable which is `ans`.

- Time complexity: `O(n)`.
- Space complexity: `O(1)`.

## Python

```python
class Solution:
    def candyDistribution(self, numAdults: int, numChildren: int) -> int:
        ans = 0
        numChildren += 1

        while numChildren > 8:
            numChildren -= 8

            if numAdults >= 4:
                numAdults -= 4
            else:
                numChildren -= (4 - numAdults)
                numAdults = 0
            
            if numChildren <= 0:
                return ans

            ans += 5
        
        return ans
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4130. Time Needed to Receive Candy - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4130-time-needed-to-receive-candy) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

