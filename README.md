# NumPy Analyzer

## Project Title
NumPy Analyzer using Python and Object-Oriented Programming (OOP)

---

# Objective

The main objective of this project is to create a simple NumPy-based analyzer using Python.  
This project helps users perform different array operations like:

- Mathematical calculations
- Searching and sorting
- Statistical analysis
- Array handling using NumPy

The project also demonstrates the use of OOP concepts such as:
- Classes
- Objects
- Methods
- Constructors

---

# Introduction

NumPy Analyzer is a menu-driven Python application developed using the NumPy library.  
It allows users to create arrays and perform various operations easily through a console interface.

The project is useful for beginners to understand:
- NumPy basics
- Python programming
- OOP concepts
- Array operations
- Statistical functions

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| NumPy | Array and Mathematical Operations |

---

# Python Concepts Used

- Classes and Objects
- Constructor (`__init__`)
- Functions / Methods
- Conditional Statements
- Loops
- User Input
- Menu Driven Program
- NumPy Arrays

---

# Features

## 1. Create Array
Users can create a NumPy array by entering elements.

Example:
```python
self.arr = np.array(data)
```

---

## 2. Mathematical Operations
The project performs:
- Addition
- Subtraction
- Multiplication
- Division

Example:
```python
self.arr + num
```

---

## 3. Search Operation
Users can search elements inside the array using:
```python
np.where()
```

---

## 4. Sorting
The project sorts array elements in ascending order using:
```python
np.sort()
```

---

## 5. Statistical Functions
The project calculates:
- Sum
- Mean
- Maximum
- Minimum

Functions used:
```python
np.sum()
np.mean()
np.max()
np.min()
```

---

# Project Structure

```text
NumPyAnalyzer
│
├── Constructor
├── create_array()
├── operations()
├── search_sort()
├── statistics()
└── menu()
```

---

# Constructor Used

```python
def __init__(self):
    self.arr = None
```

Purpose:
- Initializes the array variable
- Stores user-created array

---

# Menu Driven Program

The project uses a loop-based menu system.

Example Menu:

```text
1. Create Array
2. Operations
3. Search & Sort
4. Statistics
5. Exit
```

---

# Installation

## Step 1: Install Python
Download Python from:

https://www.python.org/

---

## Step 2: Install NumPy

Open terminal or command prompt and run:

```bash
pip install numpy
```

---

# How to Run the Project

Save the file as:

```text
numpy_analyzer.py
```

Run using command:

```bash
python numpy_analyzer.py
```

---

# Sample Output

```text
--- NumPy Analyzer ---

1. Create Array
2. Operations
3. Search & Sort
4. Statistics
5. Exit

Enter choice: 1

Enter numbers: 10 20 30 40

Array: [10 20 30 40]
```

---

# Advantages of Project

- Easy to understand
- Beginner friendly
- Uses real NumPy functions
- Improves OOP knowledge
- Helpful for practice

---

# Limitations

- Console-based interface only
- Handles basic operations
- No file handling

---

# Future Improvements

Future updates can include:
- GUI using Tkinter
- Data visualization
- File handling
- Advanced statistics
- CSV support

---

# Conclusion

NumPy Analyzer is a simple and useful Python project for learning NumPy and OOP concepts.  
It helps beginners understand array operations, mathematical calculations, and statistical analysis in Python.

---

# Author

## Vishnu Modi
Python Developer & Student
