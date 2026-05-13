# Subsets (LeetCode 78)

## 📌 Problem

Given an integer array `nums` of **unique elements**, return all possible subsets (the power set).

## 🚀 Approach

We use **Backtracking**:

* Start with an empty subset.
* Recursively build subsets by including/excluding elements.

## 💻 Code

```cpp
class Solution {
public:
    vector<vector<int>> result;

    void backtrack(vector<int>& nums, int start, vector<int>& curr) {
        result.push_back(curr);

        for (int i = start; i < nums.size(); i++) {
            curr.push_back(nums[i]);
            backtrack(nums, i + 1, curr);
            curr.pop_back();
        }
    }

    vector<vector<int>> subsets(vector<int>& nums) {
        vector<int> curr;
        backtrack(nums, 0, curr);
        return result;
    }
};
```

## ⏱ Complexity

* Time: O(2^n * n)
* Space: O(2^n)

## 📌 Example

Input: `[1,2,3]`
Output: `[[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]`

## 🧠 Concepts Used

* Backtracking
* Recursion
* Combinatorics (Power Set)
