# 5. Miscellaneous
✏️ Covered topics in this section:
- Build complex lists using list comprehensions, including `if` conditions and nesting.
- Define and use `lambda` functions.
- Use `map()` and `filter()` with lambdas.
- Understand, define, and use closures.
- Understand basic I/O terminology (modes, streams, text vs. binary).
- Perform file I/O operations (`open()`, `close()`, `.read()`, `.write()`, `.readline()`, `readlines()`).
- Use `bytearray` as an I/O buffer.

---

## ⚡ 5.1 List Comprehensions
List comprehensions provide a concise way to create lists. The syntax is `[expression for item in iterable if condition]`.

### Basic Comprehension
```python
squares = [x**2 for x in range(5)]
print(squares) # Output: [0, 1, 4, 9, 16]
```

### Comprehension with an `if` Condition
```python
even_squares = [x**2 for x in range(10) if x % 2 == 0]
print(even_squares) # Output: [0, 4, 16, 36, 64]
```

### Nested Comprehensions
These are used for creating lists from nested iterables, like a matrix.

```python
matrix = [[1, 2], [3, 4], [5, 6]]

# Flatten the matrix into a single list
flat_list = [num for row in matrix for num in row]
print(flat_list) # Output: [1, 2, 3, 4, 5, 6]
```

> **Golden Rule**: List comprehensions are often more readable and faster than equivalent `for` loops. If you're creating a list from an iterable, think about using a comprehension.

---

## 🐑 5.2 Lambdas, `map()`, and `filter()`

### Lambda Functions
A `lambda` is a small, anonymous function defined with the `lambda` keyword. The syntax is `lambda arguments: expression`.

```python
# A regular function
def add(x, y):
    return x + y

# The equivalent lambda function
add_lambda = lambda x, y: x + y

print(add_lambda(5, 3)) # Output: 8
```

Lambdas are most useful when you need a short, throwaway function, often as an argument to a higher-order function.

### `map()`
`map(function, iterable)` applies a function to every item of an iterable and returns a map object (an iterator).

```python
nums = [1, 2, 3, 4]
squares = map(lambda x: x**2, nums)

print(list(squares)) # Output: [1, 4, 9, 16]
```

### `filter()`
`filter(function, iterable)` filters an iterable, returning a filter object (an iterator) with only the items for which the function returns `True`.

```python
nums = [1, 2, 3, 4, 5, 6]
evens = filter(lambda x: x % 2 == 0, nums)

print(list(evens)) # Output: [2, 4, 6]
```

---

## 🔗 5.3 Closures
A closure is a function object that remembers values in the enclosing scope even if they are not present in memory. It occurs when a nested function references a value from its containing function.

```python
def outer_function(text):
    # This is the enclosing scope
    def inner_function():
        # The inner function 'remembers' the 'text' variable
        print(text)
    return inner_function

# Create a closure
my_closure = outer_function("Hello, World!")

# The outer_function has finished, but the closure still has access to 'text'
my_closure() # Output: Hello, World!
```

> **Golden Rule**: A closure exists if a nested function (1) references a value from its parent's scope and (2) the parent function returns the nested function.

---

## 💾 5.4 Input/Output Operations

### I/O Terminology
- **Stream**: A flow of data. Can be a text stream (characters) or a binary stream (bytes).
- **Handle**: A reference (like a variable) to an opened stream/file.
- **I/O Modes**: Control how a file is opened.
  - `'r'`: Read (default). Error if file doesn't exist.
  - `'w'`: Write. Creates file if it doesn't exist; **truncates** (empties) it if it does.
  - `'a'`: Append. Creates file if it doesn't exist; adds to the end if it does.
  - `'x'`: Exclusive creation. Fails if the file already exists.
  - `'+'`: Update (reading and writing). E.g., `'r+'` or `'w+'`.
  - `'t'`: Text mode (default).
  - `'b'`: Binary mode. For non-text files like images.

### The `open()` function
The standard way to work with files is using the `with` statement, which ensures the file is automatically closed.

```python
# Writing to a file
with open('my_file.txt', 'w') as f:
    f.write("Hello\n")
    f.write("World\n")

# Reading from a file
with open('my_file.txt', 'r') as f:
    content = f.read()
    print(content)
```

### Common File Methods
- `.read(size)`: Reads `size` bytes/characters. If `size` is omitted, reads the whole file.
- `.readline()`: Reads a single line, including the newline character.
- `.readlines()`: Reads all lines into a list of strings.
- `.write(string)`: Writes a string to the file.
- `.close()`: Closes the file (handled automatically by `with`).

### `bytearray`
A `bytearray` is a mutable sequence of integers in the range 0 <= x < 256. It can be used as a buffer when dealing with binary data.

```python
data = bytearray(b'hello')
data[0] = ord('H') # bytearrays are mutable

# Use as a buffer for binary I/O
with open('data.bin', 'wb') as f:
    f.write(data)
```

---

## 🚨 Exam Traps
1.  **`map` and `filter` are Iterators**: They don't return lists directly. You must wrap them in `list()` to see the contents. A common trap is to forget this and check if the result is equal to a list.
2.  **List Comprehension vs. Generator Expression**: `[x for x in ...]` is a list comprehension. `(x for x in ...)` is a generator expression, which is an iterator like `map`.
3.  **File Modes**: Know the difference between `'w'`, `'a'`, and `'r+'`. `'w'` is destructive! It will erase the file's content. `'a'` always writes to the end. `'r+'` allows reading and writing but doesn't erase the file.
4.  **`readline()` vs. `readlines()`**: `readline()` reads one line. `readlines()` reads all lines into a list. Don't mix them up.
5.  **Closures and Late Binding**: In a loop, closures capture variables by reference, not by value. This can lead to surprising results if not handled carefully.
    ```python
    funcs = []
    for i in range(3):
        funcs.append(lambda: print(i)) # All will print 2!
    for f in funcs:
        f() # Prints 2, 2, 2
    ```
6.  **`with open(...)`**: This is the correct, modern way to handle files. The exam will favor this as it guarantees files are closed, even if errors occur.
