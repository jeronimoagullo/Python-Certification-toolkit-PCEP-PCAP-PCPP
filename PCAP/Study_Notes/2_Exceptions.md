# 2. Exceptions
✏️ Covered topics in this section:
- Handle errors using Python-defined exceptions (`try`, `except`, `else`, `finally`)
- Handling multiple specific exceptions
- The hierarchy of built-in exceptions
- The `raise` statement to trigger exceptions
- The `assert` statement for debugging checks
- The `except Exception as e` pattern
- Accessing exception arguments with `.args`
- Creating and using self-defined (custom) exceptions

---

## 🐛 2.1 Handling Errors with `try` and `except`
Exceptions are events that disrupt the normal flow of a program. We use the `try...except` block to handle them gracefully.

### The `try...except` Block
The `try` block contains code that might raise an exception. If it does, the corresponding `except` block is executed.

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Oops! You can't divide by zero.")
# Output: Oops! You can't divide by zero.
```

### The `else` and `finally` Clauses
- **`else`**: This block executes only if the `try` block completes **without** raising an exception.
- **`finally`**: This block **always** executes, whether an exception occurred or not. It's used for cleanup actions, like closing a file.

```python
try:
    num = int(input("Enter a number: "))
    result = 20 / num
except ValueError:
    print("That wasn't a valid number!")
except ZeroDivisionError:
    print("You can't divide by zero!")
else:
    print(f"Success! The result is {result}")
finally:
    print("Execution finished.")
```

### Handling Multiple Exceptions
You can handle multiple exceptions in a single `except` block by passing them as a tuple.

```python
try:
    # Code that could raise either error
    pass
except (ValueError, TypeError) as e:
    print(f"A ValueError or TypeError occurred: {e}")
```

> **Golden Rule**: The order of `except` blocks matters. Always place handlers for more specific exceptions **before** handlers for more general ones. Otherwise, the general handler will catch the exception first, and the specific handler will never be reached.

--- 

## 📚 2.2 The Hierarchy of Exceptions
Python's exceptions are organized in a class hierarchy. All exceptions inherit from `BaseException`. Most user-code should catch exceptions that inherit from `Exception`.

Here's a simplified view:
```
BaseException
 +-- SystemExit
 +-- KeyboardInterrupt
 +-- Exception
      +-- ArithmeticError
      |    +-- ZeroDivisionError
      |    +-- OverflowError
      +-- LookupError
      |    +-- IndexError
      |    +-- KeyError
      +-- ValueError
      +-- TypeError
```

Catching a parent exception class will also catch all its child exception classes.

```python
try:
    x = 1 / 0
except ArithmeticError:
    # This will catch ZeroDivisionError, OverflowError, etc.
    print("An arithmetic error occurred!")
```

--- 

## 🚀 2.3 Raising Exceptions

### The `raise` Statement
You can intentionally raise an exception using the `raise` keyword.

```python
def check_age(age):
    if age < 18:
        raise ValueError("Must be 18 or older to enter.")
    print("Access granted.")

try:
    check_age(15)
except ValueError as e:
    print(f"Error: {e}") # Output: Error: Must be 18 or older to enter.
```

An empty `raise` statement within an `except` block re-raises the exception that was just caught. This is useful for logging an error before passing it on.

### The `assert` Statement
An `assert` statement checks if a condition is true. If it's `False`, it raises an `AssertionError`.

```python
x = -1
assert x > 0, "x must be positive"
# Raises: AssertionError: x must be positive
```

> **Golden Rule**: `assert` is primarily for debugging. It can be disabled globally in the Python interpreter (with the `-O` or `-OO` flags), so it should **not** be used for runtime error handling that your application logic depends on.

--- 

## 🔧 2.4 Self-Defined Exceptions
You can create custom exception classes by inheriting from the `Exception` class. This makes your error handling more specific and readable.

```python
class MyCustomError(Exception):
    """A custom exception for my application."""
    pass

def my_function(value):
    if value < 0:
        raise MyCustomError("The value cannot be negative.")

try:
    my_function(-5)
except MyCustomError as e:
    print(f"Caught a custom error: {e}")
# Output: Caught a custom error: The value cannot be negative.
```

--- 

## 🚨 Exam Traps
1.  **Order of `except` Blocks**: A very common trap. `except Exception:` will catch a `ZeroDivisionError`, so if it comes first, the `except ZeroDivisionError:` block is unreachable.
2.  **`else` vs. `finally`**: Know the difference. `else` runs only on success (no exception). `finally` runs no matter what.
3.  **Bare `except:`**: A `try...except:` with no specified exception will catch **everything**, including `SystemExit` and `KeyboardInterrupt`, which is usually not what you want. The exam will test if you know this is bad practice.
4.  **`assert` Disabled**: Remember that `assert` statements can be turned off. Code that relies on an `assert` for validation will fail if assertions are disabled.
5.  **Re-raising with `raise`**: An empty `raise` can only be used inside an `except` block. Using it elsewhere will raise a `RuntimeError`.
6.  **Exception Arguments**: The arguments passed to an exception are stored in its `.args` attribute, which is a tuple. `except Exception as e:` assigns the exception instance to `e`.
