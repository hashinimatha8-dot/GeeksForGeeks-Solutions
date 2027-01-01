## 01. Evaluate Formulae

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/evaluate-formulae--133849/1?selectedLang=python3&source=python-programming-360)

### Problem Description

**Task:** Given four inputs that are stored in variables a, b, c, and d. Write an expression to evaluate the following formula. Use integer division. The expression should be a single statement.Examples:Input: a = 10, b = 4, c = 7, d = 9

#### Examples

##### Example 1

- **Output:**
```text
11
```
- **Explanation:** The sum of a and b is 14. Dividing it by c gives 2. Adding d to the result gives the final answer 11.Input: a = 5, b = 6, c = 8, d = 9Output: 10Explanation: The sum of a and b is 11. Dividing it by c gives 1. Adding d to the result gives the final answer 10.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2027-01-01 16:05:36
- **Status:** Correct
- **Marks:** 1

```python
a = int(input())
b = int(input())
c = int(input())
d = int(input())
formula=int((a+b)/c+d)
print(formula)
```

*Generated on: 01/01/2027, 16:06:11*