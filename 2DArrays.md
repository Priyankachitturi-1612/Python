# 2D Arrays in Python 

A **2D array** is an arrangement of elements in rows and columns, just like a table or matrix.

In Python, we generally use **nested lists** to represent 2D arrays.

For example, consider a matrix with 2 rows and 3 columns:

## **2 × 3 Matrix**

**10**

**20**

**30**

**40**

**50**

**60**

Row 0: 10, 20, 30Row 1: 40, 50, 60

3 columns and 2 rows

## **1. How to declare a 2D array**

**Syntax:**

```
a = [    [10, 20, 30],    [40, 50, 60]]
```

Here:

- `a` represents the complete 2D list.
- Each inner list represents one row.
- First row contains `10, 20, 30`.
- Second row contains `40, 50, 60`.

## **2. How to take 2D array input from the user**

This is the most important syntax for coding-platform problems.

```
r, c = map(int, input().split())
a = []
for i in range(r):
    row = list(map(int, input().split()))
    a.append(row)print(a)
```

**Input:**

```
2 3
10 20 30
40 50 60
```

**Output:**

```
[[10, 20, 30], [40, 50, 60]]
```

**Explanation line by line:**

| Statement                          | Meaning                        |
| ---------------------------------- | ------------------------------ |
| `r, c = map(int, input().split())` | Reads rows and columns         |
| `a = []`                           | Creates an empty list          |
| `for i in range(r):`               | Repeats for every row          |
| `input().split()`                  | Reads row elements             |
| `map(int, ...)`                    | Converts strings into integers |
| `list(...)`                        | Creates a list                 |
| `a.append(row)`                    | Adds the row to the 2D list    |

## **3. Accessing elements in a 2D array**

We use two indexes:

```
a[row][column]
```

Example:

```
a = [    [10, 20, 30],    [40, 50, 60]]
print(a[0][0])
print(a[0][2])
print(a[1][1])
```

**Output:**

```
10
30
50
```

Remember Python indexing starts from `0`.

**Index positions**

**10**

[0][0]

**20**

[0][1]

**30**

[0][2]

**40**

[1][0]

**50**

[1][1]

**60**

[1][2]

## **4. Traversing a 2D array using nested loops**

To access every element, we use two `for` loops.

```
a = [    [10, 20, 30],    [40, 50, 60]]
for i in range(2):
    for j in range(3):
        print(a[i][j], end=" ")
    print()
```

**Output:**

```
10 20 30
40 50 60
```

**How does it work?**

- Outer loop `i` represents rows.
- Inner loop `j` represents columns.
- `a[i][j]` accesses each element.
- `print()` moves to the next line after each row.

Rough dry run:

| `i` | `j` | `a[i][j]` |
| --- | --- | --------- |
| 0   | 0   | 10        |
| 0   | 1   | 20        |
| 0   | 2   | 30        |
| 1   | 0   | 40        |
| 1   | 1   | 50        |
| 1   | 2   | 60        |

## **5. Important operations on 2D arrays**

Assume:

```
a = [[10, 20, 30],    [40, 50, 60]]
```

| Operation         | Syntax       | Result         |
| ----------------- | ------------ | -------------- |
| Number of rows    | `len(a)`     | 2              |
| Number of columns | `len(a[0])`  | 3              |
| First row         | `a[0]`       | `[10, 20, 30]` |
| Last element      | `a[1][2]`    | 60             |
| Sum of first row  | `sum(a[0])`  | 60             |
| Reverse first row | `a[0][::-1]` | `[30, 20, 10]` |

# **6. Example programming problems with code and output**

These examples are useful for practicing 2D arrays.

## **Problem 1: Find the sum of all elements in a matrix**

**Question:** Given a matrix, calculate the sum of all its elements.

**Code:**

```
r, c = map(int, input().split())
a = []
for i in range(r):
    row = list(map(int, input().split()))
    a.append(row)
total = 0
for i in range(r):
    for j in range(c):
        total = total + a[i][j]
print(total)
```

**Input:**

```
2 3
10 20 30
40 50 60
```

**Output:**

```
210
```

**Explanation:**

We add every element:

\\[ 10+20+30+40+50+60=210 \\]

## **Problem 2: Find the sum of each row**

**Question:** Calculate and print the sum of every row.

**Code:**

```
r, c = map(int, input().split())
a = []
for i in range(r):
    row = list(map(int, input().split()))
    a.append(row)
for i in range(r):
    total = 0
    for j in range(c):
        total = total + a[i][j]
    print(total)
```

**Input:**

```
2 3
10 20 30
40 50 60
```

**Output:**

```
60
150
```

**Explanation:**

- Row 0: 10 + 20 + 30 = 60
- Row 1: 40 + 50 + 60 = 150

## **Problem 3: Find the sum of each column**

**Question:** Calculate the sum of every column.

**Code:**

```
r, c = map(int, input().split())
a = []
for i in range(r):
    row = list(map(int, input().split()))
    a.append(row)
for j in range(c):
    total = 0
    for i in range(r):
        total = total + a[i][j]
    print(total)
```

**Input:**

```
2 3
10 20 30
40 50 60
```

**Output:**

```
50
70
90
```

**Explanation:**

- Column 0: 10 + 40 = 50
- Column 1: 20 + 50 = 70
- Column 2: 30 + 60 = 90

**Important difference:**

- Row sum: Outer loop `i`, inner loop `j`.
- Column sum: Outer loop `j`, inner loop `i`.

## **Problem 4: Find the largest element in a matrix**

**Question:** Find the maximum element in the given matrix.

**Code:**

```
r = int(input())
c = int(input())
a = []
for i in range(r):
    row = list(map(int, input().split()))
    a.append(row)
maximum = a[0][0]
for i in range(r):
    for j in range(c):
        if a[i][j] > maximum:
            maximum = a[i][j]
print(maximum)
```

**Input:**

```
2 3
10 80 30
40 50 60
```

**Output:**

```
80
```

**Explanation:**

Initially, `maximum = 10`.

Compare every element with the current maximum. Whenever a larger value is found, update `maximum`.

## **Problem 5: Find the sum of diagonal elements**

**Question:** Find the sum of the main diagonal elements of a square matrix.

**Code:**

```
n = int(input())
a = []
for i in range(n):
    row = list(map(int, input().split()))
    a.append(row)
total = 0
for i in range(n):
    total = total + a[i][i]
print(total)
```

**Input:**

```
3
1 2 3
4 5 6
7 8 9
```

**Output:**

```
15
```

**Explanation:**


Diagonal elements: 1, 5, 9

\\[ 1+5+9=15 \\]

Notice that the row index and column index are the same: `a[i][i]`.

## **Problem 6: Find the transpose of a matrix**

**Question:** Convert rows into columns and columns into rows.

**Code:**

```
r, c = map(int, input().split())
a = []
for i in range(r):
    row = list(map(int, input().split()))
    a.append(row)
for j in range(c):
    for i in range(r):
        print(a[i][j], end=" ")
    print()
```

**Input:**

```
2 3
10 20 30
40 50 60
```

**Output:**

```
10 40
20 50
30 60
```

**Explanation:**

Original matrix:

```
10 20 30
40 50 60
```

Transposed matrix:

```
10 40
20 50
30 60
```

Here we interchange the row and column indexes: `a[i][j]` becomes `a[j][i]` conceptually.

## **Problem 7: Count even and odd numbers**

**Question:** Count how many even and odd numbers are present in the matrix.

**Code:**

```
r, c = map(int, input().split())
a = []
for i in range(r):
    row = list(map(int, input().split()))
    a.append(row)
even = 0
odd = 0
for i in range(r):
    for j in range(c):
        if a[i][j] % 2 == 0:
            even += 1
        else:
            odd += 1
print("Even:", even)
print("Odd:", odd)
```

**Input:**

```
2 3
10 15 20
25 30 35
```

**Output:**

```
Even: 3
Odd: 3
```

## **Problem 8: Check whether a matrix is an identity matrix**

**Question:** An identity matrix has `1` on its main diagonal and `0` everywhere else.

**Code:**

```
n = int(input())
a = []
for i in range(n):
    row = list(map(int, input().split()))
    a.append(row)
flag = 1
for i in range(n):
    for j in range(n):
        if i == j and a[i][j] != 1:
            flag = 0
        elif i != j and a[i][j] != 0:
            flag = 0if flag == 1:
    print("Identity Matrix")
else:
    print("Not an Identity Matrix")
```

**Input:**

```
3
1 0 0
0 1 0
0 0 1
```

**Output:**

```
Identity Matrix
```

