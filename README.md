# 🐍 Python Programming — Complete Deep Guide

> From absolute beginner to advanced expert — theory, examples, and code all in one place.

---

## 📚 Table of Contents

1. [Introduction to Python](#1-introduction-to-python)
2. [Installation & Setup](#2-installation--setup)
3. [Variables & Data Types](#3-variables--data-types)
4. [Operators](#4-operators)
5. [Control Flow](#5-control-flow)
6. [Functions](#6-functions)
7. [Data Structures](#7-data-structures)
8. [Object-Oriented Programming (OOP)](#8-object-oriented-programming-oop)
9. [Modules & Packages](#9-modules--packages)
10. [File Handling](#10-file-handling)
11. [Exception Handling](#11-exception-handling)
12. [Iterators & Generators](#12-iterators--generators)
13. [Decorators](#13-decorators)
14. [Context Managers](#14-context-managers)
15. [Comprehensions](#15-comprehensions)
16. [Lambda, Map, Filter, Reduce](#16-lambda-map-filter-reduce)
17. [Regular Expressions](#17-regular-expressions)
18. [Concurrency & Parallelism](#18-concurrency--parallelism)
19. [Memory Management & Internals](#19-memory-management--internals)
20. [Metaprogramming](#20-metaprogramming)
21. [Design Patterns in Python](#21-design-patterns-in-python)
22. [Testing](#22-testing)
23. [Type Hints & Annotations](#23-type-hints--annotations)
24. [Advanced Standard Library](#24-advanced-standard-library)
25. [Performance Optimization](#25-performance-optimization)

---

## 1. Introduction to Python

### What is Python?

Python is a **high-level**, **interpreted**, **dynamically typed**, **garbage-collected** programming language created by **Guido van Rossum** and first released in **1991**. It emphasizes code readability and follows the **Zen of Python** philosophy.

```python
import this  # prints the Zen of Python
```

**Key Features:**
- Interpreted (no compilation step needed)
- Dynamically typed
- Garbage collected
- Supports multiple paradigms: procedural, OOP, functional
- Huge standard library
- Massive ecosystem (PyPI has 500,000+ packages)

### Python Versions

| Version | Released | Status        |
|---------|----------|---------------|
| 2.7     | 2010     | EOL (dead)    |
| 3.8     | 2019     | Security only |
| 3.10    | 2021     | Active        |
| 3.12    | 2023     | Active        |

Always use **Python 3.10+** for new projects.

---

## 2. Installation & Setup

### Install Python

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install python3 python3-pip

# macOS (with Homebrew)
brew install python

# Windows — download from python.org
```

### Virtual Environments

```bash
# Create
python -m venv myenv

# Activate (Linux/macOS)
source myenv/bin/activate

# Activate (Windows)
myenv\Scripts\activate

# Deactivate
deactivate
```

### Check Version

```python
python --version       # Python 3.12.0
python -c "import sys; print(sys.version)"
```

---

## 3. Variables & Data Types

### Theory

Python variables are **labels/references** pointing to objects in memory. Python is **dynamically typed** — a variable's type is determined at runtime, not declared in advance.

```python
x = 10          # x points to integer object 10
x = "hello"     # now x points to a string object — perfectly valid
```

### Built-in Types

```python
# Integer
age = 25
big_num = 1_000_000     # underscores for readability
hex_val = 0xFF          # 255 in hexadecimal
bin_val = 0b1010        # 10 in binary
oct_val = 0o17          # 15 in octal

# Float
pi = 3.14159
sci = 1.5e-3            # scientific notation: 0.0015

# Complex
z = 3 + 4j
print(z.real, z.imag)   # 3.0  4.0

# Boolean (subclass of int!)
t = True
f = False
print(True + True)      # 2  (True == 1)

# String
name = "Python"
multi = """This is
a multi-line string"""

# NoneType
result = None
print(type(None))       # <class 'NoneType'>
```

### Type Checking & Conversion

```python
x = "42"
print(type(x))          # <class 'str'>
print(isinstance(x, str))  # True

# Type conversion
n = int(x)              # "42" → 42
f = float("3.14")       # "3.14" → 3.14
s = str(100)            # 100 → "100"
b = bool(0)             # 0 → False (0, "", [], {}, None are falsy)
```

### Mutable vs Immutable

| Immutable               | Mutable             |
|-------------------------|---------------------|
| int, float, complex     | list                |
| str, bytes              | dict                |
| tuple                   | set                 |
| frozenset               | bytearray           |

```python
# Immutable example
a = "hello"
# a[0] = "H"  → TypeError! strings are immutable

# Mutable example
lst = [1, 2, 3]
lst[0] = 99             # works fine
```

---

## 4. Operators

```python
# Arithmetic
print(17 // 5)    # 3  (floor division)
print(17 % 5)     # 2  (modulo)
print(2 ** 10)    # 1024 (exponentiation)

# Comparison
print(1 == 1.0)   # True  (value equality)
print(1 is 1.0)   # False (identity — different objects)

# Logical
print(True and False)  # False
print(True or False)   # True
print(not True)        # False

# Bitwise
print(0b1010 & 0b1100)  # 8  (AND)
print(0b1010 | 0b1100)  # 14 (OR)
print(0b1010 ^ 0b1100)  # 6  (XOR)
print(~0b1010)          # -11 (NOT — two's complement)
print(1 << 3)           # 8  (left shift)
print(16 >> 2)          # 4  (right shift)

# Assignment operators
x = 5
x += 3     # x = 8
x **= 2    # x = 64
x //= 10   # x = 6

# Walrus operator (Python 3.8+)
import re
if m := re.search(r"\d+", "abc123"):
    print(m.group())   # 123
```

---

## 5. Control Flow

### if / elif / else

```python
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

# Ternary (one-liner)
status = "pass" if score >= 50 else "fail"
```

### for loops

```python
# Iterate over sequence
for i in range(5):
    print(i)        # 0, 1, 2, 3, 4

# range(start, stop, step)
for i in range(10, 0, -2):
    print(i)        # 10, 8, 6, 4, 2

# enumerate — get index + value
fruits = ["apple", "banana", "cherry"]
for idx, fruit in enumerate(fruits, start=1):
    print(f"{idx}. {fruit}")

# zip — iterate multiple lists together
names = ["Alice", "Bob"]
ages  = [25, 30]
for name, age in zip(names, ages):
    print(f"{name} is {age}")
```

### while loops

```python
n = 1
while n <= 5:
    print(n)
    n += 1

# Loop with else (executes if loop didn't break)
for i in range(5):
    if i == 10:
        break
else:
    print("Loop completed without break")
```

### match statement (Python 3.10+)

```python
command = "quit"

match command:
    case "quit":
        print("Quitting...")
    case "start" | "go":
        print("Starting!")
    case _:
        print("Unknown command")

# Structural pattern matching
point = (1, 0)
match point:
    case (0, 0):
        print("Origin")
    case (x, 0):
        print(f"On x-axis at {x}")
    case (0, y):
        print(f"On y-axis at {y}")
    case (x, y):
        print(f"Point at ({x}, {y})")
```

---

## 6. Functions

### Basic Functions

```python
def greet(name, greeting="Hello"):
    """Docstring: describes the function."""
    return f"{greeting}, {name}!"

print(greet("Alice"))            # Hello, Alice!
print(greet("Bob", "Hi"))        # Hi, Bob!
print(greet(greeting="Hey", name="Carol"))  # keyword args
```

### *args and **kwargs

```python
def total(*args):
    return sum(args)

print(total(1, 2, 3, 4))        # 10

def show_info(**kwargs):
    for k, v in kwargs.items():
        print(f"{k}: {v}")

show_info(name="Alice", age=30)
# name: Alice
# age: 30

# Combined
def everything(a, b, *args, **kwargs):
    print(a, b, args, kwargs)

everything(1, 2, 3, 4, x=10, y=20)
# 1 2 (3, 4) {'x': 10, 'y': 20}
```

### Unpacking

```python
def add(a, b, c):
    return a + b + c

nums = [1, 2, 3]
print(add(*nums))         # unpack list → add(1,2,3)

info = {"a": 1, "b": 2, "c": 3}
print(add(**info))        # unpack dict → add(a=1, b=2, c=3)
```

### First-Class Functions

Functions are objects in Python. They can be passed, returned, and stored.

```python
def apply(func, value):
    return func(value)

print(apply(str.upper, "hello"))    # HELLO
print(apply(abs, -42))              # 42

# Store in a list
ops = [str.upper, str.lower, str.title]
word = "hElLo"
for op in ops:
    print(op(word))
```

### Closures

```python
def make_counter(start=0):
    count = start        # enclosed variable

    def counter():
        nonlocal count
        count += 1
        return count

    return counter

c1 = make_counter()
c2 = make_counter(10)

print(c1())   # 1
print(c1())   # 2
print(c2())   # 11
```

### Recursion

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(6))    # 720

# Fibonacci with memoization
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n < 2:
        return n
    return fib(n-1) + fib(n-2)

print(fib(50))   # 12586269025  (fast!)
```

---

## 7. Data Structures

### List

```python
lst = [3, 1, 4, 1, 5, 9, 2, 6]

# Slicing: lst[start:stop:step]
print(lst[2:6])         # [4, 1, 5, 9]
print(lst[::-1])        # reversed
print(lst[::2])         # every 2nd element

# Methods
lst.append(7)
lst.extend([8, 9])
lst.insert(0, 0)        # insert at index
lst.remove(1)           # removes first occurrence
popped = lst.pop()      # removes & returns last
lst.sort()
lst.sort(reverse=True)
lst.sort(key=lambda x: -x)
```

### Tuple

```python
# Immutable, ordered, hashable (can be dict key)
point = (3, 4)
x, y = point            # unpacking

# Named tuple — like a lightweight struct
from collections import namedtuple
Person = namedtuple("Person", ["name", "age"])
p = Person("Alice", 30)
print(p.name, p.age)    # Alice  30
```

### Dictionary

```python
d = {"name": "Alice", "age": 30}

# Access
print(d["name"])
print(d.get("email", "N/A"))   # safe get with default

# Iteration
for key in d:               print(key)
for val in d.values():      print(val)
for k, v in d.items():      print(k, v)

# Merging (Python 3.9+)
a = {"x": 1}
b = {"y": 2}
c = a | b                   # {'x': 1, 'y': 2}

# Nested dict
config = {
    "database": {"host": "localhost", "port": 5432},
    "cache": {"ttl": 300}
}
print(config["database"]["host"])

# defaultdict
from collections import defaultdict
word_count = defaultdict(int)
for word in "to be or not to be".split():
    word_count[word] += 1
print(dict(word_count))
```

### Set

```python
s1 = {1, 2, 3, 4, 5}
s2 = {4, 5, 6, 7, 8}

print(s1 & s2)    # intersection: {4, 5}
print(s1 | s2)    # union: {1, 2, 3, 4, 5, 6, 7, 8}
print(s1 - s2)    # difference: {1, 2, 3}
print(s1 ^ s2)    # symmetric difference: {1, 2, 3, 6, 7, 8}

# Fast membership testing O(1)
big_set = set(range(1_000_000))
print(999999 in big_set)   # True — instant
```

### Collections Module

```python
from collections import Counter, deque, OrderedDict

# Counter
c = Counter("abracadabra")
print(c.most_common(3))    # [('a', 5), ('b', 2), ('r', 2)]

# deque — efficient O(1) from both ends
dq = deque([1, 2, 3], maxlen=5)
dq.appendleft(0)
dq.rotate(1)               # rotate right by 1
```

---

## 8. Object-Oriented Programming (OOP)

### Classes & Objects

```python
class Animal:
    # Class variable (shared by all instances)
    kingdom = "Animalia"

    def __init__(self, name, sound):
        # Instance variables (unique per instance)
        self.name = name
        self.sound = sound

    def speak(self):
        return f"{self.name} says {self.sound}"

    def __repr__(self):
        return f"Animal(name={self.name!r})"

    def __str__(self):
        return self.name

dog = Animal("Dog", "Woof")
print(dog.speak())        # Dog says Woof
print(repr(dog))          # Animal(name='Dog')
```

### Inheritance

```python
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name, "Woof")
        self.breed = breed

    def fetch(self, item):
        return f"{self.name} fetches the {item}!"

    # Override parent method
    def speak(self):
        return super().speak() + "!"

rex = Dog("Rex", "Labrador")
print(rex.speak())        # Rex says Woof!
print(rex.fetch("ball"))  # Rex fetches the ball!
print(isinstance(rex, Animal))   # True
print(isinstance(rex, Dog))      # True
```

### Multiple Inheritance & MRO

```python
class A:
    def method(self): return "A"

class B(A):
    def method(self): return "B"

class C(A):
    def method(self): return "C"

class D(B, C):
    pass

d = D()
print(d.method())       # B  (MRO: D → B → C → A)
print(D.__mro__)        # Method Resolution Order
```

### Dunder (Magic) Methods

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __mul__(self, scalar):
        return Vector(self.x * scalar, self.y * scalar)

    def __abs__(self):
        return (self.x**2 + self.y**2) ** 0.5

    def __len__(self):
        return 2

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

    def __iter__(self):
        yield self.x
        yield self.y

v1 = Vector(1, 2)
v2 = Vector(3, 4)
print(v1 + v2)     # Vector(4, 6)
print(abs(v2))     # 5.0
print(list(v1))    # [1, 2]
```

### Properties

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
            raise ValueError("Below absolute zero!")
        self._celsius = value

    @property
    def fahrenheit(self):
        return self._celsius * 9/5 + 32

t = Temperature(100)
print(t.fahrenheit)    # 212.0
t.celsius = 0
print(t.fahrenheit)    # 32.0
```

### Dataclasses (Python 3.7+)

```python
from dataclasses import dataclass, field

@dataclass(order=True, frozen=True)
class Point:
    x: float
    y: float
    label: str = ""
    tags: list = field(default_factory=list)

    def distance_from_origin(self):
        return (self.x**2 + self.y**2) ** 0.5

p = Point(3.0, 4.0, "A")
print(p)                       # Point(x=3.0, y=4.0, label='A', tags=[])
print(p.distance_from_origin())  # 5.0
```

### Abstract Classes

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...

    @abstractmethod
    def perimeter(self) -> float: ...

    def describe(self):
        print(f"Area: {self.area():.2f}, Perimeter: {self.perimeter():.2f}")

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        import math
        return math.pi * self.radius ** 2

    def perimeter(self):
        import math
        return 2 * math.pi * self.radius

c = Circle(5)
c.describe()    # Area: 78.54, Perimeter: 31.42
```

---

## 9. Modules & Packages

```python
# mymodule.py
def add(a, b): return a + b
PI = 3.14159

# main.py
import mymodule
print(mymodule.add(2, 3))

from mymodule import add, PI
print(add(2, 3))

import mymodule as mm
print(mm.PI)
```

### Package Structure

```
mypackage/
├── __init__.py
├── utils.py
├── models/
│   ├── __init__.py
│   └── user.py
└── services/
    ├── __init__.py
    └── auth.py
```

### `__init__.py` control

```python
# mypackage/__init__.py
from .utils import helper_func
from .models.user import User

__all__ = ["helper_func", "User"]   # public API
```

---

## 10. File Handling

```python
# Write
with open("data.txt", "w", encoding="utf-8") as f:
    f.write("Hello, World!\n")
    f.writelines(["line 1\n", "line 2\n"])

# Read
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()          # entire file
    # lines = f.readlines()     # list of lines
    # for line in f:            # iterate line by line (memory efficient)

# Append
with open("data.txt", "a") as f:
    f.write("new line\n")

# Binary
with open("image.png", "rb") as f:
    data = f.read()

# Using pathlib (modern approach)
from pathlib import Path

p = Path("data") / "subdir" / "file.txt"
p.parent.mkdir(parents=True, exist_ok=True)
p.write_text("content", encoding="utf-8")
print(p.read_text())
print(list(Path(".").glob("*.py")))   # find all .py files

# JSON
import json
config = {"host": "localhost", "port": 8080}

with open("config.json", "w") as f:
    json.dump(config, f, indent=2)

with open("config.json") as f:
    loaded = json.load(f)
```

---

## 11. Exception Handling

### Basic try/except

```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Error: {e}")
except (TypeError, ValueError) as e:
    print(f"Type/Value error: {e}")
except Exception as e:
    print(f"Unexpected: {e}")
    raise                          # re-raise
else:
    print("No exception occurred")  # runs if no exception
finally:
    print("Always runs")            # cleanup code
```

### Custom Exceptions

```python
class AppError(Exception):
    """Base class for application errors."""
    pass

class ValidationError(AppError):
    def __init__(self, field, message):
        self.field = field
        super().__init__(f"{field}: {message}")

class NotFoundError(AppError):
    def __init__(self, resource, id):
        super().__init__(f"{resource} with id={id} not found")

# Usage
def get_user(user_id):
    if not isinstance(user_id, int):
        raise ValidationError("user_id", "must be an integer")
    if user_id <= 0:
        raise NotFoundError("User", user_id)
    return {"id": user_id, "name": "Alice"}

try:
    user = get_user(-1)
except ValidationError as e:
    print(f"Validation failed: {e}")
except NotFoundError as e:
    print(f"Not found: {e}")
```

### Exception Chaining

```python
try:
    int("abc")
except ValueError as e:
    raise RuntimeError("Failed to parse config") from e
```

---

## 12. Iterators & Generators

### Iterator Protocol

```python
# An iterator implements __iter__ and __next__
class CountUp:
    def __init__(self, start, stop):
        self.current = start
        self.stop = stop

    def __iter__(self):
        return self

    def __next__(self):
        if self.current >= self.stop:
            raise StopIteration
        val = self.current
        self.current += 1
        return val

for n in CountUp(1, 5):
    print(n)    # 1 2 3 4
```

### Generator Functions

```python
# Generators are lazy — they produce one value at a time
def fibonacci():
    a, b = 0, 1
    while True:                    # infinite sequence!
        yield a
        a, b = b, a + b

gen = fibonacci()
print([next(gen) for _ in range(10)])
# [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

# Generator with send()
def accumulator():
    total = 0
    while True:
        value = yield total
        if value is None:
            break
        total += value

acc = accumulator()
next(acc)                # prime the generator
print(acc.send(10))      # 10
print(acc.send(20))      # 30
print(acc.send(5))       # 35
```

### Generator Expressions

```python
# Memory-efficient alternative to list comprehension
squares = (x**2 for x in range(1_000_000))
print(next(squares))    # 0  — only computes on demand
print(sum(x for x in range(100)))  # 4950
```

### itertools

```python
import itertools

# Infinite iterators
counter = itertools.count(start=1, step=2)   # 1, 3, 5, 7...
cycled  = itertools.cycle(["A", "B", "C"])   # A B C A B C...
repeated = itertools.repeat(42, times=3)     # 42 42 42

# Finite iterators
print(list(itertools.chain([1,2], [3,4], [5])))    # [1,2,3,4,5]
print(list(itertools.islice(counter, 5)))           # [1, 3, 5, 7, 9]
print(list(itertools.combinations("ABCD", 2)))
print(list(itertools.permutations("ABC", 2)))
print(list(itertools.groupby("AABBBCC", key=lambda x: x)))

# Accumulate
print(list(itertools.accumulate([1,2,3,4,5])))  # [1,3,6,10,15]
```

---

## 13. Decorators

### Theory

A decorator is a **higher-order function** that takes a function, wraps it with additional behavior, and returns the wrapped function.

```python
import functools

def my_decorator(func):
    @functools.wraps(func)    # preserves metadata of original func
    def wrapper(*args, **kwargs):
        print("Before call")
        result = func(*args, **kwargs)
        print("After call")
        return result
    return wrapper

@my_decorator
def say_hello(name):
    print(f"Hello, {name}!")

say_hello("Alice")
# Before call
# Hello, Alice!
# After call
```

### Decorator with Arguments

```python
def repeat(n):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(n):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def greet():
    print("Hi!")

greet()   # prints "Hi!" three times
```

### Practical Decorators

```python
import time

# Timer
def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

# Memoization (manual)
def memoize(func):
    cache = {}
    @functools.wraps(func)
    def wrapper(*args):
        if args not in cache:
            cache[args] = func(*args)
        return cache[args]
    return wrapper

# Retry
def retry(times=3, exceptions=(Exception,), delay=0):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(times):
                try:
                    return func(*args, **kwargs)
                except exceptions as e:
                    if attempt == times - 1:
                        raise
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(times=3, exceptions=(ConnectionError,), delay=1)
def fetch_data(url):
    pass  # ... network call
```

### Class Decorators

```python
class singleton:
    """Ensures only one instance of a class exists."""
    def __init__(self, cls):
        self._cls = cls
        self._instance = None

    def __call__(self, *args, **kwargs):
        if self._instance is None:
            self._instance = self._cls(*args, **kwargs)
        return self._instance

@singleton
class Database:
    def __init__(self):
        print("Connecting to DB...")

db1 = Database()   # Connecting to DB...
db2 = Database()   # (no output — same instance returned)
print(db1 is db2)  # True
```

---

## 14. Context Managers

### `with` Statement

```python
# The 'with' statement ensures proper resource cleanup
# It calls __enter__ on entry and __exit__ on exit (even if exception)

# Custom context manager using class
class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.elapsed = time.perf_counter() - self.start
        print(f"Elapsed: {self.elapsed:.4f}s")
        return False  # don't suppress exceptions

with Timer() as t:
    time.sleep(0.1)
# Elapsed: 0.1001s
```

### contextlib

```python
from contextlib import contextmanager, suppress

# Generator-based context manager
@contextmanager
def managed_resource(name):
    print(f"Acquiring {name}")
    try:
        yield name.upper()
    finally:
        print(f"Releasing {name}")

with managed_resource("database") as res:
    print(f"Using {res}")

# suppress exceptions
with suppress(FileNotFoundError):
    open("nonexistent.txt")   # silently ignored
```

---

## 15. Comprehensions

```python
# List comprehension
squares = [x**2 for x in range(10)]
evens   = [x for x in range(20) if x % 2 == 0]
flat    = [x for row in [[1,2],[3,4]] for x in row]   # nested

# Dict comprehension
word_len = {word: len(word) for word in ["apple", "banana", "cherry"]}
inverted = {v: k for k, v in {"a": 1, "b": 2}.items()}

# Set comprehension
unique_lengths = {len(w) for w in ["cat", "dog", "elephant", "ant"]}

# Generator expression (lazy)
total = sum(x**2 for x in range(1000))

# Conditional expression inside
result = ["even" if x % 2 == 0 else "odd" for x in range(6)]
# ['even', 'odd', 'even', 'odd', 'even', 'odd']
```

---

## 16. Lambda, Map, Filter, Reduce

```python
# Lambda — anonymous one-line function
square = lambda x: x**2
add    = lambda x, y: x + y

# map — apply function to every element
nums = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, nums))
# Prefer: [x**2 for x in nums]

# filter — keep elements where function returns True
evens = list(filter(lambda x: x % 2 == 0, nums))
# Prefer: [x for x in nums if x % 2 == 0]

# reduce — fold a sequence to single value
from functools import reduce
product = reduce(lambda acc, x: acc * x, nums)   # 120

# sorted with key
words = ["banana", "apple", "cherry", "date"]
print(sorted(words, key=lambda x: len(x)))
print(sorted(words, key=lambda x: (len(x), x)))   # multi-key

# operator module (faster than lambda)
from operator import attrgetter, itemgetter
people = [{"name": "Bob", "age": 25}, {"name": "Alice", "age": 30}]
print(sorted(people, key=itemgetter("age")))
```

---

## 17. Regular Expressions

```python
import re

text = "Contact us at support@example.com or sales@company.org"

# Search
match = re.search(r"\b\w+@\w+\.\w+\b", text)
print(match.group())    # support@example.com

# Find all
emails = re.findall(r"[\w.+-]+@[\w-]+\.[a-zA-Z]+", text)
print(emails)           # ['support@example.com', 'sales@company.org']

# Substitution
clean = re.sub(r"\s+", " ", "hello   world   !")
print(clean)            # "hello world !"

# Groups
log = "2024-01-15 14:30:45 ERROR Connection refused"
pattern = r"(\d{4}-\d{2}-\d{2}) (\d{2}:\d{2}:\d{2}) (\w+) (.+)"
m = re.match(pattern, log)
if m:
    date, time_, level, msg = m.groups()

# Named groups
m = re.match(r"(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})", "2024-01-15")
print(m.group("year"))  # 2024

# Compiled pattern (reuse for performance)
email_re = re.compile(r"[\w.+-]+@[\w-]+\.[a-zA-Z]+", re.IGNORECASE)
print(bool(email_re.match("User@EXAMPLE.COM")))   # True

# Flags
re.IGNORECASE  # re.I
re.MULTILINE   # re.M  — ^ and $ match line starts/ends
re.DOTALL      # re.S  — . matches newline too
re.VERBOSE     # re.X  — allow comments in pattern
```

---

## 18. Concurrency & Parallelism

### Theory

| Approach        | When to use                        | GIL affected? |
|-----------------|------------------------------------|---------------|
| Threading       | I/O-bound tasks                    | Yes (limited) |
| Multiprocessing | CPU-bound tasks                    | No            |
| asyncio         | I/O-bound, many concurrent tasks   | Yes           |

### Threading

```python
import threading

def download(url, results, idx):
    import time
    time.sleep(1)   # simulate network
    results[idx] = f"data from {url}"

urls = ["url1", "url2", "url3"]
results = [None] * len(urls)
threads = []

for i, url in enumerate(urls):
    t = threading.Thread(target=download, args=(url, results, i))
    threads.append(t)
    t.start()

for t in threads:
    t.join()

print(results)
```

### ThreadPoolExecutor

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def fetch(url):
    import time; time.sleep(0.5)
    return f"result:{url}"

with ThreadPoolExecutor(max_workers=4) as executor:
    futures = {executor.submit(fetch, url): url for url in ["a","b","c","d"]}
    for future in as_completed(futures):
        url = futures[future]
        print(f"{url} → {future.result()}")
```

### Multiprocessing

```python
from multiprocessing import Pool
import os

def cpu_task(n):
    return sum(i**2 for i in range(n))

if __name__ == "__main__":
    with Pool(processes=os.cpu_count()) as pool:
        results = pool.map(cpu_task, [100_000] * 8)
    print(results)
```

### asyncio

```python
import asyncio
import aiohttp   # pip install aiohttp

async def fetch(session, url):
    async with session.get(url) as resp:
        return await resp.text()

async def main():
    urls = ["https://httpbin.org/delay/1"] * 5
    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
    print(f"Got {len(results)} responses")

asyncio.run(main())

# async generators
async def ticker(delay, count):
    for i in range(count):
        yield i
        await asyncio.sleep(delay)

async def use_ticker():
    async for val in ticker(0.1, 5):
        print(val)
```

---

## 19. Memory Management & Internals

### How Python Memory Works

Python uses **reference counting** as its primary memory management strategy. Each object tracks how many references point to it. When the count drops to zero, the memory is freed.

```python
import sys

x = [1, 2, 3]
y = x           # reference count increases
print(sys.getrefcount(x))  # 3 (x, y, and the getrefcount arg)

del y           # reference count decreases
```

### Garbage Collector

Python also has a **cyclic garbage collector** (in the `gc` module) to handle reference cycles:

```python
import gc

# Reference cycle
a = []
b = [a]
a.append(b)
del a, b
gc.collect()    # manually trigger collection
```

### `__slots__`

Using `__slots__` prevents the creation of `__dict__` on each instance, saving significant memory:

```python
class Point:
    __slots__ = ("x", "y")   # no __dict__ created

    def __init__(self, x, y):
        self.x = x
        self.y = y

# Can save 40-60% memory per instance compared to regular classes
import tracemalloc
tracemalloc.start()
pts = [Point(i, i) for i in range(100_000)]
current, peak = tracemalloc.get_traced_memory()
print(f"Peak memory: {peak / 1024 / 1024:.1f} MB")
```

### Interning

```python
# Small integers (-5 to 256) and short strings are interned
a = 100; b = 100
print(a is b)   # True  (same object)

a = 1000; b = 1000
print(a is b)   # False (different objects)

# String interning
s1 = "hello"
s2 = "hello"
print(s1 is s2)   # True  (interned automatically)

import sys
s1 = sys.intern("my dynamic string")
s2 = sys.intern("my dynamic string")
print(s1 is s2)   # True
```

---

## 20. Metaprogramming

### `type()` and Dynamic Classes

```python
# type(name, bases, dict) creates a class dynamically
Dog = type("Dog", (object,), {
    "sound": "woof",
    "speak": lambda self: f"I say {self.sound}"
})

d = Dog()
print(d.speak())   # I say woof
```

### Metaclasses

```python
class SingletonMeta(type):
    _instances = {}

    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Config(metaclass=SingletonMeta):
    def __init__(self):
        self.debug = False

c1 = Config()
c2 = Config()
print(c1 is c2)    # True
```

### `__getattr__` and `__getattribute__`

```python
class LazyLoader:
    """Load attributes on first access."""
    def __init__(self):
        self._data = {}

    def __getattr__(self, name):
        # called only when normal attribute lookup fails
        print(f"Loading {name}...")
        self._data[name] = f"loaded_{name}"
        return self._data[name]

obj = LazyLoader()
print(obj.config)   # Loading config...  loaded_config
print(obj.config)   # loaded_config  (no "Loading..." — now a real attr)
```

### `__init_subclass__`

```python
class Plugin:
    _registry = {}

    def __init_subclass__(cls, name=None, **kwargs):
        super().__init_subclass__(**kwargs)
        if name:
            Plugin._registry[name] = cls

class PDFPlugin(Plugin, name="pdf"):
    def process(self): return "processing PDF"

class CSVPlugin(Plugin, name="csv"):
    def process(self): return "processing CSV"

print(Plugin._registry)
# {'pdf': <class 'PDFPlugin'>, 'csv': <class 'CSVPlugin'>}
plugin = Plugin._registry["pdf"]()
print(plugin.process())
```

### Descriptors

```python
class Validator:
    """Descriptor that validates assigned values."""
    def __init__(self, min_val, max_val):
        self.min_val = min_val
        self.max_val = max_val
        self.name = None

    def __set_name__(self, owner, name):
        self.name = name

    def __get__(self, obj, objtype=None):
        if obj is None: return self
        return obj.__dict__.get(self.name)

    def __set__(self, obj, value):
        if not (self.min_val <= value <= self.max_val):
            raise ValueError(
                f"{self.name} must be between {self.min_val} and {self.max_val}"
            )
        obj.__dict__[self.name] = value

class Person:
    age    = Validator(0, 150)
    height = Validator(0, 300)

    def __init__(self, age, height):
        self.age = age
        self.height = height

p = Person(25, 175)
# p.age = 200  → ValueError!
```

---

## 21. Design Patterns in Python

### Singleton

```python
# Using metaclass (see above) or module-level variable (simplest)
# config.py — just use a module! Python modules are natural singletons
```

### Observer

```python
from __future__ import annotations
from typing import Protocol

class Observer(Protocol):
    def update(self, event: str, data: object) -> None: ...

class EventBus:
    def __init__(self):
        self._listeners: dict[str, list] = {}

    def subscribe(self, event: str, observer):
        self._listeners.setdefault(event, []).append(observer)

    def publish(self, event: str, data=None):
        for obs in self._listeners.get(event, []):
            obs.update(event, data)

bus = EventBus()
class Logger:
    def update(self, event, data):
        print(f"[LOG] {event}: {data}")

bus.subscribe("user.login", Logger())
bus.publish("user.login", {"user": "Alice"})
```

### Strategy

```python
from typing import Callable

def bubble_sort(data: list) -> list:
    d = data[:]
    for i in range(len(d)):
        for j in range(len(d)-i-1):
            if d[j] > d[j+1]:
                d[j], d[j+1] = d[j+1], d[j]
    return d

class Sorter:
    def __init__(self, strategy: Callable = sorted):
        self.strategy = strategy

    def sort(self, data):
        return self.strategy(data)

s = Sorter(strategy=bubble_sort)
print(s.sort([3,1,4,1,5,9]))
```

---

## 22. Testing

### unittest

```python
import unittest

def add(a, b): return a + b
def divide(a, b):
    if b == 0: raise ValueError("Cannot divide by zero")
    return a / b

class TestMath(unittest.TestCase):
    def test_add(self):
        self.assertEqual(add(2, 3), 5)
        self.assertEqual(add(-1, 1), 0)

    def test_divide(self):
        self.assertAlmostEqual(divide(1, 3), 0.333, places=3)
        with self.assertRaises(ValueError):
            divide(10, 0)

    def setUp(self):     print("Before each test")
    def tearDown(self):  print("After each test")

if __name__ == "__main__":
    unittest.main()
```

### pytest

```bash
pip install pytest
```

```python
# test_math.py
import pytest

def test_add():
    assert 2 + 3 == 5

@pytest.mark.parametrize("a,b,expected", [
    (1, 2, 3),
    (-1, 1, 0),
    (0, 0, 0),
])
def test_add_parametrized(a, b, expected):
    assert a + b == expected

@pytest.fixture
def database():
    db = {"users": []}   # setup
    yield db
    db.clear()           # teardown

def test_insert_user(database):
    database["users"].append("Alice")
    assert "Alice" in database["users"]

# Run: pytest -v test_math.py
```

---

## 23. Type Hints & Annotations

```python
from typing import Optional, Union, List, Dict, Tuple, Any, Callable
from typing import TypeVar, Generic, Protocol

# Basic
def greet(name: str) -> str:
    return f"Hello, {name}"

# Optional (can be None)
def find_user(user_id: int) -> Optional[dict]:
    return None

# Union (Python 3.10+: use X | Y)
def process(value: int | str) -> str:
    return str(value)

# Generic containers
def first(items: list[int]) -> int:
    return items[0]

# TypeVar
T = TypeVar("T")

def identity(x: T) -> T:
    return x

# Protocol (structural subtyping / duck typing)
class Drawable(Protocol):
    def draw(self) -> None: ...

def render(shape: Drawable) -> None:
    shape.draw()

# Callable
def apply(func: Callable[[int], int], value: int) -> int:
    return func(value)

# TypedDict
from typing import TypedDict

class UserDict(TypedDict):
    name: str
    age: int
    email: str

def create_user(data: UserDict) -> UserDict:
    return data

# Run type checking: mypy script.py
```

---

## 24. Advanced Standard Library

### functools

```python
from functools import partial, reduce, lru_cache, cached_property

# partial — freeze some arguments
def power(base, exp): return base ** exp
square = partial(power, exp=2)
cube   = partial(power, exp=3)
print(square(5))   # 25
print(cube(3))     # 27

# cached_property — compute once, cache on instance
class Circle:
    def __init__(self, r): self.r = r

    @cached_property
    def area(self):
        import math
        print("Computing area...")
        return math.pi * self.r ** 2

c = Circle(5)
print(c.area)   # Computing area...  78.539...
print(c.area)   # 78.539...  (cached — no recompute)
```

### dataclasses advanced

```python
from dataclasses import dataclass, field, asdict, astuple

@dataclass
class Config:
    host: str = "localhost"
    port: int = 8080
    tags: list[str] = field(default_factory=list)

    def __post_init__(self):
        if not 0 < self.port < 65536:
            raise ValueError(f"Invalid port: {self.port}")

cfg = Config(port=3000, tags=["web", "api"])
print(asdict(cfg))    # {'host': 'localhost', 'port': 3000, 'tags': [...]}
```

### heapq

```python
import heapq

nums = [5, 1, 8, 3, 9, 2]
heapq.heapify(nums)

print(heapq.heappop(nums))   # 1 (smallest)
heapq.heappush(nums, 0)
print(heapq.nlargest(3, nums))    # [9, 8, 5]
print(heapq.nsmallest(3, nums))   # [0, 2, 3]

# Priority queue
import heapq
class PriorityQueue:
    def __init__(self):
        self._heap = []
        self._counter = 0

    def push(self, priority, item):
        heapq.heappush(self._heap, (priority, self._counter, item))
        self._counter += 1

    def pop(self):
        return heapq.heappop(self._heap)[2]
```

---

## 25. Performance Optimization

### Profiling

```python
# cProfile
import cProfile
cProfile.run("sum(range(1_000_000))", sort="cumulative")

# timeit
import timeit
t = timeit.timeit("'-'.join(str(n) for n in range(100))", number=10000)
print(f"{t:.4f}s")

# Line profiler (pip install line-profiler)
# @profile  decorator, run: kernprof -l script.py
```

### Optimization Tips

```python
# 1. Use local variables in tight loops
import math
def slow():
    results = []
    for i in range(10000):
        results.append(math.sqrt(i))   # attribute lookup each iteration

def fast():
    results = []
    sqrt = math.sqrt              # cache attribute lookup
    append = results.append       # cache method lookup
    for i in range(10000):
        append(sqrt(i))

# 2. String concatenation
# Bad: O(n²)
s = ""
for w in ["a"] * 1000:
    s += w

# Good: O(n)
s = "".join(["a"] * 1000)

# 3. Use numpy for numerical operations
import numpy as np
a = np.arange(1_000_000)
result = np.sum(a ** 2)   # 100x faster than pure Python loop

# 4. slots for many instances (see section 19)

# 5. Use sets for membership testing
lst = list(range(10000))
st  = set(range(10000))
# 9999 in lst  → O(n) slow
# 9999 in st   → O(1) fast

# 6. Avoid global variables in loops
# 7. Use built-ins (map, filter, sum) — they're implemented in C
```

### Cython & Numba (brief overview)

```python
# Numba — JIT compile Python + NumPy code
from numba import jit
import numpy as np

@jit(nopython=True)
def monte_carlo_pi(n):
    inside = 0
    for _ in range(n):
        x = np.random.random()
        y = np.random.random()
        if x**2 + y**2 <= 1:
            inside += 1
    return 4 * inside / n

print(monte_carlo_pi(1_000_000))   # ~3.14, runs near C speed after first call
```

---

## 🎯 Quick Reference Cheat Sheet

```python
# Swapping
a, b = b, a

# Ternary
x = "yes" if condition else "no"

# Chained comparisons
if 0 < x < 10: ...

# Unpack with *
first, *rest = [1, 2, 3, 4, 5]
*init, last  = [1, 2, 3, 4, 5]
a, *mid, z   = [1, 2, 3, 4, 5]

# Dictionary merge (3.9+)
merged = {**dict1, **dict2}
merged = dict1 | dict2

# f-string formatting
name, pi = "Alice", 3.14159
print(f"{name!r}")              # 'Alice'
print(f"{pi:.2f}")              # 3.14
print(f"{1_000_000:,}")         # 1,000,000
print(f"{0.85:.1%}")            # 85.0%
print(f"{'hello':>10}")         # right-align
print(f"{name=}")               # name='Alice' (debug, 3.8+)

# Walrus
while chunk := file.read(8192):
    process(chunk)

# zip with strict (3.10+)
for a, b in zip(list1, list2, strict=True):
    ...

# Exception groups (3.11+)
try:
    ...
except* ValueError as eg:
    for e in eg.exceptions:
        print(e)
```

---

## 📦 Essential Third-Party Libraries

| Category         | Library              | Use Case                          |
|------------------|----------------------|-----------------------------------|
| Data Science     | NumPy, Pandas        | Arrays, DataFrames                |
| Visualization    | Matplotlib, Seaborn  | Charts and graphs                 |
| Machine Learning | scikit-learn         | Classical ML algorithms           |
| Deep Learning    | PyTorch, TensorFlow  | Neural networks                   |
| Web Framework    | FastAPI, Django      | REST APIs, full-stack web apps    |
| HTTP             | requests, httpx      | HTTP clients                      |
| Async HTTP       | aiohttp              | Async HTTP                        |
| CLI              | Click, Typer         | Command-line interfaces           |
| Config           | pydantic             | Data validation with type hints   |
| Testing          | pytest               | Modern test framework             |
| Linting          | ruff, flake8, mypy   | Code quality, type checking       |

---

## 🔗 Resources

- 📖 Official Docs: https://docs.python.org/3/
- 📘 Python Cookbook (O'Reilly)
- 🎓 Real Python: https://realpython.com
- 💡 PEPs (Python Enhancement Proposals): https://peps.python.org
- 🛠️ PyPI (packages): https://pypi.org

---

