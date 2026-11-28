# 1. Two Sum

[Problem on LeetCode](https://leetcode.com/problems/two-sum/)

## Idea
For each number, its partner is exactly `target - nums[i]`, so there's no need to search for it. An `unordered_map` stores every number already seen, with its index (value → index):
- If the needed partner is already in the map (checked with `.count()`), return its index and `i`.
- Otherwise, store `nums[i]` with index `i`, so a later number can find it.

The check happens **before** storing, so a number can't be matched with itself (e.g. `3 + 3 = 6` with only one 3).

`.count()` is used instead of `seen[needed]`, because reading a missing key with `[]` quietly adds it to the map with the value 0.

## Complexity
- **Time:** O(n), since the array is scanned once and map lookups are O(1) on average.
- **Space:** O(n) for the map. This trades memory for speed.