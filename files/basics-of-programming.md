## Table of Contents
- [Introduction to Python](#-introduction-to-python)
- [What is a Program?](#-what-is-a-program)
- [Python Syntax & Indentation](#-python-syntax--indentation)
- [Keywords](#-keywords)
- [Identifiers](#-identifiers)
- [Variables](#-variables)
- [Constants](#-constants)
- [Data Types](#-data-types)
- [Type Casting / Type Conversion](#-type-casting--type-conversion)
- [Comments](#-comments)
- [Input and Output (I/O)](#-input-and-output-io)
- [Operators](#-operators)

---

## 🌟 Introduction to Python

**Python** is a high-level, interpreted, general-purpose programming language created by **Guido van Rossum** and first released in 1991. It is designed with a philosophy that emphasizes **code readability** and **simplicity**.

### Key characteristics of Python:

| Feature               | Description                                                     |
| --------------------- | --------------------------------------------------------------- |
| **Interpreted**       | Code is executed line-by-line, no separate compile step needed  |
| **Dynamically Typed** | Variable types are determined at runtime, not declared upfront  |
| **Indentation-based** | Code blocks are defined by indentation, not curly braces        |
| **Multi-paradigm**    | Supports procedural, object-oriented, and functional styles     |
| **Batteries included**| Huge standard library for common tasks                          |

> Python's design philosophy is captured in **PEP 20** — "The Zen of Python": *Beautiful is better than ugly. Explicit is better than implicit. Simple is better than complex.*

---

## 📄 What is a Program?

A **program** is a set of instructions written in a specific order that tells a computer how to perform a task or solve a problem.

> A Python program that calculates the average of three numbers:

```python
# Take three numbers as input
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))
num3 = float(input("Enter third number: "))

# Calculate the average
average = (num1 + num2 + num3) / 3

# Display the result
print(f"The average is: {average}")
```

Output (example):
```
Enter first number: 10
Enter second number: 20
Enter third number: 30
The average is: 20.0
```

---

**Programming** is the process of designing, writing, testing, and maintaining instructions that a computer can execute.

> **Problem:** Find whether a number is even or odd.

```python
number = int(input("Enter a number: "))

if number % 2 == 0:
    print(f"{number} is Even")
else:
    print(f"{number} is Odd")
```

---

## 🔤 Python Syntax & Indentation

**Syntax** refers to the rules that define how valid Python code must be written.

The most distinctive feature of Python syntax is **indentation** — Python uses whitespace (spaces or tabs) to define code blocks, instead of curly braces `{}`.

### General Rules

```python
# Correct: consistent indentation (4 spaces recommended)
if True:
    print("This is inside the if block")
    print("So is this")

print("This is outside the if block")
```

```python
# Incorrect: inconsistent indentation causes IndentationError
if True:
    print("Line 1")
  print("Line 2")  # IndentationError!
```

### Python Statements

Each statement is typically written on its own line:

```python
name = "Alice"       # assignment statement
print(name)          # function call statement
x = 10 + 5           # expression statement
```

For long statements, use a backslash `\` or wrap in parentheses:

```python
# Using backslash
total = 10 + 20 + \
        30 + 40

# Using parentheses (preferred)
total = (10 + 20 +
         30 + 40)
```

> **Note:** Python is **case-sensitive**. `Name`, `name`, and `NAME` are three different identifiers.

---

## 🔑 Keywords

**Keywords** are reserved words that have a predefined meaning in Python. They **cannot** be used as identifiers.

Python 3 keywords:

```
False     None      True      and       as
assert    async     await     break     class
continue  def       del       elif      else
except    finally   for       from      global
if        import    in        is        lambda
nonlocal  not       or        pass      raise
return    try       while     with      yield
```

To see all keywords in Python:

```python
import keyword
print(keyword.kwlist)
```

---

## 🏷️ Identifiers

**Identifiers** are names used to identify variables, functions, classes, modules, or other objects.

### Examples
```python
student_name = "Alice"
total_amount = 1500.75
calculate_result = True
Employee = object()
```

### Naming Rules for Identifiers

| Rule                                       | Description                                         |
| ------------------------------------------ | --------------------------------------------------- |
| Start with a letter or underscore `_`      | `_name`, `name` are valid; `1name` is not           |
| Followed by letters, digits, underscores   | `student_1`, `total_2024` are valid                 |
| Case-sensitive                             | `count`, `Count`, `COUNT` are three different names |
| Cannot be a keyword                        | `for`, `while`, `class` cannot be used as names     |
| No special characters                      | `$`, `@`, `-` are not allowed                       |

### Python Naming Conventions (PEP 8)

| Type              | Convention         | Example                    |
| ----------------- | ------------------ | -------------------------- |
| Variables          | `snake_case`       | `student_name`, `total_price` |
| Functions          | `snake_case`       | `calculate_area()`, `get_name()` |
| Constants          | `UPPER_SNAKE_CASE` | `MAX_SIZE`, `PI`           |
| Classes            | `PascalCase`       | `BankAccount`, `StudentRecord` |
| Private attributes | `_single_underscore` | `_internal_value`        |
| Name-mangled       | `__double_underscore` | `__secret_data`         |

✅ **Good identifiers:**
```python
total_marks = 95
user_age = 22
calculate_salary = True
```

❌ **Poor identifiers:**
```python
x = 95          # not descriptive
123name = "hi"  # SyntaxError
total amount = 0 # SyntaxError (spaces not allowed)
```

---

## 📦 Variables

A **variable** is a named reference to a value stored in memory. In Python, variables are **dynamically typed** — you do not declare a type; Python infers it automatically.

```python
age = 20          # int
name = "Alex"     # str
price = 19.99     # float
is_active = True  # bool
data = None       # NoneType
```

### Variable Reassignment

A variable can be reassigned to a completely different type:

```python
x = 10        # x is int
print(x)      # 10

x = "hello"   # x is now str
print(x)      # hello
```

### Multiple Assignment

```python
# Assign the same value to multiple variables
a = b = c = 0

# Assign different values at once (tuple unpacking)
x, y, z = 1, 2, 3

# Swap values without a temp variable
x, y = y, x
```

### Checking a Variable's Type

```python
age = 25
print(type(age))      # <class 'int'>

name = "Alice"
print(type(name))     # <class 'str'>
```

---

## 🔒 Constants

A **constant** is a value that should not change during program execution. Python does **not have built-in constants**, but the convention from **PEP 8** is to name them in `UPPER_SNAKE_CASE`.

```python
# Constants defined at module level
PI = 3.14159
MAX_SPEED = 300
GRAVITY = 9.8
APP_NAME = "MyApp"
```

> **Note:** Python does not enforce immutability for these — it is purely a naming convention to signal to other developers "do not modify this."

For true immutability, use `typing.Final` (Python 3.8+):

```python
from typing import Final

MAX_SIZE: Final = 100
PI: Final[float] = 3.14159
```

---

## 🗂️ Data Types

**Data types** define the type of data a variable can hold. Python has several built-in data types:

| Category     | Type       | Example                      | Description                        |
| ------------ | ---------- | ---------------------------- | ---------------------------------- |
| **Numeric**  | `int`      | `10`, `-5`, `0`              | Whole numbers                      |
| **Numeric**  | `float`    | `3.14`, `-0.5`, `2.0`        | Decimal numbers                    |
| **Numeric**  | `complex`  | `3+2j`                       | Complex numbers                    |
| **Text**     | `str`      | `"hello"`, `'world'`         | Sequence of characters             |
| **Boolean**  | `bool`     | `True`, `False`              | Logical values                     |
| **None**     | `NoneType` | `None`                       | Represents absence of a value      |
| **Sequence** | `list`     | `[1, 2, 3]`                  | Ordered, mutable collection        |
| **Sequence** | `tuple`    | `(1, 2, 3)`                  | Ordered, immutable collection      |
| **Mapping**  | `dict`     | `{"a": 1, "b": 2}`           | Key-value pairs                    |
| **Set**      | `set`      | `{1, 2, 3}`                  | Unordered, unique values           |

### Numeric Types

```python
# int — whole numbers, unlimited precision
population = 8_000_000_000   # underscores for readability
negative = -42
binary = 0b1010              # binary literal = 10
hexadecimal = 0xFF           # hex literal = 255

# float — decimal numbers (IEEE 754 double precision)
price = 19.99
scientific = 1.5e3           # 1500.0

# complex
z = 3 + 4j
print(z.real, z.imag)        # 3.0  4.0
```

### String Type

```python
single = 'Hello'
double = "World"
triple = """This is a
multi-line string"""

# f-strings (Python 3.6+) — preferred way to format strings
name = "Alice"
age = 30
print(f"Name: {name}, Age: {age}")   # Name: Alice, Age: 30
```

### Boolean Type

```python
is_logged_in = True
has_permission = False

# Booleans are subclass of int in Python
print(int(True))   # 1
print(int(False))  # 0
```

### NoneType

```python
result = None     # represents "no value" or "empty"
print(result)     # None
print(type(result))  # <class 'NoneType'>
```

---

## 🔄 Type Casting / Type Conversion

**Type casting** is the process of converting a value from one data type to another.

### Implicit Conversion (Automatic)

Python automatically converts types when needed to avoid data loss:

```python
x = 10       # int
y = 3.14     # float
result = x + y
print(result)        # 13.14 (int promoted to float automatically)
print(type(result))  # <class 'float'>
```

### Explicit Conversion (Manual)

Use built-in functions to explicitly convert types:

```python
# str to int
age_str = "25"
age_int = int(age_str)
print(age_int + 5)      # 30

# int to float
count = 10
count_float = float(count)
print(count_float)       # 10.0

# float to int (truncates decimal part)
price = 19.99
price_int = int(price)
print(price_int)         # 19

# number to str
score = 95
score_str = str(score)
print("Score: " + score_str)  # Score: 95

# str to list
word = "hello"
letters = list(word)
print(letters)           # ['h', 'e', 'l', 'l', 'o']

# int to bool
print(bool(0))           # False
print(bool(1))           # True
print(bool(-5))          # True (any non-zero is True)
```

### Common Conversion Functions

| Function  | Converts to | Example                       |
| --------- | ----------- | ----------------------------- |
| `int()`   | Integer     | `int("42")` → `42`           |
| `float()` | Float       | `float("3.14")` → `3.14`     |
| `str()`   | String      | `str(100)` → `"100"`         |
| `bool()`  | Boolean     | `bool(0)` → `False`          |
| `list()`  | List        | `list("abc")` → `['a','b','c']`|
| `tuple()` | Tuple       | `tuple([1,2,3])` → `(1,2,3)` |
| `set()`   | Set         | `set([1,1,2,3])` → `{1,2,3}` |

---

## 💬 Comments

**Comments** are explanatory notes written inside a program. Python **ignores** comments during execution.

### Single-Line Comments

Use the `#` symbol:

```python
# This is a single-line comment
age = 25  # This comment is at the end of a line

# Calculate the area of a rectangle
length = 10
width = 5
area = length * width
```

### Multi-Line Comments

Python has no official multi-line comment syntax. Use multiple `#` lines or a multi-line string:

```python
# This is a multi-line comment
# using the hash symbol
# on each line

"""
This is a multi-line string
often used as a block comment
though technically it's just an unused string literal
"""
```

### Docstrings (Documentation Strings)

**Docstrings** are special strings used to document modules, functions, classes, and methods. They are accessible at runtime via `__doc__`:

```python
def calculate_area(length, width):
    """
    Calculate the area of a rectangle.

    Args:
        length (float): The length of the rectangle.
        width (float): The width of the rectangle.

    Returns:
        float: The area of the rectangle.
    """
    return length * width

# Access the docstring
print(calculate_area.__doc__)
```

### Uses of Comments

- Explain complex logic
- Improve readability
- Provide documentation
- Temporarily disable code during debugging

```python
# TODO: Add input validation here
# result = old_calculation()   ← temporarily disabled
result = new_calculation()
```

---

## 📥 Input and Output (I/O)

### Output — `print()`

The `print()` function displays output to the console:

```python
# Basic output
print("Hello, World!")

# Multiple values (separated by space by default)
print("Name:", "Alice", "Age:", 25)

# Custom separator
print("2026", "08", "05", sep="-")   # 2026-08-05

# Custom end character (default is newline \n)
print("Hello", end=" ")
print("World")                        # Hello World

# f-string formatting
name = "Bob"
score = 98.5
print(f"{name} scored {score:.1f}%")  # Bob scored 98.5%
```

### Input — `input()`

The `input()` function reads a line from the user as a **string**:

```python
name = input("Enter your name: ")
print(f"Hello, {name}!")
```

> **Important:** `input()` always returns a `str`. Convert it if you need a number:

```python
age = int(input("Enter your age: "))
print(f"In 10 years, you will be {age + 10} years old.")

price = float(input("Enter the price: "))
tax = price * 0.18
print(f"Tax amount: {tax:.2f}")
```

### Input & Output Example

```python
# Input
length = float(input("Enter length: "))
width = float(input("Enter width: "))

# Processing
area = length * width
perimeter = 2 * (length + width)

# Output
print(f"Area      : {area:.2f}")
print(f"Perimeter : {perimeter:.2f}")
```

Output:
```
Enter length: 8
Enter width: 5
Area      : 40.00
Perimeter : 26.00
```

---

## ➕ Operators

**Operators** are symbols or keywords used to perform operations on values and variables.

### Arithmetic Operators

Used to perform mathematical calculations:

| Operation      | Symbol | Example        | Result |
| -------------- | ------ | -------------- | ------ |
| Addition       | `+`    | `10 + 5`       | `15`   |
| Subtraction    | `-`    | `10 - 5`       | `5`    |
| Multiplication | `*`    | `10 * 5`       | `50`   |
| Division       | `/`    | `10 / 4`       | `2.5`  |
| Floor Division | `//`   | `10 // 4`      | `2`    |
| Modulus        | `%`    | `10 % 3`       | `1`    |
| Exponentiation | `**`   | `2 ** 8`       | `256`  |

```python
a, b = 17, 5
print(a + b)    # 22
print(a - b)    # 12
print(a * b)    # 85
print(a / b)    # 3.4
print(a // b)   # 3   ← floor division
print(a % b)    # 2   ← remainder
print(a ** b)   # 1419857  ← 17^5
```

### Assignment Operators

Used to assign or update values:

```python
x = 10          # assign 10 to x
x += 5          # x = x + 5  →  15
x -= 3          # x = x - 3  →  12
x *= 2          # x = x * 2  →  24
x /= 4          # x = x / 4  →  6.0
x //= 2         # x = x // 2 →  3.0
x %= 2          # x = x % 2  →  1.0
x **= 3         # x = x ** 3 →  1.0
```

### Comparison Operators

Return `True` or `False`:

| Operator              | Example    | Result  |
| --------------------- | ---------- | ------- |
| Equal to `==`         | `5 == 5`   | `True`  |
| Not equal to `!=`     | `5 != 3`   | `True`  |
| Greater than `>`      | `10 > 5`   | `True`  |
| Less than `<`         | `3 < 7`    | `True`  |
| Greater or equal `>=` | `5 >= 5`   | `True`  |
| Less or equal `<=`    | `3 <= 4`   | `True`  |

```python
age = 20
print(age >= 18)     # True
print(age == 21)     # False
```

### Logical Operators

Combine or modify conditions:

| Operator | Description                               | Example                       |
| -------- | ----------------------------------------- | ----------------------------- |
| `and`    | True if **both** conditions are true      | `age > 18 and has_id == True` |
| `or`     | True if **at least one** condition is true| `is_student or age < 25`      |
| `not`    | Reverses the condition                    | `not is_expired`              |

```python
age = 22
has_id = True

if age >= 18 and has_id:
    print("Access granted")

if age < 18 or not has_id:
    print("Access denied")
```

### Bitwise Operators

Operate on binary representations of integers:

| Operator     | Symbol | Example       | Result |
| ------------ | ------ | ------------- | ------ |
| AND          | `&`    | `5 & 3`       | `1`    |
| OR           | `\|`   | `5 \| 3`      | `7`    |
| XOR          | `^`    | `5 ^ 3`       | `6`    |
| NOT          | `~`    | `~5`          | `-6`   |
| Left Shift   | `<<`   | `5 << 1`      | `10`   |
| Right Shift  | `>>`   | `5 >> 1`      | `2`    |

```python
a = 0b1010    # 10 in decimal
b = 0b1100    # 12 in decimal

print(a & b)   # 8  (0b1000)
print(a | b)   # 14 (0b1110)
print(a ^ b)   # 6  (0b0110)
print(a << 1)  # 20 (0b10100)
print(a >> 1)  # 5  (0b0101)
```

### Membership Operators

Check if a value exists in a sequence:

```python
fruits = ["apple", "banana", "cherry"]

print("apple" in fruits)      # True
print("mango" not in fruits)  # True

text = "Hello, World!"
print("World" in text)        # True
```

### Identity Operators

Check if two variables refer to the **same object** in memory:

```python
a = [1, 2, 3]
b = a           # b points to the same list as a
c = [1, 2, 3]   # c is a different object with the same values

print(a is b)   # True  (same object)
print(a is c)   # False (different objects, even though equal)
print(a == c)   # True  (same values)
print(a is not c)  # True
```

> **Note:** Use `==` to compare **values**, and `is` to compare **identity** (memory address).

---

> **📝 Note:** All code examples in this file are written in **Python 3.10+** and can be run directly in any standard Python environment. Concepts are explained in a Python-specific context with practical, runnable examples.
