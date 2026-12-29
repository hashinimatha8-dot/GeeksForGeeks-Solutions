## 01. Learning to be Precise

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/learning-to-be-precise/1?selectedLang=python3&source=python-programming-360)

### Problem Description

**Task:** There are times when your answer is a floating point that contains undesired amount of digits after decimal. We'll learn how to get a precise answer out of a floating number. Given two floating numbers a and b. You need to print the value of a/b rounded to exactly 3 decimal places.You may use library precision methods.You need to print the result (return type is void) without any spaces around it.Example:Input: a = 5.43, b = 2.653

#### Examples

##### Example 1

- **Output:**
```text
3.333
```
- **Explanation:** 10 / 3 = 3.33333... → Rounded to 3 decimal places = 3.333

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-29 18:03:19
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def precise(self, a, b):
        # code here
        
        print(f"{a/b:.3f}")
```

*Generated on: 29/12/2026, 18:03:53*