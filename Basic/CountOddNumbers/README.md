# LeetCode 1523 – Count Odd Numbers in an Interval Range

**Platform:** LeetCode #1523 | **Difficulty:** Easy | **Topic:** Math

**Link:** https://leetcode.com/problems/count-odd-numbers-in-an-interval-range/description/

## Problem
Given two non-negative integers `low` and `high`, return the count of odd numbers between `low` and `high` (inclusive).

## Approach

1. Brute force: iterate through every number from `low` to `high` and check whether it is odd using the modulo operator (`% 2`). Increase the counter whenever an odd number is found.
2. Optimized: use a mathematical formula to count odd numbers directly without iterating through the range. Calculate the number of odd integers up to `high` and subtract the number of odd integers before `low`.


## Complexity

- **Time:** O(1) – Only mathematical operations are performed.
- **Space:** O(1) – No additional data structures are used.

## Key Takeaway

Use mathematical counting instead of iterating through a large range. Integer division (`//`) helps calculate the number of odd integers efficiently in constant time.