# Python Basics — My Notes

## Variables & Data Types
```python
name = "Saif"        # str
age = 20             # int
height = 5.7         # float
is_student = True    # bool
```
Python is dynamically typed — no need to declare the type.

## Input & Output
```python
name = input("Enter your name: ")
print("Hello", name)
age = int(input("Enter age: "))   # input() always returns str
```

## Operators

### Arithmetic
| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Addition | `7 + 2` | `9` |
| `-` | Subtraction | `7 - 2` | `5` |
| `*` | Multiplication | `7 * 2` | `14` |
| `/` | Division (always float) | `7 / 2` | `3.5` |
| `//` | Floor division (whole part only) | `7 // 2` | `3` |
| `%` | Remainder (modulus) | `7 % 2` | `1` |
| `**` | Power | `7 ** 2` | `49` |

Easy way to remember `/`, `//`, `%` together: `7 / 2 = 3.5`, the whole part is `7 // 2 = 3`, and what is left over is `7 % 2 = 1`.
`%` is very useful for checking even/odd: `n % 2 == 0` means even.

### Comparison (result is True/False)
| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `5 == 5` → `True` |
| `!=` | Not equal to | `5 != 3` → `True` |
| `>` / `<` | Greater / less than | `5 > 3` → `True` |
| `>=` / `<=` | Greater-or-equal / less-or-equal | `5 >= 5` → `True` |

Note: `=` assigns a value, `==` compares two values. Mixing them up is a common beginner mistake.

### Logical
- `and` — both sides must be True
- `or` — at least one side True
- `not` — reverses True/False

```python
age = 20
print(age >= 18 and age < 60)   # True
```

## Conditions
```python
marks = 75
if marks >= 80:
    print("A+")
elif marks >= 60:
    print("A")
else:
    print("Need improvement")
```
Indentation is part of Python syntax — wrong indent = error.

## Loops
```python
for i in range(1, 6):
    print(i)          # 1 2 3 4 5

count = 0
while count < 3:
    print(count)
    count += 1
```
- `break` — exit the loop
- `continue` — skip to next round
- `pass` — do nothing (placeholder)

## Strings
```python
text = "Cyber Security"
print(text.upper())      # CYBER SECURITY
print(text.lower())      # cyber security
print(len(text))         # length
print(text[0])           # first character: C
print(text[0:5])         # slicing: Cyber
```

## Lists
```python
tools = ["nmap", "burp", "wireshark"]
tools.append("metasploit")
print(tools[0])     # nmap
print(len(tools))   # 4
```

## Functions
```python
def greet(name):
    return "Hello " + name

print(greet("Saif"))
```

## Type Conversion
```python
int("10")      # str -> int
str(10)        # int -> str
float("3.5")   # str -> float
```

## Key Points I Learned
- Python is interpreted — runs line by line.
- Comments start with `#`.
- Keywords cannot be used as variable names.
- `input()` always gives a string; convert before math.

---
*Notes from my Python basics learning. Lab setup (VirtualBox + Kali VM) is done; next is Python for security tasks.*
