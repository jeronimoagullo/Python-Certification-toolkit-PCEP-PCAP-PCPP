# 2. Exceptions: Practice Questions

## 1. What is the expected output of the following code?

```python
try:
    print(1)
    print(1 / 0)
    print(2)
except ZeroDivisionError:
    print(3)
print(4)
```
<details><summary>💡 Answer</summary>
**Output**:
```
1
3
4
```
**Explanation**:
The code prints `1`. Then, `1 / 0` raises a `ZeroDivisionError`. The `except` block catches it and prints `3`. The line `print(2)` is never reached. The code continues after the `try-except` block, printing `4`.
</details>

## 2. What is the output of this code?

```python
try:
    print("try")
except:
    print("except")
else:
    print("else")
finally:
    print("finally")
```
<details><summary>💡 Answer</summary>
**Output**:
```
try
else
finally
```
**Explanation**:
Since no exception occurs in the `try` block, the `except` block is skipped. The `else` block is executed because the `try` block completed successfully. The `finally` block is always executed, regardless of whether an exception occurred.
</details>

## 3. What is the output of the following code?

```python
def my_func():
    try:
        return 1
    finally:
        return 2

print(my_func())
```
<details><summary>💡 Answer</summary>
**Output**:
```
2
```
**Explanation**:
This is a major exam trap. If a `finally` block contains a `return` statement, it will override any `return` statement in the `try` or `except` blocks. The function will exit from the `finally` block, returning `2`.
</details>

## 4. What is the output of this code?

```python
try:
    raise ValueError("Test")
finally:
    print("Finally")

print("After")
```
<details><summary>💡 Answer</summary>
**Output**:
```
Finally
Traceback (most recent call last):
  ...
ValueError: Test
```
**Explanation**:
The `try` block raises a `ValueError`. Before the program terminates, the `finally` block is executed, printing "Finally". Since the exception is not handled by an `except` block, the program then crashes, and the line `print("After")` is never reached.
</details>

## 5. Which `except` block is executed?

```python
try:
    print(1 / 0)
except Exception:
    print("Exception")
except ZeroDivisionError:
    print("ZeroDivisionError")
```
<details><summary>💡 Answer</summary>
**Output**:
```
Exception
```
**Explanation**:
Python checks `except` blocks in the order they appear. Since `ZeroDivisionError` is a subclass of `Exception`, the first block `except Exception:` matches the error and is executed. The more specific `except ZeroDivisionError:` block is never reached. This is why you should always order exceptions from most specific to most general.
</details>

## 6. What is the output of the following code?

```python
try:
    x = int('a')
except (ValueError, TypeError) as e:
    print(type(e).__name__)
```
<details><summary>💡 Answer</summary>

**Output**:
```
ValueError
```
**Explanation**:
`int('a')` raises a `ValueError` because 'a' cannot be converted to an integer. The `except` block catches both `ValueError` and `TypeError`. The `as e` clause captures the exception object, and `type(e).__name__` prints its class name.
</details>

## 7. What is the result of this code?

```python
assert False, "Message"
```
<details><summary>💡 Answer</summary>
**Output**:
```
Traceback (most recent call last):
  ...
AssertionError: Message
```
**Explanation**:
The `assert` statement checks a condition. If the condition is `False`, it raises an `AssertionError`. The optional argument after the comma is passed as the error message.
</details>

## 8. What is the output?

```python
class MyError(Exception):
    pass

try:
    raise MyError("Custom")
except Exception as e:
    print(e)
```
<details><summary>💡 Answer</summary>
**Output**:
```
Custom
```
**Explanation**:
We define a custom exception `MyError` that inherits from `Exception`. We then `raise` an instance of it. Since `MyError` is a subclass of `Exception`, the `except Exception` block catches it. Printing the exception object `e` displays the message it was created with.
</details>

## 9. What is the output of the following code?

```python
try:
    print("try")
finally:
    print("finally")
```
<details><summary>💡 Answer</summary>
**Output**:
```
try
finally
```
**Explanation**:
A `try` block is valid as long as it has either at least one `except` block or a `finally` block. In this case, the `try` block executes, and then the `finally` block executes.
</details>

## 10. When is the `else` block of a `try` statement executed?

- a) Always.
- b) Only when an exception occurs in the `try` block.
- c) Only when no exception occurs in the `try` block.
- d) Only when an exception is caught by an `except` block.

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) The `finally` block is always executed.
- ❌ b) The `except` block is executed when an exception occurs.
- ✅ c) The `else` block runs if and only if the `try` block completes without raising an exception.
- ❌ d) The `else` block is skipped if an `except` block is run.
</details>

## 11. What is the output?

```python
def func():
    try:
        raise ValueError()
    except ValueError:
        print("Caught")
        return 1
    finally:
        print("Finally")

print(func())
```
<details><summary>💡 Answer</summary>
**Output**:
```
Caught
Finally
1
```
**Explanation**:
The `ValueError` is raised and caught, printing "Caught". The `return 1` statement is noted. Before the function actually returns, the `finally` block is executed, printing "Finally". Then, the function completes and returns the value `1`.
</details>

## 12. What is the output of this code?

```python
try:
    pass
except:
    print("except")
```
<details><summary>💡 Answer</summary>
**Output**:
(No output)
**Explanation**:
The `try` block contains `pass`, which does nothing and completes without an error. Therefore, the `except` block is skipped. There is no `else` or `finally`, so nothing is printed.
</details>

## 13. What is the output?

```python
try:
    raise IndexError
except Exception:
    print("A")
    raise TypeError
finally:
    print("B")
```
<details><summary>💡 Answer</summary>
**Output**:
```
A
B
Traceback (most recent call last):
  ...
TypeError
```
**Explanation**:
`IndexError` is caught by `except Exception`, which prints "A". It then raises a new `TypeError`. Before the program terminates with the unhandled `TypeError`, the `finally` block executes, printing "B".
</details>

## 14. Which of the following is NOT a built-in exception in Python?

- a) `ValueError`
- b) `SyntaxError`
- c) `HttpError`
- d) `AttributeError`

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) `ValueError` is a built-in exception.
- ❌ b) `SyntaxError` is a built-in exception.
- ✅ c) `HttpError` is not a standard built-in exception. It might be defined in a library like `urllib`, but it's not part of the core language exceptions.
- ❌ d) `AttributeError` is a built-in exception.
</details>

## 15. What is the output?

```python
for i in range(3):
    try:
        if i == 1:
            continue
        print(i)
    finally:
        print("Finally", i)
```
<details><summary>💡 Answer</summary>
**Output**:
```
0
Finally 0
Finally 1
2
Finally 2
```
**Explanation**:
The `finally` block is executed every time the `try` block is exited, for any reason. 
- When `i` is 0, `try` completes, prints `0`, then `finally` prints `Finally 0`.
- When `i` is 1, `continue` is hit. Before the loop continues, `finally` prints `Finally 1`.
- When `i` is 2, `try` completes, prints `2`, then `finally` prints `Finally 2`.
</details>

## 16. What does a bare `except:` clause do?

- a) It catches all exceptions, including system-exiting ones like `SystemExit` and `KeyboardInterrupt`.
- b) It catches only `Exception` and its subclasses.
- c) It is a syntax error.
- d) It catches only `RuntimeError`.

<details><summary>💡 Answer</summary>
**Output**:
- ✅ a) A bare `except:` is extremely broad and catches everything, which is why it's usually a bad idea. It can hide critical errors and make it hard to interrupt a program with Ctrl+C.
- ❌ b) `except Exception:` is the preferred way to catch most errors, as it excludes system-exiting ones.
- ❌ c) It is valid syntax.
- ❌ d) It is not limited to `RuntimeError`.
</details>

## 17. What is the output of this code?

```python
def func():
    try:
        raise ValueError()
    finally:
        print("Done")

func()
```
<details><summary>💡 Answer</summary>
**Output**:
```
Done
Traceback (most recent call last):
  ...
ValueError
```
**Explanation**:
`func()` raises a `ValueError`. The `finally` block executes, printing "Done". Since the exception was never caught with an `except` block, it continues to propagate up after the `finally` block has finished, causing the program to terminate.
</details>

## 18. What is the output?

```python
try:
    print(1)
except:
    print(2)
else:
    print(3)
print(4)
```
<details><summary>💡 Answer</summary>
**Output**:
```
1
3
4
```
**Explanation**:
No exception occurs, so the `try` block prints `1`. The `except` block is skipped. The `else` block runs, printing `3`. The code after the `try-except-else` structure runs, printing `4`.
</details>

## 19. What is the output of the following code?

```python
try:
    raise TypeError
except (ValueError, TypeError, IndexError):
    print("Caught")
```
<details><summary>💡 Answer</summary>
**Output**:
```
Caught
```
**Explanation**:
You can catch multiple exceptions by providing a tuple of exception types to a single `except` block. Since `TypeError` is in the tuple, the block is executed.
</details>

## 20. What is the output?

```python
class E1(Exception): pass
class E2(E1): pass

try:
    raise E2
except E1:
    print("E1")
except E2:
    print("E2")
```
<details><summary>💡 Answer</summary>
**Output**:
```
E1
```
**Explanation**:
Since `E2` is a subclass of `E1` (`E2` inherits from `E1`), the raised `E2` exception is caught by the first matching `except` block, which is `except E1:`. The more specific `except E2:` is never checked.
</details>

## 21. What is the output of this code?

```python
def func():
    try:
        for i in range(3):
            if i == 1:
                return
            print(i)
    finally:
        print("Finally")

func()
```
<details><summary>💡 Answer</summary>
**Output**:
```
0
Finally
```
**Explanation**:
The loop prints `0`. When `i` is `1`, the `return` statement is executed. Before the function actually returns, the `finally` block must be executed, so it prints "Finally". Then the function exits.
</details>

## 22. What is the purpose of `raise` without an argument inside an `except` block?

- a) It raises a generic `Exception`.
- b) It is a syntax error.
- c) It re-raises the exception that was just caught.
- d) It raises a `RuntimeError` indicating a re-raise.

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) It does not raise a new, generic exception.
- ❌ b) It is valid syntax in this context.
- ✅ c) This is the standard way to perform some action (like logging) in response to an exception without silencing it, allowing it to continue propagating.
- ❌ d) It does not raise a `RuntimeError`.
</details>

## 23. What is the output?

```python
try:
    assert 1 == 2
except AssertionError:
    print("Assert")
except:
    print("Other")
```
<details><summary>💡 Answer</summary>
**Output**:
```
Assert
```
**Explanation**:
The assertion `1 == 2` is false, which raises an `AssertionError`. This is caught by the first `except` block.
</details>

## 24. What is the output?

```python
try:
    print("A")
    raise ValueError()
    print("B")
except ValueError:
    print("C")
    raise TypeError()
except TypeError:
    print("D")
```
<details><summary>💡 Answer</summary>
**Output**:
```
A
C
Traceback (most recent call last):
  ...
TypeError
```
**Explanation**:
`A` is printed. `ValueError` is raised. `B` is skipped. The `except ValueError` block is executed, printing `C`. It then raises a new `TypeError`. This new exception is NOT caught by the subsequent `except TypeError` block, because only one `except` clause is executed for a single exception.
</details>

## 25. Which is the most appropriate exception to raise for an invalid function argument value?

- a) `TypeError`
- b) `IndexError`
- c) `ValueError`
- d) `AttributeError`

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) `TypeError` is for when an argument is of the wrong type (e.g., a `list` where an `int` is expected).
- ❌ b) `IndexError` is for out-of-range sequence indices.
- ✅ c) `ValueError` is the standard exception for when an argument has the right type but an inappropriate value.
- ❌ d) `AttributeError` is for when an attribute reference or assignment fails.
</details>

## 26. What is the output?

```python
val = 0
try:
    val = 1 / 0
except ZeroDivisionError:
    val = -1
print(val)
```
<details><summary>💡 Answer</summary>
**Output**:
```
-1
```
**Explanation**:
The `try` block attempts `1 / 0`, which raises a `ZeroDivisionError`. The `except` block catches this and sets `val` to `-1`. The program then continues and prints the final value of `val`.
</details>

## 27. What is the output of this code?

```python
try:
    d = {'key': 1}
    print(d['missing'])
except KeyError as k:
    print(f"Key not found: {k}")
```
<details><summary>💡 Answer</summary>
**Output**:
```
Key not found: 'missing'
```
**Explanation**:
Accessing a non-existent key in a dictionary raises a `KeyError`. The `except` block catches this. When you print the exception object, it typically displays the key that was not found.
</details>

## 28. What is the output?

```python
def func():
    try:
        return 1
    except:
        return 2
    else:
        return 3
    finally:
        return 4

print(func())
```
<details><summary>💡 Answer</summary>
**Output**:
```
4
```
**Explanation**:
This combines multiple tricky concepts. The `try` block's `return 1` is prepared. The `else` block would be skipped. However, the `finally` block MUST run before the function exits. Since the `finally` block itself has a `return 4`, it overrides all other pending returns, and the function immediately returns `4`.
</details>

## 29. What is the output of this code?

```python
import sys

try:
    sys.exit()
except SystemExit:
    print("Exiting")
```
<details><summary>💡 Answer</summary>
**Output**:
```
Exiting
```
**Explanation**:
`sys.exit()` works by raising the `SystemExit` exception. While this normally terminates the program, it can be caught like any other exception. This is generally not recommended as it interferes with the expected program flow.
</details>

## 30. What is the output?

```python
class MyError(Exception):
    def __init__(self, val):
        self.val = val
    def __str__(self):
        return f"Value: {self.val}"

try:
    raise MyError(10)
except MyError as e:
    print(e)
```
<details><summary>💡 Answer</summary>
**Output**:
```
Value: 10
```
**Explanation**:
We define a custom exception with its own `__init__` and `__str__` methods. When the exception is raised and caught, printing the exception object `e` implicitly calls its `__str__` method, resulting in the custom formatted output.
</details>
