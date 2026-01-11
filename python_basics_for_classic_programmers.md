# Python Basics for BASIC, FORTRAN, and Pascal Programmers

Welcome! If you've programmed in BASIC, FORTRAN, or Pascal, you already understand core programming concepts like variables, loops, conditionals, and procedures. This guide will help you translate that knowledge to Python.

## Table of Contents
1. [Key Philosophy Differences](#key-philosophy-differences)
2. [Program Structure](#program-structure)
3. [Variables and Data Types](#variables-and-data-types)
4. [Control Structures](#control-structures)
5. [Functions and Procedures](#functions-and-procedures)
6. [Important Differences to Note](#important-differences-to-note)
7. [Modern Python Features](#modern-python-features)

## Key Philosophy Differences

### From BASIC
- **No line numbers**: Python uses indentation instead of GOTO and line numbers
- **No GOTO**: Python encourages structured programming with functions and loops
- **Everything is an object**: Even numbers and strings have methods
- **Interpreted but modern**: Like BASIC but with sophisticated error handling and libraries

### From FORTRAN
- **Case sensitive**: Unlike FORTRAN, `variable` and `Variable` are different
- **Indentation matters**: Whitespace defines code blocks, not keywords like `END DO`
- **Dynamic typing**: No need to declare types with INTEGER, REAL, etc.
- **Zero-based indexing**: Arrays (lists) start at 0, not 1

### From Pascal
- **No explicit declarations**: Variables don't need `var` declarations
- **Indentation over BEGIN/END**: Code blocks use indentation instead of keywords
- **More flexible**: Less rigid structure, no separate interface/implementation sections
- **Interactive**: Can run code line-by-line in a REPL (Read-Eval-Print Loop)

## Program Structure

### Classic BASIC
```basic
10 PRINT "Hello, World!"
20 LET X = 5
30 IF X > 3 THEN PRINT "X is large"
40 END
```

### Classic FORTRAN
```fortran
      PROGRAM HELLO
      PRINT *, 'Hello, World!'
      STOP
      END
```

### Classic Pascal
```pascal
program Hello;
begin
    writeln('Hello, World!');
end.
```

### Python
```python
print("Hello, World!")
```

That's it! No line numbers, no program declarations, no explicit end statements. Python executes top-to-bottom.

## Variables and Data Types

### Declaration and Assignment

**BASIC:**
```basic
10 LET X = 5
20 LET NAME$ = "John"
```

**FORTRAN:**
```fortran
      INTEGER X
      REAL Y
      X = 5
      Y = 3.14
```

**Pascal:**
```pascal
var
    x: integer;
    y: real;
    name: string;
begin
    x := 5;
    y := 3.14;
    name := 'John';
end.
```

**Python:**
```python
x = 5           # Integer (no declaration needed!)
y = 3.14        # Float
name = "John"   # String
is_valid = True # Boolean
```

### Key Points
- **No type declarations**: Python figures out the type automatically
- **Dynamic typing**: Variables can change type
  ```python
  x = 5      # x is an integer
  x = "Hi"   # now x is a string (though not recommended)
  ```
- **No special suffixes**: No need for `$` for strings or `%` for integers
- **Comments use `#`**: Everything after `#` on a line is a comment

### Common Data Types

```python
# Numbers
integer_num = 42
float_num = 3.14159
complex_num = 3 + 4j  # Python has built-in complex numbers!

# Strings
single_quote = 'Hello'
double_quote = "World"
multi_line = """This string
spans multiple
lines"""

# Boolean
is_true = True
is_false = False

# None (like NULL in other languages)
nothing = None

# Collections
my_list = [1, 2, 3, 4, 5]        # Like arrays
my_tuple = (1, 2, 3)              # Immutable list
my_dict = {"name": "John", "age": 30}  # Like records/structures
my_set = {1, 2, 3, 4, 5}          # Unique values only
```

## Control Structures

### IF Statements

**BASIC:**
```basic
10 IF X > 10 THEN PRINT "Large"
20 IF X > 10 THEN GOTO 100
```

**FORTRAN:**
```fortran
      IF (X .GT. 10) THEN
          PRINT *, 'Large'
      ELSE IF (X .GT. 5) THEN
          PRINT *, 'Medium'
      ELSE
          PRINT *, 'Small'
      END IF
```

**Pascal:**
```pascal
if x > 10 then
    writeln('Large')
else if x > 5 then
    writeln('Medium')
else
    writeln('Small');
```

**Python:**
```python
if x > 10:
    print("Large")
elif x > 5:       # Note: "elif" not "else if"
    print("Medium")
else:
    print("Small")
```

**Critical difference**: The **colon (`:`)** and **indentation** define the block. No `THEN`, `END IF`, or `begin/end` needed!

### Comparison Operators

| Operation | BASIC | FORTRAN | Pascal | Python |
|-----------|-------|---------|--------|--------|
| Equal | = | .EQ. | = | == |
| Not equal | <> | .NE. | <> | != |
| Greater | > | .GT. | > | > |
| Less | < | .LT. | < | < |
| Greater or equal | >= | .GE. | >= | >= |
| Less or equal | <= | .LE. | <= | <= |
| And | AND | .AND. | and | and |
| Or | OR | .OR. | or | or |
| Not | NOT | .NOT. | not | not |

### FOR Loops (The Big Difference!)

**BASIC:**
```basic
10 FOR I = 1 TO 10
20   PRINT I
30 NEXT I

40 FOR I = 1 TO 10 STEP 2
50   PRINT I
60 NEXT I
```

**FORTRAN:**
```fortran
      DO 100 I = 1, 10
          PRINT *, I
  100 CONTINUE

      DO 200 I = 1, 10, 2
          PRINT *, I
  200 CONTINUE
```

**Pascal:**
```pascal
for i := 1 to 10 do
    writeln(i);

for i := 1 to 10 do
begin
    writeln(i);
    writeln(i * 2);
end;
```

**Python:**
```python
# range(start, stop, step) - stop is exclusive!
for i in range(1, 11):      # 1 to 10 (11 is exclusive)
    print(i)

for i in range(1, 11, 2):   # 1, 3, 5, 7, 9
    print(i)

# Python can iterate over anything!
for letter in "Hello":
    print(letter)           # Prints H, e, l, l, o

for item in [10, 20, 30]:
    print(item)             # Prints 10, 20, 30
```

**Important**: `range(1, 11)` goes from 1 to 10 (not 11!). The stop value is exclusive.

### WHILE Loops

**BASIC:**
```basic
10 LET X = 1
20 WHILE X <= 10
30   PRINT X
40   LET X = X + 1
50 WEND
```

**FORTRAN:**
```fortran
      X = 1
      DO WHILE (X .LE. 10)
          PRINT *, X
          X = X + 1
      END DO
```

**Pascal:**
```pascal
x := 1;
while x <= 10 do
begin
    writeln(x);
    x := x + 1;
end;
```

**Python:**
```python
x = 1
while x <= 10:
    print(x)
    x += 1        # Shorthand for x = x + 1
```

Python also has `break` (exit loop) and `continue` (skip to next iteration):

```python
for i in range(1, 100):
    if i == 50:
        break      # Exit the loop entirely
    if i % 2 == 0:
        continue   # Skip even numbers
    print(i)
```

## Functions and Procedures

### Subroutines/Procedures

**BASIC:**
```basic
10 GOSUB 1000
20 END
1000 REM Subroutine
1010 PRINT "In subroutine"
1020 RETURN
```

**FORTRAN:**
```fortran
      PROGRAM MAIN
      CALL GREET('John')
      END

      SUBROUTINE GREET(NAME)
      CHARACTER*20 NAME
      PRINT *, 'Hello, ', NAME
      END
```

**Pascal:**
```pascal
procedure greet(name: string);
begin
    writeln('Hello, ', name);
end;

begin
    greet('John');
end.
```

**Python:**
```python
def greet(name):
    print(f"Hello, {name}")

greet("John")
```

### Functions (with return values)

**BASIC:**
```basic
10 DEF FN SQUARE(X) = X * X
20 PRINT FN SQUARE(5)
```

**FORTRAN:**
```fortran
      PROGRAM MAIN
      INTEGER SQUARE, X
      X = SQUARE(5)
      PRINT *, X
      END

      INTEGER FUNCTION SQUARE(N)
      INTEGER N
      SQUARE = N * N
      END
```

**Pascal:**
```pascal
function square(n: integer): integer;
begin
    square := n * n;
end;

begin
    writeln(square(5));
end.
```

**Python:**
```python
def square(n):
    return n * n

print(square(5))        # Prints 25
result = square(7)      # Store result in variable
```

### Function Features

```python
# Multiple return values (returns a tuple)
def min_max(numbers):
    return min(numbers), max(numbers)

smallest, largest = min_max([1, 5, 3, 9, 2])
print(smallest, largest)  # 1 9

# Default parameter values
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}")

greet("John")              # Hello, John
greet("Jane", "Hi")        # Hi, Jane

# Named arguments
def describe_pet(animal, name):
    print(f"I have a {animal} named {name}")

describe_pet(name="Fluffy", animal="cat")  # Can use any order

# Variable number of arguments
def sum_all(*numbers):
    total = 0
    for num in numbers:
        total += num
    return total

print(sum_all(1, 2, 3, 4, 5))  # 15
```

## Important Differences to Note

### 1. Indentation is Syntax

This is the **most important** difference! In Python, indentation defines code blocks.

**Wrong:**
```python
if x > 5:
print("Too large")    # ERROR! Must be indented
```

**Correct:**
```python
if x > 5:
    print("Too large")    # Indented 4 spaces
```

**Standard**: Use 4 spaces for each indentation level. Don't mix tabs and spaces!

### 2. Zero-Based Indexing

**FORTRAN/BASIC** (usually):
```fortran
      DIMENSION A(10)
      A(1) = 5         ! First element
```

**Python:**
```python
a = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
a[0] = 5             # First element is at index 0
a[9] = 7             # Last element of 10-item list
```

### 3. String Operations are Easy

```python
# Concatenation
first = "Hello"
last = "World"
full = first + " " + last    # "Hello World"

# String formatting (modern way)
name = "John"
age = 30
message = f"My name is {name} and I am {age} years old"
print(message)

# String methods
text = "hello world"
print(text.upper())         # "HELLO WORLD"
print(text.title())         # "Hello World"
print(text.replace("world", "Python"))  # "hello Python"
print(text.split())         # ['hello', 'world']
```

### 4. Lists are Powerful

```python
# Creating lists
numbers = [1, 2, 3, 4, 5]
mixed = [1, "two", 3.0, True]    # Can mix types!

# Accessing elements
print(numbers[0])      # 1 (first element)
print(numbers[-1])     # 5 (last element)
print(numbers[-2])     # 4 (second to last)

# Slicing
print(numbers[1:4])    # [2, 3, 4] (elements 1, 2, 3)
print(numbers[:3])     # [1, 2, 3] (first 3)
print(numbers[3:])     # [4, 5] (from index 3 to end)
print(numbers[::2])    # [1, 3, 5] (every other element)

# List methods
numbers.append(6)      # Add to end: [1, 2, 3, 4, 5, 6]
numbers.insert(0, 0)   # Insert at position: [0, 1, 2, 3, 4, 5, 6]
numbers.remove(3)      # Remove first occurrence of 3
last = numbers.pop()   # Remove and return last element
numbers.sort()         # Sort in place
numbers.reverse()      # Reverse in place

# Length
print(len(numbers))    # Number of elements
```

### 5. Dictionaries (Like Records/Structures)

```python
# Create a dictionary (key-value pairs)
person = {
    "name": "John",
    "age": 30,
    "city": "New York"
}

# Access values
print(person["name"])           # "John"
print(person.get("age"))        # 30

# Add/modify
person["email"] = "john@example.com"
person["age"] = 31

# Check if key exists
if "name" in person:
    print("Name is present")

# Loop through dictionary
for key, value in person.items():
    print(f"{key}: {value}")
```

### 6. File I/O

**FORTRAN:**
```fortran
      OPEN(UNIT=10, FILE='data.txt', STATUS='OLD')
      READ(10, *) X
      CLOSE(10)
```

**Pascal:**
```pascal
var
    f: text;
    line: string;
begin
    assign(f, 'data.txt');
    reset(f);
    readln(f, line);
    close(f);
end.
```

**Python:**
```python
# Reading a file (modern way - automatically closes)
with open('data.txt', 'r') as f:
    content = f.read()          # Read entire file
    # or
    lines = f.readlines()       # Read as list of lines
    # or
    for line in f:              # Read line by line
        print(line.strip())     # strip() removes newline

# Writing a file
with open('output.txt', 'w') as f:
    f.write("Hello, World!\n")
    f.write("Second line\n")

# Appending to a file
with open('output.txt', 'a') as f:
    f.write("Added line\n")
```

### 7. Error Handling

Unlike BASIC/FORTRAN/Pascal which might crash on errors, Python has structured exception handling:

```python
try:
    x = int(input("Enter a number: "))
    result = 100 / x
    print(f"Result: {result}")
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("Cannot divide by zero!")
except Exception as e:
    print(f"An error occurred: {e}")
finally:
    print("This always runs, error or not")
```

### 8. No Variable Type Enforcement

```python
# This is valid but can be confusing:
x = 5           # x is an integer
x = "Hello"     # now x is a string
x = [1, 2, 3]   # now x is a list

# Better practice: keep variables consistent
count = 5       # Keep as integer
name = "John"   # Keep as string
```

## Modern Python Features

### List Comprehensions

Instead of:
```python
squares = []
for i in range(10):
    squares.append(i ** 2)
```

You can write:
```python
squares = [i ** 2 for i in range(10)]
```

More examples:
```python
# Filter even numbers
evens = [x for x in range(20) if x % 2 == 0]

# Convert to uppercase
words = ["hello", "world"]
upper_words = [word.upper() for word in words]
```

### Multiple Assignment

```python
# Swap variables (no temp variable needed!)
a, b = 5, 10
a, b = b, a        # a is now 10, b is now 5

# Unpack lists
x, y, z = [1, 2, 3]
first, *rest = [1, 2, 3, 4, 5]  # first=1, rest=[2,3,4,5]
```

### F-Strings (Formatted String Literals)

```python
name = "John"
age = 30

# Old way
print("My name is " + name + " and I am " + str(age))

# New way (Python 3.6+)
print(f"My name is {name} and I am {age}")

# Can include expressions
print(f"Next year I'll be {age + 1}")
print(f"My name in caps: {name.upper()}")
```

### Useful Built-in Functions

```python
# Math
print(abs(-5))              # 5
print(round(3.7))           # 4
print(pow(2, 3))            # 8 (2^3)
print(max(1, 5, 3))         # 5
print(min(1, 5, 3))         # 1
print(sum([1, 2, 3, 4]))    # 10

# Type conversion
int("123")      # 123
float("3.14")   # 3.14
str(123)        # "123"
list("abc")     # ['a', 'b', 'c']

# Useful utilities
len([1, 2, 3])             # 3 (length)
range(5)                   # 0, 1, 2, 3, 4
sorted([3, 1, 2])          # [1, 2, 3]
reversed([1, 2, 3])        # 3, 2, 1
enumerate(['a', 'b', 'c']) # (0,'a'), (1,'b'), (2,'c')
zip([1,2], ['a','b'])      # (1,'a'), (2,'b')
```

## Quick Reference: Common Tasks

### Input/Output
```python
name = input("Enter your name: ")    # Read string from user
age = int(input("Enter age: "))      # Read integer

print("Hello")                        # Print with newline
print("Hello", "World")              # Prints: Hello World
print(f"Value: {x}")                 # Formatted output
```

### Math Operations
```python
x + y       # Addition
x - y       # Subtraction
x * y       # Multiplication
x / y       # Division (always returns float)
x // y      # Integer division (floor division)
x % y       # Modulus (remainder)
x ** y      # Exponentiation (x to the power y)

x += 1      # Increment (no x++ in Python!)
x -= 1      # Decrement
x *= 2      # Multiply and assign
```

### Common Patterns

```python
# Count from 0 to 9
for i in range(10):
    print(i)

# Count from 1 to 10
for i in range(1, 11):
    print(i)

# Process each element in a list
numbers = [1, 2, 3, 4, 5]
for num in numbers:
    print(num * 2)

# Build a list
results = []
for i in range(5):
    results.append(i ** 2)

# Or use list comprehension
results = [i ** 2 for i in range(5)]

# Read all lines from a file
with open('file.txt') as f:
    for line in f:
        print(line.strip())
```

## Things to Remember

1. **Indentation is critical** - Use 4 spaces consistently
2. **Indexes start at 0** - First element is `array[0]`
3. **Range is exclusive** - `range(1, 10)` gives 1-9, not 1-10
4. **Use meaningful variable names** - `customer_count` not `X`
5. **Everything is an object** - Even numbers have methods: `(3.14).is_integer()`
6. **Case sensitive** - `Name` and `name` are different
7. **Use `==` for comparison** - Single `=` is assignment
8. **No variable declarations needed** - Just assign values
9. **Use `with` for files** - Automatically closes files
10. **Read error messages** - Python's error messages are helpful!

## Getting Started

To try Python:
1. Install Python from python.org
2. Run `python` or `python3` in terminal for interactive mode
3. Write scripts in `.py` files and run with `python script.py`
4. Try Jupyter notebooks for interactive learning

## Next Steps

Once comfortable with basics, explore:
- **Libraries**: numpy (arrays/math), pandas (data), requests (web)
- **Object-Oriented Programming**: classes and objects
- **Modules**: organizing code across files
- **Virtual environments**: managing dependencies
- **pip**: Python's package manager

## Example: Complete Program

Here's a complete example showing many concepts:

```python
def calculate_average(numbers):
    """Calculate the average of a list of numbers."""
    if not numbers:
        return 0
    return sum(numbers) / len(numbers)

def main():
    """Main program function."""
    print("Average Calculator")
    print("-" * 40)

    grades = []

    while True:
        user_input = input("Enter a grade (or 'done' to finish): ")

        if user_input.lower() == 'done':
            break

        try:
            grade = float(user_input)
            if 0 <= grade <= 100:
                grades.append(grade)
            else:
                print("Please enter a grade between 0 and 100")
        except ValueError:
            print("Invalid input. Please enter a number.")

    if grades:
        avg = calculate_average(grades)
        print(f"\nNumber of grades: {len(grades)}")
        print(f"Average: {avg:.2f}")
        print(f"Highest: {max(grades)}")
        print(f"Lowest: {min(grades)}")
    else:
        print("No grades entered.")

# This runs only if script is executed directly
if __name__ == "__main__":
    main()
```

This program demonstrates:
- Functions with docstrings
- Lists
- Loops (while, for)
- User input
- Error handling
- String formatting
- Conditional logic
- Built-in functions

Welcome to Python! Your programming experience will serve you well. The syntax is different, but the logic and problem-solving skills transfer perfectly.
