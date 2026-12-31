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

## Numbers

Python supports different numeric data types, allowing us to perform
mathematical calculations, process data and automate engineering tasks.

The two main numeric types covered in this chapter are integers and floats.

### Integers and Floats

| Data Type     | Example | Description                     |
| ------------- | ------- | ------------------------------- |
| Integer (int) | 10      | Whole number                    |
| Float (float) | 10.5    | Floating-point number           |
| String (str)  | "10"    | Text representation of a number |

```python
vm_count = 5
hourly_cost = 0.25

print(vm_count)
print(hourly_cost)
```

### Mathematical Operators

| Operator | Description    | Example  | Result |
| -------- | -------------- | -------- | ------ |
| `+`      | Addition       | `4 + 4`  | 8      |
| `-`      | Subtraction    | `16 - 8` | 8      |
| `*`      | Multiplication | `2 * 4`  | 8      |
| `/`      | Division       | `24 / 3` | 8.0    |
| `**`     | Exponentiation | `2 ** 3` | 8      |

### Performing Calculations

Calculations can be performed directly inside a print statement.

```python
print(4 + 4)
print(16 - 8)
print(2 * 4)
print(24 / 3)
print(2 ** 3)
```

Alternatively, the result can be stored in a variable and reused.

```python
result = 4 + 4
print(result)
```

### Order of Operations (BODMAS)

Python follows the mathematical order of operations.

| Priority | Operation                   |
| -------- | --------------------------- |
| 1        | Brackets                    |
| 2        | Orders (powers)             |
| 3        | Multiplication and division |
| 4        | Addition and subtraction    |

Multiplication and division have equal priority and are evaluated
from left to right. The same applies to addition and subtraction.

```python
print(2 + 3 * 4)
print((2 + 3) * 4)
```

#### Output

```text
14
20
```

In the first calculation, multiplication takes priority.

In the second calculation, brackets force Python to perform
the addition first.

### Exponents

Python uses two asterisks (`**`) to represent exponentiation.

```python
print(2 ** 3)
print(2 ** 4)
print(2 ** 8)
```

#### Output

```text
8
16
256
```

This is particularly useful when calculating IPv4 subnet sizes
and address capacity.

### Floating-Point Numbers

Dividing two integers using `/` produces a float, even when
the result is a whole number.

```python
print(4 / 2)
print(5 * 2.5)
print(3.0 ** 2)
```

#### Output

```text
2.0
12.5
9.0
```

### Floating-Point Precision

Some decimal numbers cannot be represented exactly in binary.

```python
print(0.1 + 0.2)
```

#### Output

```text
0.30000000000000004
```

This is a consequence of how floating-point numbers are stored
and processed by computers.

### Underscores in Numbers

Underscores can improve the readability of large numbers without
changing their value.

```python
storage_capacity = 1_000_000

print(storage_capacity)
```

#### Output

```text
1000000
```

### Multiple Assignment

Python allows multiple variables to be assigned in a single statement.

```python
dev_vms, test_vms, prod_vms = 2, 3, 5

print(dev_vms)
print(test_vms)
print(prod_vms)
```

#### Output

```text
2
3
5
```

Values are assigned to their corresponding variables in order.

### Constants

Constants represent values that are intended to remain unchanged
throughout a program.

Python uses uppercase naming conventions to identify constants.

```python
IPV4_BITS = 32
AZURE_RESERVED_IPS = 5
MAX_CONNECTIONS = 5_000
```

Python does not automatically prevent these values from being changed.
The uppercase naming convention communicates the intention to other
developers.

## Comments

Comments are used to explain the purpose of code, document assumptions
and improve maintainability.

Python uses the `#` symbol to introduce a comment.

```python
# Calculate the daily running cost of an Azure VM
hourly_cost = 0.25
daily_cost = hourly_cost * 24

print(daily_cost)
```

Comments are ignored during execution.

Good comments should explain the reasoning behind the code,
particularly when business rules or assumptions are involved.

## Formatting Decimal Places

F-strings allow numerical values to be displayed with a specified
number of decimal places.

```python
cost = 30.0

print(f"Cost: £{cost:.2f}")
```

### Output

```text
Cost: £30.00
```

### Understanding the Syntax

| Syntax | Description                             |
| ------ | --------------------------------------- |
| `cost` | Variable containing the value           |
| `:`    | Introduces the formatting specification |
| `.2`   | Display two decimal places              |
| `f`    | Fixed-point number formatting           |

### Formatting Examples

| Expression   | Output |
| ------------ | ------ |
| `{cost}`     | 30.0   |
| `{cost:.1f}` | 30.0   |
| `{cost:.2f}` | 30.00  |
| `{cost:.3f}` | 30.000 |

Formatting changes the displayed representation of the number
without modifying the original variable.

## Practical Example — Azure VM Cost Calculator

### Objective

Calculate the estimated daily and monthly compute costs of running
multiple Azure virtual machines using hypothetical pricing.

### Requirements

- Five virtual machines.
- Estimated hourly cost of £0.25 per VM.
- Continuous operation for 24 hours per day.
- A 30-day billing period.
- Display monetary values to two decimal places.

### Python Code

```python
vm_count = 5
hourly_cost = 0.25
hours_per_day = 24
days_per_month = 30

# Calculate the daily cost of all virtual machines
daily_cost = vm_count * hourly_cost * hours_per_day

# Calculate the estimated monthly cost
monthly_cost = daily_cost * days_per_month

print(f"Number of VMs: {vm_count}")
print(f"Daily Cost: £{daily_cost:.2f}")
print(f"Monthly Cost: £{monthly_cost:.2f}")
```

### Output

```text
Number of VMs: 5
Daily Cost: £30.00
Monthly Cost: £900.00
```

### Lessons Learnt

- Variables make calculations reusable.
- Previously calculated values can be used in subsequent calculations.
- F-strings can combine text with numerical results.
- Currency values can be formatted to two decimal places.
- VM quantities should be displayed as integers.

This simplified calculation excludes storage, networking, licensing
and other potential Azure charges.

## Practical Example — Azure Subnet Calculator

### Objective

Calculate the total number of IPv4 addresses within an Azure subnet
and determine the available capacity after Azure reservations.

### Understanding the Calculation

IPv4 addresses consist of 32 bits.

The number of host bits is calculated by subtracting the CIDR
prefix length from 32.

The total number of addresses is calculated by raising 2 to the
power of the remaining host bits.

Azure reserves five IP addresses within a standard IPv4 subnet.

### Python Code

```python
# Calculate available IP addresses in an Azure subnet

cidr = 24
IPV4_BITS = 32
AZURE_RESERVED_IPS = 5

host_bits = IPV4_BITS - cidr
total_ips = 2 ** host_bits
available_ips = total_ips - AZURE_RESERVED_IPS

print(f"Subnet: /{cidr}")
print(f"Total IP addresses: {total_ips}")
print(f"Available IP addresses: {available_ips}")
```

### Output — /24 Subnet

```text
Subnet: /24
Total IP addresses: 256
Available IP addresses: 251
```

### Output — /28 Subnet

Changing only the CIDR variable to 28 produces the following result.

```text
Subnet: /28
Total IP addresses: 16
Available IP addresses: 11
```

### Subnet Capacity Reference

| CIDR | Host Bits | Total Addresses | Azure Available Capacity |
| ---- | --------- | --------------- | ------------------------ |
| /16  | 16        | 65,536          | 65,531                   |
| /20  | 12        | 4,096           | 4,091                    |
| /22  | 10        | 1,024           | 1,019                    |
| /23  | 9         | 512             | 507                      |
| /24  | 8         | 256             | 251                      |
| /25  | 7         | 128             | 123                      |
| /26  | 6         | 64              | 59                       |
| /27  | 5         | 32              | 27                       |
| /28  | 4         | 16              | 11                       |
| /29  | 3         | 8               | 3                        |

This calculator determines the theoretical capacity of an empty
Azure subnet. Existing resource allocations would need to be
considered when calculating remaining available addresses.

### Lessons Learnt

- Exponentiation has practical applications in IP networking.
- Constants improve readability and maintainability.
- Changing a single input variable can dynamically update multiple results.
- Breaking complex calculations into smaller steps makes code easier
  to understand and troubleshoot.

### Potential Future Improvements

- Accept user input for CIDR prefix lengths.
- Validate supported Azure subnet sizes.
- Retrieve existing virtual networks using the Azure SDK.
- Identify unused address space.
- Generate Terraform subnet configurations.

---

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