## Part 1: String Theory

### 1. What is a string?

A **string** is a sequence of characters. It is used to store text such as names, words, sentences, symbols, and numbers represented as text.

```python
name = "Priya"
city = 'Madurai'
message = "Welcome to Python!"
```

A string can contain:
- Alphabets: `"Python"`
- Digits: `"12345"`
- Special characters: `"@#$%"`
- Spaces: `"Hello World"`
- A combination: `"Room 12-A"`

Even when a string contains digits, Python treats them as text:

```python
a = "25"
b = "10"
print(a + b)
```

Output:
```text
2510
```

To perform arithmetic, convert the strings to integers:

```python
a = int("25")
b = int("10")
print(a + b)
```

Output:
```text
35
```

### 2. Creating strings

Python supports single quotes, double quotes, and triple quotes.

```python
s1 = 'Python'
s2 = "Programming"
s3 = """This is
a multi-line
string."""
print(s1)
print(s2)
print(s3)
```

Output:
```text
Python
Programming
This is
a multi-line
string.
```

Use different quote types when the text itself contains a quote:

```python
print("It's a Python class")
print('He said "Hello"')
```

Output:
```text
It's a Python class
He said "Hello"
```

### 3. Reading strings from input

`input()` reads one complete line as a string. It also reads spaces.

```python
name = input()
print("Hello", name)
```

Sample input:
```text
Priya Chitturi
```

Output:
```text
Hello Priya Chitturi
```

For coding platforms, avoid adding input prompts unless the problem asks for them.

### 4. Strings are ordered sequences

Each character has a position called an **index**. Python indexing starts at `0`.

For `s = "PYTHON"`:

| Character | P | Y | T | H | O | N |
|---|---:|---:|---:|---:|---:|---:|
| Positive index | 0 | 1 | 2 | 3 | 4 | 5 |
| Negative index | -6 | -5 | -4 | -3 | -2 | -1 |

```python
s = "PYTHON"
print(s[0])
print(s[3])
print(s[-1])
print(s[-2])
```

Output:
```text
P
H
N
O
```

Accessing an index outside the valid range causes `IndexError`.

### 5. String slicing

Slicing extracts part of a string.

Syntax:

```python
string[start : stop : step]
```

- `start`: index where extraction begins; included.
- `stop`: index where extraction ends; excluded.
- `step`: how many positions to move each time.
- If omitted, defaults are used.

```python
s = "PYTHON"
print(s[1:4])
print(s[:3])
print(s[2:])
print(s[::2])
print(s[::-1])
```

Output:
```text
YTH
PYT
THON
PTO
NOHTYP
```

### 6. Strings are immutable

**Immutable** means that an existing string cannot be changed character by character.

Incorrect:

```python
s = "CAT"
s[0] = "B"   # TypeError
```

Correct: create a new string.

```python
s = "CAT"
s = "B" + s[1:]
print(s)
```

Output:
```text
BAT
```

String methods also return new strings; they do not modify the original string.

### 7. Joining and concatenating strings

- `+` joins strings together (concatenation).
- `*` repeats a string.
- `join()` combines multiple strings using a separator.

```python
a = "Hello"
b = "Python"
print(a + " " + b)
print("Hi " * 3)
print("-".join(["A", "B", "C"]))
```

Output:
```text
Hello Python
Hi Hi Hi
A-B-C
```

### 8. Traversing a string

A string can be traversed using an index-based loop or a character-based loop.

```python
s = "CODE"

for i in range(len(s)):
    print(i, s[i])

for ch in s:
    print(ch)
```

Output:
```text
0 C
1 O
2 D
3 E
C
O
D
E
```

### 9. Escape characters

Escape characters begin with a backslash.

| Escape | Meaning |
|---|---|
| `\n` | New line |
| `\t` | Tab space |
| `\\` | Backslash |
| `\'` | Single quote |
| `\"` | Double quote |

```python
print("Hello\nPython")
print("Name:\tPriya")
print("C:\\Users\\Student")
```

Output:
```text
Hello
Python
Name:   Priya
C:\Users\Student
```

### 10. Common string operators

| Operator | Purpose | Example |
|---|---|---|
| `+` | Concatenation | `"Py" + "thon"` |
| `*` | Repetition | `"Hi" * 2` |
| `in` | Membership test | `"P" in "Python"` |
| `not in` | Negative membership test | `"z" not in "Python"` |
| `==` | Equality | `"cat" == "cat"` |
| `!=` | Not equal | `"cat" != "dog"` |
| `[]` | Indexing | `"Python"[0]` |
| `[:]` | Slicing | `"Python"[1:4]` |

### 11. Important built-in functions and string methods

Assume:

```python
s = "  python programming  "
```

| Method/function | Purpose | Example result |
|---|---|---|
| `len(s)` | Number of characters, including spaces | `22` |
| `s.upper()` | Converts letters to uppercase | `"  PYTHON PROGRAMMING  "` |
| `s.lower()` | Converts letters to lowercase | `"  python programming  "` |
| `s.title()` | Capitalizes each word | `"  Python Programming  "` |
| `s.capitalize()` | Capitalizes first character | `"  python programming  "` |
| `s.strip()` | Removes spaces at both ends | `"python programming"` |
| `s.lstrip()` | Removes left-side whitespace | `"python programming  "` |
| `s.rstrip()` | Removes right-side whitespace | `"  python programming"` |
| `s.replace("python", "java")` | Replaces matching text | `"  java programming  "` |
| `s.find("pro")` | First matching index, or `-1` | `9` |
| `s.count("m")` | Counts occurrences | `2` |
| `s.startswith("  py")` | Checks starting text | `True` |
| `s.endswith("  ")` | Checks ending text | `True` |

More useful methods:

```python
text = "Python is easy"
print(text.split())
print("-".join(["red", "green", "blue"]))
print("123".isdigit())
print("Python".isalpha())
print("Python123".isalnum())
print("hello".islower())
print("HELLO".isupper())
```

Output:
```text
['Python', 'is', 'easy']
red-green-blue
True
True
True
True
True
```

Notes:
- `split()` converts a string into a list of words.
- `join()` combines iterable strings into one string.
- `isalpha()` is true only when all characters are alphabetic and the string is not empty.
- `isdigit()` is true only when all characters are digits and the string is not empty.
- `isalnum()` allows letters and digits, but no spaces or punctuation.
- `find()` returns `-1` if the substring is absent. `index()` raises an error if absent.

### 12. `for` loop and `while` loop

```python
s = "DOG"

for ch in s:
    print(ch)

i = 0
while i < len(s):
    print(s[i])
    i += 1
```

Both loops print:
```text
D
O
G
D
O
G
```

### 13. Comparing strings

Python compares strings lexicographically (based on character code values), not by dictionary meaning in every language-specific sense. Uppercase and lowercase characters have different code values.

```python
print("apple" == "apple")
print("Apple" == "apple")
print("apple" < "banana")
```

Output:
```text
True
False
True
```

For case-insensitive comparison, use `lower()` or `casefold()`:

```python
a = "Python"
b = "PYTHON"
print(a.lower() == b.lower())
```

Output:
```text
True
```

### 14. Important reminders

1. Strings are sequences of Unicode characters.
2. Indexing starts at zero.
3. The end index in slicing is excluded.
4. Strings are immutable.
5. `input()` returns a string.
6. Convert numeric text with `int()` or `float()` before arithmetic.
7. `len()` counts spaces and punctuation too.
8. `split()` returns a list; `join()` returns a string.
9. `==` compares values; `is` checks object identity and is not the normal way to compare string contents.
10. Be careful about uppercase/lowercase, spaces, punctuation, and empty strings in programming problems.

---

## Part 2: Python String Syntax Quick Reference

```python
# Create
s = "Python"

# Input
s = input()

# Length
n = len(s)

# Indexing
first = s[0]
last = s[-1]

# Slicing
part = s[1:4]
reverse = s[::-1]

# Traverse by character
for ch in s:
    print(ch)

# Traverse by index
for i in range(len(s)):
    print(s[i])

# Concatenate
result = "Hello" + " " + "World"

# Repeat
result = "Hi " * 3

# Membership
if "Py" in s:
    print("Found")

# Convert case
s.upper()
s.lower()
s.title()
s.capitalize()

# Remove surrounding whitespace
s.strip()

# Replace
s.replace("old", "new")

# Search and count
s.find("th")
s.count("o")

# Split and join
words = s.split()
line = " ".join(words)

# Character checks
ch.isalpha()
ch.isdigit()
ch.isalnum()
ch.isupper()
ch.islower()
ch.isspace()
```

---


## 1. Find the length of a string without using `len()`

**Task:** Count the number of characters, including spaces.

### Approach 1: Traverse each character

```python
s = input()
count = 0

for ch in s:
    count += 1

print(count)
```

### Approach 2: Use a while loop

```python
s = input()
count = 0
i = 0

while i < len(s):
    count += 1
    i += 1

print(count)
```

Sample input:
```text
Hello Python
```

Output:
```text
12
```

## 2. Reverse a string

**Task:** Print the characters in reverse order.

### Approach 1: Using slicing

```python
s = input()
print(s[::-1])
```

### Approach 2: Using a loop

```python
s = input()
rev = ""

for ch in s:
    rev = ch + rev

print(rev)
```

Sample input:
```text
PYTHON
```

Output:
```text
NOHTYP
```

## 3. Check whether a string is a palindrome

**Task:** A palindrome reads the same forward and backward. This version is case-sensitive and includes spaces.

### Approach 1: Using slicing

```python
s = input()

if s == s[::-1]:
    print("Palindrome")
else:
    print("Not Palindrome")
```

### Approach 2: Compare characters from both ends

```python
s = input()
left = 0
right = len(s) - 1
flag = True

while left < right:
    if s[left] != s[right]:
        flag = False
        break
    left += 1
    right -= 1

if flag:
    print("Palindrome")
else:
    print("Not Palindrome")
```

Sample input:
```text
madam
```

Output:
```text
Palindrome
```

## 4. Count vowels and consonants

**Task:** Count English vowels (`a, e, i, o, u`) and consonants. Ignore spaces, digits, and punctuation. Treat `y` as a consonant.

### Approach 1: Using membership

```python
s = input()
vowels = 0
consonants = 0

for ch in s.lower():
    if ch.isalpha():
        if ch in "aeiou":
            vowels += 1
        else:
            consonants += 1

print("Vowels:", vowels)
print("Consonants:", consonants)
```

### Approach 2: Using explicit comparisons

```python
s = input()
vowels = 0
consonants = 0

for ch in s:
    ch = ch.lower()

    if ch in "abcdefghijklmnopqrstuvwxyz":
        if (ch == 'a' or ch == 'e' or ch == 'i' or
            ch == 'o' or ch == 'u'):
            vowels += 1
        else:
            consonants += 1

print("Vowels:", vowels)
print("Consonants:", consonants)
```

Sample input:
```text
Python 123
```

Output:
```text
Vowels: 1
Consonants: 5
```

## 5. Count uppercase and lowercase letters

**Task:** Count uppercase and lowercase alphabetic characters separately.

### Approach 1: Using string methods

```python
s = input()
upper = 0
lower = 0

for ch in s:
    if ch.isupper():
        upper += 1
    elif ch.islower():
        lower += 1

print("Uppercase:", upper)
print("Lowercase:", lower)
```

### Approach 2: Using character ranges

```python
s = input()
upper = 0
lower = 0

for ch in s:
    if 'A' <= ch <= 'Z':
        upper += 1
    elif 'a' <= ch <= 'z':
        lower += 1

print("Uppercase:", upper)
print("Lowercase:", lower)
```

Sample input:
```text
PyThOn123
```

Output:
```text
Uppercase: 3
Lowercase: 3
```

## 6. Count digits, letters, and special characters

**Task:** Count alphabetic characters, digits, and other characters. Spaces are counted as special characters in this problem.

### Approach 1: Using built-in checks

```python
s = input()
letters = 0
digits = 0
special = 0

for ch in s:
    if ch.isalpha():
        letters += 1
    elif ch.isdigit():
        digits += 1
    else:
        special += 1

print("Letters:", letters)
print("Digits:", digits)
print("Special characters:", special)
```

### Approach 2: Using ASCII English ranges

```python
s = input()
letters = 0
digits = 0
special = 0

for ch in s:
    if ('A' <= ch <= 'Z') or ('a' <= ch <= 'z'):
        letters += 1
    elif '0' <= ch <= '9':
        digits += 1
    else:
        special += 1

print("Letters:", letters)
print("Digits:", digits)
print("Special characters:", special)
```

Sample input:
```text
Hi@123!
```

Output:
```text
Letters: 2
Digits: 3
Special characters: 2
```

## 7. Count the frequency of a given character

**Task:** Count how many times the target character occurs. The comparison is case-sensitive.

### Approach 1: Using a loop

```python
s = input()
target = input()
count = 0

for ch in s:
    if ch == target:
        count += 1

print(count)
```

### Approach 2: Using `count()`

```python
s = input()
target = input()
print(s.count(target))
```

Sample input:
```text
programming
m
```

Output:
```text
2
```

## 8. Remove all spaces from a string

**Task:** Remove ordinary space characters (`" "`).

### Approach 1: Using a loop

```python
s = input()
result = ""

for ch in s:
    if ch != " ":
        result += ch

print(result)
```

### Approach 2: Using `replace()`

```python
s = input()
print(s.replace(" ", ""))
```

Sample input:
```text
Python is easy
```

Output:
```text
Pythoniseasy
```

## 9. Remove vowels from a string

**Task:** Remove `a, e, i, o, u` in both uppercase and lowercase.

### Approach 1: Build a result using a loop

```python
s = input()
result = ""

for ch in s:
    if ch.lower() not in "aeiou":
        result += ch

print(result)
```

### Approach 2: Using `replace()`

```python
s = input()

for ch in "aeiouAEIOU":
    s = s.replace(ch, "")

print(s)
```

Sample input:
```text
Education
```

Output:
```text
dctn
```

## 10. Convert lowercase letters to uppercase

**Task:** Convert all lowercase letters to uppercase.

### Approach 1: Using `upper()`

```python
s = input()
print(s.upper())
```

### Approach 2: Using character conversion

```python
s = input()
result = ""

for ch in s:
    if 'a' <= ch <= 'z':
        result += chr(ord(ch) - 32)
    else:
        result += ch

print(result)
```

Sample input:
```text
Python 3
```

Output:
```text
PYTHON 3
```

## 11. Convert uppercase letters to lowercase

### Approach 1: Using `lower()`

```python
s = input()
print(s.lower())
```

### Approach 2: Using character conversion

```python
s = input()
result = ""

for ch in s:
    if 'A' <= ch <= 'Z':
        result += chr(ord(ch) + 32)
    else:
        result += ch

print(result)
```

Sample input:
```text
HELLO Python
```

Output:
```text
hello python
```

## 12. Toggle the case of every alphabet

**Task:** Change uppercase to lowercase and lowercase to uppercase. Leave digits and symbols unchanged.

### Approach 1: Using `swapcase()`

```python
s = input()
print(s.swapcase())
```

### Approach 2: Using conditions

```python
s = input()
result = ""

for ch in s:
    if ch.isupper():
        result += ch.lower()
    elif ch.islower():
        result += ch.upper()
    else:
        result += ch

print(result)
```

Sample input:
```text
PyThOn123
```

Output:
```text
pYtHoN123
```

## 13. Count the number of words

**Task:** Count words separated by whitespace. Multiple spaces should not create empty words.

### Approach 1: Using `split()`

```python
s = input()
words = s.split()
print(len(words))
```

### Approach 2: Count transitions into words

```python
s = input()
count = 0
inside_word = False

for ch in s:
    if not ch.isspace():
        if not inside_word:
            count += 1
            inside_word = True
    else:
        inside_word = False

print(count)
```

Sample input:
```text
Python is very easy
```

Output:
```text
4
```

## 14. Reverse the order of words in a sentence

**Task:** Reverse word order, not the letters inside each word.

### Approach 1: Using slicing on the word list

```python
s = input()
words = s.split()
print(" ".join(words[::-1]))
```

### Approach 2: Using a loop

```python
s = input()
words = s.split()
result = []

for i in range(len(words) - 1, -1, -1):
    result.append(words[i])

print(" ".join(result))
```

Sample input:
```text
Python is very easy
```

Output:
```text
easy very is Python
```

## 15. Reverse each word without changing word order

**Task:** Reverse the letters of each word while keeping the word positions unchanged.

### Approach 1: Using slicing

```python
s = input()
words = s.split()
result = []

for word in words:
    result.append(word[::-1])

print(" ".join(result))
```

### Approach 2: Using a loop to reverse each word

```python
s = input()
words = s.split()
result = []

for word in words:
    rev = ""
    for ch in word:
        rev = ch + rev
    result.append(rev)

print(" ".join(result))
```

Sample input:
```text
Python is easy
```

Output:
```text
nohtyP si ysae
```

## 16. Find the first character that does not repeat

**Task:** Print the first character whose frequency is exactly one. If none exists, print the message shown.

### Approach 1: Using `count()`

```python
s = input()
found = False

for ch in s:
    if s.count(ch) == 1:
        print(ch)
        found = True
        break

if not found:
    print("No non-repeating character")
```

### Approach 2: Using a frequency dictionary

```python
s = input()
freq = {}

for ch in s:
    freq[ch] = freq.get(ch, 0) + 1

found = False

for ch in s:
    if freq[ch] == 1:
        print(ch)
        found = True
        break

if not found:
    print("No non-repeating character")
```

Sample input:
```text
swiss
```

Output:
```text
w
```

## 17. Find the first repeating character

**Task:** Print the first character in left-to-right order that appears more than once in the complete string.

### Approach 1: Using `count()`

```python
s = input()
found = False

for ch in s:
    if s.count(ch) > 1:
        print(ch)
        found = True
        break

if not found:
    print("No repeating character")
```

### Approach 2: Using a set

```python
s = input()
seen = set()
found = False

for ch in s:
    if ch in seen:
        print(ch)
        found = True
        break
    seen.add(ch)

if not found:
    print("No repeating character")
```

Sample input:
```text
programming
```

Output:
```text
r
```

## 18. Check whether two strings are anagrams

**Task:** Two strings are anagrams if they contain the same characters with the same frequencies. This version ignores spaces and letter case.

### Approach 1: Sort both strings

```python
s1 = input().replace(" ", "").lower()
s2 = input().replace(" ", "").lower()

if sorted(s1) == sorted(s2):
    print("Anagram")
else:
    print("Not Anagram")
```

### Approach 2: Compare character frequencies

```python
s1 = input().replace(" ", "").lower()
s2 = input().replace(" ", "").lower()

if len(s1) != len(s2):
    print("Not Anagram")
else:
    freq = {}

    for ch in s1:
        freq[ch] = freq.get(ch, 0) + 1

    for ch in s2:
        if ch not in freq:
            print("Not Anagram")
            break
        freq[ch] -= 1
    else:
        if all(value == 0 for value in freq.values()):
            print("Anagram")
        else:
            print("Not Anagram")
```

Sample input:
```text
Listen
Silent
```

Output:
```text
Anagram
```

## 19. Remove duplicate characters while preserving order

**Task:** Keep only the first occurrence of each character. This problem is case-sensitive.

### Approach 1: Using a result string

```python
s = input()
result = ""

for ch in s:
    if ch not in result:
        result += ch

print(result)
```

### Approach 2: Using a set for checking

```python
s = input()
seen = set()
result = []

for ch in s:
    if ch not in seen:
        seen.add(ch)
        result.append(ch)

print("".join(result))
```

Sample input:
```text
programming
```

Output:
```text
progamin
```

## 20. Find the most frequent character

**Task:** Print the character with the highest frequency. If there is a tie, print the character that appears first in the string.

### Approach 1: Using `count()`

```python
s = input()

if s == "":
    print("Empty string")
else:
    maximum = 0
    answer = ""

    for ch in s:
        current = s.count(ch)
        if current > maximum:
            maximum = current
            answer = ch

    print(answer, maximum)
```

### Approach 2: Using a dictionary

```python
s = input()

if s == "":
    print("Empty string")
else:
    freq = {}

    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1

    answer = s[0]

    for ch in s:
        if freq[ch] > freq[answer]:
            answer = ch

    print(answer, freq[answer])
```

Sample input:
```text
banana
```

Output:
```text
a 3
```

## 21. Check whether a string contains only digits

**Task:** Print whether every character is a digit. An empty string is treated as not valid for this problem.

### Approach 1: Using `isdigit()`

```python
s = input()

if s != "" and s.isdigit():
    print("Only digits")
else:
    print("Not only digits")
```

### Approach 2: Using a loop

```python
s = input()
flag = len(s) > 0

for ch in s:
    if ch < '0' or ch > '9':
        flag = False
        break

if flag:
    print("Only digits")
else:
    print("Not only digits")
```

Sample input:
```text
123456
```

Output:
```text
Only digits
```

## 22. Check whether a string contains only alphabets

**Task:** Check whether all characters are English letters A-Z or a-z. Spaces are not allowed.

### Approach 1: Using `isalpha()`

```python
s = input()

if s != "" and s.isalpha():
    print("Only alphabets")
else:
    print("Not only alphabets")
```

### Approach 2: Using character ranges

```python
s = input()
flag = len(s) > 0

for ch in s:
    if not (('A' <= ch <= 'Z') or ('a' <= ch <= 'z')):
        flag = False
        break

if flag:
    print("Only alphabets")
else:
    print("Not only alphabets")
```

Sample input:
```text
Python
```

Output:
```text
Only alphabets
```

## 23. Find the longest word in a sentence

**Task:** Print the longest word. If multiple words have the same maximum length, print the first one.

### Approach 1: Using `len()` and a loop

```python
s = input()
words = s.split()

if len(words) == 0:
    print("No words")
else:
    longest = words[0]

    for word in words:
        if len(word) > len(longest):
            longest = word

    print(longest)
```

### Approach 2: Using `max()` with a key

```python
s = input()
words = s.split()

if len(words) == 0:
    print("No words")
else:
    print(max(words, key=len))
```

Sample input:
```text
Python programming is interesting
```

Output:
```text
interesting
```

## 24. Capitalize the first letter of every word

**Task:** Convert each word so its first character is uppercase and the remaining characters are lowercase.

### Approach 1: Using `title()`

```python
s = input()
print(s.title())
```

### Approach 2: Using `split()` and `capitalize()`

```python
s = input()
words = s.split()
result = []

for word in words:
    result.append(word.capitalize())

print(" ".join(result))
```

Sample input:
```text
python programming language
```

Output:
```text
Python Programming Language
```

## 25. Replace every space with a hyphen

### Approach 1: Using `replace()`

```python
s = input()
print(s.replace(" ", "-"))
```

### Approach 2: Using a loop

```python
s = input()
result = ""

for ch in s:
    if ch == " ":
        result += "-"
    else:
        result += ch

print(result)
```

Sample input:
```text
Python is easy
```

Output:
```text
Python-is-easy
```

## 26. Check whether one string is a substring of another

**Task:** Check whether the second input string occurs inside the first input string. An empty target is considered present.

### Approach 1: Using `in`

```python
text = input()
target = input()

if target in text:
    print("Found")
else:
    print("Not Found")
```

### Approach 2: Using `find()`

```python
text = input()
target = input()

if text.find(target) != -1:
    print("Found")
else:
    print("Not Found")
```

Sample input:
```text
Python programming
gram
```

Output:
```text
Found
```

## 27. Count the occurrences of a substring

**Task:** Count non-overlapping occurrences of the second input string in the first. If the target is empty, print zero for this problem.

### Approach 1: Using `count()`

```python
text = input()
target = input()

if target == "":
    print(0)
else:
    print(text.count(target))
```

### Approach 2: Using repeated `find()`

```python
text = input()
target = input()
count = 0

if target != "":
    start = 0

    while True:
        position = text.find(target, start)

        if position == -1:
            break

        count += 1
        start = position + len(target)

print(count)
```

Sample input:
```text
abababa
aba
```

Output:
```text
2
```

## 28. Find the common characters in two strings

**Task:** Print common distinct characters in the order they first appear in the first string. Comparison is case-sensitive.

### Approach 1: Using membership

```python
s1 = input()
s2 = input()
result = ""

for ch in s1:
    if ch in s2 and ch not in result:
        result += ch

if result == "":
    print("No common characters")
else:
    print(result)
```

### Approach 2: Using sets for membership

```python
s1 = input()
s2 = input()
set2 = set(s2)
seen = set()
result = []

for ch in s1:
    if ch in set2 and ch not in seen:
        result.append(ch)
        seen.add(ch)

if len(result) == 0:
    print("No common characters")
else:
    print("".join(result))
```

Sample input:
```text
program
grammar
```

Output:
```text
gram
```

## 29. Check whether a sentence is a pangram

**Task:** A pangram contains every English alphabet letter at least once. Ignore case, spaces, and punctuation.

### Approach 1: Using a set

```python
s = input().lower()
letters = set()

for ch in s:
    if 'a' <= ch <= 'z':
        letters.add(ch)

if len(letters) == 26:
    print("Pangram")
else:
    print("Not Pangram")
```

### Approach 2: Check every alphabet letter

```python
s = input().lower()
flag = True

for ch in "abcdefghijklmnopqrstuvwxyz":
    if ch not in s:
        flag = False
        break

if flag:
    print("Pangram")
else:
    print("Not Pangram")
```

Sample input:
```text
The quick brown fox jumps over the lazy dog
```

Output:
```text
Pangram
```

## 30. Compress consecutive repeated characters

**Task:** Replace each group of consecutive identical characters with the character followed by its count. For example, `aaabbc` becomes `a3b2c1`. This is run-length encoding; it does not combine characters that appear in separate groups.

### Approach 1: Using a loop

```python
s = input()

if s == "":
    print("")
else:
    result = ""
    count = 1

    for i in range(1, len(s)):
        if s[i] == s[i - 1]:
            count += 1
        else:
            result += s[i - 1] + str(count)
            count = 1

    result += s[-1] + str(count)
    print(result)
```

### Approach 2: Using a while loop

```python
s = input()
result = ""
i = 0

while i < len(s):
    count = 1

    while i + 1 < len(s) and s[i] == s[i + 1]:
        count += 1
        i += 1

    result += s[i] + str(count)
    i += 1

print(result)
```

Sample input:
```text
aaabbccccd
```

Output:
```text
a3b2c4d1
```

---

