## Table of Contents
- [Debugging](#-debugging)
- [Testing](#-testing)
- [Virtual Environments](#-virtual-environments)
- [Package Management](#-package-management)
- [Version Control (Git)](#-version-control-git)
- [PEP 8 Style Guide](#-pep-8-style-guide)
- [Formatting and Linting](#-formatting-and-linting)
- [Type Checking](#-type-checking)
- [Documentation](#-documentation)
- [Coding Best Practices](#-coding-best-practices)

---

## 🐛 Debugging

Debugging is the process of finding and fixing errors in your code. Python provides several tools for this.

### Print Debugging

The simplest approach — temporarily add `print()` statements:

```python
def calculate_discount(price, rate):
    print(f"DEBUG: price={price}, rate={rate}")   # temporary debug line
    discount = price * rate
    print(f"DEBUG: discount={discount}")
    return price - discount

result = calculate_discount(100, 0.2)
print(result)
```

> **Tip:** Remove debug prints before committing. Use a proper logger for permanent diagnostics.

### `pdb` — Python Debugger

The built-in interactive debugger:

```python
import pdb

def buggy_function(data):
    result = []
    for item in data:
        pdb.set_trace()   # execution pauses here, opens interactive debugger
        processed = item * 2
        result.append(processed)
    return result
```

### `breakpoint()` — Modern Python Debugger (Python 3.7+)

```python
def process(items):
    for i, item in enumerate(items):
        if item < 0:
            breakpoint()   # pause execution here
        result = abs(item)
    return result
```

### pdb Commands Reference

| Command        | Description                              |
| -------------- | ---------------------------------------- |
| `n` (next)     | Execute next line                        |
| `s` (step)     | Step into a function call                |
| `c` (continue) | Continue until next breakpoint           |
| `p expr`       | Print value of expression                |
| `l` (list)     | Show source code around current line     |
| `w` (where)    | Show call stack                          |
| `b 10`         | Set breakpoint at line 10                |
| `q` (quit)     | Quit the debugger                        |
| `h` (help)     | Show help                                |

### Logging — Better than Print

```python
import logging

# Configure logging
logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s [%(levelname)s] %(message)s",
    handlers=[
        logging.FileHandler("app.log"),
        logging.StreamHandler()   # also print to console
    ]
)

logger = logging.getLogger(__name__)

def process_order(order_id, amount):
    logger.debug(f"Processing order {order_id}")
    if amount <= 0:
        logger.error(f"Invalid amount: {amount}")
        raise ValueError("Amount must be positive")
    logger.info(f"Order {order_id} processed: ₹{amount}")
    return True

process_order("ORD-001", 250)
```

Output:
```
2026-08-05 23:30:00,000 [DEBUG] Processing order ORD-001
2026-08-05 23:30:00,001 [INFO] Order ORD-001 processed: ₹250
```

### Logging Levels

| Level      | Value | Use case                                        |
| ---------- | ----- | ----------------------------------------------- |
| `DEBUG`    | 10    | Detailed diagnostic info for developers          |
| `INFO`     | 20    | Confirmation that things are working             |
| `WARNING`  | 30    | Something unexpected, but not an error           |
| `ERROR`    | 40    | A serious problem occurred                       |
| `CRITICAL` | 50    | Program may be unable to continue               |

---

## ✅ Testing

Testing verifies that your code works correctly and continues to work after changes.

### `unittest` — Built-in Testing Framework

```python
import unittest

def add(a, b):
    return a + b

def divide(a, b):
    if b == 0:
        raise ZeroDivisionError("Cannot divide by zero")
    return a / b

class TestMathFunctions(unittest.TestCase):

    def test_add_positive_numbers(self):
        self.assertEqual(add(3, 5), 8)

    def test_add_negative_numbers(self):
        self.assertEqual(add(-1, -1), -2)

    def test_add_with_zero(self):
        self.assertEqual(add(0, 5), 5)

    def test_divide_normal(self):
        self.assertAlmostEqual(divide(10, 3), 3.333, places=3)

    def test_divide_by_zero(self):
        with self.assertRaises(ZeroDivisionError):
            divide(10, 0)

    def setUp(self):
        """Runs before each test method."""
        self.test_data = [1, 2, 3, 4, 5]

    def tearDown(self):
        """Runs after each test method."""
        pass

if __name__ == "__main__":
    unittest.main()
```

### Common Assertions

| Assertion                     | Checks                              |
| ----------------------------- | ----------------------------------- |
| `assertEqual(a, b)`           | `a == b`                            |
| `assertNotEqual(a, b)`        | `a != b`                            |
| `assertTrue(x)`               | `bool(x) is True`                   |
| `assertFalse(x)`              | `bool(x) is False`                  |
| `assertIsNone(x)`             | `x is None`                         |
| `assertIn(a, b)`              | `a in b`                            |
| `assertRaises(Error, func)`   | `func` raises the given exception   |
| `assertAlmostEqual(a, b)`     | `a ≈ b` (floating point)            |

### `pytest` — Popular Third-Party Framework

```bash
pip install pytest
```

```python
# test_calculator.py
import pytest

def add(a, b):
    return a + b

def divide(a, b):
    if b == 0:
        raise ZeroDivisionError
    return a / b

# Simpler syntax — no class required
def test_add():
    assert add(3, 5) == 8

def test_add_negative():
    assert add(-1, -1) == -2

def test_divide():
    assert divide(10, 2) == 5.0

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(10, 0)

# Parametrize — run same test with multiple inputs
@pytest.mark.parametrize("a, b, expected", [
    (1, 2, 3),
    (10, -5, 5),
    (0, 0, 0),
    (-3, -4, -7),
])
def test_add_parametrized(a, b, expected):
    assert add(a, b) == expected
```

```bash
# Run tests
pytest                    # discover and run all tests
pytest test_calculator.py # run specific file
pytest -v                 # verbose output
pytest -k "test_add"      # run tests matching pattern
pytest --tb=short         # shorter traceback on failure
```

### Fixtures in pytest

```python
import pytest

@pytest.fixture
def sample_student():
    return {"name": "Alice", "scores": [85, 92, 78, 96]}

@pytest.fixture
def empty_db():
    db = {}
    yield db   # setup — yield instead of return
    db.clear() # teardown — runs after test

def test_average(sample_student):
    scores = sample_student["scores"]
    avg = sum(scores) / len(scores)
    assert avg == pytest.approx(87.75)

def test_db_empty(empty_db):
    assert len(empty_db) == 0
```

---

## 🏠 Virtual Environments

Virtual environments isolate project dependencies:

```bash
# Create virtual environment
python -m venv venv

# Activate
source venv/bin/activate          # Linux/macOS
.\venv\Scripts\activate           # Windows

# Verify Python path
which python                      # should point to venv/bin/python
python --version

# Install packages into venv
pip install requests flask pandas

# Save dependencies
pip freeze > requirements.txt

# Install from requirements
pip install -r requirements.txt

# Deactivate
deactivate

# Delete venv (just delete the folder)
rm -rf venv
```

### conda (Alternative)

```bash
# Create conda environment
conda create -n myproject python=3.11

# Activate
conda activate myproject

# Install packages
conda install numpy pandas

# Export environment
conda env export > environment.yml

# Create from file
conda env create -f environment.yml
```

---

## 📦 Package Management

### `pip` Commands

```bash
# Install
pip install package_name
pip install package==1.2.3      # specific version
pip install "package>=1.0,<2.0" # version range

# Upgrade
pip install --upgrade package_name

# Uninstall
pip uninstall package_name

# List
pip list
pip list --outdated

# Show info
pip show package_name

# Search (deprecated in new pip; use pypi.org)
pip search package_name
```

### `requirements.txt`

```
# Exact versions for reproducibility
requests==2.31.0
numpy==1.26.2
pandas==2.1.4
pytest==7.4.3
black==23.12.1
```

### `pyproject.toml` — Modern Standard

```toml
[build-system]
requires = ["setuptools>=65", "wheel"]
build-backend = "setuptools.backends.legacy:build"

[project]
name = "my-python-guide"
version = "1.0.0"
description = "A comprehensive Python guide project"
readme = "README.md"
requires-python = ">=3.10"
license = {text = "MIT"}
authors = [
    {name = "Your Name", email = "you@example.com"},
]
dependencies = [
    "requests>=2.31.0",
    "click>=8.1.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "black>=23.0.0",
    "mypy>=1.7.0",
    "ruff>=0.1.0",
]

[tool.black]
line-length = 88
target-version = ["py310"]

[tool.mypy]
python_version = "3.10"
strict = true
```

---

## 🌿 Version Control (Git)

### Essential Git Commands for Python Projects

```bash
# Initialize a repository
git init

# Configure identity
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Track changes
git status
git add .                    # stage all changes
git add src/module.py        # stage specific file
git commit -m "feat: add user authentication module"

# Branching
git branch feature/login     # create branch
git checkout feature/login   # switch to branch
git checkout -b feature/api  # create and switch

# Merging
git checkout main
git merge feature/login

# Remote
git remote add origin https://github.com/user/repo.git
git push -u origin main
git pull origin main

# Log
git log --oneline --graph
```

### `.gitignore` for Python Projects

```gitignore
# Virtual environments
venv/
.venv/
env/
.env/

# Python cache
__pycache__/
*.py[cod]
*$py.class
*.pyo

# Build artifacts
dist/
build/
*.egg-info/

# Testing
.pytest_cache/
.coverage
htmlcov/

# IDE settings
.idea/
.vscode/
*.sublime-project

# Environment variables
.env
.env.local
secrets.py

# OS files
.DS_Store
Thumbs.db
```

---

## 📐 PEP 8 Style Guide

**PEP 8** is Python's official style guide. Following it makes code readable and consistent.

### Naming Conventions

```python
# Variables and functions — snake_case
total_price = 100
def calculate_area(length, width):
    return length * width

# Constants — UPPER_SNAKE_CASE
MAX_RETRIES = 3
DATABASE_URL = "localhost:5432"

# Classes — PascalCase
class BankAccount:
    pass

class HttpResponseError(Exception):
    pass

# Modules — short, lowercase
import math_utils
```

### Whitespace Rules

```python
# Around operators
x = 10 + 5     # ✅
x=10+5         # ❌

# After commas
def func(a, b, c):     # ✅
def func(a,b,c):       # ❌

# No space before function call parenthesis
print("hello")         # ✅
print ("hello")        # ❌

# Blank lines
# 2 blank lines between top-level definitions
class First:
    pass


class Second:          # 2 blank lines above
    pass

    def method_one(self):
        pass

    def method_two(self):  # 1 blank line between methods
        pass
```

### Line Length and Continuation

```python
# Max 79 characters per line (PEP 8) or 88 (Black's default)
# Break long lines using parentheses
result = (
    first_value +
    second_value +
    third_value
)

# Long function signatures
def long_function_name(
    argument_one,
    argument_two,
    argument_three,
):
    pass
```

### Import Organization

```python
# 1. Standard library imports
import os
import sys
from datetime import datetime

# 2. Third-party imports (blank line before)
import requests
import numpy as np

# 3. Local imports (blank line before)
from mypackage import utils
from mypackage.models import User
```

---

## 🎨 Formatting and Linting

### `black` — Opinionated Code Formatter

```bash
pip install black

# Format a file
black myfile.py

# Format entire project
black .

# Check without modifying
black --check .

# Configure line length
black --line-length 88 .
```

Before:
```python
def add( a,b ):
    return a+b
```

After `black`:
```python
def add(a, b):
    return a + b
```

### `ruff` — Fast Linter (replaces flake8 + isort + more)

```bash
pip install ruff

# Check for errors
ruff check .

# Fix auto-fixable issues
ruff check --fix .

# Sort imports and format
ruff format .
```

`ruff.toml` configuration:
```toml
line-length = 88
target-version = "py310"

[lint]
select = ["E", "F", "W", "I", "UP"]
ignore = ["E501"]
```

### `flake8` — Classic Linter

```bash
pip install flake8

flake8 myfile.py
flake8 --max-line-length=88 .
```

---

## 🔍 Type Checking

### `mypy` — Static Type Checker

```bash
pip install mypy

# Check a file
mypy myfile.py

# Check entire project
mypy src/

# Strict mode
mypy --strict src/
```

```python
# example.py — with type hints
def greet(name: str) -> str:
    return f"Hello, {name}!"

def process(items: list[int]) -> int:
    return sum(items)

# mypy would catch this error:
result = greet(42)   # error: Argument 1 to "greet" has incompatible type "int"
```

### `mypy.ini` Configuration

```ini
[mypy]
python_version = 3.10
strict = True
ignore_missing_imports = True
exclude = [
    "tests/",
    "setup.py",
]
```

---

## 📚 Documentation

### Docstring Conventions

Python uses **docstrings** to document modules, functions, classes, and methods.

```python
def calculate_bmi(weight_kg: float, height_m: float) -> float:
    """
    Calculate Body Mass Index (BMI).

    BMI is calculated as weight (kg) divided by height (m) squared.

    Args:
        weight_kg (float): Weight in kilograms. Must be positive.
        height_m (float): Height in meters. Must be positive.

    Returns:
        float: The calculated BMI value.

    Raises:
        ValueError: If weight or height is not positive.

    Example:
        >>> calculate_bmi(70, 1.75)
        22.857142857142858
    """
    if weight_kg <= 0 or height_m <= 0:
        raise ValueError("Weight and height must be positive.")
    return weight_kg / (height_m ** 2)
```

### Class Documentation

```python
class BankAccount:
    """
    A simple bank account with deposit, withdrawal, and balance tracking.

    Attributes:
        owner (str): The name of the account holder.
        balance (float): The current account balance.

    Example:
        >>> account = BankAccount("Alice", 1000.0)
        >>> account.deposit(500)
        >>> account.balance
        1500.0
    """

    def __init__(self, owner: str, balance: float = 0.0) -> None:
        """
        Initialize a BankAccount.

        Args:
            owner: Name of the account holder.
            balance: Starting balance (default: 0.0).
        """
        self.owner = owner
        self.balance = balance
```

### `sphinx` — Auto-Generated Documentation

```bash
pip install sphinx sphinx-rtd-theme

# Initialize sphinx project
sphinx-quickstart docs/

# Build HTML docs
cd docs/
make html
```

`docs/conf.py`:
```python
extensions = [
    'sphinx.ext.autodoc',    # auto-generate from docstrings
    'sphinx.ext.napoleon',   # support Google/NumPy docstring styles
    'sphinx.ext.viewcode',   # add links to source code
]

html_theme = 'sphinx_rtd_theme'
```

---

## 💡 Coding Best Practices

### 1. Write Self-Documenting Code

```python
# ❌ Cryptic
def proc(d, t=0.18):
    return d + d * t

# ✅ Clear
def calculate_total_with_tax(subtotal: float, tax_rate: float = 0.18) -> float:
    """Calculate total price including tax."""
    return subtotal + subtotal * tax_rate
```

### 2. Single Responsibility Principle

```python
# ❌ One function doing too many things
def process_and_save_and_email(user_data):
    # validate
    # process
    # save to DB
    # send email
    pass

# ✅ Each function has one job
def validate_user(data): ...
def save_user(user): ...
def send_welcome_email(user): ...

def register_user(data):
    user = validate_user(data)
    save_user(user)
    send_welcome_email(user)
```

### 3. Don't Repeat Yourself (DRY)

```python
# ❌ Repeated logic
area_circle = 3.14159 * 5 ** 2
area_circle2 = 3.14159 * 8 ** 2

# ✅ Abstracted into a function
PI = 3.14159

def circle_area(radius: float) -> float:
    return PI * radius ** 2

area1 = circle_area(5)
area2 = circle_area(8)
```

### 4. Use Context Managers

```python
# ❌ Manual resource management
file = open("data.txt")
content = file.read()
file.close()

# ✅ Context manager ensures cleanup
with open("data.txt", encoding="utf-8") as file:
    content = file.read()
```

### 5. Prefer Exceptions to Error Codes

```python
# ❌ Error codes
def find_user(user_id):
    if user_id not in database:
        return -1   # error code
    return database[user_id]

# ✅ Exceptions
def find_user(user_id: int):
    if user_id not in database:
        raise KeyError(f"User {user_id} not found")
    return database[user_id]
```

### 6. Use Comprehensions for Simple Transformations

```python
# ❌ Verbose
result = []
for x in range(10):
    if x % 2 == 0:
        result.append(x ** 2)

# ✅ Concise
result = [x**2 for x in range(10) if x % 2 == 0]
```

### 7. Use `enumerate()` and `zip()`

```python
# ❌ Manual index tracking
i = 0
for item in items:
    print(i, item)
    i += 1

# ✅ enumerate
for i, item in enumerate(items):
    print(i, item)

# ✅ zip for parallel iteration
for name, score in zip(names, scores):
    print(f"{name}: {score}")
```

### 8. Fail Fast and Explicitly

```python
def create_user(name: str, age: int) -> dict:
    # Validate immediately at the top
    if not name or not name.strip():
        raise ValueError("Name cannot be empty.")
    if not isinstance(age, int) or age < 0 or age > 150:
        raise ValueError(f"Invalid age: {age}")

    return {"name": name.strip(), "age": age}
```

### 9. Keep Functions Small

A function should do **one thing** and fit in one screen (< ~20 lines ideally).

### 10. Use Type Hints

```python
from typing import Optional

def find_max(numbers: list[int]) -> Optional[int]:
    """Return the maximum value, or None if list is empty."""
    return max(numbers) if numbers else None
```

---

> **📝 Note:** The tools mentioned (`black`, `ruff`, `mypy`, `pytest`) are installed separately via `pip`. They are not part of Python's standard library. All code examples use **Python 3.10+** syntax.
