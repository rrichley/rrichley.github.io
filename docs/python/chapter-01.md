# Chapter 1 — Getting Started

## Introduction

Python is a programming language that can be used for cloud automation,
infrastructure management, data analysis and application development.

My primary objectives for learning Python are to automate cloud
infrastructure tasks and develop practical projects, including
programming a DJI Tello drone.

## Development Environment

| Component            | Technology         |
| -------------------- | ------------------ |
| Operating System     | Windows 11         |
| Code Editor          | Visual Studio Code |
| Terminal             | PowerShell         |
| Programming Language | Python 3           |
| Version Control      | Git                |
| Repository Hosting   | GitHub             |

## Checking the Python Installation

Check the installed version of Python using PowerShell.

```powershell
python --version
```

Check the installed Python package manager.

```powershell
python -m pip --version
```

## Creating a Python File

Python scripts use the `.py` file extension.

The following PowerShell command creates a new Python file.

```powershell
New-Item -ItemType File -Name "hello_world.py"
```

## Writing Your First Program

The `print()` function displays information in the terminal.

```python
print("Hello Python world!")
```

### Running the Program

```powershell
python hello_world.py
```

### Expected Output

```text
Hello Python world!
```

## Understanding the Syntax

| Syntax                  | Description              |
| ----------------------- | ------------------------ |
| `print`                 | Built-in Python function |
| `()`                    | Calls the function       |
| `"Hello Python world!"` | A string containing text |
| `.py`                   | Python file extension    |

## Common Errors

### SyntaxError

A syntax error occurs when Python encounters code that breaks
the rules of the language.

Incorrect example:

```python
print("Hello Python world!"
```

Correct example:

```python
print("Hello Python world!")
```

The first example is missing a closing parenthesis.

### NameError

A name error can occur when Python encounters an undefined name,
including a misspelt function name.

```python
prnt("Hello Python world!")
```

Python recognises `print()` but does not recognise `prnt()`.

## Key Takeaways

- Python scripts use the `.py` extension.
- Python is case-sensitive.
- The Python interpreter executes the code.
- The `print()` function displays information.
- Error messages help identify problems in the code.
- Every opening bracket requires a corresponding closing bracket.