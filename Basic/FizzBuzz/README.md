# LeetCode 412 – Fizz Buzz

**Platform:** LeetCode #412 | **Difficulty:** Easy | **Topic:** Math, Strings, Simulation

**Link:** https://leetcode.com/problems/fizz-buzz/

## Problem
Given an integer `n`, return a list of strings from `1` to `n` based on the following conditions:

- If a number is divisible by both 3 and 5, return `"FizzBuzz"`.
- If a number is divisible by 3, return `"Fizz"`.
- If a number is divisible by 5, return `"Buzz"`.
- Otherwise, return the number as a string.

## Approach

1. Brute force: iterate through every number from `1` to `n` and check its divisibility by 3 and 5.
2. Optimized: use a single loop and build the result string using divisibility conditions. Append `"Fizz"` for multiples of 3 and `"Buzz"` for multiples of 5. If neither condition matches, convert the number into a string.

## Complexity

- **Time:** O(n) – We iterate through numbers from 1 to n exactly once.
- **Space:** O(n) – We store n strings in the result list.

## Key Takeaway

Use the modulo operator (`%`) to check divisibility. Checking the combined condition first ensures that numbers divisible by both 3 and 5 return `"FizzBuzz"`.