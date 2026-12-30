## 01. Compare Two Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/compare-two-numbers/1?selectedLang=python3&source=python-programming-360)

### Problem Description

**Task:** Given two integers a and b, print 1 if a is greater than b; otherwise, print 0.Example :Input: a = 4, b = 6

#### Examples

##### Example 1

- **Output:**
```text
0Explanation: Since both numbers are equal, a is not greater than b.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-30 18:08:29
- **Status:** Correct
- **Marks:** 1

```python
a = int(input())
b = int(input())
if a<=b:
    print("0")
else:
    print("1")
```

*Generated on: 30/12/2026, 18:09:04*