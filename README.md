<p align="center">
  <img src="./banner.svg" alt="Python Programming — From Basics to Advanced Banner" width="100%">
</p>

# 🐍 Python Programming — From Basics to Advanced

> A comprehensive, step-by-step guide to Python programming — covering everything from foundational concepts to advanced topics, with real Python 3 code examples throughout.

---

## 📑 Table of Contents

| #  | Topic                                                                 |
| -- | --------------------------------------------------------------------- |
| 1  | [Programming Basics](#1--programming-basics)                          |
| 2  | [Control Flow](#2--control-flow)                                      |
| 3  | [Functions & Object-Oriented Programming](#3--functions--object-oriented-programming-oop) |
| 4  | [Data Structures](#4--data-structures)                                |
| 5  | [Error Handling](#5--error-handling)                                   |
| 6  | [File Handling](#6--file-handling)                                     |
| 7  | [Advanced Concepts](#7--advanced-concepts)                            |
| 8  | [Development Skills](#8--development-skills)                          |

---

## 1 · [Programming Basics](./files/basics-of-programming.md)

- Introduction to Python
- What is a Program?
- Python Syntax & Indentation
- Keywords
- Identifiers
    - Naming Rules (snake_case)
    - Variables (Dynamic Typing)
    - Constants (PEP 8 Convention)
- Data Types (`int`, `float`, `str`, `bool`, `NoneType`)
- Type Casting / Type Conversion
- Comments (`#` and `""" """` docstrings)
- Input and Output (`print()`, `input()`)
- Operators
    - Arithmetic
    - Assignment
    - Comparison
    - Logical
    - Bitwise
    - Membership (`in`, `not in`)
    - Identity (`is`, `is not`)

---

## 2 · [Control Flow](./files/control-flow.md)

- **Conditional Statements**
    - `if`
    - `if-else`
    - `elif`
    - `match` / `case` (Python 3.10+)
- **Loops**
    - `for` loop (iterating sequences)
    - `while` loop
    - `range()` function
    - Nested Loops
    - Loop with `else`
- **Control Statements**
    - `break`
    - `continue`
    - `pass`
    - `return`
- **Comprehensions**
    - List Comprehensions
    - Dictionary Comprehensions
    - Set Comprehensions
    - Generator Expressions

---

## 3 · [Functions & Object-Oriented Programming (OOP)](./files/functions-and-oop.md)

### Functions

- Defining Functions (`def`)
- Parameters and Arguments
    - Positional, Keyword, Default
    - `*args` and `**kwargs`
- Return Values (including multiple returns)
- Recursion
- Scope
    - Local Variables
    - Global Variables
    - `global` and `nonlocal` keywords
- Lambda Functions
- Decorators (`@functools.wraps`)

### Object-Oriented Programming

- Classes and Objects
- `__init__` Constructor
- `self` Keyword
- Encapsulation (Private: `__attr`, Protected: `_attr`)
- Abstraction (`abc.ABC`, `@abstractmethod`)
- Inheritance (`super()`)
- Multiple Inheritance & MRO
- Polymorphism (Duck Typing, Method Overriding)
- Dunder / Magic Methods (`__str__`, `__repr__`, `__len__`, etc.)
- `@property`, `@staticmethod`, `@classmethod`

---

## 4 · [Data Structures](./files/data-structures.md)

- Strings (Immutable Sequences)
- Lists (`[]`)
- Tuples (`()` — Immutable)
- Sets (`{}` — Unique, Unordered)
- Dictionaries (`{key: value}`)
- Comparison of Built-in Structures
- `collections` Module
    - `deque`
    - `Counter`
    - `defaultdict`
    - `OrderedDict`
    - `namedtuple`
- Stack and Queue Implementations

---

## 5 · [Error Handling](./files/error-handling.md)

- Syntax Errors vs Runtime Errors vs Logical Errors
- Exception Handling
    - `try`
    - `except`
    - `else`
    - `finally`
    - `raise`
- Built-in Exception Types
- Custom Exceptions
- Context Managers (`with` statement)

---

## 6 · [File Handling](./files/file-handling.md)

- Opening and Closing Files (`open()`)
- File Modes (`r`, `w`, `a`, `rb`, `wb`)
- Reading Files (`read()`, `readline()`, `readlines()`)
- Writing Files (`write()`, `writelines()`)
- The `with` Statement (Best Practice)
- Working with CSV (`csv` module)
- Working with JSON (`json` module)
- File & Directory Operations (`os`, `pathlib`)

---

## 7 · [Advanced Concepts](./files/advanced-concepts.md)

- Modules and Packages (`import`, `from ... import`)
- Virtual Environments & `pip`
- Decorators (Function & Class Decorators)
- Generators (`yield`, `next()`)
- Iterators (`__iter__`, `__next__`)
- Context Managers (`__enter__`, `__exit__`)
- Enumerations (`enum.Enum`)
- Type Hints (PEP 484)
- Multithreading (`threading`)
- Multiprocessing (`multiprocessing`)
- Asynchronous Programming (`asyncio`, `async`/`await`)
- Memory Management & Garbage Collection
- Design Patterns (Singleton, Factory, Observer)

---

## 8 · [Development Skills](./files/development-skills.md)

- Debugging (`pdb`, `breakpoint()`)
- Testing (`unittest`, `pytest`)
- Virtual Environments (`venv`, `conda`)
- Package Management (`pip`, `pyproject.toml`, `requirements.txt`)
- Version Control (Git)
- PEP 8 Style Guide
- Formatting (`black`) & Linting (`flake8`, `ruff`)
- Type Checking (`mypy`)
- Documentation (Docstrings, `sphinx`)
- Coding Best Practices

---

> **📝 Note:** All code examples in this guide use **Python 3.10+** syntax. Examples are self-contained and runnable in any standard Python environment.