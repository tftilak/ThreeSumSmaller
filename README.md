# DSA LeetCode Java

This repository contains my Data Structures and Algorithms practice solutions in Java.

I am solving problems topic-wise to improve my problem-solving skills and prepare for coding interviews.

## Topics Covered

- Arrays
- Strings
- Two Pointers
- Sliding Window
- HashMap
- Recursion
- Searching and Sorting

## Problem 1: 3Sum Smaller

**LeetCode:** 259. 3Sum Smaller  
**Topic:** Two Pointers  
**Language:** Java  

### Approach

First, sort the array.  
Then fix one element using a loop and use two pointers to find pairs whose sum with the fixed element is smaller than the target.

If the current sum is smaller than the target, then all elements between `left` and `right` will also form valid triplets because the array is sorted.

So we add:

```java
count += right - left;
