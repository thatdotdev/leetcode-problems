# 4131. Decrypt the Message - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

Visit original link: [4131. Decrypt the Message - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4131-decrypt-the-message) for a better experience!

LeetCode link: [4131. Decrypt the Message](https://leetcode.com/problems/decrypt-the-message), difficulty: **Medium**.

## LeetCode description of "4131. Decrypt the Message"

You are given a string `s` representing an encrypted message consisting of one or more tokens.

Each token consists of lowercase English letters, followed by `'#'` and an integer representing its encryption key. The tokens are separated by single spaces.

To **decrypt** a token, shift each letter **backward** by the number of positions specified by its key. The alphabet wraps around, so shifting `'a'` backward by one position produces `'z'`.

Return the **decrypted message**, with the keys removed and the decrypted words in their original order, separated by single spaces.

### [Example 1]

**Input**: `s = "abc#1"`

**Output**: `"zab"`

**Explanation**: 

<ul>
<li>The token <code>&quot;abc#1&quot;</code> has a key of 1, so each letter is shifted backward by one position.</li>
<li>The letter <code>&#39;a&#39;</code> wraps around to <code>&#39;z&#39;</code>, while <code>&#39;b&#39;</code> and <code>&#39;c&#39;</code> become <code>&#39;a&#39;</code> and <code>&#39;b&#39;</code>, respectively.</li>
<li>Thus, the decrypted message is <code>&quot;zab&quot;</code>.</li>
</ul>


### [Example 2]

**Input**: `s = "az#2 bcd#27"`

**Output**: `"yx abc"`

**Explanation**: 

<ul>
<li>The token <code>&quot;az#2&quot;</code> has a key of 2, so its letters are shifted backward by two positions, becoming <code>&quot;yx&quot;</code>.</li>
<li>The token <code>&quot;bcd#27&quot;</code> has a key of 27, which is equivalent to shifting backward by one position. Its letters become <code>&quot;abc&quot;</code>.</li>
<li>Thus, the decrypted message is <code>&quot;yx abc&quot;</code>.</li>
</ul>


### [Constraints]

- `1 <= s.length <= 10^5`
- `s` consists of lowercase English letters, `'#'`, digits, and spaces.
- Tokens are separated by exactly one space, with no leading or trailing spaces.
- Each token contains one or more lowercase English letters, followed by `'#'` and an integer in the range `[1, 10^9]` without leading zeros.

### [Hints]

<details>
  <summary>Hint 1</summary>
  Split the message into tokens, then separate each token into its word and encryption key.

  
</details>

<details>
  <summary>Hint 2</summary>
  Shifting by 26 positions leaves a letter unchanged, so reduce each key modulo 26.

  
</details>

<details>
  <summary>Hint 3</summary>
  Represent letters by integers from 0 to 25 and apply a backward circular shift. Join the decrypted words with single spaces.

  
</details>

## Intuition

- For problems involving systematic letter transformations, you need to convert each character into its corresponding numerical index and compare it with the index of the letter 'a'.
- Shifting each letter backward by `n` positions is equivalent to shifting it backward by `n % 26` positions.

## Step-by-Step Solution

1. `tokens = s.split(' ')`.
2. Iterate through `tokens`.
3. For the first `token`, extract the `chars` and the shift `count`.
4. Iterate through the `chars`.
  - Apply a shift of `count` to each `char` (this is the key step).
  - Append the resulting new character to `ans`.
5. Add a space between each `token`.

## Complexity

> - **Time Complexity**: `O(n)`. Iterated through every character in the entire string.
- **Space Complexity**: `O(n)`. An array named `tokens` was used.

- Time complexity: `O(n)`.
- Space complexity: `O(n)`.

## Python

```python
class Solution:
    def decryptMessage(self, s: str) -> str:
        tokens = s.split(' ')
        ans = ''

        for token in tokens:
            chars, count = token.split('#')
            count = int(count) % 26
            
            for c in chars:
                inc = (ord(c) - ord('a') - count) % 26 # key.
                ans += chr(ord('a') + inc)
            
            ans += ' '

        return ans[:-1] # Remove the last blank.
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

---

Visit original link: [4131. Decrypt the Message - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://that.dev/leetcode/4131-decrypt-the-message) for a better experience!

GitHub repository: [leetcode-problems](https://github.com/thatdotdev/leetcode-problems).

