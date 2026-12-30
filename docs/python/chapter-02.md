# Chapter 2 — Variables and Simple Data Types

## Variables

A variable is a name associated with a value.

Python creates a variable when a value is first assigned to a new name.

```python
first_name = "Rob"
last_name = "Richley"
occupation = "Lead Cloud Engineer"

print(first_name)
print(last_name)
print(occupation)
```

### Output

```text
Rob
Richley
Lead Cloud Engineer
```

### Understanding the syntax

| Syntax       | Description                                 |
| ------------ | ------------------------------------------- |
| `first_name` | Variable name                               |
| `=`          | Assignment operator                         |
| `"Rob"`      | String value                                |
| `print()`    | Built-in function that displays information |

### Variable naming conventions

- Use meaningful and descriptive names.
- Separate words using underscores.
- Avoid spaces and hyphens.
- Do not begin variable names with numbers.
- Avoid Python keywords.
- Remember that variable names are case-sensitive.

Examples of good variable names:

```python
resource_group_name = "rg-development"
azure_location = "uksouth"
drone_name = "Tello"
```

## Reassigning Variables

A variable can be assigned different values throughout a program.

```python
occupation = "Cloud Engineer"
print(occupation)

occupation = "Lead Cloud Engineer"
print(occupation)

occupation = "Cloud Architect"
print(occupation)
```

### Output

```text
Cloud Engineer
Lead Cloud Engineer
Cloud Architect
```

Python executes these statements from top to bottom.
Each assignment replaces the previous value associated with the variable.

## Strings

A string is a sequence of characters representing text.

Python supports both single and double quotation marks.

```python
message_1 = "Hello Python"
message_2 = 'Hello Python'
```

Both variables contain the same text.

### Using quotation marks

Choosing the appropriate quotation marks allows apostrophes
and quotation marks to appear within a string.

```python
message_1 = "Rob's drone is ready to fly."
message_2 = 'Rob said "Time to fly!"'
message_3 = "I'm learning Python at the moment."

print(message_1)
print(message_2)
print(message_3)
```

## String Methods

A method is an action that can be performed on an object.

String methods can be used to manipulate and format text.

```python
full_name = "rob richley"

print(full_name.upper())
print(full_name.lower())
print(full_name.title())
```

### Output

```text
ROB RICHLEY
rob richley
Rob Richley
```

### Common string methods

| Method            | Purpose                           |
| ----------------- | --------------------------------- |
| `.upper()`        | Converts text to uppercase        |
| `.lower()`        | Converts text to lowercase        |
| `.title()`        | Converts text to title case       |
| `.strip()`        | Removes surrounding whitespace    |
| `.lstrip()`       | Removes whitespace from the left  |
| `.rstrip()`       | Removes whitespace from the right |
| `.removeprefix()` | Removes a specified prefix        |
| `.removesuffix()` | Removes a specified suffix        |

### Understanding method syntax

```python
print(full_name.upper())
```

- `full_name` retrieves the variable's value.
- `.` accesses a method belonging to that value.
- `upper` identifies the method.
- `()` executes the method.
- `print()` displays the returned result.

## Formatted Strings (f-strings)

An f-string allows variables and expressions to be inserted
directly into a string.

```python
first_name = "Rob"
language = "Python"

print(f"Hello {first_name}, would you like to learn some {language} today?")
```

### Output

```text
Hello Rob, would you like to learn some Python today?
```

The letter `f` stands for formatted.

Python evaluates expressions inside curly brackets and inserts
their results into the string.

### With and without an f-string

```python
name = "Rob"

print("Hello {name}")
print(f"Hello {name}")
```

### Output

```text
Hello {name}
Hello Rob
```

### Terraform comparison

Terraform uses string interpolation to achieve a similar result.

Terraform:

```hcl
name = "rg-${var.environment}-${var.application}-uks-001"
```

Python:

```python
environment = "dev"
application = "app1"

name = f"rg-{environment}-{application}-uks-001"

print(name)
```

### Output

```text
rg-dev-app1-uks-001
```

## Whitespace

Whitespace includes spaces, tabs and new lines.

| Character | Purpose                    |
| --------- | -------------------------- |
| `\n`      | New line                   |
| `\t`      | Horizontal tab             |
| `\n\t`    | New line followed by a tab |

```python
print("Skills:\n\tAzure\n\tTerraform\n\tPython")
```

### Removing whitespace

Unwanted whitespace can cause problems when comparing,
processing or validating data.

```python
full_name = "   Rob Richley   "

print(f"|{full_name}|")
print(f"|{full_name.lstrip()}|")
print(f"|{full_name.rstrip()}|")
print(f"|{full_name.strip()}|")
```

### Output

```text
|   Rob Richley   |
|Rob Richley   |
|   Rob Richley|
|Rob Richley|
```

The vertical bars make the surrounding whitespace visible.

### Terraform comparison

Terraform:

```hcl
trimspace("   uksouth   ")
```

Python:

```python
location = "   uksouth   "

print(location.strip())
```

## Updating the Original Variable

String methods return a string without modifying the original string.

```python
location = "uksouth"

print(location.upper())
print(location)
```

### Output

```text
UKSOUTH
uksouth
```

To retain the modified value, reassign the variable.

```python
location = "uksouth"
location = location.upper()

print(location)
```

### Output

```text
UKSOUTH
```

## Removing Prefixes and Suffixes

A prefix appears at the beginning of a string.
A suffix appears at the end.

```python
website = "https://robrichley.com"
filename = "python_notes.txt"

print(website.removeprefix("https://"))
print(filename.removesuffix(".txt"))
```

### Output

```text
robrichley.com
python_notes
```

These methods require an argument specifying the exact text
to remove.

## Method Chaining

Multiple string methods can be combined in a single expression.

```python
engineer = "   rob richley   "

print(engineer.strip().title())
```

### Output

```text
Rob Richley
```

The `strip()` method removes surrounding whitespace.
The `title()` method then operates on the returned string.

## Practical Example — Azure Environment Information

This example combines variables, f-strings, string methods
and method chaining.

```python
engineer = "   rob richley   "
environment = "DEVELOPMENT"
location = "uksouth"
website = "https://robrichley.com"
filename = "terraform_notes.txt"

print(f"Engineer: {engineer.strip().title()}")
print(f"Environment: {environment.lower()}")
print(f"Location: {location.upper()}")
print(f"Website: {website.removeprefix('https://')}")
print(f"Filename: {filename.removesuffix('.txt')}")
```

### Output

```text
Engineer: Rob Richley
Environment: development
Location: UKSOUTH
Website: robrichley.com
Filename: terraform_notes
```

## Common Mistakes

### Forgetting method parentheses

Incorrect:

```python
print(full_name.upper)
```

Correct:

```python
print(full_name.upper())
```

Without parentheses, Python references the method without executing it.

### Incorrect bracket placement

Incorrect:

```python
print(f"{full_name.rstrip}()")
```

Correct:

```python
print(f"{full_name.rstrip()}")
```

The complete method call must be inside the curly brackets.

### Missing arguments

Incorrect:

```python
print(website.removeprefix())
```

Correct:

```python
print(website.removeprefix("https://"))
```

### Forgetting to reassign a variable

```python
name = "rob"

name.upper()

print(name)
```

The output remains lowercase because the returned value
was never assigned to the variable.

## Key Takeaways

- Variables associate names with values.
- Strings represent text.
- Methods perform operations on values.
- F-strings allow expressions to be embedded within text.
- String methods leave the original string unchanged.
- Reassignment retains a modified value.
- Method chaining combines multiple operations.
- Reading and understanding error messages is an essential
  part of programming.