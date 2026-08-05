## Table of Contents
- [Opening and Closing Files](#-opening-and-closing-files)
- [File Modes](#-file-modes)
- [Reading Files](#-reading-files)
- [Writing Files](#-writing-files)
- [The with Statement (Best Practice)](#-the-with-statement-best-practice)
- [Working with CSV](#-working-with-csv)
- [Working with JSON](#-working-with-json)
- [File and Directory Operations](#-file-and-directory-operations)

---

## 📂 Opening and Closing Files

In Python, the `open()` function is used to open a file. It returns a **file object** (also called a file handle):

```python
# Basic syntax
file = open("filename.txt", mode)

# Always close the file when done
file.close()
```

The `open()` function signature:
```python
open(file, mode='r', encoding=None, errors=None, newline=None, ...)
```

### Parameters

| Parameter  | Description                                          |
| ---------- | ---------------------------------------------------- |
| `file`     | Path to the file (string or path-like object)        |
| `mode`     | File access mode (see table below)                   |
| `encoding` | Character encoding (e.g., `'utf-8'`, `'ascii'`)      |
| `errors`   | How to handle encoding errors (`'strict'`, `'ignore'`)|

---

## 🔑 File Modes

| Mode   | Name           | Description                                          |
| ------ | -------------- | ---------------------------------------------------- |
| `'r'`  | Read           | Default. Read only. File must exist.                 |
| `'w'`  | Write          | Write only. Creates file or **overwrites** existing. |
| `'a'`  | Append         | Write only. Creates file or **appends** to existing. |
| `'x'`  | Exclusive      | Write only. Creates new file; **fails if exists**.   |
| `'r+'` | Read + Write   | Read and write. File must exist.                     |
| `'w+'` | Write + Read   | Read and write. Creates or overwrites.               |
| `'a+'` | Append + Read  | Read and append. Creates or appends.                 |
| `'rb'` | Read Binary    | Read bytes (images, audio, etc.)                     |
| `'wb'` | Write Binary   | Write bytes.                                         |
| `'ab'` | Append Binary  | Append bytes.                                        |

```python
# Text mode (default) — reads/writes strings
file = open("notes.txt", "r")

# Binary mode — reads/writes bytes
file = open("image.png", "rb")
```

---

## 📖 Reading Files

### `read()` — Read Entire File

```python
# Read all content as a single string
with open("sample.txt", "r", encoding="utf-8") as file:
    content = file.read()
    print(content)
```

### `readline()` — Read One Line

```python
with open("sample.txt", "r", encoding="utf-8") as file:
    line1 = file.readline()   # reads first line (including \n)
    line2 = file.readline()   # reads second line
    print(repr(line1))
    print(repr(line2))
```

### `readlines()` — Read All Lines as a List

```python
with open("sample.txt", "r", encoding="utf-8") as file:
    lines = file.readlines()   # returns a list of strings

for i, line in enumerate(lines, 1):
    print(f"{i}: {line.strip()}")
```

### Iterating Line by Line (Most Memory-Efficient)

```python
with open("large_file.txt", "r", encoding="utf-8") as file:
    for line in file:              # file object is iterable
        print(line.strip())        # strip removes trailing \n
```

### Reading a Specific Amount

```python
with open("sample.txt", "r", encoding="utf-8") as file:
    chunk = file.read(50)    # read first 50 characters
    print(chunk)

    file.seek(0)             # move cursor back to start
    first_100 = file.read(100)
```

### Checking File Position

```python
with open("sample.txt", "r") as file:
    print(file.tell())       # 0 — position at start
    file.read(10)
    print(file.tell())       # 10 — after reading 10 chars
    file.seek(0)             # jump back to start
    print(file.tell())       # 0 again
```

---

## ✏️ Writing Files

### `write()` — Write a String

```python
with open("output.txt", "w", encoding="utf-8") as file:
    file.write("Hello, World!\n")
    file.write("This is the second line.\n")
    chars_written = file.write("Third line.\n")
    print(f"Wrote {chars_written} characters in last write.")
```

> **Warning:** Mode `"w"` **overwrites** existing content. Use `"a"` to append.

### `writelines()` — Write a List of Lines

```python
lines = [
    "Line 1\n",
    "Line 2\n",
    "Line 3\n",
]

with open("output.txt", "w", encoding="utf-8") as file:
    file.writelines(lines)
```

### Appending to an Existing File

```python
with open("log.txt", "a", encoding="utf-8") as file:
    from datetime import datetime
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    file.write(f"[{timestamp}] Application started.\n")
```

---

## 🏆 The `with` Statement (Best Practice)

The `with` statement is the **recommended** way to work with files. It automatically closes the file when the block exits — even if an exception occurs.

```python
# ❌ Manual approach — risk of file not being closed
file = open("data.txt", "r")
content = file.read()
file.close()   # might be missed if an exception occurs above

# ✅ Best practice — automatic cleanup
with open("data.txt", "r", encoding="utf-8") as file:
    content = file.read()
# File is guaranteed to be closed here
```

### Complete Read-Process-Write Example

```python
def process_grades(input_file, output_file):
    """Read student grades, calculate average, write results."""
    try:
        with open(input_file, "r", encoding="utf-8") as infile:
            lines = infile.readlines()

        results = []
        for line in lines:
            name, *scores_str = line.strip().split(",")
            scores = [float(s) for s in scores_str]
            avg = sum(scores) / len(scores)
            results.append(f"{name}: avg = {avg:.1f}\n")

        with open(output_file, "w", encoding="utf-8") as outfile:
            outfile.writelines(results)

        print(f"Results written to {output_file}")

    except FileNotFoundError:
        print(f"File not found: {input_file}")
    except ValueError as e:
        print(f"Data format error: {e}")

# process_grades("students.txt", "results.txt")
```

---

## 📊 Working with CSV

The `csv` module makes reading and writing CSV files simple:

### Reading CSV

```python
import csv

# Read as list of rows
with open("students.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.reader(file)
    header = next(reader)   # read and skip the header
    print(f"Columns: {header}")

    for row in reader:
        print(row)
```

```python
# Read as list of dictionaries (uses header row as keys)
with open("students.csv", "r", newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(f"{row['name']}: {row['score']}")
```

### Writing CSV

```python
import csv

students = [
    {"name": "Alice", "age": 20, "grade": "A"},
    {"name": "Bob", "age": 22, "grade": "B"},
    {"name": "Carol", "age": 21, "grade": "A+"},
]

with open("students.csv", "w", newline="", encoding="utf-8") as file:
    fieldnames = ["name", "age", "grade"]
    writer = csv.DictWriter(file, fieldnames=fieldnames)

    writer.writeheader()        # writes: name,age,grade
    writer.writerows(students)  # writes all rows

print("CSV file created.")
```

### CSV File Contents
```
name,age,grade
Alice,20,A
Bob,22,B
Carol,21,A+
```

### Handling Different Delimiters

```python
# Tab-separated values (TSV)
with open("data.tsv", "r", newline="") as file:
    reader = csv.reader(file, delimiter="\t")
    for row in reader:
        print(row)
```

---

## 🔵 Working with JSON

The `json` module handles reading and writing JSON data:

### Writing JSON (`json.dump` / `json.dumps`)

```python
import json

data = {
    "name": "Alice",
    "age": 25,
    "skills": ["Python", "SQL", "Git"],
    "address": {
        "city": "Mumbai",
        "pincode": "400001"
    },
    "is_employed": True,
    "salary": None
}

# Write to file
with open("profile.json", "w", encoding="utf-8") as file:
    json.dump(data, file, indent=4)   # indent for pretty printing

# Convert to JSON string
json_string = json.dumps(data, indent=2)
print(json_string)
```

### Reading JSON (`json.load` / `json.loads`)

```python
import json

# Read from file
with open("profile.json", "r", encoding="utf-8") as file:
    profile = json.load(file)

print(profile["name"])        # Alice
print(profile["skills"])      # ['Python', 'SQL', 'Git']
print(profile["address"]["city"])  # Mumbai

# Parse JSON string
json_str = '{"x": 10, "y": 20}'
point = json.loads(json_str)
print(point["x"])   # 10
```

### JSON Data Type Mapping

| Python Type | JSON Type  |
| ----------- | ---------- |
| `dict`      | `object`   |
| `list`      | `array`    |
| `str`       | `string`   |
| `int`       | `number`   |
| `float`     | `number`   |
| `True`      | `true`     |
| `False`     | `false`    |
| `None`      | `null`     |

### Practical: Config File Pattern

```python
import json
from pathlib import Path

CONFIG_FILE = Path("config.json")

def load_config():
    """Load config or return defaults."""
    defaults = {
        "debug": False,
        "max_connections": 10,
        "timeout": 30,
        "log_level": "INFO"
    }
    if CONFIG_FILE.exists():
        with open(CONFIG_FILE, "r") as f:
            return json.load(f)
    return defaults

def save_config(config):
    """Save config to file."""
    with open(CONFIG_FILE, "w") as f:
        json.dump(config, f, indent=4)

config = load_config()
config["debug"] = True
save_config(config)
```

---

## 🗂️ File and Directory Operations

### `os` Module

```python
import os

# Current working directory
cwd = os.getcwd()
print(cwd)

# List directory contents
files = os.listdir(".")   # "." means current directory
print(files)

# Create directories
os.mkdir("new_folder")              # create one directory
os.makedirs("parent/child/grandchild", exist_ok=True)  # create nested

# Rename / Move
os.rename("old_name.txt", "new_name.txt")

# Delete
os.remove("file_to_delete.txt")    # delete a file
os.rmdir("empty_folder")           # delete empty directory

# Check existence
print(os.path.exists("myfile.txt"))
print(os.path.isfile("myfile.txt"))
print(os.path.isdir("myfolder"))

# Join paths (cross-platform)
filepath = os.path.join("data", "reports", "sales.csv")
print(filepath)   # data/reports/sales.csv (on Linux/Mac)

# Get file info
size = os.path.getsize("myfile.txt")
print(f"Size: {size} bytes")
```

### `pathlib` Module (Modern, Recommended)

`pathlib` provides an object-oriented interface to file system paths:

```python
from pathlib import Path

# Create a Path object
p = Path("data/reports/sales.csv")

# Path components
print(p.name)       # sales.csv
print(p.stem)       # sales
print(p.suffix)     # .csv
print(p.parent)     # data/reports
print(p.parts)      # ('data', 'reports', 'sales.csv')

# Check existence
print(p.exists())
print(p.is_file())
print(p.is_dir())

# Create directories
Path("output/results").mkdir(parents=True, exist_ok=True)

# Reading and writing
p = Path("notes.txt")
p.write_text("Hello, Pathlib!", encoding="utf-8")
content = p.read_text(encoding="utf-8")
print(content)   # Hello, Pathlib!

# Bytes
p.write_bytes(b"Binary data")
data = p.read_bytes()
```

### Listing Files with Patterns (`glob`)

```python
from pathlib import Path

folder = Path(".")

# All Python files in current directory
for py_file in folder.glob("*.py"):
    print(py_file)

# All Python files in all subdirectories (recursive)
for py_file in folder.rglob("*.py"):
    print(py_file)

# All text and markdown files
all_docs = list(folder.glob("*.txt")) + list(folder.glob("*.md"))
```

### Walking Directory Trees

```python
import os

# Walk through all files in a directory tree
for root, dirs, files in os.walk("my_project"):
    print(f"Directory: {root}")
    for filename in files:
        filepath = os.path.join(root, filename)
        print(f"  File: {filepath}")
```

### File Size and Statistics

```python
from pathlib import Path
import os
from datetime import datetime

p = Path("myfile.txt")
stat = p.stat()

print(f"Size: {stat.st_size} bytes")
print(f"Created: {datetime.fromtimestamp(stat.st_ctime)}")
print(f"Modified: {datetime.fromtimestamp(stat.st_mtime)}")
print(f"Accessed: {datetime.fromtimestamp(stat.st_atime)}")
```

---

> **📝 Note:** All code examples in this file use **Python 3.6+** syntax. The `pathlib` module is available since Python 3.4. The `csv` and `json` modules are part of the standard library — no installation required. Always use `encoding="utf-8"` when opening text files for consistent cross-platform behavior.
