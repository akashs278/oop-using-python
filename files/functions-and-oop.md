## Table of Contents
- [Functions / Methods](#%EF%B8%8F-functions--methods)
- [Parameters and Arguments](#parameters-and-arguments)
- [Return Values](#return-values)
- [Recursion](#recursion)
- [Scope](#scope)
  - [Local Variables](#-local-variables)
  - [Global Variables](#-global-variables)
  - [nonlocal Keyword](#-nonlocal-keyword)
- [Lambda Functions](#-lambda-functions)
- [Decorators](#-decorators)
- [Classes and Objects](#-classes-and-objects)
- [__init__ Constructor](#__init__-constructor)
- [self Keyword](#self-keyword)
- [Encapsulation](#-encapsulation)
- [Abstraction](#-abstraction)
- [Inheritance](#-inheritance)
- [Polymorphism](#-polymorphism)
- [Dunder / Magic Methods](#-dunder--magic-methods)
- [Property, staticmethod, classmethod](#-property-staticmethod-classmethod)
- [Method Overloading](#method-overloading)
- [Method Overriding](#method-overriding)

---

## ⚙️ Functions / Methods

A **function** is a named, reusable block of instructions that performs a specific task. In Python, functions are defined using the `def` keyword.

A **method** is a function that belongs to a class.

### Why Use Functions?
- **Reusability** — Write once, use many times.
- **Organization** — Break a large program into smaller, manageable parts.
- **Readability** — Each function has a clear, descriptive name.
- **Maintainability** — Changes only need to be made in one place.

### Defining and Calling a Function

```python
def greet_user(name):
    print(f"Hello, {name}!")

greet_user("Alice")   # Hello, Alice!
greet_user("Bob")     # Hello, Bob!
```

Here:
- `def` is the keyword to define a function.
- `greet_user` is the function name.
- `name` is the parameter.
- The indented block is the function body.

---

## Parameters and Arguments

**Parameters** are the variables listed in a function's definition.
**Arguments** are the actual values passed when the function is called.

### Positional Arguments

```python
def calculate_area(length, width):
    return length * width

area = calculate_area(10, 5)   # 10 → length, 5 → width
print(area)   # 50
```

### Keyword Arguments

Arguments can be passed by name, in any order:

```python
def introduce(name, age, city):
    print(f"{name} is {age} years old from {city}.")

introduce(age=25, city="Delhi", name="Alice")
# Alice is 25 years old from Delhi.
```

### Default Parameters

Parameters can have default values if no argument is provided:

```python
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Alice")               # Hello, Alice!
greet("Bob", "Good morning") # Good morning, Bob!
```

### `*args` — Variable Positional Arguments

Accept any number of positional arguments as a **tuple**:

```python
def calculate_sum(*numbers):
    total = 0
    for num in numbers:
        total += num
    return total

print(calculate_sum(1, 2, 3))         # 6
print(calculate_sum(10, 20, 30, 40))  # 100
```

### `**kwargs` — Variable Keyword Arguments

Accept any number of keyword arguments as a **dictionary**:

```python
def display_info(**details):
    for key, value in details.items():
        print(f"{key}: {value}")

display_info(name="Alice", age=25, city="Mumbai")
# name: Alice
# age: 25
# city: Mumbai
```

### Combining All Parameter Types

```python
def full_example(required, default="default", *args, **kwargs):
    print(f"Required: {required}")
    print(f"Default: {default}")
    print(f"Args: {args}")
    print(f"Kwargs: {kwargs}")

full_example("must", "custom", 1, 2, 3, x=10, y=20)
```

Output:
```
Required: must
Default: custom
Args: (1, 2, 3)
Kwargs: {'x': 10, 'y': 20}
```

### Types of Parameters

| Type                  | Description                                        |
| --------------------- | -------------------------------------------------- |
| **Positional**        | Must be provided in the correct order              |
| **Keyword**           | Passed by name, order-independent                  |
| **Default**           | Have a preset value if no argument is given        |
| **`*args`**           | Accepts any number of positional arguments         |
| **`**kwargs`**        | Accepts any number of keyword arguments            |

---

## Return Values

A **return value** is the result a function sends back to the caller using the `return` statement.

### Returning a Single Value

```python
def square(number):
    return number ** 2

result = square(7)
print(result)   # 49
```

### Returning Multiple Values

Python functions can return multiple values as a **tuple**:

```python
def min_max(numbers):
    return min(numbers), max(numbers)

low, high = min_max([3, 1, 4, 1, 5, 9, 2, 6])
print(f"Min: {low}, Max: {high}")   # Min: 1, Max: 9
```

### Returning Nothing

A function without `return` (or with just `return`) returns `None`:

```python
def print_separator():
    print("-" * 40)

result = print_separator()
print(result)   # None
```

### How It Works
```
Caller calls function
        │
        ▼
Function executes
        │
        ▼
return value ──→ Value sent back to caller
        │
        ▼
Caller uses the returned value
```

---

## Recursion

**Recursion** is a technique where a function **calls itself** to solve a problem by breaking it into smaller, identical sub-problems.

Every recursive function must have:
1. **Base case** — A condition that stops the recursion.
2. **Recursive case** — The function calling itself with a smaller problem.

### Example: Factorial

```python
def factorial(n):
    if n == 0 or n == 1:          # Base case
        return 1
    return n * factorial(n - 1)   # Recursive case

print(factorial(5))   # 120
print(factorial(0))   # 1
```

### How It Works
```
factorial(5)
    │
    ├── 5 * factorial(4)
    │       ├── 4 * factorial(3)
    │       │       ├── 3 * factorial(2)
    │       │       │       ├── 2 * factorial(1)
    │       │       │       │       └── return 1  (base case)
    │       │       │       └── return 2 * 1 = 2
    │       │       └── return 3 * 2 = 6
    │       └── return 4 * 6 = 24
    └── return 5 * 24 = 120
```

### Example: Fibonacci

```python
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

for i in range(8):
    print(fibonacci(i), end=" ")   # 0 1 1 2 3 5 8 13
```

### Recursion vs Loops

| Feature       | Recursion                          | Loops                             |
| ------------- | ---------------------------------- | --------------------------------- |
| Mechanism     | Function calls itself              | Repeats a block                   |
| Termination   | Base case                          | Loop condition becomes false      |
| Memory        | Uses call stack (more memory)      | Less memory                       |
| Readability   | Elegant for tree/divide problems   | Simpler for straightforward tasks |
| Risk          | Stack overflow if no base case     | Infinite loop if condition wrong  |

---

## Scope

**Scope** defines where a variable is accessible in a program.

---

### 📦 Local Variables

A **local variable** is declared inside a function and only accessible within it:

```python
def calculate_total():
    price = 100     # local variable
    tax = 10        # local variable
    total = price + tax
    print(total)    # 110

calculate_total()
# print(price)     # NameError: name 'price' is not defined
```

---

### 🌍 Global Variables

A **global variable** is declared outside all functions and accessible from anywhere:

```python
app_name = "MyApp"   # global variable

def display_info():
    print(app_name)   # accessible

def display_welcome():
    print(f"Welcome to {app_name}")

display_info()      # MyApp
display_welcome()   # Welcome to MyApp
```

### The `global` Keyword

To **modify** a global variable inside a function, use the `global` keyword:

```python
counter = 0

def increment():
    global counter
    counter += 1

increment()
increment()
print(counter)   # 2
```

---

### 🔁 `nonlocal` Keyword

Used inside nested functions to modify a variable from the **enclosing (outer) function**:

```python
def outer():
    count = 0

    def inner():
        nonlocal count
        count += 1
        print(f"Inner count: {count}")

    inner()
    inner()
    print(f"Outer count: {count}")

outer()
```

Output:
```
Inner count: 1
Inner count: 2
Outer count: 2
```

### Scope Resolution (LEGB Rule)

Python searches for variables in this order:

```
L → Local (inside the current function)
E → Enclosing (outer function, for nested functions)
G → Global (module level)
B → Built-in (Python's built-in names like print, len)
```

---

## ⚡ Lambda Functions

**Lambda functions** are small, anonymous functions defined with the `lambda` keyword. They can have any number of arguments but only one expression:

**Syntax:** `lambda arguments: expression`

```python
# Regular function
def add(x, y):
    return x + y

# Equivalent lambda
add = lambda x, y: x + y
print(add(3, 5))   # 8
```

### Common Uses with Built-ins

```python
numbers = [5, 2, 8, 1, 9, 3]

# sort using lambda
sorted_nums = sorted(numbers)
print(sorted_nums)   # [1, 2, 3, 5, 8, 9]

# sort a list of tuples by second element
pairs = [(1, 'b'), (3, 'a'), (2, 'c')]
pairs.sort(key=lambda pair: pair[1])
print(pairs)   # [(3, 'a'), (1, 'b'), (2, 'c')]

# filter — keep only even numbers
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)   # [2, 8]

# map — square each number
squares = list(map(lambda x: x ** 2, numbers))
print(squares)   # [25, 4, 64, 1, 81, 9]
```

---

## 🎨 Decorators

A **decorator** is a function that wraps another function to extend or modify its behavior **without changing its source code**.

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("Before the function runs")
        result = func(*args, **kwargs)
        print("After the function runs")
        return result
    return wrapper

@my_decorator
def say_hello(name):
    print(f"Hello, {name}!")

say_hello("Alice")
```

Output:
```
Before the function runs
Hello, Alice!
After the function runs
```

### Practical Example: Timing Decorator

```python
import time
from functools import wraps

def timer(func):
    @wraps(func)   # preserves the original function's metadata
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} ran in {end - start:.4f}s")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(0.1)
    return "done"

print(slow_function())
```

---

## 🏛️ Classes and Objects

A **class** is a blueprint that defines the structure and behavior of something. An **object** is a specific instance created from a class.

### Analogy
Think of a class as a **cookie cutter** and objects as the **cookies** made from it.

```python
class Car:
    # Class attribute (shared by all instances)
    vehicle_type = "Automobile"

    def start_engine(self):
        print(f"{self.brand} engine started.")

    def accelerate(self, amount):
        self.speed += amount
        print(f"Speed is now {self.speed} km/h")

# Creating objects
my_car = Car()
my_car.brand = "Sedan"
my_car.speed = 0

my_car.start_engine()    # Sedan engine started.
my_car.accelerate(30)    # Speed is now 30 km/h
```

---

## `__init__` Constructor

The `__init__` method is Python's **constructor** — it's called automatically when a new object is created, used to initialize attributes:

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age
        self.grade = "Not Assigned"   # default value

    def display_info(self):
        print(f"{self.name}, Age: {self.age}, Grade: {self.grade}")

student1 = Student("Alice", 20)
student2 = Student("Bob", 22)

student1.display_info()   # Alice, Age: 20, Grade: Not Assigned
student2.display_info()   # Bob, Age: 22, Grade: Not Assigned

student1.grade = "A"
student1.display_info()   # Alice, Age: 20, Grade: A
```

### `self` Keyword

`self` refers to the **current instance** of the class. It is always the first parameter of instance methods, but you don't pass it when calling — Python does it automatically:

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius   # self.radius is the instance attribute

    def area(self):
        return 3.14159 * self.radius ** 2

c1 = Circle(5)
c2 = Circle(10)
print(c1.area())   # 78.53...
print(c2.area())   # 314.15...
```

---

## 🔒 Encapsulation

**Encapsulation** bundles data and the methods that operate on it inside a class, and restricts direct access to internal data.

### Access Modifiers in Python

| Modifier   | Syntax       | Meaning                                               |
| ---------- | ------------ | ----------------------------------------------------- |
| Public     | `name`       | Accessible from anywhere                              |
| Protected  | `_name`      | Convention: internal use, accessible but discouraged  |
| Private    | `__name`     | Name-mangled: not directly accessible outside class   |

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner           # public
        self._account_type = "Savings"  # protected
        self.__balance = balance     # private (name-mangled to _BankAccount__balance)

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
            print(f"Deposited ₹{amount}. New balance: ₹{self.__balance}")
        else:
            print("Invalid deposit amount.")

    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
            print(f"Withdrawn ₹{amount}. Remaining: ₹{self.__balance}")
        else:
            print("Insufficient funds or invalid amount.")

    def get_balance(self):
        return self.__balance   # controlled read access

account = BankAccount("Alice", 1000)
account.deposit(500)
account.withdraw(200)
print(account.get_balance())   # 1300

# print(account.__balance)   # AttributeError!
# Access via name mangling (not recommended):
# print(account._BankAccount__balance)
```

Output:
```
Deposited ₹500. New balance: ₹1500
Withdrawn ₹200. Remaining: ₹1300
1300
```

---

## 🎭 Abstraction

**Abstraction** hides complex internal details and exposes only the essential interface. Python achieves abstraction using the `abc` module:

```python
from abc import ABC, abstractmethod

class Shape(ABC):                # Abstract Base Class
    @abstractmethod
    def area(self):              # Abstract method — must be implemented by subclasses
        pass

    @abstractmethod
    def perimeter(self):
        pass

    def describe(self):          # Concrete method — shared by all subclasses
        print(f"I am a {self.__class__.__name__}")

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14159 * self.radius ** 2

    def perimeter(self):
        return 2 * 3.14159 * self.radius

class Rectangle(Shape):
    def __init__(self, length, width):
        self.length = length
        self.width = width

    def area(self):
        return self.length * self.width

    def perimeter(self):
        return 2 * (self.length + self.width)

# shape = Shape()   # TypeError: Can't instantiate abstract class

c = Circle(7)
r = Rectangle(4, 6)

c.describe()
print(f"Area: {c.area():.2f}, Perimeter: {c.perimeter():.2f}")

r.describe()
print(f"Area: {r.area():.2f}, Perimeter: {r.perimeter():.2f}")
```

Output:
```
I am a Circle
Area: 153.94, Perimeter: 43.98
I am a Rectangle
Area: 24.00, Perimeter: 20.00
```

---

## 🧬 Inheritance

**Inheritance** allows a class to acquire attributes and methods from another class.

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def make_sound(self):
        print(f"{self.name} makes a sound.")

    def eat(self):
        print(f"{self.name} is eating.")

class Dog(Animal):                     # Dog inherits from Animal
    def __init__(self, name, breed):
        super().__init__(name)         # call Animal's __init__
        self.breed = breed

    def make_sound(self):              # override parent method
        print(f"{self.name} says: Woof!")

    def fetch(self):
        print(f"{self.name} is fetching the ball.")

class Cat(Animal):
    def make_sound(self):
        print(f"{self.name} says: Meow!")

dog = Dog("Buddy", "Labrador")
cat = Cat("Whiskers")

dog.make_sound()   # Buddy says: Woof!
dog.eat()          # Buddy is eating.  ← inherited
dog.fetch()        # Buddy is fetching the ball.

cat.make_sound()   # Whiskers says: Meow!
cat.eat()          # Whiskers is eating.  ← inherited
```

### Multiple Inheritance

Python supports inheriting from multiple classes:

```python
class Flyable:
    def fly(self):
        print(f"{self.name} is flying.")

class Swimmable:
    def swim(self):
        print(f"{self.name} is swimming.")

class Duck(Animal, Flyable, Swimmable):
    def make_sound(self):
        print(f"{self.name} says: Quack!")

duck = Duck("Donald")
duck.make_sound()   # Donald says: Quack!
duck.fly()          # Donald is flying.
duck.swim()         # Donald is swimming.
```

### Method Resolution Order (MRO)

Python uses the **C3 linearization** algorithm to determine method lookup order:

```python
print(Duck.__mro__)
# (<class 'Duck'>, <class 'Animal'>, <class 'Flyable'>, <class 'Swimmable'>, <class 'object'>)
```

### Types of Inheritance

| Type              | Description                                          |
| ----------------- | ---------------------------------------------------- |
| **Single**        | One child inherits from one parent                   |
| **Multilevel**    | Child → Parent → Grandparent chain                   |
| **Hierarchical**  | Multiple children from one parent                    |
| **Multiple**      | One child inherits from multiple parents             |
| **Hybrid**        | Combination of above types                           |

---

## 🦆 Polymorphism

**Polymorphism** means "many forms." Python uses **duck typing** — if an object has the right methods, it can be used regardless of its type.

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius
    def area(self):
        return 3.14159 * self.radius ** 2

class Rectangle:
    def __init__(self, length, width):
        self.length = length
        self.width = width
    def area(self):
        return self.length * self.width

class Triangle:
    def __init__(self, base, height):
        self.base = base
        self.height = height
    def area(self):
        return 0.5 * self.base * self.height

# Polymorphic behavior — same call, different results
shapes = [Circle(5), Rectangle(4, 6), Triangle(3, 8)]

for shape in shapes:
    print(f"{shape.__class__.__name__}: area = {shape.area():.2f}")
```

Output:
```
Circle: area = 78.54
Rectangle: area = 24.00
Triangle: area = 12.00
```

---

## 🔮 Dunder / Magic Methods

**Dunder (double underscore) methods** let you define how objects behave with Python's built-in operations:

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"Vector({self.x}, {self.y})"   # for print()

    def __repr__(self):
        return f"Vector(x={self.x}, y={self.y})"  # for repr()

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __sub__(self, other):
        return Vector(self.x - other.x, self.y - other.y)

    def __mul__(self, scalar):
        return Vector(self.x * scalar, self.y * scalar)

    def __len__(self):
        return 2   # a 2D vector has 2 components

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

v1 = Vector(3, 4)
v2 = Vector(1, 2)

print(v1)           # Vector(3, 4)
print(v1 + v2)      # Vector(4, 6)
print(v1 - v2)      # Vector(2, 2)
print(v1 * 3)       # Vector(9, 12)
print(len(v1))      # 2
print(v1 == v2)     # False
```

### Common Dunder Methods

| Method       | Triggered by      | Description                         |
| ------------ | ----------------- | ----------------------------------- |
| `__init__`   | `Class()`         | Constructor                         |
| `__str__`    | `print()`, `str()`| Human-readable string representation|
| `__repr__`   | `repr()`          | Developer string representation     |
| `__len__`    | `len()`           | Length of object                    |
| `__add__`    | `+`               | Addition operator                   |
| `__sub__`    | `-`               | Subtraction operator                |
| `__mul__`    | `*`               | Multiplication operator             |
| `__eq__`     | `==`              | Equality comparison                 |
| `__lt__`     | `<`               | Less-than comparison                |
| `__contains__`| `in`             | Membership test                     |
| `__iter__`   | `for ... in`      | Make object iterable                |
| `__enter__`  | `with` statement  | Context manager entry               |
| `__exit__`   | `with` statement  | Context manager exit                |

---

## 🏷️ `@property`, `@staticmethod`, `@classmethod`

### `@property`

Creates a managed attribute with getter, setter, and deleter:

```python
class Temperature:
    def __init__(self, celsius=0):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature below absolute zero!")
        self._celsius = value

    @property
    def fahrenheit(self):
        return self._celsius * 9/5 + 32

t = Temperature(25)
print(t.celsius)      # 25
print(t.fahrenheit)   # 77.0

t.celsius = 100
print(t.fahrenheit)   # 212.0

# t.celsius = -300    # ValueError!
```

### `@staticmethod`

A method that doesn't receive `self` or `cls` — acts like a regular function, but lives in the class's namespace:

```python
class MathUtils:
    @staticmethod
    def is_prime(n):
        if n < 2:
            return False
        for i in range(2, int(n**0.5) + 1):
            if n % i == 0:
                return False
        return True

print(MathUtils.is_prime(17))   # True
print(MathUtils.is_prime(10))   # False
```

### `@classmethod`

Receives the **class** (`cls`) as the first argument instead of the instance. Often used as alternative constructors:

```python
class Date:
    def __init__(self, year, month, day):
        self.year = year
        self.month = month
        self.day = day

    @classmethod
    def from_string(cls, date_string):
        year, month, day = map(int, date_string.split("-"))
        return cls(year, month, day)   # creates a new Date instance

    def __str__(self):
        return f"{self.year}-{self.month:02d}-{self.day:02d}"

d1 = Date(2026, 8, 5)
d2 = Date.from_string("2026-12-25")

print(d1)   # 2026-08-05
print(d2)   # 2026-12-25
```

---

## Method Overloading

Python does **not support traditional method overloading** (multiple methods with the same name and different signatures). Instead, use default arguments or `*args`:

```python
class Calculator:
    def add(self, *args):
        return sum(args)

calc = Calculator()
print(calc.add(1, 2))          # 3
print(calc.add(1, 2, 3))       # 6
print(calc.add(10, 20, 30, 40)) # 100
```

---

## Method Overriding

**Method overriding** happens when a child class redefines a method already defined in the parent class:

```python
class Animal:
    def speak(self):
        print("Animal makes a generic sound.")

class Dog(Animal):
    def speak(self):              # overrides Animal.speak
        print("Dog says: Woof!")

class Cat(Animal):
    def speak(self):              # overrides Animal.speak
        print("Cat says: Meow!")

class GoldenRetriever(Dog):
    def speak(self):
        super().speak()           # call parent's speak first
        print("(tail wagging)")

animals = [Animal(), Dog(), Cat(), GoldenRetriever()]
for animal in animals:
    animal.speak()
    print()
```

Output:
```
Animal makes a generic sound.

Dog says: Woof!

Cat says: Meow!

Dog says: Woof!
(tail wagging)
```

---

> **📝 Note:** All code examples in this file use **Python 3.10+** syntax. The `abc` module requires Python 3.4+. All other constructs are compatible with Python 3.6+.
