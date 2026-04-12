# 4. Object-Oriented Programming
✏️ Covered topics in this section:
- The Object-Oriented approach (class, object, property, method, encapsulation)
- Instance vs. class variables and the `__dict__` property
- Name mangling for private components
- Methods and the `self` parameter
- Introspection with `hasattr()`, `__name__`, `__module__`, `__bases__`
- Inheritance (single, multiple, `isinstance()`, overriding, `super()`)
- Polymorphism and overriding the `__str__()` method
- Understanding Method Resolution Order (MRO) and the diamond problem
- Constructors (`__init__`)

---

## 🏛️ 4.1 The Object-Oriented Approach
Object-Oriented Programming (OOP) is a paradigm based on the concept of "objects", which can contain data (attributes) and code (methods).

- **Class**: A blueprint for creating objects.
- **Object (Instance)**: An instance of a class.
- **Attribute**: A variable that belongs to an object (instance variable) or a class (class variable).
- **Method**: A function that belongs to a class.
- **Encapsulation**: Bundling data and methods that operate on the data within a single unit (a class). It restricts direct access to some of an object's components.

```python
class Dog:
    # This is a class attribute
    species = "Canis familiaris"

    # The constructor method
    def __init__(self, name, age):
        # These are instance attributes
        self.name = name
        self.age = age

    # This is an instance method
    def bark(self):
        return "Woof!"

# Creating objects (instances) of the Dog class
dog1 = Dog("Buddy", 3)
dog2 = Dog("Lucy", 5)

print(f"{dog1.name} is a {dog1.species}") # Output: Buddy is a Canis familiaris
print(dog2.bark()) # Output: Woof!
```

---

## 📦 4.2 Class and Object Properties

### Instance vs. Class Variables
- **Class Variable**: Shared by all instances of a class. Defined directly inside the class.
- **Instance Variable**: Specific to each instance. Defined inside the `__init__` method using `self`.

```python
class Car:
    wheels = 4 # Class variable

    def __init__(self, color):
        self.color = color # Instance variable

c1 = Car("Red")
c2 = Car("Blue")

print(c1.wheels, c2.wheels, Car.wheels) # Output: 4 4 4
Car.wheels = 3 # Change the class variable
print(c1.wheels, c2.wheels, Car.wheels) # Output: 3 3 3
```

### The `__dict__` Property
`__dict__` is a dictionary that contains the namespace of an object or class.
- For an **object**, it contains its instance attributes.
- For a **class**, it contains its class attributes and methods.

```python
print(dog1.__dict__) # Output: {'name': 'Buddy', 'age': 3}
# print(Dog.__dict__) # Shows class attributes and methods
```

### Private Components and Name Mangling
A single underscore (`_`) is a convention for internal use. A double underscore (`__`) at the beginning of an attribute name triggers **name mangling**.

```python
class MyClass:
    def __init__(self):
        self.public = "Public"
        self._internal = "Internal"
        self.__private = "Private"

m = MyClass()
print(m.public) # OK
print(m._internal) # OK, but by convention shouldn't be touched
# print(m.__private) # AttributeError!

# The name has been mangled to _ClassName__private
print(m._MyClass__private) # Output: Private
```

---

## 🛠️ 4.3 Methods and the `self` Parameter
The `self` parameter is a reference to the current instance of the class. It is the first argument of any instance method. You don't pass it when you call the method; Python does it for you.

---

## 🔍 4.4 Discovering Class Structure (Introspection)
Introspection is the ability to examine the type or properties of an object at runtime.

- `hasattr(object, name)`: Checks if an object has an attribute with the given name.
- `__name__`: The name of the class, function, or module.
- `__module__`: The name of the module in which the class was defined.
- `__bases__`: A tuple containing the base classes of a class.

```python
class Parent: pass
class Child(Parent): pass

c = Child()
print(hasattr(c, 'name')) # False
print(Child.__name__)     # Output: Child
print(Child.__module__)   # Output: __main__ (or the module name)
print(Child.__bases__)    # Output: (<class '__main__.Parent'>,)
```

---

## 🧬 4.5 Inheritance
Inheritance allows a class (subclass/child) to inherit attributes and methods from another class (superclass/parent).

### Single and Multiple Inheritance
- **Single**: A class inherits from one superclass.
- **Multiple**: A class inherits from multiple superclasses.

```python
class A: pass
class B: pass
class C(A, B): pass # Multiple inheritance
```

### The `isinstance()` Function
`isinstance(object, classinfo)` checks if an object is an instance of a class or a subclass thereof.

```python
print(isinstance(c, Child))  # True
print(isinstance(c, Parent)) # True
print(isinstance(c, A))      # False (if C(A,B) example)
```

### Overriding and `super()`
Subclasses can override methods of their superclass. The `super()` function lets you call the superclass's version of the method.

```python
class Animal:
    def speak(self):
        return "Some sound"

class Cat(Animal):
    def speak(self):
        # Call the parent method first
        base_sound = super().speak()
        return f"{base_sound}, and specifically Meow!"

cat = Cat()
print(cat.speak()) # Output: Some sound, and specifically Meow!
```

### Polymorphism
Polymorphism means "many forms". It's the ability of different classes to be treated as instances of the same class through a common interface (like a method name).

### Method Resolution Order (MRO) and Diamonds
When a class inherits from multiple classes, Python uses the C3 linearization algorithm to determine the order in which to search for methods (MRO). This is crucial in the "diamond problem".

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass

# D -> B -> C -> A -> object
print(D.mro()) # or D.__mro__
```

---

## 🏗️ 4.6 Constructors (`__init__`)
The `__init__` method is the constructor. It's called automatically when a new instance of a class is created. Its job is to initialize the instance's attributes.

---

## 🚨 Exam Traps
1.  **Instance vs. Class Variables**: A very common trap. Modifying an instance variable only affects that instance. Modifying a class variable affects all instances *unless* an instance has its own variable of the same name.
2.  **`self`**: Forgetting `self` when defining or calling methods from within the class is a common mistake.
3.  **`__init__` is not a constructor**: Technically, `__new__` is the constructor (it creates the object), and `__init__` is the initializer. But for the PCAP, you mainly need to know `__init__`'s role.
4.  **Name Mangling**: Remember the format `_ClassName__attributeName`. The exam will test if you know how to access (or that you can't directly access) mangled names.
5.  **`super()`**: `super()` with no arguments works inside methods. `super(ClassName, self)` is an older form. Know that `super()` allows you to call the method from the next class in the MRO.
6.  **MRO**: Understand the basics of how the MRO is determined in a multiple inheritance scenario, especially the diamond shape. You might be asked to predict the output of a method call.
