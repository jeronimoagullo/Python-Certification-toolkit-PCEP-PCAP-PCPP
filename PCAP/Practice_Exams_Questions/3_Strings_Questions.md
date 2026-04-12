# 3. Strings: Practice Questions

## 1. What is the expected output of the following code?

```python
s = 'python'
print(s[1:4])
```
<details><summary>💡 Answer</summary>
**Output**:
```
yth
```
**Explanation**:
Slicing `s[start:end]` extracts the part of the string from index `start` up to, but not including, index `end`. So, it extracts characters at indices 1, 2, and 3.
</details>

## 2. What is the output of this code?

```python
s = 'abc'
s[1] = 'B'
print(s)
```
<details><summary>💡 Answer</summary>
**Output**:
```
TypeError: 'str' object does not support item assignment
```
**Explanation**:
Strings in Python are immutable. You cannot change a character in a string by assigning to a specific index. To modify a string, you must create a new one.
</details>

## 3. What is the output of the following code?

```python
print('a' > 'A')
print(ord('a') - ord('A'))
```
<details><summary>💡 Answer</summary>
**Output**:
```
True
32
```
**Explanation**:
String comparison is done based on the ASCII/Unicode ordinal values of characters. Lowercase letters have higher ordinal values than uppercase letters. The difference between `ord('a')` (97) and `ord('A')` (65) is 32.
</details>

## 4. What is the result of this code?

```python
s = 'mississippi'
print(s.find('iss', 2, 8))
```
<details><summary>💡 Answer</summary>
**Output**:
```
4
```
**Explanation**:
`s.find(sub, start, end)` searches for the substring `sub` within the slice `s[start:end]`. The search starts at index 2. The first 'iss' is at index 1, which is before the start of the search. The next 'iss' is at index 4, which is within the range `s[2:8]` ('ssissip').
</details>

## 5. What is the output of the following code?

```python
s = 'exam'
print(s.index('a'))
print(s.find('z'))
```
<details><summary>💡 Answer</summary>
**Output**:
```
2
-1
```
**Explanation**:
Both `.index()` and `.find()` locate a substring. `.index('a')` finds 'a' at index 2. However, when a substring is not found, `.find()` returns `-1`, while `.index()` would raise a `ValueError`. This is a critical difference.
</details>

## 6. What is the output of this code?

```python
print(",".join(["alpha", "beta", "gamma"]))
```
<details><summary>💡 Answer</summary>
**Output**:
```
alpha,beta,gamma
```
**Explanation**:
The `.join()` method is called on the separator string (`","`). It concatenates the elements of the provided iterable (the list) with the separator between them.
</details>

## 7. What is the result of this code?

```python
s = '  spacious  '
print(s.strip())
```
<details><summary>💡 Answer</summary>
**Output**:
```
spacious
```
**Explanation**:
`s.strip()` returns a new string with leading and trailing whitespace removed. The original string `s` remains unchanged due to immutability.
</details>

## 8. What is the output?

```python
s = '1,2,3,4'
print(s.split(',', 2))
```
<details><summary>💡 Answer</summary>
**Output**:
```
['1', '2', '3,4']
```
**Explanation**:
`s.split(sep, maxsplit)` splits the string at the separator `sep`. The `maxsplit` argument specifies the maximum number of splits to perform. Here, it splits twice, resulting in three elements. The rest of the string is the last element.
</details>

## 9. Which of the following methods returns `True`?

- a) `'123'.isalpha()`
- b) `'abc1'.isalnum()`
- c) `'ABC'.isupper()`
- d) `'  '.isspace()`

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) Returns `False` because it contains digits, not alphabetic characters.
- ✅ b) Returns `True` because all characters are either letters or numbers.
- ✅ c) Returns `True` because all cased characters are uppercase.
- ✅ d) Returns `True` because it contains only whitespace characters.

Wait, the question asks which *returns* `True`, and three of them do. This is a trick question format. Let's re-evaluate. Assuming a single choice question format, let's pick the most universally true or representative one. However, based on the code, b, c, and d are all correct. Let's assume multi-selection.

**Correct Answers**: b, c, d
</details>

## 10. What is the output of the following code?

```python
print('Py' 'thon')
print('Py' + 'thon')
```
<details><summary>💡 Answer</summary>
**Output**:
```
Python
Python
```
**Explanation**:
Python automatically concatenates adjacent string literals. This is a feature of the parser. The `+` operator also performs string concatenation. Both produce the same result.
</details>

## 11. What is the output?

```python
s = 'banana'
print(s.rfind('a'))
```
<details><summary>💡 Answer</summary>
**Output**:
```
5
```
**Explanation**:
`rfind()` is "right find". It finds the last occurrence of the substring, searching from the right side of the string. The last 'a' is at index 5.
</details>

## 12. What is the output of this code?

```python
s = 'abc'
print(s * 3)
```
<details><summary>💡 Answer</summary>
**Output**:
```
abcabcabc
```
**Explanation**:
The `*` operator, when used with a string and an integer, performs repetition, creating a new string.
</details>

## 13. What is the output?

```python
s = 'foobar'
print(s.replace('o', 'x', 1))
```
<details><summary>💡 Answer</summary>
**Output**:
```
fxobar
```
**Explanation**:
`s.replace(old, new, count)` replaces occurrences of `old` with `new`. The optional `count` argument limits the number of replacements. Here, only the first 'o' is replaced.
</details>

## 14. What is the output of the following code?

```python
s = 'Hello'
print(s.startswith('he'))
print(s.endswith('lo'))
```
<details><summary>💡 Answer</summary>
**Output**:
```
False
True
```
**Explanation**:
`.startswith()` and `.endswith()` are case-sensitive. 'Hello' does not start with lowercase 'he', so the first is `False`. It does end with 'lo', so the second is `True`.
</details>

## 15. What is the value of `s` after this code runs?

```python
s = 'start'
s.upper()
```
<details><summary>💡 Answer</summary>
**Output**:
`'start'`
**Explanation**:
String methods like `.upper()` do not modify the string in place because strings are immutable. They return a new, modified string. Since the result of `s.upper()` was not assigned to any variable, the original string `s` remains unchanged.
</details>

## 16. What is the output?

```python
print(chr(ord('A') + 1))
```
<details><summary>💡 Answer</summary>
**Output**:
```
B
```
**Explanation**:
`ord('A')` gets the ASCII/Unicode value of 'A' (which is 65). Adding 1 gives 66. `chr(66)` converts this value back to its corresponding character, which is 'B'.
</details>

## 17. What is the output of this code?

```python
s = 'test'
print(s.center(8, '*'))
```
<details><summary>💡 Answer</summary>
**Output**:
```
**test**
```
**Explanation**:
`s.center(width, fillchar)` creates a new string of `width` characters, with the original string centered and padded with `fillchar`.
</details>

## 18. What is the output?

```python
s = 'a\nb\tc'
print(len(s))
```
<details><summary>💡 Answer</summary>
**Output**:
```
5
```
**Explanation**:
This is a trap. Escape sequences like `\n` (newline) and `\t` (tab) each count as a single character. The characters are 'a', `\n`, 'b', `\t`, 'c'. Therefore, the length is 5.
</details>

## 19. What is the output of the following code?

```python
print('python'[-1])
print('python'[-6])
```
<details><summary>💡 Answer</summary>
**Output**:
```
n
p
```
**Explanation**:
Negative indexing in Python counts from the end of the sequence. `-1` is the last character, `-2` is the second to last, and so on. `-6` is the first character in a 6-character string.
</details>

## 20. What is the output?

```python
s = 'xyz'
print(s.ljust(5, '0'))
print(s.rjust(5, '0'))
```
<details><summary>💡 Answer</summary>
**Output**:
```
xyz00
00xyz
```
**Explanation**:
`ljust` and `rjust` left-justify and right-justify a string within a field of a given width, padding with a specified character.
</details>

## 21. What is the output of this code?

```python
s = '123'
print(s.isdigit())
print(s.isnumeric())
```
<details><summary>💡 Answer</summary>
**Output**:
```
True
True
```
**Explanation**:
For simple digit strings, `isdigit()` and `isnumeric()` behave similarly. `isdigit()` is true if all characters are digits. `isnumeric()` is broader and includes other numeric characters (like fractions), but for '123', both are true.
</details>

## 22. What is the output?

```python
s = 'abracadabra'
print(s.count('abra'))
```
<details><summary>💡 Answer</summary>
**Output**:
```
2
```
**Explanation**:
`s.count(sub)` counts non-overlapping occurrences of the substring `sub`. The first 'abra' is at the beginning. The next search starts after it, finding the second 'abra' at the end.
</details>

## 23. What is the output?

```python
s = 'abc'
t = s
t = t + 'd'
print(s)
print(t)
```
<details><summary>💡 Answer</summary>
**Output**:
```
abc
abcd
```
**Explanation**:
`t = s` makes `t` refer to the same string object as `s`. However, the line `t = t + 'd'` creates a *new* string object ('abcd') and makes `t` refer to it. The original string 'abc' is unchanged, and `s` still refers to it.
</details>

## 24. What is the output of the following code?

```python
s = 'p_y_t_h_o_n'
print(s.split('_'))
```
<details><summary>💡 Answer</summary>
**Output**:
```
['p', 'y', 't', 'h', 'o', 'n']
```
**Explanation**:
`s.split('_')` splits the string at every underscore, returning a list of the substrings.
</details>

## 25. Which of the following is true about `sorted(string)`?

- a) It sorts the string in-place.
- b) It returns a sorted string.
- c) It returns a sorted list of characters.
- d) It is not a valid operation.

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) Strings are immutable and cannot be sorted in-place.
- ❌ b) It does not return a string. To get a sorted string, you would need to do `''.join(sorted(string))`.
- ✅ c) The `sorted()` function takes any iterable and always returns a new, sorted list of its elements.
- ❌ d) It is a valid and common operation.
</details>

## 26. What is the output?

```python
s = 'Title Case'
print(s.istitle())
```
<details><summary>💡 Answer</summary>
**Output**:
```
True
```
**Explanation**:
A string is in title case if all words start with an uppercase letter and are followed by only lowercase letters. 'Title' and 'Case' both fit this rule.
</details>

## 27. What is the output of this code?

```python
s = 'hello world'
print(s.capitalize())
```
<details><summary>💡 Answer</summary>
**Output**:
```
Hello world
```
**Explanation**:
`capitalize()` returns a copy of the string with its first character capitalized and the rest lowercased. It does not affect other words in the string.
</details>

## 28. What is the output?

```python
s = 'Python'
print(s[::-1])
```
<details><summary>💡 Answer</summary>
**Output**:
```
nohtyP
```
**Explanation**:
The slice `[::step]` can be used to step through a string. A step of `-1` means to go backward from the end to the beginning, effectively reversing the string.
</details>

## 29. What is the output of the following code?

```python
print('apple' < 'apply')
```
<details><summary>💡 Answer</summary>
**Output**:
```
True
```
**Explanation**:
Strings are compared lexicographically (like in a dictionary). 'appl' is the same for both. The next character is 'e' in the first string and 'y' in the second. Since `ord('e')` is less than `ord('y')`, the first string is considered smaller.
</details>

## 30. What is the output?

```python
s = 'a b c '
print(s.split())
```
<details><summary>💡 Answer</summary>
**Output**:
```
['a', 'b', 'c']
```
**Explanation**:
`split()` with no arguments has special behavior: it splits on any sequence of whitespace and discards empty strings. This is different from `split(' ')`, which would produce empty strings for multiple spaces.
</details>
