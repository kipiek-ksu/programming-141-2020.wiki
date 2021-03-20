# Лабораторна робота №5. Функції. Списки.

[http://ksuonline.kspu.edu/course/view.php?id=129](http://ksuonline.kspu.edu/course/view.php?id=129)

## Завдання 1: Розробіть функції для здійснення наступних операцій зі списками:
_Для всіх_

1. Введення списку;
2. Заповнення списку випадковими числами;
3. Виведення списку;
4. Пошук елементу за значенням;
5. Пошук максимального елементу;
6. Сортування списку за зростанням (спаданням);
7. Пошук середнього арифметичного;

_Помістіть функції в окремий модуль. Реалізуйте програму, яка використовує всі функції зі створеного модуля. Зробіть описи Doc strings для кожної реалізованої функції._

## Завдання 2: Обробка двовимірних масивів. Кожну задачу обов’язково реалізувати за допомогою функцій):
_Виконати два завдання; перше - номер по списку; друге - номер по списку з кінця (якщо ви #3, то ваші завдання #3 та #12)._

1. Задано список. Написати програму, яка визначить суму елементів парних рядків, записати результат у новий список.
2. Задано список. Написати програму, яка визначить суму елементів в кожному стовпчику, записати результат у новий список.
3. Задано список. Написати програму, яка змінить місцями перший рядок і рядок, який містить мінімальний елемент матриці.
4. Задано список. Написати програму, в якій кожен елемент матриці помножено на максимальний елемент у поточному рядку.
5. Задано список. Написати програму, яка змінить матрицю таким чином, щоб всі елементи нижче головної діагоналі були нульовими.
6. Задано список. Написати програму, яка сформує новий список в якому змінено місцями два рядки: рядок, що містить максимальний елемент, і рядок, що місмтить мінімальний елемент.
7. Задано список (якщо треба згенерувати відповідний список). Написати програму, яка визначає добуток від‘ємних парних чисел першого стовпчика.
8. Задано список. Написати програму, яка сформує новий список в якому змінено місцями останній рядок і рядок, що містить мінімальний за абсолютною величиною елемент.
9. Задано список. Написати програму, яка визначає скалярний добуток рядка, в якому знаходиться найбільший елемент матриці, на стовпчик із найменшим елементом.
10. Задано список, n=m (якщо треба згенерувати відповідний список). Написати програму, яка визначає чи є задана квадратна матриця ортонормованою. Підказка: квадратна матриця є ортонормованою, якщо в ній скалярний добуток кожної пари різних рядків дорівнює «0», а скалярний добуток кожного рядка на себе – «1».
11. Задано список (якщо треба згенерувати відповідний список). Написати програму, яка визначає суму чисел, які кратні трьом, та суму від‘ємних чисел елементів третього стовпчика.
12. Задано список (якщо треба згенерувати відповідний список). Написати програму, яка визначає добуток парних елементів другого стовпчика та добуток непарних елементів другого рядка матриці.
13. Задано список. Написати програму, яка перетворить масив, виконавши поворот елементів навколо його центра на 90° проти часової стрілки.
14. Задано список. Для заданої матриці написати програму, яка визначить індекси всіх її сідлових точок. Примітка. Елемент матриці назвемо cідловою точкою, якщо він є найменшим у своєму рядку й одночачно найбільшим у своєму стовпчику або навпаки (є найбільшим у своєму рядку й найменшим у своєму стовпчику).

## Поради

1. Створіть наступну структуру в своїй папці
- labs
    - denis_senchishen
        - lab_5
            - \_\_init\_\_.py
            - test.py
            - list_utils
              - \_\_init\_\_.py
              - test.py
              - foo_a.py
              - foo_b.py
            - task_X.py
            - task_Y.py
    
`list_utils` - пакет для модулів для функцій роботи зі списками

`task_X.py` та `task_Y.py` - файли для ваших завдань, наприклад `task_3.py` та `task_12.py`

`test.py` - файли з тестами

---
В файли в `list_utils` помістіть функції 1-7 з першого завдання. Можете згрупувати їх в декілька файлів

В файл `list_utils/__init__.py` імпортуйте всі потрібні функції з файлів пакету. Можете додати опис пакету

```python
"""
Опис проекту.
Такою сюди можна помістити інформацію про автора та ліцензію
"""
# foo_a, foo_b - назви файлів без `.py`
# foo_1, foo_2 - назви функцій
from .foo_a import foo_1, foo_2, foo_3 #...
from .foo_b import foo_4, foo_5, foo_6 #...
```

`from typing import List` - модуль `typing` містить класи що слід використовувати для вказання складних сигнатур

Сигнатури функцій можуть бути такими:
Зверніть увагу на завдання, адаптуйте функції під отримання одно- або дво- вимірних списків в залежності від вашої необхідності 

1. Введення списку; `foo() -> List[List[int]]`
2. Заповнення списку випадковими числами; `foo(size_n: int, size_m) -> List[List[int]]`
3. Виведення списку; `foo(list_: List[List[int]])`
4. Пошук елементу за значенням; `foo(list_: List[List[int]], value: int) -> int`
5. Пошук максимального елементу; `foo(list_: List[List[int]]) -> int`
6. Сортування списку за зростанням (спаданням); `foo(list_: List[int]) -> List[int]`
7. Пошук середнього арифметичного; `foo(list_: List[List[int]]) -> int`

`foo` - заглушка для назви функціі, уважно підберіть назви відповідно до логіки функцій

---
В `test.py` помістіть тести для функцій (крім I/O функцій - 1 та 3).

Запустіть тести: `python3 test.py`

Приклад того, як можуть виглядати деякі з тестів, розширте і доповніть за зразком

```python
# library that provides functionality for tests
import unittest
# your_module_name is your program module name; it is file name without ".py" part
# foo_x... are your functions name
from list_utils import foo_2, foo_5, foo_7 #...


# class name describes functionality to be tested. Have to be inherited from TestCase and name starts with Test
class TestListUtils(unittest.TestCase):

    def test_foo_5(self): 
        cases = (
            ([[]], None),  # each case consists of input and output data
            ([[0]], 0),
            ([[0, 4, 2], [0, 5, 2]], 5),
            ([[-2, -3, -1], [-2, -3, -3], [-2, -5, -3]], -1),
            ([[-3, -5, -7]], -3),
        )
        for list_, expected_max in cases:  # loop over cases, each case will be unpacked to variables arg1, arg2 etc.
            with self.subTest(f"foo_5({list_}) returns {expected_max} element"):  # Store some useful data of the case to sub test name
                actual = foo_5(list_)  # calculate your actual result
                self.assertEqual(actual, expected_max)  # assert that actual results of your functions equals to the expected

    def test_foo_7(self): 
        cases = (
            ([[]], None),  # each case consists of input and output data
            ([[0]], 0),
            ([[0, 4, 2]], 2),
            ([[-2, -3, -3], [-2, -3, -3]], -2.66),
            ([[-3, -5, -7], [-5, -5, -5]], -5),
        )
        for list_, expected_avg in cases:  # loop over cases, each case will be unpacked to variables arg1, arg2 etc.
            with self.subTest(f"foo_7({list_}) returns {expected_avg} element"):  # Store some useful data of the case to sub test name
                actual = foo_7(list_)  # calculate your actual result
                self.assertEqual(actual, expected_avg)  # assert that actual results of your functions equals to the expected

if __name__ == '__main__':  # ... only in the case we run test.py directly...
    unittest.main()  # ... run unittests

```
В `task_X.py` помістіть функцію, котра виконує необхідні обчислення. 

Імпортуйте необхідні функції з модулю

```python
from typing import List
# your_module_name is your program module name; it is file name without ".py" part
# foo_x... are your functions name
from list_utils import foo_2, foo_5, foo_7 #...

def bar(list_: List[List[int]]) -> List:
    # Не виконуйте жодних I/O операцій в функції!
    # Виконайте необхідні обчислення над отриманим в аргументі списком і поверніть результат
    return list_
```

`Написати програму` читати як `написати функцію`

`Задано список` читати як `отримайте список від користувача з використанням функцій`

`записати результат у новий список` читати як `повернути з функції новий список, НЕ змінюючи переданний в функцію`

У всіх завданнях функція має отримувати список та НЕ виконувати жодних I/O операцій (тобто не містити викликів `print`, `input`)

В залежності від завдання, функція може очікувати одно або двовимірний список (список списків)

В залежності від завдання, функція може повертати новий список (теж одно- або дво- вимірний), число або булеве значення

За потреби створюйте додаткові функції!

Не викликайте головну функцію, I/O операції в основному блоці програми, а винесіть виклики в блок (деталі в `Python modules` нижче):

```python
if __name__ == '__main__':
    # your I/O operations and functions calls
    arg = input()
    list_ = foo(arg)
    result = bar(list_)
    print(result)
```

---
Додайте тест, що перевіряє завдання.

```python
...
from task_2 import bar_2
...
class TestTasks(unittest.TestCase):

    def test_task_2(self): 
        cases = (
            (
                [
                    [1, 2, 3, 4, 5],
                    [1, 2, 3, 4, 5],
                    [1, 2, 3, 4, 5],
                ], 
                [3, 6, 9, 12, 15]
            ),  # each case consists of input and output data
        )
        for list_, expected_result in cases:  # loop over cases, each case will be unpacked to variables arg1, arg2 etc.
            with self.subTest(f"foo_5({list_}) returns {expected_result} list"):  # Store some useful data of the case to sub test name
                actual = bar_2(list_)  # calculate your actual result
                self.assertEqual(actual, expected_result)  # assert that actual results of your functions equals to the expected
```


---
---
---
---
---
---

### General function declaration and call syntax are the following:

```python
def function_name(function_param: int) -> int:
    # some evaluations
    return function_param + 1 # some result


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
### String formatting.

The sample above used `f-string` syntax. Check other ways and their differences and choose best for you [https://habr.com/ru/post/462179/](https://habr.com/ru/post/462179/).

Author of the course definitely prefers f-strings where possible. 

---
### Python modules.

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
# Unittests.

Test your program.

Create a separate `test.py` file in your task folder.

Put the following boilerplate to file:

```python
import unittest  # library that provides functionality for tests
from your_module_name import your_function_name  # your_module_name is your program module name; it is file name without ".py" part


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
