# All labs

Your task numbers is chosen by:  

`<your index in register> MOD <amount of tasks>`; 
`<your index in register> + 7 MOD <amount of tasks>`; 
`<your index in register> + 14 MOD <amount of tasks>`; 
`<your index in register> + 21 MOD <amount of tasks>`; 
`<your index in register> + 28 MOD <amount of tasks>`; 


The sample:

---
11. Petrov.
12. Ivanov.

---
Task `#1` has 20 variants. 

Ivanov has to choose `12 MOD 20 == 12`, `12 + 7 MOD 20 == 19`, `12 + 14 MOD 20 == 6`, `12 + 21 MOD 20 == 13`, `12 + 28 MOD 20 == 0 (take last one, 20)`,  ones. 

---
Useful tips:

`N` means natural number [https://en.wikipedia.org/wiki/Natural_number](https://en.wikipedia.org/wiki/Natural_number)

`R` means real number [https://en.wikipedia.org/wiki/Real_number](https://en.wikipedia.org/wiki/Real_number)

---


## Lab 0. Hello world

### Task 0.

---
0. A Python program that displays the message `Hello, World!`

---
For this and any further tasks copy your task to the python file in the comment. Precede it with your variant with it the separate line, followed  by an empty line.

For pasting multiline comments use Triple-double-quoted string `"""... your multiline  comment here ...""""`. This also have special sense for Python.

In case, there is no other prescriptions, you can name the main file of your program like `main.py`. 

Be sure to leave empty line in the end of file. 

Your `labs/name-surname/lab_0/task_0/main.py` could start like following:

```python
"""
Variant 0. 

A Python program that displays the message `Hello, World!`
"""

```

You could use `print()` function in your first program. This is the simplest method to output _any_ data.

For string constants use double `"..."` or single `'...'` quotes.

| Input | Output |
| ----- | ------ |
| | `Hello, World!` |



## Lab 1. Basics

### Task 0.

---
0. A Python program that expects exactly two numbers (both from `N` or `R`) from keyboard and displays their sum preceded by math expression.
0. A Python program that expects exactly two numbers (both from `N` or `R`) from keyboard and displays their difference preceded by math expression.
0. A Python program that expects exactly two numbers (both from `N` or `R`) from keyboard and displays their multiplication preceded by math expression.
0. A Python program that expects exactly two numbers (both from `N` or `R`) from keyboard and displays their quotient preceded by math expression.

---
Split your program into a functions. 

Considering that the programs are still small, it is enough to extract evaluations part and separate it from input and output.

This way you could easily change input and output source: for example, call your evaluations with inputs from a file or other program.

General function declaration and call syntax are the following:

```python
def function_name(function_param):
    # some evaluations
    return # some result


function_arg_to_be_passed_to_function = 1

function_name(function_arg_to_be_passed_to_function)
```

The sample of the splitting, that could be used:

```python
def sum_two_numbers_equation(first, second):
    result = first_arg + second_arg
    return f"{first_arg} + {second_arg} = {result}"

first_arg = input("First argument: ")
second_arg = input("Second argument: ")

print(sum_two_numbers_equation(first_arg, second_arg))
```

---
String formatting.

The sample above used `f-string` syntax. Check other ways and their differences and choose best for you [https://habr.com/ru/post/462179/](https://habr.com/ru/post/462179/).

Author of the course definitely prefers f-strings where possible. 

---
Python modules.

Each Python program is a `module` and could be `imported` to another program.

The module is being executed on the first import to a program.

Prevent any module `I/O operations` from being executed on import using following boilerplate:

```python
if __name__ == '__main__':
    # your I/O operations and functions calls
    arg = input()
    print(arg)
```

---
Unittests.

Test your program.

Create a separate `test.py` file in your task folder.

Put the following boilerplate to file:

```python
import unittest  # library that provides functionality for tests
from main import your_function_name  # main is your program module name; it is file name without ".py" part


class TestSumNumbers(unittest.TestCase):  # class name describes functionality to be tested. Have to be inherited from TestCase

    def test_sum_two_numbers(self):  # each "test_" function tests separate piece of functionality 
        cases = (
            (2, 3, 5),  # each case consists of input and output data
            (3, 4, 7),
        )
        for arg1, arg2, expected in cases:  # loop over cases, each case will be unpacked to variables arg1, arg2 etc.
            with self.subTest(f"{arg1} + {arg2} = {expected}"):  # Store some useful data of the case to sub test name
                actual = your_function_name(arg1, arg2)  # calculate your actual result
                self.assertEqual(actual, expected)  # assert that actual results of your functions equals to the expected


if __name__ == '__main__':  # ... only in the case we run test.py directly...
    unittest.main()  # ... run unittests

```


---

| Input | Output |
| ----- | ------ |
| `2 5` | `2 + 5 = 7` |
| `2 5.1` | `2 - 5.1 = -3.09` |

### Task 1.

---
0. A Python program that expects three numbers (`a`, `b`, `c`) from keyboard, solves `a*x^2 + b*x + c = 0` and displays ordered `List` of all possible roots in `R`, empty `List` otherwise.

---

| Input | Output |
| ----- | ------ |
| `1 4 0` | `[-4, 0]` |
| | |

---

### Task 2.

---
0. A Python program that expects one number (`N`) from the keyboard and displays the sum of positive numbers from `N` less than the number provided.
0. A Python program that expects one number (`N`) from the keyboard and displays the multiplication of positive numbers from `N` less than the number provided.
0. A Python program that expects one number (`N`) from the keyboard and displays the sum of odd numbers from `N` less than the number provided.
0. A Python program that expects one number (`N`) from the keyboard and displays the multiplication of even numbers from `N` not more than the number provided.

---

| Input | Output |
| ----- | ------ |
| `5` | `15` |
| | |

---

---
---
To be used...

| Input | Output |
| ----- | ------ |
| | |
| | |