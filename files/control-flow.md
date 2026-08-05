## Table of Contents
- [Conditional Statements](#-conditional-statements)
  - [if](#if)
  - [if-else](#if-else)
  - [elif](#elif)
  - [match / case (Python 3.10+)](#match--case-python-310)
- [Loops](#-loops)
  - [for Loop](#for-loop)
  - [while Loop](#while-loop)
  - [range() Function](#range-function)
  - [Nested Loops](#nested-loops)
  - [Loop with else](#loop-with-else)
- [Control Statements](#-control-statements)
  - [break](#break)
  - [continue](#continue)
  - [pass](#pass)
  - [return](#return)
- [Comprehensions](#-comprehensions)
  - [List Comprehensions](#list-comprehensions)
  - [Dictionary Comprehensions](#dictionary-comprehensions)
  - [Set Comprehensions](#set-comprehensions)
  - [Generator Expressions](#generator-expressions)

---

## 🔀 Conditional Statements

Conditional statements allow a program to make decisions — executing different blocks of code depending on whether a condition is `True` or `False`.

---

### `if`

The simplest form — runs a block only if the condition is true:

```python
temperature = 35

if temperature > 30:
    print("It's hot outside!")
    print("Stay hydrated.")
```

Output:
```
It's hot outside!
Stay hydrated.
```

Here:
- The condition `temperature > 30` evaluates to `True`.
- Both indented lines execute.
- If the condition were `False`, nothing would print.

---

### `if-else`

Provides an alternative block to execute when the condition is `False`:

```python
age = 16

if age >= 18:
    print("You are eligible to vote.")
else:
    print("You are not old enough to vote yet.")
```

Output:
```
You are not old enough to vote yet.
```

### How It Works
```
Condition evaluated
        │
   ┌────┴────┐
  True      False
   │          │
 if block  else block
   │          │
   └────┬─────┘
    continues...
```

---

### `elif`

Allows checking multiple conditions in sequence. Only the first `True` branch executes:

```python
score = 78

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

Output:
```
Grade: C
```

Here:
- Python checks each condition from top to bottom.
- As soon as one is `True`, it executes that block and skips the rest.

---

### `match` / `case` (Python 3.10+)

Python's structural pattern matching — similar to `switch` in other languages but far more powerful:

```python
command = "quit"

match command:
    case "start":
        print("Starting the program...")
    case "pause":
        print("Pausing...")
    case "resume":
        print("Resuming...")
    case "quit":
        print("Exiting. Goodbye!")
    case _:
        print(f"Unknown command: {command}")
```

Output:
```
Exiting. Goodbye!
```

#### Matching with conditions (guards)

```python
point = (3, 0)

match point:
    case (0, 0):
        print("Origin")
    case (x, 0):
        print(f"On X-axis at x={x}")
    case (0, y):
        print(f"On Y-axis at y={y}")
    case (x, y):
        print(f"Point at ({x}, {y})")
```

Output:
```
On X-axis at x=3
```

#### Matching types

```python
value = 42

match value:
    case int(n) if n > 0:
        print(f"Positive integer: {n}")
    case int(n):
        print(f"Non-positive integer: {n}")
    case str(s):
        print(f"String: {s}")
    case _:
        print("Something else")
```

---

## 🔁 Loops

Loops allow a block of code to be executed **repeatedly** until a condition is met.

---

### `for` Loop

The `for` loop iterates over any **iterable** — a list, tuple, string, range, dictionary, etc.:

```python
# Iterating over a list
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print(f"I like {fruit}")
```

Output:
```
I like apple
I like banana
I like cherry
```

```python
# Iterating over a string
for char in "Python":
    print(char, end=" ")
```

Output:
```
P y t h o n
```

```python
# Iterating over a dictionary
student = {"name": "Alice", "age": 20, "grade": "A"}

for key, value in student.items():
    print(f"{key}: {value}")
```

Output:
```
name: Alice
age: 20
grade: A
```

#### `enumerate()` — Loop with Index

```python
colors = ["red", "green", "blue"]

for index, color in enumerate(colors):
    print(f"{index}: {color}")
```

Output:
```
0: red
1: green
2: blue
```

#### `zip()` — Loop over multiple iterables

```python
names = ["Alice", "Bob", "Carol"]
scores = [95, 87, 92]

for name, score in zip(names, scores):
    print(f"{name}: {score}")
```

Output:
```
Alice: 95
Bob: 87
Carol: 92
```

---

### `while` Loop

The `while` loop repeats as long as its condition remains `True`:

```python
count = 1

while count <= 5:
    print(f"Count: {count}")
    count += 1
```

Output:
```
Count: 1
Count: 2
Count: 3
Count: 4
Count: 5
```

#### Infinite loop with `break`

```python
while True:
    user_input = input("Type 'quit' to exit: ")
    if user_input == "quit":
        print("Goodbye!")
        break
    print(f"You entered: {user_input}")
```

> **Warning:** Always ensure a `while` loop has a reachable exit condition to prevent an infinite loop.

---

### `range()` Function

`range()` generates a sequence of numbers and is commonly used with `for` loops:

```python
# range(stop) — 0 to stop-1
for i in range(5):
    print(i, end=" ")   # 0 1 2 3 4

# range(start, stop)
for i in range(2, 7):
    print(i, end=" ")   # 2 3 4 5 6

# range(start, stop, step)
for i in range(0, 20, 5):
    print(i, end=" ")   # 0 5 10 15

# Counting backwards
for i in range(10, 0, -2):
    print(i, end=" ")   # 10 8 6 4 2
```

---

### Nested Loops

A loop inside another loop. The inner loop completes all its iterations for each iteration of the outer loop:

```python
# Multiplication table
for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i} x {j} = {i * j}")
    print()   # blank line between rows
```

Output:
```
1 x 1 = 1
1 x 2 = 2
1 x 3 = 3

2 x 1 = 2
2 x 2 = 4
2 x 3 = 6

3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
```

```python
# Pattern using nested loops
for row in range(1, 6):
    print("*" * row)
```

Output:
```
*
**
***
****
*****
```

---

### Loop with `else`

Python's unique `else` clause on loops — the `else` block runs **only if the loop completed normally** (not terminated by `break`):

```python
# Searching for a number
numbers = [1, 3, 5, 7, 9]
target = 6

for num in numbers:
    if num == target:
        print(f"Found {target}!")
        break
else:
    print(f"{target} was not found in the list.")
```

Output:
```
6 was not found in the list.
```

```python
# With while loop
n = 2
while n < 10:
    for i in range(2, n):
        if n % i == 0:
            break
    else:
        print(f"{n} is prime")
    n += 1
```

Output:
```
2 is prime
3 is prime
5 is prime
7 is prime
```

---

## 🛑 Control Statements

Control statements alter the flow of a loop or function.

---

### `break`

Immediately **exits** the current loop:

```python
for i in range(10):
    if i == 5:
        break
    print(i, end=" ")
```

Output:
```
0 1 2 3 4
```

```python
# Finding first even number
numbers = [1, 3, 7, 4, 9, 2]

for num in numbers:
    if num % 2 == 0:
        print(f"First even number: {num}")
        break
```

Output:
```
First even number: 4
```

---

### `continue`

**Skips** the current iteration and continues with the next:

```python
for i in range(10):
    if i % 2 == 0:
        continue    # skip even numbers
    print(i, end=" ")
```

Output:
```
1 3 5 7 9
```

```python
# Skip invalid values
data = [10, -1, 25, -3, 0, 42]

for value in data:
    if value <= 0:
        continue    # skip non-positive values
    print(f"Processing: {value}")
```

Output:
```
Processing: 10
Processing: 25
Processing: 42
```

---

### `pass`

A **null statement** — does nothing. Used as a placeholder when a code block is required syntactically but no action is needed yet:

```python
# Placeholder for future implementation
def process_data():
    pass   # TODO: implement this later

class EmptyClass:
    pass   # valid empty class

for i in range(5):
    if i == 2:
        pass   # do nothing for 2, continue as normal
    print(i)
```

Output:
```
0
1
2
3
4
```

---

### `return`

Exits a function and optionally sends a value back to the caller. (Covered in detail in the Functions section.)

```python
def is_even(number):
    if number % 2 == 0:
        return True
    return False

print(is_even(4))   # True
print(is_even(7))   # False
```

---

## ⚡ Comprehensions

Comprehensions provide a concise, readable way to create collections from other iterables — often replacing multi-line loops with a single expressive line.

---

### List Comprehensions

**Syntax:** `[expression for item in iterable if condition]`

```python
# Without comprehension
squares = []
for x in range(1, 6):
    squares.append(x ** 2)

# With comprehension — one line
squares = [x ** 2 for x in range(1, 6)]
print(squares)   # [1, 4, 9, 16, 25]
```

```python
# With condition — filter even numbers
evens = [x for x in range(20) if x % 2 == 0]
print(evens)   # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

```python
# Transform strings
names = ["alice", "bob", "charlie"]
upper_names = [name.upper() for name in names]
print(upper_names)   # ['ALICE', 'BOB', 'CHARLIE']
```

```python
# Nested comprehension (flatten a 2D list)
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flat = [num for row in matrix for num in row]
print(flat)   # [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

---

### Dictionary Comprehensions

**Syntax:** `{key: value for item in iterable if condition}`

```python
# Square numbers as dictionary
squares = {x: x ** 2 for x in range(1, 6)}
print(squares)   # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

```python
# Swap keys and values
original = {"a": 1, "b": 2, "c": 3}
swapped = {v: k for k, v in original.items()}
print(swapped)   # {1: 'a', 2: 'b', 3: 'c'}
```

```python
# Filter a dictionary
scores = {"Alice": 92, "Bob": 65, "Carol": 88, "Dave": 55}
passed = {name: score for name, score in scores.items() if score >= 70}
print(passed)   # {'Alice': 92, 'Carol': 88}
```

---

### Set Comprehensions

**Syntax:** `{expression for item in iterable if condition}`

```python
# Unique squares
numbers = [1, -1, 2, -2, 3, 3, 4]
unique_squares = {x ** 2 for x in numbers}
print(unique_squares)   # {1, 4, 9, 16}
```

```python
# Extract unique first letters
words = ["apple", "avocado", "banana", "blueberry", "cherry"]
first_letters = {word[0] for word in words}
print(first_letters)   # {'a', 'b', 'c'}
```

---

### Generator Expressions

Like list comprehensions but use `()` instead of `[]`. They are **lazy** — values are produced one at a time, saving memory for large datasets:

```python
# List comprehension — creates the whole list in memory
squares_list = [x ** 2 for x in range(1_000_000)]

# Generator expression — computes values one at a time
squares_gen = (x ** 2 for x in range(1_000_000))

# Use next() to get values one by one
gen = (x ** 2 for x in range(5))
print(next(gen))   # 0
print(next(gen))   # 1
print(next(gen))   # 4
```

```python
# Sum using a generator (memory-efficient)
total = sum(x ** 2 for x in range(1, 101))
print(total)   # 338350
```

### Comparison: Loop vs Comprehension

| Feature         | Loop                              | Comprehension                     |
| --------------- | --------------------------------- | --------------------------------- |
| Lines of code   | Multiple lines                    | Single line                       |
| Readability     | Clear for complex logic           | Best for simple transformations   |
| Performance     | Slightly slower                   | Slightly faster (optimized)       |
| Memory          | Depends on implementation         | List: all in memory; Gen: lazy    |
| Use when        | Complex logic, side effects       | Simple transformations/filtering  |

> **📝 Note:** Comprehensions are a powerful Python feature, but avoid overusing them when the logic becomes complex — a regular loop may be more readable.

---

> **📝 Note:** All code examples in this file use **Python 3.10+** syntax. The `match`/`case` statement requires Python 3.10 or later. All other constructs are compatible with Python 3.6+.
