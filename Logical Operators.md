## 01. Logical Operators

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/logical-operators-1605596247--132814/1?selectedLang=python3&source=python-programming-360)

### Problem Description

**Task:** Given two boolean variables x and y, perform the following logical operations:p: Logical AND of x and y.q: Logical OR of x and y.r: Logical NOT of x.s: Logical NOT of y.Examples:Input: x = true, y = falseOutput: false true false trueExplanation: The given logical operations are performed:Logical AND of x and y = falseLogical OR of x and y = trueLogical NOT of x = falseLogical NOT of y = trueHence, the output is false true false true.Input: x = true, y = trueOutput: true true false falseExplanation: The given logical operations are performed:Logical AND of x and y = trueLogical OR of x and y = trueLogical NOT of x = falseLogical NOT of y = falseHence, the output is true true false false.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-05-11 22:30:20
- **Status:** Correct
- **Marks:** 0

```python
a=int(input())
b=int(input())
p=a and b
q=a or b
r=not a
print(p,q,r)
```

*Generated on: 02/01/2027, 08:54:36*