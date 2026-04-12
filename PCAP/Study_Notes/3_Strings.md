# 3. Strings
✏️ Covered topics in this section:
- Understand machine representation of characters (ASCII, Unicode, UTF-8, code points)
- Use `ord()` and `chr()` to convert between characters and code points
- Operate on strings (indexing, slicing, concatenation, multiplication, comparison)
- Understand string immutability
- Use the `in` and `not in` operators
- Employ common built-in string methods (`.isxxx()`, `.join()`, `.split()`, `.find()`, `.rfind()`, `.index()`)
- Differentiate between `.sort()` (for lists) and `sorted()` (for any iterable)

---

## 🔡 3.1 Machine Representation of Characters
Computers store text as numbers. Encoding standards map characters to these numbers (code points).

- **ASCII**: An early standard using 7 bits for 128 characters (English alphabet, numbers, symbols). It's a subset of Unicode.
- **Unicode**: A universal standard that assigns a unique code point (a number) to every character in every language. Python's strings are Unicode strings.
- **UTF-8**: The most common way to *encode* Unicode code points into bytes. It's a variable-width encoding, using 1 to 4 bytes per character. It's backward-compatible with ASCII.

> **Golden Rule**: Think of a Python string as a sequence of Unicode code points. `ord()` and `chr()` are the tools to move between a character and its integer code point.

### `ord()` and `chr()`
- `ord(char)`: Returns the Unicode code point of a single character string.
- `chr(code_point)`: Returns the character for a given Unicode code point.

```python
print(ord('A'))  # Output: 65
print(chr(65))   # Output: A
print(ord('€'))  # Output: 8364
print(chr(8364)) # Output: €
```

---

## ✂️ 3.2 Operating on Strings
Strings are sequences, so you can access their parts using indexing and slicing.

### Indexing and Slicing
- **Indexing**: Access a single character. `my_string[0]` is the first, `my_string[-1]` is the last.
- **Slicing**: Extract a substring. `my_string[start:stop:step]`.

```python
s = "Python"
print(s[0])    # Output: P
print(s[-1])   # Output: n
print(s[2:5])  # Output: tho (from index 2 up to, but not including, 5)
print(s[::-1]) # Output: nohtyP (reverses the string)
```

### String Immutability
Strings are **immutable**. You cannot change a string in place. Any operation that seems to modify a string actually creates a new one.

```python
s = "hello"
# s[0] = 'H'  # This will raise a TypeError!

s = 'H' + s[1:] # This creates a new string 'Hello'
print(s)        # Output: Hello
```

### Common Operations
- **Concatenation (`+`)**: Joins strings.
- **Multiplication (`*`)**: Repeats a string.
- **Membership (`in`, `not in`)**: Checks for a substring.
- **Comparison (`<`, `>`, `==`)**: Compares strings lexicographically (based on code point values).

```python
print("a" + "b")   # Output: ab
print("a" * 3)     # Output: aaa
print('py' in 'python') # Output: True
print('apple' < 'banana') # Output: True (because 'a' < 'b')
```

---

## 🛠️ 3.3 Built-in String Methods
String methods return new strings; they do not modify the original.

### `.is...()` Methods
These methods check the characters in a string and return `True` or `False`. They are useful for validation.
- `.isalpha()`: Are all characters alphabetic?
- `.isdigit()`: Are all characters digits?
- `.isalnum()`: Are all characters alphanumeric?
- `.isspace()`: Are all characters whitespace?
- `.islower()`/`.isupper()`: Case checks.

```python
print("abc".isalpha())  # True
print("123".isdigit())  # True
print(" ".isspace())   # True
print("Abc".islower())  # False
```

### `.join()` and `.split()`
- `separator.join(iterable)`: Joins elements of an iterable into a single string, using `separator` between elements.
- `string.split(separator)`: Splits a string into a list of substrings based on a `separator`.

```python
words = ['hello', 'world']
print(' '.join(words)) # Output: hello world

sentence = "Python is fun"
print(sentence.split(' ')) # Output: ['Python', 'is', 'fun']
```

### `.find()`, `.rfind()`, and `.index()`
These methods search for substrings.
- `.find(sub)`: Returns the lowest index of `sub`. Returns **-1** if not found.
- `.rfind(sub)`: Returns the highest index of `sub`. Returns **-1** if not found.
- `.index(sub)`: Same as `.find()`, but raises a **`ValueError`** if not found.

```python
s = "mississippi"
print(s.find('ss'))   # Output: 2
print(s.rfind('ss'))  # Output: 5
print(s.index('ss'))  # Output: 2
# print(s.index('zz'))  # Raises ValueError
```

### `sorted()` vs. `.sort()`
This is a common point of confusion.
- `sorted(iterable)`: A built-in **function** that takes any iterable (like a string or list) and returns a **new, sorted list**.
- `.sort()`: A **method** that only exists for **lists**. It sorts the list **in-place** and returns `None`.

```python
s = "bac"

# Correct way to sort characters of a string:
sorted_list = sorted(s) # Returns ['a', 'b', 'c']
print("".join(sorted_list)) # Output: abc

# Incorrect - strings have no .sort() method
# s.sort() # AttributeError

my_list = [3, 1, 2]
my_list.sort() # Sorts the list in-place
print(my_list) # Output: [1, 2, 3]
```

---

## 🚨 Exam Traps
1.  **Immutability**: The most important concept. Any string method (`.upper()`, `.replace()`, etc.) returns a **new string**. The original is unchanged. A common trap is `my_string.upper()` followed by `print(my_string)`, expecting the printed string to be uppercase.
2.  **`.find()` vs. `.index()`**: Know the difference. `find()` returns `-1` on failure; `index()` raises a `ValueError`. The exam will test this distinction.
3.  **`.join()` Syntax**: The separator comes first: `separator.join(list)`. It feels backward to many people, making it a good trap.
4.  **`.split()` Default**: `my_string.split()` with no arguments splits on any whitespace and handles multiple spaces gracefully. `my_string.split(' ')` will create empty strings in the list if there are multiple spaces.
5.  **`sorted()` vs. `.sort()`**: Remember `sorted()` is a general function that returns a new list, while `.sort()` is a list-only method that modifies in-place and returns `None`.
