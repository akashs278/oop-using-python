## Table of Contents
- [Strings](#-strings)
- [Lists](#-lists)
- [Tuples](#-tuples)
- [Sets](#-sets)
- [Dictionaries](#-dictionaries)
- [Comparison of Built-in Structures](#-comparison-of-built-in-structures)
- [collections Module](#-collections-module)
- [Stack and Queue Implementations](#-stack-and-queue-implementations)

---

## 📝 Strings

A **string** is an **immutable sequence of characters**. Strings are one of the most-used data types in Python.

### Creating Strings

```python
single = 'Hello'
double = "World"
triple = """This is a
multi-line string"""

# Raw string (ignores escape sequences)
raw = r"C:\Users\name\Documents"
print(raw)   # C:\Users\name\Documents
```

### String Indexing and Slicing

```python
text = "Python"
#       012345   ← positive indices
#      -654321   ← negative indices

print(text[0])    # P
print(text[-1])   # n
print(text[1:4])  # yth
print(text[:3])   # Pyt
print(text[3:])   # hon
print(text[::-1]) # nohtyP  (reversed)
```

### Common String Methods

```python
s = "  Hello, World!  "

print(s.strip())           # "Hello, World!"     (remove whitespace)
print(s.lower())           # "  hello, world!  "
print(s.upper())           # "  HELLO, WORLD!  "
print(s.replace("World", "Python"))  # "  Hello, Python!  "
print(s.find("World"))     # 9
print(s.count("l"))        # 3
print("hello".capitalize()) # "Hello"
print("hello world".title()) # "Hello World"
print("  ".isspace())       # True
print("123".isdigit())      # True
print("abc".isalpha())      # True
```

### String Formatting

```python
name = "Alice"
score = 98.756

# f-strings (recommended, Python 3.6+)
print(f"Name: {name}, Score: {score:.2f}")  # Name: Alice, Score: 98.76

# format() method
print("Name: {}, Score: {:.2f}".format(name, score))

# Padding and alignment
print(f"{'left':<10}|")   # left      |
print(f"{'center':^10}|") #   center  |
print(f"{'right':>10}|")  #      right|
```

### Splitting and Joining

```python
csv_line = "Alice,25,Engineer,Mumbai"
parts = csv_line.split(",")
print(parts)   # ['Alice', '25', 'Engineer', 'Mumbai']

words = ["Python", "is", "awesome"]
sentence = " ".join(words)
print(sentence)   # Python is awesome
```

---

## 📋 Lists

A **list** is an **ordered, mutable** collection that can hold items of any type.

### Creating Lists

```python
empty = []
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True, None]
nested = [[1, 2], [3, 4], [5, 6]]
```

### Accessing Elements

```python
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

print(fruits[0])    # apple
print(fruits[-1])   # elderberry
print(fruits[1:4])  # ['banana', 'cherry', 'date']
print(fruits[::2])  # ['apple', 'cherry', 'elderberry']
```

### Modifying Lists

```python
fruits = ["apple", "banana", "cherry"]

fruits[1] = "mango"           # replace by index
fruits.append("pineapple")    # add to end
fruits.insert(1, "avocado")   # insert at index
fruits.extend(["kiwi", "pear"]) # add multiple items

print(fruits)
# ['apple', 'avocado', 'mango', 'cherry', 'pineapple', 'kiwi', 'pear']
```

### Removing Elements

```python
fruits = ["apple", "banana", "cherry", "banana"]

fruits.remove("banana")   # removes first occurrence
print(fruits)             # ['apple', 'cherry', 'banana']

popped = fruits.pop()     # removes and returns last element
print(popped)             # banana

popped_index = fruits.pop(0)  # removes and returns element at index 0
print(popped_index)           # apple

fruits = ["apple", "banana", "cherry"]
del fruits[1]             # delete by index
print(fruits)             # ['apple', 'cherry']

fruits.clear()            # remove all elements
print(fruits)             # []
```

### Searching and Sorting

```python
numbers = [3, 1, 4, 1, 5, 9, 2, 6]

print(numbers.index(5))   # 4 (index of first occurrence)
print(numbers.count(1))   # 2 (number of occurrences)

numbers.sort()
print(numbers)   # [1, 1, 2, 3, 4, 5, 6, 9]

numbers.sort(reverse=True)
print(numbers)   # [9, 6, 5, 4, 3, 2, 1, 1]

words = ["banana", "apple", "cherry"]
words.sort(key=len)   # sort by length
print(words)   # ['apple', 'banana', 'cherry']

numbers.reverse()   # reverse in place
```

### List Comprehensions (Quick Reference)

```python
squares = [x**2 for x in range(1, 6)]
evens = [x for x in range(20) if x % 2 == 0]
flat = [item for row in [[1,2],[3,4]] for item in row]
```

---

## 🔐 Tuples

A **tuple** is an **ordered, immutable** collection. Once created, its elements cannot be changed.

### Creating Tuples

```python
empty = ()
single = (42,)          # note the trailing comma
coordinates = (10.5, 20.3)
mixed = (1, "hello", 3.14)
no_parens = 1, 2, 3     # parentheses are optional
```

### Why Use Tuples?

| Feature              | Tuple                           | List                            |
| -------------------- | ------------------------------- | ------------------------------- |
| Mutability           | Immutable (cannot be changed)   | Mutable (can be changed)        |
| Performance          | Faster to iterate               | Slightly slower                 |
| Use case             | Fixed data (coordinates, config)| Dynamic collections             |
| Can be dict key      | Yes (hashable)                  | No (unhashable)                 |
| Memory               | Less memory                     | More memory                     |

### Accessing Elements

```python
point = (3, 7, 2)
print(point[0])    # 3
print(point[-1])   # 2
print(point[0:2])  # (3, 7)
```

### Tuple Unpacking

```python
# Basic unpacking
x, y, z = (10, 20, 30)
print(x, y, z)   # 10 20 30

# Extended unpacking
first, *rest = (1, 2, 3, 4, 5)
print(first)   # 1
print(rest)    # [2, 3, 4, 5]

*start, last = (1, 2, 3, 4, 5)
print(start)   # [1, 2, 3, 4]
print(last)    # 5

# Swap variables
a, b = 10, 20
a, b = b, a
print(a, b)   # 20 10
```

### Named Tuples

For more readable tuples with named fields:

```python
from collections import namedtuple

Point = namedtuple("Point", ["x", "y"])
p = Point(3, 7)
print(p.x)         # 3
print(p.y)         # 7
print(p)           # Point(x=3, y=7)

Person = namedtuple("Person", ["name", "age", "city"])
alice = Person("Alice", 25, "Mumbai")
print(alice.name)  # Alice
```

---

## 🎲 Sets

A **set** is an **unordered, mutable** collection of **unique** values.

### Creating Sets

```python
empty = set()          # NOT {}, which creates an empty dict
numbers = {1, 2, 3, 4, 5}
duplicates = {1, 2, 2, 3, 3, 3}
print(duplicates)   # {1, 2, 3}  ← duplicates removed
```

### Common Set Operations

```python
s = {3, 1, 4, 1, 5, 9, 2, 6}

s.add(7)           # add single element
s.update([8, 10])  # add multiple elements
s.remove(1)        # remove (raises KeyError if not found)
s.discard(99)      # remove (no error if not found)
popped = s.pop()   # remove and return arbitrary element
s.clear()          # remove all elements
```

### Mathematical Set Operations

```python
a = {1, 2, 3, 4, 5}
b = {3, 4, 5, 6, 7}

print(a | b)         # Union: {1, 2, 3, 4, 5, 6, 7}
print(a & b)         # Intersection: {3, 4, 5}
print(a - b)         # Difference (in a but not b): {1, 2}
print(a ^ b)         # Symmetric difference: {1, 2, 6, 7}

print(a.issubset(b))    # False
print({3,4}.issubset(a)) # True
print(a.issuperset({1,2})) # True
print(a.isdisjoint({6,7})) # True (no common elements)
```

### Practical Use: Removing Duplicates

```python
scores = [95, 87, 95, 72, 87, 100, 72]
unique_scores = list(set(scores))
unique_scores.sort()
print(unique_scores)   # [72, 87, 95, 100]
```

---

## 🗺️ Dictionaries

A **dictionary** is a **mutable, ordered** (Python 3.7+) collection of **key-value pairs**.

### Creating Dictionaries

```python
empty = {}
student = {"name": "Alice", "age": 20, "grade": "A"}
using_dict = dict(name="Bob", age=22)
from_pairs = dict([("x", 1), ("y", 2)])
```

### Accessing Values

```python
student = {"name": "Alice", "age": 20, "grade": "A"}

print(student["name"])             # Alice
print(student.get("age"))          # 20
print(student.get("score", 0))     # 0 (default if key missing)
```

### Modifying Dictionaries

```python
student = {"name": "Alice", "age": 20}

student["grade"] = "A"        # add new key
student["age"] = 21           # update existing key
student.update({"city": "Mumbai", "age": 22})  # update multiple
del student["city"]           # delete a key
popped = student.pop("grade", None)  # remove and return value
```

### Iterating

```python
student = {"name": "Alice", "age": 20, "grade": "A"}

# Iterate over keys
for key in student:
    print(key)

# Iterate over values
for value in student.values():
    print(value)

# Iterate over key-value pairs
for key, value in student.items():
    print(f"{key}: {value}")
```

### Dictionary Methods

```python
d = {"a": 1, "b": 2, "c": 3}

print(d.keys())    # dict_keys(['a', 'b', 'c'])
print(d.values())  # dict_values([1, 2, 3])
print(d.items())   # dict_items([('a', 1), ('b', 2), ('c', 3)])

# setdefault — set value only if key doesn't exist
d.setdefault("d", 4)
d.setdefault("a", 99)  # 'a' already exists, no change
print(d)   # {'a': 1, 'b': 2, 'c': 3, 'd': 4}

# Merging dictionaries (Python 3.9+)
d1 = {"x": 1}
d2 = {"y": 2}
merged = d1 | d2
print(merged)   # {'x': 1, 'y': 2}
```

### Nested Dictionaries

```python
employees = {
    "E001": {"name": "Alice", "dept": "Engineering", "salary": 85000},
    "E002": {"name": "Bob", "dept": "Marketing", "salary": 72000},
    "E003": {"name": "Carol", "dept": "Engineering", "salary": 91000},
}

for emp_id, info in employees.items():
    print(f"{emp_id}: {info['name']} - {info['dept']}")
```

---

## 📊 Comparison of Built-in Structures

| Feature          | List `[]`       | Tuple `()`     | Set `{}`        | Dict `{k:v}`        |
| ---------------- | --------------- | -------------- | --------------- | ------------------- |
| Ordered          | ✅ Yes          | ✅ Yes         | ❌ No           | ✅ Yes (3.7+)       |
| Mutable          | ✅ Yes          | ❌ No          | ✅ Yes          | ✅ Yes              |
| Duplicates       | ✅ Allowed      | ✅ Allowed     | ❌ Not allowed  | Keys: ❌, Values: ✅|
| Indexed          | ✅ Yes          | ✅ Yes         | ❌ No           | By key              |
| Hashable         | ❌ No           | ✅ Yes         | ❌ No           | ❌ No               |
| Use case         | Dynamic data    | Fixed records  | Unique items    | Key-value mapping   |

---

## 🧰 `collections` Module

The `collections` module provides specialized container types:

### `deque` — Double-Ended Queue

Efficient insertions and removals from **both ends** (O(1)):

```python
from collections import deque

dq = deque([1, 2, 3])
dq.append(4)        # add to right: deque([1, 2, 3, 4])
dq.appendleft(0)    # add to left:  deque([0, 1, 2, 3, 4])
dq.pop()            # remove from right: 4
dq.popleft()        # remove from left:  0

# Rotate
dq = deque([1, 2, 3, 4, 5])
dq.rotate(2)        # deque([4, 5, 1, 2, 3])

# Fixed-size deque (keeps only last n elements)
log = deque(maxlen=3)
for i in range(6):
    log.append(i)
print(log)   # deque([3, 4, 5], maxlen=3)
```

### `Counter` — Count Hashable Objects

```python
from collections import Counter

words = ["apple", "banana", "apple", "cherry", "banana", "apple"]
count = Counter(words)

print(count)              # Counter({'apple': 3, 'banana': 2, 'cherry': 1})
print(count["apple"])     # 3
print(count.most_common(2))  # [('apple', 3), ('banana', 2)]

# Counter arithmetic
c1 = Counter("aabbc")
c2 = Counter("bcc")
print(c1 + c2)   # Counter({'c': 3, 'b': 2, 'a': 2})
print(c1 - c2)   # Counter({'a': 2, 'b': 1})
```

### `defaultdict` — Dictionary with Default Values

```python
from collections import defaultdict

# Group words by first letter
words = ["apple", "avocado", "banana", "blueberry", "cherry"]

grouped = defaultdict(list)
for word in words:
    grouped[word[0]].append(word)

print(dict(grouped))
# {'a': ['apple', 'avocado'], 'b': ['banana', 'blueberry'], 'c': ['cherry']}
```

### `OrderedDict` — Dictionary that Remembers Insertion Order

```python
from collections import OrderedDict

# Before Python 3.7, regular dicts didn't guarantee order
od = OrderedDict()
od["first"] = 1
od["second"] = 2
od["third"] = 3

# move_to_end
od.move_to_end("first")
print(list(od.keys()))   # ['second', 'third', 'first']
```

### `namedtuple` — Tuple with Named Fields

```python
from collections import namedtuple

# Define
Point3D = namedtuple("Point3D", ["x", "y", "z"])
Color = namedtuple("Color", "red green blue")

p = Point3D(1, 2, 3)
print(p.x, p.y, p.z)    # 1 2 3
print(p[0], p[1])        # 1 2  ← also works by index
print(p._asdict())       # {'x': 1, 'y': 2, 'z': 3}

# Replace values (creates a new namedtuple)
p2 = p._replace(z=10)
print(p2)   # Point3D(x=1, y=2, z=10)
```

---

## 🏗️ Stack and Queue Implementations

### Stack (LIFO — Last In, First Out)

```python
# Using a list as a stack
stack = []

stack.append(10)   # push
stack.append(20)
stack.append(30)
print(stack)       # [10, 20, 30]

top = stack.pop()  # pop (removes last = top)
print(top)         # 30
print(stack)       # [10, 20]

print(stack[-1])   # peek (view top without removing)
print(len(stack))  # size
print(not stack)   # is_empty → False
```

### Queue (FIFO — First In, First Out)

```python
from collections import deque

# Using deque for O(1) enqueue and dequeue
queue = deque()

queue.append("Alice")   # enqueue
queue.append("Bob")
queue.append("Carol")
print(queue)            # deque(['Alice', 'Bob', 'Carol'])

first = queue.popleft() # dequeue (removes first)
print(first)            # Alice
print(queue)            # deque(['Bob', 'Carol'])

print(queue[0])         # peek (front element)
```

### Priority Queue

```python
import heapq

# Min-heap (smallest element has highest priority)
tasks = []
heapq.heappush(tasks, (3, "Low priority task"))
heapq.heappush(tasks, (1, "High priority task"))
heapq.heappush(tasks, (2, "Medium priority task"))

while tasks:
    priority, task = heapq.heappop(tasks)
    print(f"[{priority}] {task}")
```

Output:
```
[1] High priority task
[2] Medium priority task
[3] Low priority task
```

---

> **📝 Note:** All code examples in this file use **Python 3.7+** syntax. Dictionary ordering requires Python 3.7+. The `|` operator for merging dicts requires Python 3.9+. The `collections` module is part of Python's standard library — no installation needed.
