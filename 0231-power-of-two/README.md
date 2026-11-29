# 231. Power of Two

[Problem on LeetCode](https://leetcode.com/problems/power-of-two/)

## Idea
Every power of 2 that fits in an `int` can be written as `1 << i`, which is 2 to the power of `i`, for `i` from 0 to 30. Loop through those 31 values and return `true` if one of them equals `n`. If none do, `n` isn't a power of 2.

Zero and negative numbers return `false` automatically, since no `1 << i` in that range is zero or negative.

## Pitfall
My first version looped `i` from 0 up to `n`. For large `n`, that made `i` reach 32, and shifting an `int` by 32 or more is undefined behavior. The largest power of 2 that fits in an `int` is `1 << 30`, so the loop only needs to go up to 30. That also made it much faster: at most 31 iterations instead of up to `n`.

## Complexity
- **Time:** O(1), since the loop runs at most 31 times, whatever `n` is.
- **Space:** O(1), since only the loop index is used.

## Note
Claude pointed out that there is a more efficient one-line method.