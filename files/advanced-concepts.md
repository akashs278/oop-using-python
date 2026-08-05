## Table of Contents
- [Modules and Packages](#-modules-and-packages)
- [Virtual Environments and pip](#-virtual-environments-and-pip)
- [Decorators](#-decorators)
- [Generators](#-generators)
- [Iterators](#-iterators)
- [Context Managers (Advanced)](#-context-managers-advanced)
- [Enumerations](#-enumerations)
- [Type Hints](#-type-hints)
- [Multithreading](#-multithreading)
- [Multiprocessing](#-multiprocessing)
- [Asynchronous Programming](#-asynchronous-programming)
- [Memory Management](#-memory-management)
- [Design Patterns](#-design-patterns)

---

## 📦 Modules and Packages

### Modules

A **module** is a Python file (`.py`) containing functions, classes, and variables that can be imported into other files:

```python
# math_utils.py
PI = 3.14159

def area_of_circle(radius):
    return PI * radius ** 2

def circumference(radius):
    return 2 * PI * radius
```

```python
# main.py — importing the module
import math_utils

print(math_utils.PI)
print(math_utils.area_of_circle(5))   # 78.53...
```

### Import Styles

```python
# Import entire module
import math
print(math.sqrt(16))   # 4.0

# Import specific names
from math import sqrt, pi
print(sqrt(25))   # 5.0
print(pi)         # 3.14159...

# Import with alias
import numpy as np
from datetime import datetime as dt

# Import all (not recommended for large modules)
from math import *
print(floor(3.7))   # 3
```

### Packages

A **package** is a directory containing multiple modules and an `__init__.py` file:

```
mypackage/
├── __init__.py
├── math_utils.py
├── string_utils.py
└── data/
    ├── __init__.py
    └── loader.py
```

```python
# __init__.py — controls what's exported when package is imported
from .math_utils import area_of_circle
from .string_utils import capitalize_all

# Importing from a package
from mypackage import area_of_circle
from mypackage.data.loader import load_csv
```

### The `__name__` Variable

```python
# module.py
def main():
    print("Running as main program")

if __name__ == "__main__":
    main()   # only runs when this file is executed directly, not imported
```

### Standard Library Highlights

```python
import os, sys, math, random, datetime, re, json, csv
import collections, itertools, functools
import pathlib, shutil, tempfile
import threading, multiprocessing, asyncio
import logging, unittest, typing
```

---

## 🏠 Virtual Environments and `pip`

### Virtual Environments

A **virtual environment** isolates project dependencies so different projects can use different package versions:

```bash
# Create a virtual environment
python -m venv venv

# Activate it
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

# Deactivate
deactivate
```

### pip — Package Manager

```bash
# Install a package
pip install requests

# Install a specific version
pip install requests==2.31.0

# Install from requirements file
pip install -r requirements.txt

# List installed packages
pip list

# Show package info
pip show requests

# Freeze current environment
pip freeze > requirements.txt

# Uninstall
pip uninstall requests
```

### `requirements.txt`

```
requests==2.31.0
numpy>=1.24.0
pandas~=2.0.0
pytest==7.4.0
```

### `pyproject.toml` (Modern Standard)

```toml
[build-system]
requires = ["setuptools", "wheel"]
build-backend = "setuptools.backends.legacy:build"

[project]
name = "my-project"
version = "1.0.0"
description = "A sample Python project"
requires-python = ">=3.10"
dependencies = [
    "requests>=2.31.0",
    "numpy>=1.24.0",
]

[project.optional-dependencies]
dev = ["pytest", "black", "mypy"]
```

---

## 🎨 Decorators

**Decorators** wrap functions or classes to modify or extend their behavior.

### Function Decorators

```python
from functools import wraps

def logger(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}({args}, {kwargs})")
        result = func(*args, **kwargs)
        print(f"{func.__name__} returned: {result}")
        return result
    return wrapper

@logger
def add(a, b):
    return a + b

add(3, 5)
```

Output:
```
Calling add((3, 5), {})
add returned: 8
```

### Decorator with Arguments

```python
def repeat(times):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(times=3)
def say_hello(name):
    print(f"Hello, {name}!")

say_hello("Alice")
# Hello, Alice!
# Hello, Alice!
# Hello, Alice!
```

### Class Decorators

```python
def singleton(cls):
    """Decorator that makes a class a singleton."""
    instances = {}

    @wraps(cls)
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]

    return get_instance

@singleton
class DatabaseConnection:
    def __init__(self):
        print("Database connection created.")

db1 = DatabaseConnection()
db2 = DatabaseConnection()
print(db1 is db2)   # True — same instance
```

### Stacking Decorators

```python
@decorator_a
@decorator_b
@decorator_c
def my_function():
    pass

# Equivalent to:
my_function = decorator_a(decorator_b(decorator_c(my_function)))
```

---

## ⚡ Generators

**Generators** produce values **lazily** — one at a time, on demand — saving memory for large sequences.

### `yield` Keyword

```python
def count_up(start, end):
    current = start
    while current <= end:
        yield current       # suspend and produce value
        current += 1

gen = count_up(1, 5)

print(next(gen))   # 1
print(next(gen))   # 2

for num in gen:    # continue iterating
    print(num)     # 3, 4, 5
```

### Generator vs List

```python
import sys

# List — creates everything in memory upfront
my_list = [x**2 for x in range(1_000_000)]
print(sys.getsizeof(my_list))   # ~8 MB

# Generator — computes values one at a time
my_gen = (x**2 for x in range(1_000_000))
print(sys.getsizeof(my_gen))    # ~104 bytes
```

### Infinite Generator

```python
def fibonacci():
    """Infinite Fibonacci number generator."""
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

gen = fibonacci()
print([next(gen) for _ in range(10)])
# [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

### `send()` — Two-Way Communication

```python
def accumulator():
    total = 0
    while True:
        value = yield total   # receive value via send()
        if value is None:
            break
        total += value

acc = accumulator()
next(acc)           # start the generator
print(acc.send(10)) # 10
print(acc.send(20)) # 30
print(acc.send(5))  # 35
```

### `yield from` — Delegating to Sub-generators

```python
def chain(*iterables):
    for iterable in iterables:
        yield from iterable   # delegate to sub-generator

result = list(chain([1, 2], [3, 4], [5]))
print(result)   # [1, 2, 3, 4, 5]
```

---

## 🔄 Iterators

An **iterator** is any object that implements `__iter__()` and `__next__()`.

### Creating a Custom Iterator

```python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self   # the iterator is the object itself

    def __next__(self):
        if self.current <= 0:
            raise StopIteration   # signals end of iteration
        value = self.current
        self.current -= 1
        return value

countdown = Countdown(5)
for num in countdown:
    print(num, end=" ")   # 5 4 3 2 1
```

### Itertools — Powerful Iterator Tools

```python
import itertools

# chain — combine iterables
combined = list(itertools.chain([1,2], [3,4], [5]))
print(combined)   # [1, 2, 3, 4, 5]

# islice — slice a lazy iterable
first_5 = list(itertools.islice(range(100), 5))
print(first_5)   # [0, 1, 2, 3, 4]

# enumerate equivalent
for i, val in itertools.islice(enumerate("hello"), 3):
    print(i, val)

# cycle — repeat infinitely
counter = itertools.cycle(["A", "B", "C"])
print([next(counter) for _ in range(7)])   # ['A','B','C','A','B','C','A']

# combinations and permutations
print(list(itertools.combinations("ABC", 2)))
# [('A','B'), ('A','C'), ('B','C')]

print(list(itertools.permutations("ABC", 2)))
# [('A','B'), ('A','C'), ('B','A'), ('B','C'), ('C','A'), ('C','B')]

# product — Cartesian product
print(list(itertools.product([1,2], ["a","b"])))
# [(1,'a'), (1,'b'), (2,'a'), (2,'b')]
```

---

## 🔑 Context Managers (Advanced)

### `contextlib` Utilities

```python
from contextlib import contextmanager, suppress, redirect_stdout
import io

# contextmanager — generator-based
@contextmanager
def timer():
    import time
    start = time.time()
    yield
    elapsed = time.time() - start
    print(f"Elapsed: {elapsed:.4f}s")

with timer():
    result = sum(range(1_000_000))

# suppress — ignore specific exceptions
with suppress(FileNotFoundError, PermissionError):
    import os
    os.remove("nonexistent.txt")

# redirect_stdout — capture print output
output = io.StringIO()
with redirect_stdout(output):
    print("This goes to the StringIO buffer")
captured = output.getvalue()
print(f"Captured: {captured.strip()}")
```

---

## 🏷️ Enumerations

**Enums** provide a set of named constants that are type-safe and readable:

```python
from enum import Enum, auto, IntEnum

class Direction(Enum):
    NORTH = 1
    SOUTH = 2
    EAST = 3
    WEST = 4

class Color(Enum):
    RED = auto()     # auto() assigns 1, 2, 3... automatically
    GREEN = auto()
    BLUE = auto()

class HttpStatus(IntEnum):
    OK = 200
    NOT_FOUND = 404
    SERVER_ERROR = 500

# Usage
current_dir = Direction.NORTH
print(current_dir)          # Direction.NORTH
print(current_dir.name)     # NORTH
print(current_dir.value)    # 1
print(current_dir == Direction.NORTH)   # True

# Iteration
for direction in Direction:
    print(f"{direction.name}: {direction.value}")

# Lookup by value
d = Direction(3)
print(d)   # Direction.EAST

# Lookup by name
d = Direction["WEST"]
print(d)   # Direction.WEST

# IntEnum can be used where int is expected
status = HttpStatus.OK
print(status == 200)   # True
```

---

## 🏷 Type Hints

**Type hints** (PEP 484) make code self-documenting and enable static analysis:

```python
from typing import Optional, Union, List, Dict, Tuple, Callable, Any

# Basic type hints
def greet(name: str) -> str:
    return f"Hello, {name}!"

def add(a: int, b: int) -> int:
    return a + b

# Optional (can be None)
def find_user(user_id: int) -> Optional[str]:
    users = {1: "Alice", 2: "Bob"}
    return users.get(user_id)

# Union
def process(data: Union[str, int]) -> str:
    return str(data)

# Collections
def get_scores() -> List[float]:
    return [95.5, 87.0, 92.3]

def get_record() -> Dict[str, int]:
    return {"alice": 95, "bob": 87}

# Tuple with fixed types
def get_point() -> Tuple[int, int]:
    return (10, 20)

# Callable
def apply(func: Callable[[int], int], value: int) -> int:
    return func(value)

# Python 3.10+ — simpler syntax
def modern(name: str | None = None) -> str:
    return name or "Unknown"
```

### Python 3.9+ — Built-in Generic Types

```python
# No need to import from typing for common types (Python 3.9+)
def process(items: list[int]) -> dict[str, int]:
    return {f"item_{i}": v for i, v in enumerate(items)}
```

---

## 🧵 Multithreading

**Threads** run concurrently within the same process, sharing memory. Best for **I/O-bound** tasks (network, disk):

```python
import threading
import time

def download_file(filename, duration):
    print(f"Starting download: {filename}")
    time.sleep(duration)   # simulate download
    print(f"Finished: {filename}")

# Sequential — takes 6 seconds total
# download_file("file1.zip", 2)
# download_file("file2.zip", 3)
# download_file("file3.zip", 1)

# Concurrent threads — takes ~3 seconds total
threads = [
    threading.Thread(target=download_file, args=("file1.zip", 2)),
    threading.Thread(target=download_file, args=("file2.zip", 3)),
    threading.Thread(target=download_file, args=("file3.zip", 1)),
]

for t in threads:
    t.start()   # start all threads

for t in threads:
    t.join()    # wait for all to finish

print("All downloads complete!")
```

### Thread Safety with Locks

```python
import threading

counter = 0
lock = threading.Lock()

def increment(n):
    global counter
    for _ in range(n):
        with lock:        # acquire lock before modifying shared state
            counter += 1

threads = [threading.Thread(target=increment, args=(1000,)) for _ in range(5)]
for t in threads: t.start()
for t in threads: t.join()

print(f"Counter: {counter}")   # 5000 (safe with lock)
```

### Thread Pool Executor

```python
from concurrent.futures import ThreadPoolExecutor

def fetch_data(url):
    import time
    time.sleep(0.1)   # simulate network request
    return f"Data from {url}"

urls = ["url1", "url2", "url3", "url4", "url5"]

with ThreadPoolExecutor(max_workers=3) as executor:
    results = list(executor.map(fetch_data, urls))

print(results)
```

---

## ⚙️ Multiprocessing

**Processes** run in parallel with separate memory spaces. Best for **CPU-bound** tasks:

```python
import multiprocessing
import time

def cpu_intensive(n):
    """Simulate CPU-bound work."""
    return sum(i**2 for i in range(n))

if __name__ == "__main__":
    data = [1_000_000] * 4

    # Sequential
    start = time.time()
    results = [cpu_intensive(n) for n in data]
    print(f"Sequential: {time.time() - start:.2f}s")

    # Parallel
    start = time.time()
    with multiprocessing.Pool(processes=4) as pool:
        results = pool.map(cpu_intensive, data)
    print(f"Parallel: {time.time() - start:.2f}s")
```

### Process Pool Executor

```python
from concurrent.futures import ProcessPoolExecutor

def heavy_computation(x):
    return x ** 2 + x ** 3

numbers = list(range(100))

with ProcessPoolExecutor() as executor:
    results = list(executor.map(heavy_computation, numbers))
```

---

## 🌊 Asynchronous Programming

**Asyncio** enables concurrent I/O-bound tasks in a single thread using an event loop:

```python
import asyncio

async def fetch_data(name, delay):
    print(f"Started fetching {name}")
    await asyncio.sleep(delay)   # non-blocking sleep
    print(f"Finished fetching {name}")
    return f"Data from {name}"

async def main():
    # Run tasks concurrently
    tasks = [
        fetch_data("API-1", 2),
        fetch_data("API-2", 1),
        fetch_data("API-3", 3),
    ]
    results = await asyncio.gather(*tasks)   # wait for all
    print(f"Results: {results}")

asyncio.run(main())
```

Output:
```
Started fetching API-1
Started fetching API-2
Started fetching API-3
Finished fetching API-2
Finished fetching API-1
Finished fetching API-3
Results: ['Data from API-1', 'Data from API-2', 'Data from API-3']
```

### Async Context Manager and Async Generator

```python
import asyncio

class AsyncDB:
    async def __aenter__(self):
        print("Connecting to DB...")
        await asyncio.sleep(0.1)
        return self

    async def __aexit__(self, *args):
        print("Disconnecting from DB.")

async def gen_numbers(n):
    for i in range(n):
        await asyncio.sleep(0.1)
        yield i

async def main():
    async with AsyncDB() as db:
        print("Using DB connection")

    async for num in gen_numbers(3):
        print(num)

asyncio.run(main())
```

---

## 🧠 Memory Management

### Reference Counting

Python uses **reference counting** as its primary garbage collection mechanism:

```python
import sys

# Check reference count
a = [1, 2, 3]
b = a             # b references the same list object
print(sys.getrefcount(a))   # 3 (a, b, and the getrefcount argument)

del b             # reference count decreases
# When count reaches 0, object is deallocated
```

### Garbage Collector

Python's `gc` module handles **cyclic references** (objects referring to each other):

```python
import gc

# Enable/disable garbage collector
gc.enable()
gc.disable()

# Force a collection cycle
gc.collect()

# Class with __del__ (destructor) — called when object is collected
class ManagedResource:
    def __init__(self, name):
        self.name = name
        print(f"Created: {self.name}")

    def __del__(self):
        print(f"Cleaned up: {self.name}")

r = ManagedResource("Resource A")
del r   # triggers __del__
```

### Memory Optimization Tips

```python
# Use __slots__ to reduce memory per instance
class WithSlots:
    __slots__ = ["x", "y"]   # limits attributes to just x and y
    def __init__(self, x, y):
        self.x = x
        self.y = y

# Use generators instead of lists for large data
total = sum(x**2 for x in range(1_000_000))   # generator, not list

# Use array for homogeneous numeric data
from array import array
nums = array('i', range(1_000_000))   # more memory-efficient than list
```

---

## 🏗️ Design Patterns

### Singleton Pattern

Ensures only one instance of a class exists:

```python
class Singleton:
    _instance = None

    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self, value):
        self.value = value

s1 = Singleton(10)
s2 = Singleton(20)
print(s1 is s2)     # True — same instance
print(s1.value)     # 20 — value was overwritten
```

### Factory Pattern

Creates objects without specifying the exact class:

```python
from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def speak(self):
        pass

class Dog(Animal):
    def speak(self):
        return "Woof!"

class Cat(Animal):
    def speak(self):
        return "Meow!"

class Bird(Animal):
    def speak(self):
        return "Tweet!"

class AnimalFactory:
    _animals = {
        "dog": Dog,
        "cat": Cat,
        "bird": Bird,
    }

    @classmethod
    def create(cls, animal_type: str) -> Animal:
        animal_class = cls._animals.get(animal_type.lower())
        if not animal_class:
            raise ValueError(f"Unknown animal type: {animal_type}")
        return animal_class()

dog = AnimalFactory.create("dog")
cat = AnimalFactory.create("cat")
print(dog.speak())   # Woof!
print(cat.speak())   # Meow!
```

### Observer Pattern

Defines a subscription mechanism to notify multiple objects about events:

```python
from typing import List, Callable

class EventEmitter:
    def __init__(self):
        self._listeners: dict[str, List[Callable]] = {}

    def on(self, event: str, callback: Callable):
        self._listeners.setdefault(event, []).append(callback)

    def emit(self, event: str, *args, **kwargs):
        for callback in self._listeners.get(event, []):
            callback(*args, **kwargs)

# Usage
emitter = EventEmitter()

emitter.on("login", lambda user: print(f"Logger: {user} logged in"))
emitter.on("login", lambda user: print(f"Notifier: Welcome, {user}!"))
emitter.on("logout", lambda user: print(f"Logger: {user} logged out"))

emitter.emit("login", "Alice")
emitter.emit("logout", "Alice")
```

Output:
```
Logger: Alice logged in
Notifier: Welcome, Alice!
Logger: Alice logged out
```

---

> **📝 Note:** All code examples in this file use **Python 3.10+** syntax. Asyncio requires Python 3.4+. `match/case` requires Python 3.10+. `ProcessPoolExecutor` and `ThreadPoolExecutor` require Python 3.2+. The `|` syntax for Union types requires Python 3.10+.
