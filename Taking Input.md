## 01. Taking Input

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/taking-input/1?selectedLang=python3&source=python-programming-360)

### Problem Description

**Task:** You need to perform three separate tasks based on the given input:String Input and Print: Read a string s (which may contain spaces) and print it as it is.Integer Input and Print: Read an integer n and print it without any change.Float Input and floor Print: Read a floating-point number as input, take its floor value, and print as an integer.Examples:Input: s = "Hello", n = 20, f = 5.5Output: Hello
20
5Explanation: The string Hello is printed as it is.
The integer 20 is printed without any change.For floating-point number 5.5, its floor value 5 is printed.Input: s = "GfG", n = 30, f = 8.5Output: GfG
30
8Explanation: The string GfG is printed as it is.
The integer 30 is printed without any change.For floating-point number 8.5, its floor value 8 is printed.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-05-30 11:55:00
- **Status:** Correct
- **Marks:** 2

```python
import math

s=str(input())
n=int(input())
f=float(input())
print(s)
print(n)
print(int(f))
```

*Generated on: 29/12/2026, 17:43:00*