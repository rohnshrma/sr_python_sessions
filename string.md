# String in Python

## 1) Data Types (quick recap)

### Primitive types
- `int`: whole numbers (no decimal), e.g. `10`
- `float`: decimal numbers, e.g. `10.5`
- `bool`: `True` or `False`
- `str`: sequence of characters inside `' '` or `" "`
- `NoneType`: absence of value (`None`)

### Collection types
- `list`
- `tuple`
- `set`
- `dict`

## 2) What is a String?
A **string** is a sequence of characters (letters, numbers, symbols, spaces) written inside quotes.

```python
name = "john doe"
```

## 3) `type()` function
`type()` tells us the data type of a value/variable.

```python
x = 34
name = "john doe"

print(type(x))      # <class 'int'>
print(type(name))   # <class 'str'>
```

## 4) `input()` returns string by default
Whatever we take from `input()` is `str` by default.

```python
age = input("Enter your age: ")
print(age, type(age))
```

If needed, convert it:

```python
age = int(input("Enter your age: "))
print(age, type(age))
```

## 5) Length of string: `len()`
`len()` returns total number of characters in a string (including spaces).

```python
name = "john doe"
print(name, len(name))
```

## 6) Concatenation (`+`)
Joining strings using `+`.

```python
print("34" + "3")   # "343"
```

```python
first = input("Enter your first name: ")
last = input("Enter your last name: ")
city = input("Enter your city: ")

print("hello world my name is " + first + " " + last + " and i live in " + city)
```

### Important note
This will fail if `age` is an `int`:

```python
# TypeError if age is int
# print("... i am " + age + " years old")
```

Fix with either conversion or f-string:

```python
print("hello world my name is " + first + " " + last + " and i am " + str(age) + " years old")
```

## 7) Formatted string (f-string)
Use `f"..."` and put variables inside `{}`.

```python
print(f"Hello world my name is {first} {last} and i am {age} years old")
```

## 8) Indexing
String indexing starts from `0`.

```python
city = "gurugram"
print(city[0])              # first character
print(city[len(city) - 1])  # last character
```

Example:

```python
city = "delhi"
print(city[0])
print(city[len(city) - 1])
```

## 9) Slicing
Syntax:

```python
string[start:stop]  # start inclusive, stop exclusive
```

Examples:

```python
city = "delhi"

print(city[0:3])  # "del"
print(city[2:5])  # "lhi"
print(city[2:])   # from index 2 to end
print(city[:3])   # start to index 2
print(city[:])    # full copy
```

---

# Practice Tasks (only from what you covered)

1. Create variables of each primitive type (`int`, `float`, `bool`, `str`, `NoneType`) and print their types using `type()`.
2. Take your name as input and print: value, type, and length.
3. Take age as input twice:
   - first without conversion
   - then with `int()` conversion
   Print type both times.
4. Concatenate first name and last name into one full name using `+`.
5. Write the same full-name output using f-string.
6. Take a city name from input and print:
   - first character
   - last character
   - total length
7. For a word entered by user, print these slices:
   - first 3 characters
   - last 3 characters
   - from index 1 to index 4
8. Create a sentence using `first`, `last`, `city`, and `age` in one f-string.
9. Show why this gives error and fix it:
   - `"My age is " + age`
10. Use `len()` to compare two input strings and print which one is longer.
