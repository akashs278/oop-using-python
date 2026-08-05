## Table of Contents
- [Types of Errors](#-types-of-errors)
- [Exception Handling](#-exception-handling)
  - [try / except](#try--except)
  - [else](#else-clause)
  - [finally](#finally-clause)
  - [raise](#raise)
- [Built-in Exception Types](#-built-in-exception-types)
- [Custom Exceptions](#-custom-exceptions)
- [Context Managers (with statement)](#-context-managers-with-statement)

---

## ⚠️ Types of Errors

Python errors fall into three broad categories:

| Category            | Description                                               | Detected When      |
| ------------------- | --------------------------------------------------------- | -------------------|
| **Syntax Error**    | Code violates Python grammar rules                        | At parse time      |
| **Runtime Error**   | Code is syntactically valid but fails during execution    | During execution   |
| **Logical Error**   | Code runs without error but produces the wrong result     | During testing     |

### Syntax Error

Detected before the program runs:

```python
# SyntaxError: missing colon
if True
    print("hello")

# SyntaxError: mismatched parenthesis
x = (1 + 2
```

### Runtime Error (Exception)

Occurs during execution:

```python
# ZeroDivisionError
result = 10 / 0

# NameError — variable not defined
print(undefined_variable)

# TypeError — wrong type for operation
result = "hello" + 5
```

### Logical Error

Code runs but gives wrong results:

```python
# Logical error: should be (a + b) / 2 for average
def average(a, b):
    return a + b / 2   # wrong! operator precedence issue

print(average(10, 20))   # 20.0 instead of 15.0
```

---

## 🛡️ Exception Handling

Python uses `try-except` blocks to catch and handle runtime errors gracefully.

---

### `try` / `except`

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number
    print(f"Result: {result}")
except ZeroDivisionError:
    print("Error: Cannot divide by zero!")
except ValueError:
    print("Error: Please enter a valid integer.")
```

### Catching Multiple Exceptions

```python
try:
    data = [1, 2, 3]
    index = int(input("Enter index: "))
    print(data[index])
except ValueError:
    print("That's not a valid number.")
except IndexError:
    print("Index out of range.")
```

### Catching Multiple Exceptions Together

```python
try:
    x = int("abc")
except (ValueError, TypeError) as e:
    print(f"Conversion error: {e}")
```

### Catching All Exceptions

```python
try:
    risky_operation()
except Exception as e:
    print(f"An error occurred: {type(e).__name__}: {e}")
```

> **Warning:** Avoid catching `Exception` without re-raising or logging — it can hide bugs. Always be as specific as possible with exception types.

---

### `else` Clause

The `else` block runs **only if no exception was raised** in the `try` block:

```python
try:
    number = int(input("Enter a number: "))
    result = 100 / number
except ZeroDivisionError:
    print("Cannot divide by zero!")
except ValueError:
    print("Invalid input!")
else:
    # Runs only if try block succeeded
    print(f"Success! Result: {result}")
```

```python
# Practical use: distinguish between "error" and "success"
def safe_divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        return None
    else:
        print(f"Division successful: {a} / {b}")
        return result

print(safe_divide(10, 2))   # Division successful: 10 / 2 → 5.0
print(safe_divide(10, 0))   # None
```

---

### `finally` Clause

The `finally` block **always runs**, whether an exception occurred or not. Used for cleanup:

```python
def read_data(filename):
    file = None
    try:
        file = open(filename, "r")
        data = file.read()
        return data
    except FileNotFoundError:
        print(f"File '{filename}' not found.")
        return None
    finally:
        if file:
            file.close()   # always close the file
        print("Cleanup done.")
```

### Full try-except-else-finally Example

```python
import json

def load_config(filepath):
    file = None
    try:
        file = open(filepath, "r")
        config = json.load(file)
    except FileNotFoundError:
        print(f"Config file '{filepath}' not found.")
        config = {}
    except json.JSONDecodeError as e:
        print(f"Invalid JSON: {e}")
        config = {}
    else:
        print("Config loaded successfully.")
    finally:
        if file:
            file.close()
        print("Done with config loading.")
    return config
```

---

### `raise`

Use `raise` to manually trigger exceptions:

```python
def set_age(age):
    if not isinstance(age, int):
        raise TypeError(f"Age must be an integer, got {type(age).__name__}")
    if age < 0 or age > 150:
        raise ValueError(f"Age {age} is not a valid age.")
    return age

try:
    set_age(-5)
except ValueError as e:
    print(f"ValueError: {e}")

try:
    set_age("twenty")
except TypeError as e:
    print(f"TypeError: {e}")
```

### Re-raising Exceptions

```python
def process(data):
    try:
        return int(data)
    except ValueError as e:
        print(f"Logging the error: {e}")
        raise   # re-raises the same exception to the caller
```

### Exception Chaining (`raise ... from`)

```python
class DatabaseError(Exception):
    pass

def fetch_record(id):
    try:
        # simulate a low-level error
        raise ConnectionError("DB connection failed")
    except ConnectionError as e:
        raise DatabaseError("Failed to fetch record") from e

try:
    fetch_record(1)
except DatabaseError as e:
    print(f"Error: {e}")
    print(f"Caused by: {e.__cause__}")
```

---

## 🏷️ Built-in Exception Types

Python has a rich hierarchy of built-in exceptions:

```
BaseException
├── SystemExit
├── KeyboardInterrupt
├── GeneratorExit
└── Exception
    ├── ArithmeticError
    │   ├── ZeroDivisionError
    │   ├── OverflowError
    │   └── FloatingPointError
    ├── LookupError
    │   ├── IndexError
    │   └── KeyError
    ├── TypeError
    ├── ValueError
    ├── NameError
    ├── AttributeError
    ├── IOError / OSError
    │   ├── FileNotFoundError
    │   ├── PermissionError
    │   └── FileExistsError
    ├── RuntimeError
    │   └── RecursionError
    ├── StopIteration
    ├── ImportError
    │   └── ModuleNotFoundError
    └── ...
```

### Common Built-in Exceptions

| Exception            | Cause                                              | Example                         |
| -------------------- | -------------------------------------------------- | ------------------------------- |
| `ZeroDivisionError`  | Division by zero                                   | `10 / 0`                        |
| `TypeError`          | Wrong type for operation                           | `"hello" + 5`                   |
| `ValueError`         | Correct type but invalid value                     | `int("abc")`                    |
| `IndexError`         | Index out of range                                 | `[1,2,3][10]`                   |
| `KeyError`           | Key not found in dictionary                        | `{"a":1}["b"]`                  |
| `AttributeError`     | Object has no such attribute                       | `"hello".nonexistent`           |
| `NameError`          | Variable not defined                               | `print(undefined_var)`          |
| `FileNotFoundError`  | File does not exist                                | `open("missing.txt")`           |
| `ImportError`        | Module cannot be imported                          | `import nonexistent_module`     |
| `RecursionError`     | Maximum recursion depth exceeded                   | Infinite recursion              |
| `PermissionError`    | No permission for file/directory operation         | Writing to a read-only file     |
| `StopIteration`      | Iterator is exhausted                              | `next()` on empty iterator      |
| `MemoryError`        | Out of memory                                      | Extremely large allocation      |

```python
# Demonstrating various exceptions
examples = [
    ("ZeroDivisionError",  lambda: 1/0),
    ("TypeError",          lambda: "x" + 1),
    ("ValueError",         lambda: int("abc")),
    ("IndexError",         lambda: [][0]),
    ("KeyError",           lambda: {}["x"]),
    ("AttributeError",     lambda: (42).nonexistent),
]

for name, operation in examples:
    try:
        operation()
    except Exception as e:
        print(f"{name}: {e}")
```

---

## 🎯 Custom Exceptions

You can create custom exception classes by inheriting from `Exception` or any of its subclasses:

```python
class InsufficientFundsError(Exception):
    """Raised when a withdrawal exceeds the available balance."""

    def __init__(self, amount, balance):
        self.amount = amount
        self.balance = balance
        super().__init__(
            f"Cannot withdraw ₹{amount}. Balance is ₹{balance}."
        )

class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Deposit amount must be positive.")
        self.balance += amount
        print(f"Deposited ₹{amount}. Balance: ₹{self.balance}")

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Withdrawal amount must be positive.")
        if amount > self.balance:
            raise InsufficientFundsError(amount, self.balance)
        self.balance -= amount
        print(f"Withdrawn ₹{amount}. Balance: ₹{self.balance}")

account = BankAccount("Alice", 1000)

try:
    account.deposit(500)
    account.withdraw(200)
    account.withdraw(2000)   # will raise InsufficientFundsError
except InsufficientFundsError as e:
    print(f"Transaction failed: {e}")
    print(f"Attempted: ₹{e.amount}, Available: ₹{e.balance}")
except ValueError as e:
    print(f"Invalid operation: {e}")
```

Output:
```
Deposited ₹500. Balance: ₹1500
Withdrawn ₹200. Balance: ₹1300
Transaction failed: Cannot withdraw ₹2000. Balance is ₹1300.
Attempted: ₹2000, Available: ₹1300
```

### Exception Hierarchy for Custom Errors

```python
# Create a hierarchy of application-specific exceptions
class AppError(Exception):
    """Base exception for all application errors."""
    pass

class ValidationError(AppError):
    """Raised when input validation fails."""
    pass

class DatabaseError(AppError):
    """Raised when a database operation fails."""
    pass

class NetworkError(AppError):
    """Raised when a network operation fails."""
    pass

# Can catch at different levels of specificity
try:
    raise ValidationError("Invalid email format")
except ValidationError as e:
    print(f"Validation issue: {e}")
except AppError as e:
    print(f"App error: {e}")
```

---

## 🔑 Context Managers (`with` statement)

**Context managers** handle setup and teardown automatically — ensuring cleanup happens even if an exception occurs.

### The `with` Statement

```python
# Without context manager (manual close required)
file = open("data.txt", "r")
try:
    content = file.read()
finally:
    file.close()   # must manually close

# With context manager (automatic close)
with open("data.txt", "r") as file:
    content = file.read()
# file is automatically closed here, even if an exception occurred
```

### Multiple Context Managers

```python
with open("input.txt", "r") as infile, open("output.txt", "w") as outfile:
    for line in infile:
        outfile.write(line.upper())
```

### Creating a Custom Context Manager

**Method 1:** Using a class with `__enter__` and `__exit__`:

```python
class DatabaseConnection:
    def __init__(self, host):
        self.host = host
        self.connection = None

    def __enter__(self):
        print(f"Connecting to {self.host}...")
        self.connection = f"conn@{self.host}"  # simulate connection
        return self.connection

    def __exit__(self, exc_type, exc_value, traceback):
        print(f"Closing connection to {self.host}.")
        self.connection = None
        if exc_type:
            print(f"Exception handled: {exc_value}")
        return False   # don't suppress exceptions

with DatabaseConnection("localhost:5432") as conn:
    print(f"Using: {conn}")
    # raise ValueError("test error")  # __exit__ would still run
```

Output:
```
Connecting to localhost:5432...
Using: conn@localhost:5432
Closing connection to localhost:5432.
```

**Method 2:** Using `contextlib.contextmanager` (generator-based):

```python
from contextlib import contextmanager

@contextmanager
def managed_resource(name):
    print(f"Acquiring {name}...")
    try:
        yield name   # control goes to the with block here
    finally:
        print(f"Releasing {name}.")

with managed_resource("GPU Memory") as resource:
    print(f"Using {resource}")
```

Output:
```
Acquiring GPU Memory...
Using GPU Memory
Releasing GPU Memory.
```

### `contextlib.suppress` — Ignore Specific Exceptions

```python
from contextlib import suppress

with suppress(FileNotFoundError):
    import os
    os.remove("temp_file_that_may_not_exist.tmp")
# No error raised even if file doesn't exist
```

---

> **📝 Note:** All code examples in this file use **Python 3.6+** syntax. Exception chaining (`raise ... from`) requires Python 3.0+. Context managers (`with` statement) require Python 2.6+. The `contextlib.suppress` requires Python 3.4+.
