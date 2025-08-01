Here's a simple and clear **README.md** file for your `sortColors` C++ solution that uses the **counting sort approach** to solve the **"Sort Colors"** (Leetcode Problem 75):

---

### 📄 `README.md`

```markdown
# Sort Colors - Leetcode Problem 75

This project contains a C++ solution to the "Sort Colors" problem from Leetcode.

## 🚀 Problem Statement

Given an array `nums` with `n` objects colored red (`0`), white (`1`), or blue (`2`), sort them **in-place** so that objects of the same color are adjacent, with the colors in the order red, white, and blue.

You must solve this problem **without using any library's sort function**.

---

## ✅ Example

Input:
```

nums = \[2, 0, 2, 1, 1, 0]

```

Output:
```

nums = \[0, 0, 1, 1, 2, 2]

````

---

## 🔧 Approach

This solution uses the **Counting Sort** technique:

1. **Count** the number of 0s, 1s, and 2s in the array.
2. **Overwrite** the array:
   - Fill in the first `count0` elements with 0.
   - Then the next `count1` elements with 1.
   - Finally the remaining `count2` elements with 2.

This is a **two-pass algorithm** with O(n) time and O(1) space complexity.

---

## 📦 Code

```cpp
class Solution {
public:
    void sortColors(vector<int>& nums) {
        int i = 0;
        int n = nums.size();
        int count0 = 0, count1 = 0, count2 = 0;

        // Counting number of 0s, 1s, and 2s
        while (i < n) {
            if (nums[i] == 0) {
                count0++;
            } else if (nums[i] == 1) {
                count1++;
            } else {
                count2++;
            }
            i++;
        }

        // Overwriting nums array
        for (int i = 0; i < count0; i++) {
            nums[i] = 0;
        }
        for (int x = 0; x < count1; x++) {
            nums[x + count0] = 1;
        }
        for (int x = 0; x < count2; x++) {
            nums[x + count0 + count1] = 2;
        }
    }
};
````

---

## 📈 Time and Space Complexity

* **Time Complexity:** O(n)
* **Space Complexity:** O(1) (in-place)

---

## 📚 Alternative Approaches

* **Dutch National Flag Algorithm** (single-pass, in-place)
* Useful if constant extra space and minimal traversal is desired.

---

## 🧠 Topics Covered

* Arrays
* Sorting
* Two-Pointer Techniques
* Counting Sort

---

## 🔗 Related Links

* [Leetcode Problem #75](https://leetcode.com/problems/sort-colors/)




