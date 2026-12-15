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
- Arithmetic: `+  -  *  /  //  %  **`
- Comparison: `==  !=  >  <  >=  <=`
- Logical: `and  or  not`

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
*Notes from my Python basics learning. Next: lab setup (VirtualBox + Kali VM), then Python for security tasks.*
