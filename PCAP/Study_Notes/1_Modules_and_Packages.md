# 1. Modules and Packages
✏️ Covered topics in this section:
- Import and use modules and packages (import, from import, import as, import *)
- Advanced qualifying for nested modules
- The dir() function
- The sys.path variable
- Perform evaluations using the math module (ceil(), floor(), trunc(), factorial(), hypot(), sqrt())
- Generate random values using the random module (random(), seed(), choice(), sample())
- Discover host platform properties using the platform module (platform(), machine(), processor(), system(), version(), python_implementation(), python_version_tuple())
- Create and use user-defined modules and packages
- The __pycache__ directory
- The __name__ variable
- Public and private variables
- The __init__.py file
- Searching for/through modules/packages
- Nested packages vs. directory trees

---

## 📦 1.1 Import and Use Modules and Packages
A module is a file containing Python definitions and statements. A package is a way of organizing related modules into a directory hierarchy.

### Import Variants

**1. `import module_name`**
This imports the entire module. You must prefix its contents with the module name.

```python
import math

print(math.pi)  # Output: 3.141592653589793
print(math.sqrt(16)) # Output: 4.0
```

**2. `from module_name import name1, name2`**
This imports specific names from a module into the current scope. No prefix is needed.

```python
from math import pi, sqrt

print(pi)      # Output: 3.141592653589793
print(sqrt(16))  # Output: 4.0
```

**3. `import module_name as alias`**
This imports a module and gives it an alias, which is useful for long module names.

```python
import math as m

print(m.pi) # Output: 3.141592653589793
```

**4. `from module_name import *`**
This imports all public names from a module into the current scope. It's generally discouraged as it can lead to name conflicts and make code harder to read.

```python
from math import *

print(pi)       # Output: 3.141592653589793
print(sqrt(16))   # Output: 4.0
```

> **Golden Rule**: Explicit is better than implicit. Prefer `import module` or `from module import name` over `from module import *` to keep your namespace clean and your code readable.

### Advanced Qualifying for Nested Modules
Packages can contain other packages (subpackages). You use dot notation to access them.

Imagine this structure:
```
my_package/
├── __init__.py
├── subpackage1/
│   ├── __init__.py
│   └── module1.py
└── subpackage2/
    ├── __init__.py
    └── module2.py
```

To import `module1`:
```python
import my_package.subpackage1.module1

my_package.subpackage1.module1.my_function()
```
Or using an alias:
```python
from my_package.subpackage1 import module1 as m1

m1.my_function()
```

### The `dir()` function
The `dir()` function, when called without an argument, returns a list of names in the current local scope. When called with a module as an argument, it returns a list of the names defined in that module.

```python
import math

# print(dir()) # Lists names in the current scope, including 'math'
# print('---')
# print(dir(math)) # Lists all names inside the math module
```

### The `sys.path` variable
`sys.path` is a list of strings that specifies the search paths for modules. When you `import` a module, Python searches through the directories listed in `sys.path`.

```python
import sys

print(sys.path)
# Output is a list of paths, starting with the current script's directory.
```

> **Golden Rule**: You can modify `sys.path` to include custom directories where your modules are located, but it's often better to structure your project as a proper package or manage paths with environment variables like `PYTHONPATH`.

---

## 📐 1.2 The `math` Module
Provides access to mathematical functions.

| Function         | Description                                     | Example                    |
|------------------|-------------------------------------------------|----------------------------|
| `math.ceil(x)`   | Returns the smallest integer >= x (ceiling)     | `math.ceil(4.2)` -> `5`    |
| `math.floor(x)`  | Returns the largest integer <= x (floor)        | `math.floor(4.9)` -> `4`   |
| `math.trunc(x)`  | Truncates the decimal part, returns integer part| `math.trunc(4.9)` -> `4`   |
| `math.factorial(x)`| Returns the factorial of x                      | `math.factorial(5)` -> `120`|
| `math.hypot(x, y)`| Returns `sqrt(x*x + y*y)`                       | `math.hypot(3, 4)` -> `5.0`|
| `math.sqrt(x)`   | Returns the square root of x                    | `math.sqrt(16)` -> `4.0`   |

---

## 🎲 1.3 The `random` Module
Used for generating pseudo-random numbers.

| Function             | Description                                          | Example                               |
|----------------------|------------------------------------------------------|---------------------------------------|
| `random.random()`    | Returns a random float in the range [0.0, 1.0)       | `random.random()` -> `0.71...`        |
| `random.seed(a)`     | Initializes the random number generator for reproducibility | `random.seed(0)`                      |
| `random.choice(seq)` | Returns a random element from a non-empty sequence   | `random.choice(['a', 'b'])` -> `'a'` or `'b'` |
| `random.sample(pop, k)`| Returns a k-length list of unique elements from `pop` | `random.sample(range(10), 3)` -> `[2, 5, 8]` |

---

## 💻 1.4 The `platform` Module
Used to access underlying platform's identifying data.

```python
import platform

print(f"Platform: {platform.platform()}")
print(f"Machine: {platform.machine()}")
print(f"Processor: {platform.processor()}")
print(f"System: {platform.system()}") # 'Windows', 'Linux', 'Java'
print(f"Version: {platform.version()}")
print(f"Python Implementation: {platform.python_implementation()}") # 'CPython', 'Jython'
print(f"Python Version: {platform.python_version_tuple()}") # ('3', '9', '1')
```

---

## 🛠️ 1.5 User-Defined Modules and Packages

### Creating a Module
Any `.py` file can be a module.
`my_module.py`:
```python
# my_module.py
def greet(name):
    print(f"Hello from my_module, {name}!")

PI = 3.14
```
`main.py`:
```python
# main.py
import my_module

my_module.greet("World") # Output: Hello from my_module, World!
print(my_module.PI)      # Output: 3.14
```

### The `__pycache__` directory
When you import a module, Python compiles it into bytecode and stores it in a `.pyc` file inside a `__pycache__` directory. This makes subsequent imports faster. You can safely ignore and delete this directory.

### The `__name__` variable
`__name__` is a special built-in variable.
- If the script is run directly, `__name__` is set to `"__main__"`.
- If the script is imported as a module, `__name__` is set to the module's name (the filename).

This allows you to write code that runs only when the file is executed directly.
`my_module.py`:
```python
# my_module.py
def some_function():
    print("Function in my_module")

if __name__ == "__main__":
    # This code runs only when my_module.py is executed directly
    print("my_module is being run directly.")
else:
    # This code runs when my_module.py is imported
    print("my_module has been imported.")
```

### Public and Private Variables
Python doesn't have strict private variables like Java or C++. By convention:
- `_variable`: A name prefixed with an underscore is treated as non-public. It's a hint to other programmers that it's for internal use. `from module import *` will not import it.
- `__variable`: A name prefixed with two underscores triggers name mangling. It becomes `_ClassName__variable`, making it harder to access from outside the class.

### The `__init__.py` file
This file tells Python that a directory should be treated as a package.
- It can be empty.
- It can also contain initialization code for the package or specify which modules to expose using the `__all__` variable.

### Searching for Modules/Packages
Python's import search path:
1. The directory containing the input script (or the current directory).
2. `PYTHONPATH` (an environment variable).
3. The installation-dependent default directories.
This path is stored in `sys.path`.

---

## 🚨 Exam Traps
1.  **`from module import *` Name Clashes**: Be careful. If you import `*` from two modules that both define a function named `sqrt`, the second import will overwrite the first. The exam might test this.
2.  **`math.trunc()` vs. `math.floor()`**: They behave identically for positive numbers but differently for negative numbers.
    - `math.trunc(-4.9)` is `-4`.
    - `math.floor(-4.9)` is `-5`.
3.  **Circular Imports**: If `moduleA` imports `moduleB` and `moduleB` imports `moduleA`, you'll get an `ImportError`. Be aware of this dependency issue.
4.  **Modifying `sys.path`**: While possible, it's not the standard way. Questions might test your knowledge that `sys.path` is just a regular list and can be modified with methods like `.append()`.
5.  **`__name__ == "__main__"`**: Understand exactly when this block executes. It's a very common topic for questions.
6.  **Relative vs. Absolute Imports**: Within a package, you can use relative imports (e.g., `from . import sibling_module`). The exam might test your understanding of the dot notation. `.` means current package, `..` means parent package.
