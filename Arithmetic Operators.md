## 01. Arithmetic Operators

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/arithmetic-operators/1?selectedLang=python3&source=python-programming-360)

### Problem Description

**Task:** Given two integer variables x and y, perform the following operations:p: Addition of x and yq: Subtraction of y from xr: Multiplication of x and ys: Floating-point division of x by yt: Integer division of x by yu: Modulo (remainder when x is divided by y)Examples:Input: x = 1, y = 2

#### Examples

##### Example 1

- **Output:**
```text
3 -1 2 0.500 0 1
```
- **Explanation:** The given operations are performed:Addition of x and y = 3Subtraction of y from x = -1Multiplication of x and y = 2Floating-point division of x by y = 0.500Integer division of x by y = 0Modulo of x and y = 1Hence, the output is 3 -1 2 0.500 0 1.

##### Example 2

- **Input:**
```text
x = 3, y = 4
```
- **Output:**
```text
7 -1 12 0.750 0 3
```
- **Explanation:** The given operations are performed.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-05-31 13:10:11
- **Status:** Correct
- **Marks:** 1

```python
x = int(input())
y = int(input())

p=x+y
q=x-y
r=x*y
s=int(x/y)
t=x%y
print(p, q, r, s, t)
```

#### Solution 2 (Python)

- **Submitted:** 2026-05-11 22:19:07
- **Status:** Correct
- **Marks:** 1

```python
x=int(input())
y=int(input())
p=x+y
q=x-y
r=x*y
s=x//y
t=x%y
print(p,q,r,s,t)
```

*Generated on: 30/12/2026, 18:06:49*