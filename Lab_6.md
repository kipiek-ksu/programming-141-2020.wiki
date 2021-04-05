# Лабораторна робота №6. Функції.

Виконати одну задачу з кожного розділу.

В кожній задачі описати функцію з відповідною сигнатурою (назвою, порядком та типом аргументів, типом результату).

Обов'язково додати docstring.

Для демонстрації роботи функції опишіть мінімальний фрагмент коду, котрий викликатиме її для отриманих від користувача параметрів та надаватиме йому результат.

Для однієї з функцій підготуйте тести (зразки в [лабораторній №5](https://github.com/kipiek-ksu/programming-141-2020/wiki/Labs_5)).

## Розділ 1.

1. `power_3(param: float) -> float`: 3 ступінь числа
1. `power_234(param: float) -> Tuple[float, float, float]`: 2, 3, 4 ступінь числа
1. `mean(List[float]) -> Tuple[float, float]`: середнє арифметичне і середнє геометричне для списку чисел
1. `triangle_ps(length: float) -> Tuple[float, float]`: по стороні рівностороннього трикутника його периметр і площу
1. `digit_sum_count(d: int) -> Tuple[int, int]`: кількість та суму цифр числа
1. `reverse(d: int) -> int`: міняє порядок цифр числа на зворотній: `123 -> 321`, `10 -> 1`
1. `add_rigth(d: int, k: int) -> int`: додає до запису числа інше: `123, 45 -> 12345`
1. `add_left(d: int, k: int) -> int`: додає до запису числа інше: `123, 45 -> 45123`

## Розділ 2.

1. `sign(x: int) -> int`: -1, якщо x < 0; 0, якщо x = 0; 1, якщо x > 0
1. `root_count(a: float, b: float, c: float) -> int`: визначає кількість коренів квадратного рівняння `ax^2 + bx + c = 0`
1. `ring_s(r1: float, r2: float) -> float`: площа кільця, укладеного між двома колами із загальним центром і радіусами r1, r2
1. `triangle_p(a: float, h: float) -> float`: периметр рівнобедреного трикутника за його основою a і висотою до основи h
1. `sum_range(a: int, b: int) -> int`: сума всіх цілих чисел між a та b
1. `quarter(x: float, y: float) -> int`: номер координатної чверті, в якій знаходиться точка (x, y)
1. `even(k: int) -> bool`: k (k >= 0) є парним
1. `is_square(k: int) -> bool` k (k >= 0) є квадратом деякого цілого числа

## Розділ 3.
1. `is_prime(n: int) -> bool`:  n (n >= 1) є простим числом
1. `deg2rad(d: float) -> float`: знаходить величину кута в радіанах (d - величина в градусах, 0 ≤ d <360)
1. `fact(n: int) -> int`: значення факторіала
1. `gcd(a: int, b: int) -> int`: найбільший спільний дільник двох цілих позитивних чисел

## Розділ 4.
Встановіть модуль Flask.

Спробуйте використати virtualenv.

Для Windows слідуйте інструкціям `CMD`, для macOS та Linux-based систем - `Bash`.

[https://flask.palletsprojects.com/en/master/](https://flask.palletsprojects.com/en/master/)

`pip3 install flask`

## Розділ 5.
Запустіть мінімальний веб-додаток.

[https://flask.palletsprojects.com/en/master/quickstart/#a-minimal-application](https://flask.palletsprojects.com/en/master/quickstart/#a-minimal-application)

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```

Після запуску за інструкцією за посиланням `127.0.0.1:5000/` має бути доступною ваша перша веб-сторінка.

Спробуйте додати ще декілька сторінок, наприклад `/about_me`.
