# 1. Modules and Packages: Practice Questions

## 1. What is the expected output of the following code?

```python
# main.py
import math as m
from math import sin

print(m.sin(m.pi / 2))
print(sin(m.pi / 2))
```
<details><summary>💡 Answer</summary>
**Output**:
```
1.0
1.0
```
**Explanation**:
Both `import math as m` and `from math import sin` are valid ways to import. The first requires the alias `m.` to access `sin`, while the second brings `sin` directly into the global namespace. Both calls correctly compute the sine of π/2, which is 1.0.
</details>

## 2. What is the output of this code, assuming the `my_pkg` structure exists?

```python
# my_pkg/module.py
val = 10

# main.py
from my_pkg import module

print(module.val)
```
<details><summary>💡 Answer</summary>
**Output**:
```
10
```
**Explanation**:
The `from my_pkg import module` statement imports the `module` object into the main script's namespace. You can then access its attributes using dot notation, like `module.val`.
</details>

## 3. Which statement is true regarding `from math import *`?

- a) It is the recommended way to import modules for clarity.
- b) It imports all names from the `math` module, including those starting with an underscore.
- c) It can lead to name conflicts if the importing script defines a name that also exists in the `math` module.
- d) It improves performance significantly over `import math`.

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) It is generally discouraged because it pollutes the global namespace and makes code harder to read.
- ❌ b) It only imports public names, not those starting with an underscore (`_`).
- ✅ c) This is the primary reason it's discouraged. If you have a variable named `pi`, it will be overwritten by `pi` from the `math` module.
- ❌ d) Any performance difference is negligible and not a reason to use this form of import.
</details>

## 4. What is the result of the following code?

```python
import math

print(math.trunc(-3.99))
print(math.floor(-3.99))
```
<details><summary>💡 Answer</summary>
**Output**:
```
-3
-4
```
**Explanation**:
This is a classic trap. `trunc()` simply removes the decimal part, moving towards zero. `floor()` finds the greatest integer less than or equal to the number, so for negatives, it moves away from zero.
</details>

## 5. Consider the following module:

```python
# my_module.py
print("Initializing")

if __name__ == "__main__":
    print("Executed directly")
else:
    print("Imported")
```
What is the output when `main.py` is run?

```python
# main.py
import my_module
import my_module
```
<details><summary>💡 Answer</summary>
**Output**:
```
Initializing
Imported
```
**Explanation**:
A module's body is executed only once, the first time it is imported. The second `import my_module` statement does nothing because the module is already loaded in `sys.modules`. The `__name__ == "__main__"` block is not run because `my_module` is being imported, so its `__name__` is `'my_module'`. 
</details>

## 6. What is the output of this code?

```python
import random

random.seed(5)
print(random.choice(['a', 'b', 'c']))

random.seed(5)
print(random.choice(['a', 'b', 'c']))
```
<details><summary>💡 Answer</summary>
**Output**:
```
c
c
```
**Explanation**:
`random.seed()` initializes the pseudo-random number generator to a specific state. Using the same seed will produce the same sequence of random numbers. Therefore, the `random.choice()` call will yield the same result in both cases.
</details>

## 7. What is the expected output?

```python
import sys

sys.path.insert(0, './my_modules')
# Assume my_modules/test.py exists and contains: val = 100

import test

print(test.val)
```
<details><summary>💡 Answer</summary>
**Output**:
```
100
```
**Explanation**:
`sys.path` is a list of directories where Python looks for modules. By inserting a custom path at the beginning of the list (`index 0`), we tell Python to look there first. The `import test` statement then successfully finds and loads the module from that directory.
</details>

## 8. What is the output of the following code?

```python
import math

def sqrt(x):
    return "No!"

print(sqrt(4))
print(math.sqrt(4))
```
<details><summary>💡 Answer</summary>
**Output**:
```
No!
2.0
```
**Explanation**:
Defining a function `sqrt` in the global namespace does not affect the `sqrt` function inside the `math` module. To call the one from the math module, you must prefix it with `math.`.
</details>

## 9. Which of the following `platform` module functions would you use to check if the Python interpreter is CPython or Jython?

- a) `platform.python_version()`
- b) `platform.system()`
- c) `platform.python_implementation()`
- d) `platform.processor()`

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) This returns the version of Python (e.g., '3.9.1').
- ❌ b) This returns the operating system (e.g., 'Windows', 'Linux').
- ✅ c) This returns the specific Python implementation, such as 'CPython', 'Jython', 'PyPy'.
- ❌ d) This returns the processor name (e.g., 'Intel64 Family 6 Model 158 Stepping 10, GenuineIntel').
</details>

## 10. What is the purpose of the `__init__.py` file in a directory?

- a) It is where all package-level variables must be initialized.
- b) It is a script that runs automatically when the package is installed.
- c) It signals to Python that the directory should be treated as a package.
- d) It contains a list of all modules in the package.

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) While you *can* initialize variables there, it is not required.
- ❌ b) It does not run on installation; it runs when the package or a module within it is imported.
- ✅ c) Its presence, even if empty, marks the directory as a Python package, allowing it to be imported.
- ❌ d) It does not automatically contain a list of modules, although you can use the `__all__` variable for that purpose.
</details>

## 11. What is the output of this code?

```python
import random

my_list = [1, 2, 3, 4, 5]
print(len(random.sample(my_list, 5)))
```
<details><summary>💡 Answer</summary>
**Output**:
```
5
```
**Explanation**:
`random.sample(population, k)` returns a new list of length `k` containing unique elements from the population. Here, we are sampling 5 unique elements from `my_list`, so the length of the resulting list is 5.
</details>

## 12. What is the output?

```python
import math

print(math.ceil(5.0))
print(math.floor(5.0))
```
<details><summary>💡 Answer</summary>
**Output**:
```
5
5
```
**Explanation**:
For a whole number (even as a float), both `ceil` (smallest integer greater than or equal to) and `floor` (largest integer less than or equal to) will return the number itself as an integer.
</details>

## 13. Given this module:

```python
# my_mod.py
_private_val = 1
public_val = 2
```
What happens when `main.py` is run?

```python
# main.py
from my_mod import *

print(public_val)
print(_private_val)
```
<details><summary>💡 Answer</summary>
**Output**:
```
2
NameError: name '_private_val' is not defined
```
**Explanation**:
The `import *` statement only imports public names from a module. By convention, names starting with a single underscore (`_`) are considered non-public and are not imported by `*`.
</details>

## 14. What is the expected output?

```python
import math

print(math.factorial(0))
```
<details><summary>💡 Answer</summary>
**Output**:
```
1
```
**Explanation**:
By mathematical definition, the factorial of 0 (0!) is 1. The `math.factorial` function correctly implements this.
</details>

## 15. What is the role of the `__pycache__` directory?

- a) It stores backup copies of your Python scripts.
- b) It stores the compiled bytecode (`.pyc` files) of imported modules to speed up subsequent imports.
- c) It is a cache for package downloads from PyPI.
- d) It is where Python stores user-defined modules.

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) It is not for user backups.
- ✅ b) When a module is imported, Python compiles it to bytecode and saves it in `__pycache__`. The next time it's imported, Python can skip the compilation step if the source hasn't changed.
- ❌ c) That is handled by package managers like `pip`.
- ❌ d) User-defined modules are stored in directories listed in `sys.path`.
</details>

## 16. What is the output of this code?

```python
# a/b/c.py
def hi():
    print("hi")

# main.py
from a.b import c
c.hi()
```
<details><summary>💡 Answer</summary>
**Output**:
```
hi
```
**Explanation**:
This demonstrates a standard nested package import. `from a.b import c` imports the module `c.py`. Then `c.hi()` calls the function within that module.
</details>

## 17. What is the output?

```python
import math

print(math.hypot(3, 4))
```
<details><summary>💡 Answer</summary>
**Output**:
```
5.0
```
**Explanation**:
`math.hypot(x, y)` calculates the hypotenuse of a right-angled triangle, which is equivalent to `sqrt(x*x + y*y)`. `sqrt(3*3 + 4*4)` is `sqrt(9 + 16)` which is `sqrt(25)`, resulting in 5.0.
</details>

## 18. If a script `main.py` imports module `mod1`, and `mod1` imports `mod2`, what is `mod2.__name__` when `main.py` is run?

- a) `__main__`
- b) `mod1`
- c) `mod2`
- d) `main`

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) Only the script executed directly has `__name__ == '__main__'`.
- ❌ b) This would be the name of the first imported module.
- ✅ c) When a module is imported, its `__name__` attribute is set to its filename (without the `.py`).
- ❌ d) `main` is not the value of `__name__`.
</details>

## 19. What is the output?

```python
import random

print(random.sample(range(10), 1))
```
<details><summary>💡 Answer</summary>
**Output**:
A list containing one random integer between 0 and 9 (e.g., `[7]`).
**Explanation**:
`random.sample()` always returns a list of a specified size (`k`). Even if `k` is 1, the result is a list containing a single element, not the element itself. This is a key difference from `random.choice()`.
</details>

## 20. Which statement will cause an error?

```python
import math
```
- a) `math.pi = 3.14`
- b) `from math import pi`
- c) `import math.pi`
- d) `import math as m`

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) This is valid; it changes the `pi` attribute within the `math` module object for the current session.
- ❌ b) This is a standard way to import a specific name.
- ✅ c) This is invalid syntax. You cannot import an attribute from a module directly using this `import` syntax. You must import the module first or use the `from ... import ...` syntax.
- ❌ d) This is a standard way to alias a module.
</details>

## 21. What is printed by the following code?

```python
import math

print(dir()[-3:])
```
<details><summary>💡 Answer</summary>
**Output**:
It's impossible to predict the exact output, but it will be a list of the last three names in the current scope. It will likely include `'__builtins__'` and `'math'`. 
**Explanation**:
`dir()` without arguments lists the names in the current local scope. This includes modules you've imported (`math`) and Python's own built-in names (like `__name__`, `__doc__`, etc.). The exact content and order can vary slightly between environments.
</details>

## 22. What is the result of this code?

```python
import platform

ver = platform.python_version_tuple()
print(ver[0])
print(type(ver[0]))
```
<details><summary>💡 Answer</summary>
**Output**:
```
3
<class 'str'>
```
**Explanation**:
`platform.python_version_tuple()` returns a tuple of strings, for example, `('3', '9', '1')`. Even though they represent numbers, the elements of the tuple are strings. Accessing the first element `ver[0]` gives the major version as a string.
</details>

## 23. What is the output?

```python
# my_pkg/__init__.py
print("init")

# my_pkg/mod.py
print("mod")

# main.py
from my_pkg import mod
```
<details><summary>💡 Answer</summary>
**Output**:
```
init
mod
```
**Explanation**:
When you import a module from a package (`from my_pkg import mod`), Python first executes the package's `__init__.py` file. After that, it executes the body of the imported module (`mod.py`).
</details>

## 24. What is the output of this code?

```python
import math

print(math.ceil(-5.1))
print(math.floor(-5.1))
```
<details><summary>💡 Answer</summary>
**Output**:
```
-5
-6
```
**Explanation**:
`ceil` (ceiling) finds the smallest integer greater than or equal to the number. For -5.1, the next integer moving towards positive infinity is -5. `floor` finds the largest integer less than or equal to the number. For -5.1, the next integer moving towards negative infinity is -6.
</details>

## 25. If `dir(math)` is executed, which of the following would NOT be in the output?

- a) `pi`
- b) `__name__`
- c) `sqrt`
- d) `__main__`

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) `pi` is a public attribute of the `math` module.
- ❌ b) `__name__` is a standard attribute for any module, containing its name.
- ❌ c) `sqrt` is a public function in the `math` module.
- ✅ d) `__main__` is the value given to the `__name__` attribute of the script being run directly, not an attribute within the `math` module itself.
</details>

## 26. What is the output?

```python
import random

class MyRandom:
    def choice(self, seq):
        return seq[0]

random = MyRandom()
print(random.choice([1, 2, 3]))
```
<details><summary>💡 Answer</summary>
**Output**:
```
1
```
**Explanation**:
The script rebinds the name `random` to an instance of the `MyRandom` class. When `random.choice()` is called, it's now calling the method from the `MyRandom` instance, which is programmed to always return the first element of the sequence.
</details>

## 27. What is the output of the following code?

```python
import math

try:
    math.factorial(-1)
except ValueError:
    print("Error")
```
<details><summary>💡 Answer</summary>
**Output**:
```
Error
```
**Explanation**:
Factorials are only defined for non-negative integers. Calling `math.factorial()` with a negative number raises a `ValueError`, which is caught by the `except` block.
</details>

## 28. Assume the following package structure:
`pkg/
  __init__.py
  mod1.py (contains `x=1`)
  mod2.py (contains `from . import mod1; print(mod1.x)`)`

What is the output when `mod2.py` is run directly (`python pkg/mod2.py`)?

<details><summary>💡 Answer</summary>
**Output**:
An `ImportError`.
**Explanation**:
Relative imports (like `from . import mod1`) only work when the file is part of a package that is being imported elsewhere. When you run a file inside a package directly, its `__name__` is `'__main__'` and Python doesn't know its package context, so the relative import fails.
</details>

## 29. What is the expected output?

```python
import math

old_pi = math.pi
math.pi = 3

print(math.pi)
print(old_pi)
```
<details><summary>💡 Answer</summary>
**Output**:
```
3
3.141592653589793
```
**Explanation**:
Module attributes are mutable. We first store the original value of `math.pi` in `old_pi`. Then we change `math.pi` to `3`. The `print` statements show the new value in the module and the original value we saved.
</details>

## 30. Which code snippet correctly imports and uses a function `hypot` from the `math` module?

- a) `import math.hypot; print(hypot(3,4))`
- b) `from math import hypot; print(math.hypot(3,4))`
- c) `import math; print(hypot(3,4))`
- d) `from math import hypot; print(hypot(3,4))`

<details><summary>💡 Answer</summary>
**Output**:
- ❌ a) Invalid import syntax.
- ❌ b) `from math import hypot` brings `hypot` into the global namespace, so it should be called as `hypot()`, not `math.hypot()`.
- ❌ c) `import math` requires you to use the prefix, so it should be `math.hypot()`.
- ✅ d) This correctly imports the `hypot` function directly into the current namespace and calls it without a prefix.
</details>
