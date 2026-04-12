# 5. Miscellaneous: Practice Questions

## 1. What is the output of this list comprehension?

```python
nums = [1, 2, 3, 4, 5]
result = [x * 2 for x in nums if x % 2 == 0]
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
[4, 8]
```
**Explanation**:
The list comprehension iterates through `nums`. The `if x % 2 == 0` clause filters the list, only keeping even numbers (2 and 4). The expression `x * 2` is then applied to each of these filtered numbers.
</details>

## 2. What is the output of the following code?

```python
add = lambda x, y: x + y
print(add(5, 3))
```
<details><summary>💡 Answer</summary>
**Output**:
```
8
```
**Explanation**:
A lambda function is a small anonymous function. This lambda takes two arguments, `x` and `y`, and returns their sum. It is assigned to the variable `add` and then called like a regular function.
</details>

## 3. What is the output of this code?

```python
nums = [1, 2, 3, 4]
result = list(map(lambda x: x * x, nums))
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
[1, 4, 9, 16]
```
**Explanation**:
The `map()` function applies the given lambda function (which squares a number) to every item in the `nums` iterable. `map()` returns a map object, which is then converted to a list.
</details>

## 4. What is the output?

```python
nums = [0, 1, 2, 3, 4, 5]
result = list(filter(lambda x: x > 2, nums))
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
[3, 4, 5]
```
**Explanation**:
The `filter()` function creates an iterator from elements of an iterable for which a function returns true. The lambda `lambda x: x > 2` returns `True` for numbers greater than 2. The result is converted to a list.
</details>

## 5. What is the output of this code?

```python
def outer(x):
    def inner(y):
        return x + y
    return inner

add_five = outer(5)
print(add_five(10))
```
<details><summary>💡 Answer</summary>
**Output**:
```
15
```
**Explanation**:
This is a closure. The `outer` function returns the `inner` function. The returned `inner` function "remembers" the environment in which it was created, including the value of `x` (which is 5). When `add_five(10)` is called, it executes `inner(10)` with the remembered `x=5`.
</details>

## 6. What is the output?

```python
matrix = [[1, 2], [3, 4]]
flat = [num for row in matrix for num in row]
print(flat)
```
<details><summary>💡 Answer</summary>
**Output**:
```
[1, 2, 3, 4]
```
**Explanation**:
This is a nested list comprehension. It's equivalent to nested `for` loops. The outer loop `for row in matrix` iterates through `[[1, 2], [3, 4]]`. The inner loop `for num in row` then iterates through the numbers in each `row`, collecting them into a new list.
</details>

## 7. What is the output of this code?

```python
funcs = [lambda x, i=i: x * i for i in range(3)]
results = [f(2) for f in funcs]
print(results)
```
<details><summary>💡 Answer</summary>
**Output**:
```
[0, 2, 4]
```
**Explanation**:
This is a common trap with lambdas in loops. The `i=i` default argument is crucial. It captures the value of `i` at the time the lambda is *created*. Without it, all lambdas would use the *final* value of `i` (which would be 2), resulting in `[4, 4, 4]`. With `i=i`, each lambda gets its own value: 0, 1, and 2 respectively.
</details>

## 8. What is the output?

```python
with open('test.txt', 'w') as f:
    f.write('hello')

with open('test.txt', 'r') as f:
    print(f.read(2))
    print(f.read())
```
<details><summary>💡 Answer</summary>
**Output**:
```
he
llo
```
**Explanation**:
The first `f.read(2)` reads the first two characters. The file cursor then remains at that position. The subsequent `f.read()` call reads from the current cursor position to the end of the file.
</details>

## 9. What is the output of this code?

```python
ba = bytearray(b'abc')
ba[1] = ord('x')
print(ba)
```
<details><summary>💡 Answer</summary>
**Output**:
```
bytearray(b'axc')
```
**Explanation**:
A `bytearray` is a mutable sequence of integers in the range 0 <= x < 256. Unlike `bytes`, it can be modified in place. We change the byte at index 1 to the ASCII value of 'x'.
</details>

## 10. What is the output?

```python
print(list(map(lambda x, y: x + y, [1, 2], [3, 4, 5])))
```
<details><summary>💡 Answer</summary>
**Output**:
```
[4, 6]
```
**Explanation**:
When `map` is given multiple iterables, it stops as soon as the shortest iterable is exhausted. It pairs `1` with `3` and `2` with `4`. The `5` in the second list is ignored.
</details>

## 11. What is the output?

```python
x = 10
result = (lambda y: x + y)(5)
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
15
```
**Explanation**:
A lambda function can access variables from its containing scope (in this case, the global variable `x`). The lambda is defined and immediately called with the argument `5`.
</details>

## 12. What is the output of this code?

```python
with open('test.txt', 'w') as f:
    f.write('line1\nline2')

with open('test.txt', 'r') as f:
    lines = f.readlines()
    print(lines)
```
<details><summary>💡 Answer</summary>
**Output**:
```
['line1\n', 'line2']
```
**Explanation**:
`f.readlines()` reads all lines from a file and returns them as a list of strings. Each string in the list includes the trailing newline character `\n` if it exists.
</details>

## 13. What is the output?

```python
result = [x + y for x in 'ab' for y in 'cd']
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
['ac', 'ad', 'bc', 'bd']
```
**Explanation**:
This nested list comprehension works like nested loops. The outer loop picks 'a', the inner loop picks 'c' then 'd'. Then the outer loop picks 'b', and the inner loop picks 'c' then 'd'. The expression `x + y` concatenates the strings.
</details>

## 14. What is the output of this code?

```python
import io

s = io.StringIO('first\nsecond')
print(s.readline())
```
<details><summary>💡 Answer</summary>
**Output**:
```
first

```
**Explanation**:
`io.StringIO` creates an in-memory text buffer that acts like a file. `s.readline()` reads one line from this buffer, including the newline character. The `print` function adds its own newline, resulting in a blank line in the output.
</details>

## 15. What is the output?

```python
def make_multiplier(n):
    return lambda x: x * n

times3 = make_multiplier(3)
times5 = make_multiplier(5)

print(times3(10), times5(10))
```
<details><summary>💡 Answer</summary>
**Output**:
```
30 50
```
**Explanation**:
This is another example of closures. The factory function `make_multiplier` creates and returns a lambda. Each lambda it creates remembers the value of `n` that was passed to the factory. `times3` remembers `n=3`, and `times5` remembers `n=5`.
</details>

## 16. What is the output?

```python
letters = ['a', 'b', 'c']
result = list(enumerate(letters))
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
[(0, 'a'), (1, 'b'), (2, 'c')]
```
**Explanation**:
`enumerate()` is a built-in function that adds a counter to an iterable. It returns an enumerate object, which yields pairs containing a count (from start, which defaults to 0) and a value from the iterable.
</details>

## 17. What is the output of this code?

```python
ba = bytearray(3)
print(ba)
```
<details><summary>💡 Answer</summary>
**Output**:
```
bytearray(b'\x00\x00\x00')
```
**Explanation**:
If an integer is passed to the `bytearray` constructor, it creates a new array of that size, initialized with null bytes (`\x00`).
</details>

## 18. What is the output?

```python
with open('test.txt', 'w') as f:
    f.write('123')

with open('test.txt', 'r+') as f:
    f.seek(1)
    f.write('X')
    f.seek(0)
    print(f.read())
```
<details><summary>💡 Answer</summary>
**Output**:
```
1X3
```
**Explanation**:
`r+` mode opens a file for both reading and writing. `f.seek(1)` moves the cursor to index 1. `f.write('X')` overwrites the character at that position. `f.seek(0)` moves the cursor back to the start, and `f.read()` reads the entire modified content.
</details>

## 19. What is the output?

```python
result = sorted(['c', 'B', 'a'], key=str.lower)
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
['a', 'B', 'c']
```
**Explanation**:
The `key` argument to `sorted()` specifies a function to be called on each list element prior to making comparisons. `str.lower` converts each character to lowercase for the comparison, resulting in a case-insensitive sort. The original values ('B') are returned.
</details>

## 20. What is the output?

```python
x = 'global'
def outer():
    x = 'outer'
    def inner():
        nonlocal x
        x = 'inner'
    inner()
    print(x)

outer()
```
<details><summary>💡 Answer</summary>
**Output**:
```
inner
```
**Explanation**:
The `nonlocal` keyword is used to work with variables in the nearest enclosing scope that are not global. `nonlocal x` tells `inner` that `x` refers to the `x` in `outer`'s scope. The assignment `x = 'inner'` therefore modifies `outer`'s `x`.
</details>

## 21. What is the output?

```python
nums = [1, 2, 3]
result = [x for x in nums for y in range(x)]
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
[1, 2, 2, 3, 3, 3]
```
**Explanation**:
This is a nested list comprehension. The outer loop provides `x` (1, 2, 3). The inner loop `for y in range(x)` runs `x` times. The expression being collected is `x`. So, for `x=1`, it collects `1` once. For `x=2`, it collects `2` twice. For `x=3`, it collects `3` three times.
</details>

## 22. What is the output?

```python
with open('test.txt', 'w') as f:
    pass

with open('test.txt', 'a') as f:
    f.write('first')
    f.write('second')

with open('test.txt', 'r') as f:
    print(f.read())
```
<details><summary>💡 Answer</summary>
**Output**:
```
firstsecond
```
**Explanation**:
Mode `'a'` opens a file for appending. Any data written to the file is automatically added to the end. The cursor is at the end of the file after each write.
</details>

## 23. What is the output?

```python
ba = bytearray(b'test')
ba.append(ord('!'))
print(ba)
```
<details><summary>💡 Answer</summary>
**Output**:
```
bytearray(b'test!')
```
**Explanation**:
The `.append()` method of a `bytearray` adds an integer (representing a byte) to the end of the array. `ord('!')` provides the integer value for the '!' character.
</details>

## 24. What is the output?

```python
from functools import reduce

nums = [1, 2, 3, 4]
result = reduce(lambda x, y: x * y, nums)
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
24
```
**Explanation**:
`reduce` (from the `functools` module) applies a rolling computation to sequential pairs of values in a list. Here, it computes `((1*2)*3)*4`, which is 24.
</details>

## 25. What is the output?

```python
result = {x: x**2 for x in range(3)}
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
{0: 0, 1: 1, 2: 4}
```
**Explanation**:
This is a dictionary comprehension. It works like a list comprehension but creates a dictionary with key-value pairs (`x: x**2`) instead of a list.
</details>

## 26. What is the output?

```python
with open('test.txt', 'w') as f:
    f.write('data')

with open('test.txt', 'r') as f:
    f.seek(5)
    print(f.read())
```
<details><summary>💡 Answer</summary>
**Output**:
```

```
(An empty string is printed)
**Explanation**:
`f.seek(5)` moves the file cursor to an offset of 5. Since the file only contains 4 bytes ('data'), the cursor is positioned past the end of the file. Reading from this position returns an empty string.
</details>

## 27. What is the output?

```python
x = 5
def my_func():
    x = 3
    return (lambda: x)()

print(my_func())
```
<details><summary>💡 Answer</summary>
**Output**:
```
3
```
**Explanation**:
The lambda function is defined and called within `my_func`. It captures `x` from its enclosing scope, which is `my_func`'s scope, where `x` is 3. It does not see the global `x`.
</details>

## 28. What is the output?

```python
with open('test.bin', 'wb') as f:
    f.write(b'\x01\x02\x03')

with open('test.bin', 'rb') as f:
    data = f.read()
    print(data[1])
```
<details><summary>💡 Answer</summary>
**Output**:
```
2
```
**Explanation**:
When a binary file is read, the result is a `bytes` object. Indexing a `bytes` object returns an integer representing the value of the byte at that position. The byte at index 1 is `\x02`, which has the integer value 2.
</details>

## 29. What is the output?

```python
my_list = [1, 2, 3]

def func(l):
    l.append(4)

func(my_list)
print(my_list)
```
<details><summary>💡 Answer</summary>
**Output**:
```
[1, 2, 3, 4]
```
**Explanation**:
Lists are mutable objects. When `my_list` is passed to `func`, the parameter `l` becomes a reference to the same list object. The `.append(4)` method modifies this object in place, so the change is visible outside the function.
</details>

## 30. What is the output?

```python
result = any([0, '', False, []])
print(result)
```
<details><summary>💡 Answer</summary>
**Output**:
```
False
```
**Explanation**:
The `any()` function returns `True` if at least one element of an iterable is truthy. It returns `False` if the iterable is empty or all elements are falsy. In Python, `0`, empty strings, `False`, and empty lists are all considered falsy.
</details>
