# PYTHON RECURSION 

## 1. What is Recursion?

Recursion is a programming technique in which a function calls itself to solve a problem.

A recursive function divides a large problem into smaller subproblems until it reaches a condition where it can stop.

That stopping condition is called the **Base Case**.

### Real-life example

Imagine climbing down a staircase:

- First, you are on step 5.
- Move to step 4.
- Then step 3.
- Then step 2.
- Then step 1.
- Finally, reach step 0 and stop.

This is similar to recursion because the same operation repeats with a smaller value.

### Simple Example

```python
def display(n):
    if n == 0:
        return

    print(n)
    display(n - 1)

display(5)
```

**Output:**

```text
5
4
3
2
1
```

### Explanation

1. `display(5)` calls the function with 5.
2. It prints 5.
3. It calls `display(4)`.
4. It prints 4 and calls `display(3)`.
5. This continues until `n == 0`.
6. The function stops when the base condition is reached.

---

## 2. Syntax of Recursion

```python
def function_name(parameters):

    if base_condition:
        return result

    return function_name(smaller_problem)
```

### Important Components

| Component | Meaning |
|---|---|
| `def` | Defines a function |
| Function call | Calls the same function again |
| Base case | Condition that stops recursion |
| Recursive case | Function calls itself |
| `return` | Returns the result |

---

## 3. Two Important Parts of Recursion

### A. Base Case

The condition that stops the recursive calls.

Example:

```python
if n == 0:
    return
```

Without a proper base case, recursion may continue until Python raises a `RecursionError`.

### B. Recursive Case

The part where the function calls itself with a smaller or simpler input.

Example:

```python
display(n - 1)
```

---

## 4. How Recursion Works

Consider this program:

```python
def display(n):
    if n == 0:
        return

    print(n)
    display(n - 1)

display(3)
```

### Function Calling Process

```text
display(3)
    |
    print(3)
    |
    display(2)
        |
        print(2)
        |
        display(1)
            |
            print(1)
            |
            display(0)
                |
                STOP
```

**Output:**

```text
3
2
1
```

---

## 5. Recursion vs Iteration

| Recursion | Iteration |
|---|---|
| Function calls itself | Uses loops |
| Uses a base condition | Uses loop conditions |
| Uses call stack memory | Usually uses less extra memory |
| Can make some problems easier | Often more efficient for simple repetition |
| May cause recursion depth errors | Does not have recursion depth limits |

### Iteration Example

```python
for i in range(5, 0, -1):
    print(i)
```

### Recursion Example

```python
def display(n):
    if n == 0:
        return

    print(n)
    display(n - 1)

display(5)
```

Both produce the same output.

---

# 6. PYTHON RECURSION – 20 UNIQUE PROGRAMS

For each problem:

- Approach 1: Iterative approach (without recursion).
- Approach 2: Recursive approach (using recursion).

## Problem 1: Print Numbers from 1 to N

Print all natural numbers from 1 to N.

**Input:**

```text
5
```

### Approach 1: Without Recursion

```python
n = int(input())

for i in range(1, n + 1):
    print(i, end=" ")
```

### Approach 2: With Recursion

```python
def display(n):
    if n == 0:
        return

    display(n - 1)
    print(n, end=" ")

n = int(input())
display(n)
```

**Output:**

```text
1 2 3 4 5
```

**Logic:** The recursive calls reach 0 first. During the return process, the numbers are printed in ascending order.

---

## Problem 2: Find the Sum of Squares of First N Natural Numbers

Calculate:

1² + 2² + 3² + ... + N²

**Input:**

```text
4
```

### Approach 1: Without Recursion

```python
n = int(input())
total = 0

for i in range(1, n + 1):
    total += i * i

print(total)
```

### Approach 2: With Recursion

```python
def square_sum(n):
    if n == 0:
        return 0

    return n * n + square_sum(n - 1)

n = int(input())
print(square_sum(n))
```

**Output:**

```text
30
```

**Calculation:**

1 + 4 + 9 + 16 = 30

---

## Problem 3: Find the Product of Digits of a Number

Multiply all digits of the given number.

**Input:**

```text
234
```

### Approach 1: Without Recursion

```python
n = int(input())
product = 1

while n > 0:
    digit = n % 10
    product *= digit
    n = n // 10

print(product)
```

### Approach 2: With Recursion

```python
def product_digits(n):
    if n == 0:
        return 1

    return (n % 10) * product_digits(n // 10)

n = int(input())
print(product_digits(n))
```

**Output:**

```text
24
```

**Calculation:**

2 × 3 × 4 = 24

---

## Problem 4: Count the Number of Digits

Find the total number of digits in a given number.

**Input:**

```text
56789
```

### Approach 1: Without Recursion

```python
n = int(input())
count = 0

while n > 0:
    count += 1
    n = n // 10

print(count)
```

### Approach 2: With Recursion

```python
def count_digits(n):
    if n == 0:
        return 0

    return 1 + count_digits(n // 10)

n = int(input())

if n == 0:
    print(1)
else:
    print(count_digits(n))
```

**Output:**

```text
5
```

---

## Problem 5: Find the Sum of Odd Digits

Calculate the sum of only the odd digits in a number.

**Input:**

```text
123456
```

### Approach 1: Without Recursion

```python
n = int(input())
total = 0

while n > 0:
    digit = n % 10

    if digit % 2 != 0:
        total += digit

    n = n // 10

print(total)
```

### Approach 2: With Recursion

```python
def odd_sum(n):
    if n == 0:
        return 0

    digit = n % 10

    if digit % 2 != 0:
        return digit + odd_sum(n // 10)

    return odd_sum(n // 10)

n = int(input())
print(odd_sum(n))
```

**Output:**

```text
9
```

**Calculation:** 1 + 3 + 5 = 9

---

## Problem 6: Find the Power of a Number

Calculate a raised to the power b.

**Input:**

```text
2 5
```

### Approach 1: Without Recursion

```python
a, b = map(int, input().split())

result = 1

for i in range(b):
    result *= a

print(result)
```

### Approach 2: With Recursion

```python
def power(a, b):
    if b == 0:
        return 1

    return a * power(a, b - 1)

a, b = map(int, input().split())

print(power(a, b))
```

**Output:**

```text
32
```

**Calculation:** 2 × 2 × 2 × 2 × 2 = 32

---

## Problem 7: Find the GCD of Two Numbers Using Recursion

GCD is the greatest common divisor of two numbers.

**Input:**

```text
24 36
```

### Approach 1: Without Recursion

```python
a, b = map(int, input().split())

while b != 0:
    a, b = b, a % b

print(a)
```

### Approach 2: With Recursion

```python
def gcd(a, b):
    if b == 0:
        return a

    return gcd(b, a % b)

a, b = map(int, input().split())

print(gcd(a, b))
```

**Output:**

```text
12
```

**Logic:**

```text
gcd(24, 36)
gcd(36, 24)
gcd(24, 12)
gcd(12, 0)
Result = 12
```

---

## Problem 8: Find the LCM of Two Numbers

LCM is the smallest positive number divisible by both given numbers.

**Input:**

```text
12 18
```

### Approach 1: Without Recursion

```python
a, b = map(int, input().split())

lcm = max(a, b)

while True:
    if lcm % a == 0 and lcm % b == 0:
        print(lcm)
        break

    lcm += 1
```

### Approach 2: With Recursion

```python
def gcd(a, b):
    if b == 0:
        return a

    return gcd(b, a % b)

def lcm(a, b):
    return (a * b) // gcd(a, b)

a, b = map(int, input().split())

print(lcm(a, b))
```

**Output:**

```text
36
```

**Formula:**

LCM = (a × b) / GCD(a, b)

---

## Problem 9: Check Whether a Number Is an Armstrong Number

An Armstrong number is a number equal to the sum of its digits raised to the power of the number of digits.

Example:

153 = 1³ + 5³ + 3³

**Input:**

```text
153
```

### Approach 1: Without Recursion

```python
n = int(input())
temp = n
power = len(str(n))
total = 0

while temp > 0:
    digit = temp % 10
    total += digit ** power
    temp //= 10

if total == n:
    print("Armstrong")
else:
    print("Not Armstrong")
```

### Approach 2: With Recursion

```python
def armstrong_sum(n, power):
    if n == 0:
        return 0

    digit = n % 10

    return digit ** power + armstrong_sum(n // 10, power)

n = int(input())
power = len(str(n))

if armstrong_sum(n, power) == n:
    print("Armstrong")
else:
    print("Not Armstrong")
```

**Output:**

```text
Armstrong
```

---

## Problem 10: Find the Nth Fibonacci Number Using Recursion

Each Fibonacci number is the sum of the previous two numbers.

Here, we consider F(0) = 0 and F(1) = 1.

**Input:**

```text
6
```

### Approach 1: Without Recursion

```python
n = int(input())

a = 0
b = 1

for i in range(n):
    a, b = b, a + b

print(a)
```

### Approach 2: With Recursion

```python
def fibonacci(n):
    if n == 0:
        return 0

    if n == 1:
        return 1

    return fibonacci(n - 1) + fibonacci(n - 2)

n = int(input())
print(fibonacci(n))
```

**Output:**

```text
8
```

---

## Problem 11: Reverse a String Using Recursion

Reverse the given string without using slicing.

**Input:**

```text
Python
```

### Approach 1: Without Recursion

```python
s = input()
rev = ""

for ch in s:
    rev = ch + rev

print(rev)
```

### Approach 2: With Recursion

```python
def reverse(s):
    if len(s) == 0:
        return ""

    return reverse(s[1:]) + s[0]

s = input()
print(reverse(s))
```

**Output:**

```text
nohtyP
```

---

## Problem 12: Check Whether a String Is a Palindrome Using Recursion

A palindrome string reads the same forward and backward.

**Input:**

```text
madam
```

### Approach 1: Without Recursion

```python
s = input()

if s == s[::-1]:
    print("Palindrome")
else:
    print("Not Palindrome")
```

### Approach 2: With Recursion

```python
def palindrome(s, start, end):
    if start >= end:
        return True

    if s[start] != s[end]:
        return False

    return palindrome(s, start + 1, end - 1)

s = input()

if palindrome(s, 0, len(s) - 1):
    print("Palindrome")
else:
    print("Not Palindrome")
```

**Output:**

```text
Palindrome
```

---

## Problem 13: Find the Sum of Elements in an Array Using Recursion

Calculate the sum of all array elements.

**Input:**

```text
5
10 20 30 40 50
```

### Approach 1: Without Recursion

```python
n = int(input())
a = list(map(int, input().split()))

total = 0

for x in a:
    total += x

print(total)
```

### Approach 2: With Recursion

```python
def array_sum(a, n):
    if n == 0:
        return 0

    return a[n - 1] + array_sum(a, n - 1)

n = int(input())
a = list(map(int, input().split()))

print(array_sum(a, n))
```

**Output:**

```text
150
```

---

## Problem 14: Find the Minimum Element in an Array

Find the smallest element without using the built-in min() function.

**Input:**

```text
5
30 10 50 20 40
```

### Approach 1: Without Recursion

```python
n = int(input())
a = list(map(int, input().split()))

minimum = a[0]

for i in range(1, n):
    if a[i] < minimum:
        minimum = a[i]

print(minimum)
```

### Approach 2: With Recursion

```python
def minimum(a, n):
    if n == 1:
        return a[0]

    small = minimum(a, n - 1)

    if a[n - 1] < small:
        return a[n - 1]

    return small

n = int(input())
a = list(map(int, input().split()))

print(minimum(a, n))
```

**Output:**

```text
10
```

---

## Problem 15: Count Occurrences of an Element in an Array

Count how many times the given key appears in an array.

**Input:**

```text
7
10 20 10 30 10 40 10
10
```

### Approach 1: Without Recursion

```python
n = int(input())
a = list(map(int, input().split()))
key = int(input())

count = 0

for x in a:
    if x == key:
        count += 1

print(count)
```

### Approach 2: With Recursion

```python
def count_occurrences(a, n, key):
    if n == 0:
        return 0

    if a[n - 1] == key:
        return 1 + count_occurrences(a, n - 1, key)

    return count_occurrences(a, n - 1, key)

n = int(input())
a = list(map(int, input().split()))
key = int(input())

print(count_occurrences(a, n, key))
```

**Output:**

```text
4
```

---

## Problem 16: Check Whether an Array Is Sorted

Check whether the array is arranged in ascending order.

**Input:**

```text
5
10 20 30 40 50
```

### Approach 1: Without Recursion

```python
n = int(input())
a = list(map(int, input().split()))

flag = True

for i in range(n - 1):
    if a[i] > a[i + 1]:
        flag = False
        break

if flag:
    print("Sorted")
else:
    print("Not Sorted")
```

### Approach 2: With Recursion

```python
def is_sorted(a, n):
    if n <= 1:
        return True

    if a[n - 2] > a[n - 1]:
        return False

    return is_sorted(a, n - 1)

n = int(input())
a = list(map(int, input().split()))

if is_sorted(a, n):
    print("Sorted")
else:
    print("Not Sorted")
```

**Output:**

```text
Sorted
```

---

## Problem 17: Convert a Decimal Number to Binary Using Recursion

Convert the given decimal number into binary representation.

**Input:**

```text
10
```

### Approach 1: Without Recursion

```python
n = int(input())
binary = ""

if n == 0:
    binary = "0"

while n > 0:
    binary = str(n % 2) + binary
    n //= 2

print(binary)
```

### Approach 2: With Recursion

```python
def binary(n):
    if n < 2:
        return str(n)

    return binary(n // 2) + str(n % 2)

n = int(input())
print(binary(n))
```

**Output:**

```text
1010
```

---

## Problem 18: Find the Sum of Elements in a Nested List

Find the sum of all integer elements in a nested list.

**Input:**

```text
[[1, 2], [3, 4], [5]]
```

### Approach 1: Without Recursion

```python
a = [[1, 2], [3, 4], [5]]

total = 0

for row in a:
    for x in row:
        total += x

print(total)
```

### Approach 2: With Recursion

```python
def nested_sum(a):
    total = 0

    for x in a:
        if isinstance(x, list):
            total += nested_sum(x)
        else:
            total += x

    return total

a = [[1, 2], [3, 4], [5]]

print(nested_sum(a))
```

**Output:**

```text
15
```

---

## Problem 19: Find the Length of a String Without Using len()

Calculate the number of characters in a string using recursion.

**Input:**

```text
Python
```

### Approach 1: Without Recursion

```python
s = input()
count = 0

for ch in s:
    count += 1

print(count)
```

### Approach 2: With Recursion

```python
def string_length(s):
    if s == "":
        return 0

    return 1 + string_length(s[1:])

s = input()
print(string_length(s))
```

**Output:**

```text
6
```

---

## Problem 20: Find the Number of Ways to Climb N Stairs

A person can climb either 1 stair or 2 stairs at a time.

Find the number of different ways to reach the Nth stair.

**Input:**

```text
4
```

### Approach 1: Without Recursion

```python
n = int(input())

a = 1
b = 1

for i in range(2, n + 1):
    a, b = b, a + b

print(b if n > 0 else 1)
```

### Approach 2: With Recursion and Memoization

```python
def climb(n, memo):
    if n <= 1:
        return 1

    if n in memo:
        return memo[n]

    memo[n] = climb(n - 1, memo) + climb(n - 2, memo)

    return memo[n]

n = int(input())

print(climb(n, {}))
```

**Output:**

```text
5
```

**Explanation:**

For 4 stairs, possible ways are:

1. 1 + 1 + 1 + 1
2. 1 + 1 + 2
3. 1 + 2 + 1
4. 2 + 1 + 1
5. 2 + 2

Total = 5 ways.

---

# 7. Important Recursion Concepts

## 1. Direct Recursion

A function directly calls itself.

```python
def display(n):
    if n == 0:
        return

    print(n)
    display(n - 1)

display(5)
```

## 2. Indirect Recursion

One function calls another function, which eventually calls the first function.

```python
def even(n):
    if n == 0:
        print("Even")
    else:
        odd(n - 1)

def odd(n):
    if n == 0:
        print("Odd")
    else:
        even(n - 1)

even(4)
```

**Output:**

```text
Even
```

## 3. Tail Recursion

A recursive call is the last operation performed by the function.

```python
def display(n):
    if n == 0:
        return

    print(n)
    display(n - 1)

display(5)
```

## 4. Head Recursion

The recursive call happens before the remaining operation.

```python
def display(n):
    if n == 0:
        return

    display(n - 1)
    print(n)

display(5)
```

**Output:**

```text
1
2
3
4
5
```

---


