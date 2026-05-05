# Лабораторные работы по ООП на C# | OOP Laboratory Works C#

---

## 📕 RU


### Содержание лабораторных работ

| № | Тема | Ключевые концепции |
|---|------|--------------------|
| 1 | Обзор языка C# | Консольный ввод/вывод, компиляция, отладчик Visual Studio, обработка исключений (`try/catch`) |
| 2 | Использование типов-значений | Перечисления (`enum`), структуры (`struct`) |
| 3 | Использование базовых языковых конструкций | Условные операторы, циклы (`foreach`), перечисления, исключения, поддержка високосных лет |
| 4 | Использование методов | Параметры методов, ссылочные параметры (`ref`), выходные параметры (`out`), рекурсия, вычисление факториала |
| 6 | Использование методов (инкапсуляция) | Преобразование `struct` в `class`, модификаторы доступа, инкапсуляция, статические методы, методы `Deposit` и `Withdraw` |

---

### Описание работ

#### Лабораторная работа №1 — Обзор языка C#
Освоение основ программирования на C# в среде Microsoft Visual Studio 2022: создание консольных приложений, компиляция через командную строку, использование отладчика (пошаговое выполнение), реализация обработки исключений на примере деления на ноль.

#### Лабораторная работа №2 — Использование типов-значений
Создание и применение перечислимых типов (`enum`) для представления типов банковских счетов (`Checking`, `Deposit`), а также работа со структурами (`struct BankAccount`) с полями номера счёта, баланса и типа счёта.

#### Лабораторная работа №3 — Использование базовых языковых конструкций
Разработка программы преобразования номера дня года в пару «месяц – день». В ходе работы: заменён оператор `switch` на `enum MonthName`, цикл `if` — на `foreach`, добавлена обработка исключений (`ArgumentOutOfRangeException`), реализована поддержка високосных лет.

#### Лабораторная работа №4 — Использование методов
Реализация методов с различными типами параметров:
- `Greater(int a, int b)` — возвращает максимум из двух чисел;
- `Swap(ref int a, ref int b)` — обмен значениями через ссылочные параметры;
- `Factorial(int n, ref int answer)` — факториал через цикл `for`;
- `RecursiveFactorial(int n)` — факториал с использованием рекурсии.

#### Лабораторная работа №6 — Инкапсуляция и методы класса
Освоение инкапсуляции: преобразование `struct BankAccount` в `class`, сокрытие полей (`private`), создание публичных методов-аксессоров (`GetAccNo`, `GetAccBal`, `GetAccountType`), метода `Populate`, статического метода `NextNumber` для автогенерации номеров счетов, а также методов `Deposit` и `Withdraw` для управления балансом.

---

### Технологии

- **Язык:** C# (.NET)
- **IDE:** Microsoft Visual Studio 2022
- **Парадигма:** Объектно-ориентированное программирование

---

---

## 📘 EN

### Lab Overview

| # | Topic | Key Concepts |
|---|-------|--------------|
| 1 | C# Language Overview | Console I/O, compilation, Visual Studio debugger, exception handling (`try/catch`) |
| 2 | Using Value Types | Enumerations (`enum`), structures (`struct`) |
| 3 | Using Basic Language Constructs | Conditionals, loops (`foreach`), enums, exceptions, leap year support |
| 4 | Using Methods | Method parameters, reference parameters (`ref`), output parameters (`out`), recursion, factorial computation |
| 6 | Using Methods (Encapsulation) | Converting `struct` to `class`, access modifiers, encapsulation, static methods, `Deposit` and `Withdraw` methods |

---

### Lab Descriptions

#### Lab 1 — C# Language Overview
Introduction to C# programming using Microsoft Visual Studio 2022: building console applications, compiling from the command line, using the debugger (step-by-step execution), and implementing exception handling demonstrated with a division-by-zero scenario.

#### Lab 2 — Using Value Types
Creating and using enumeration types (`enum`) to represent bank account types (`Checking`, `Deposit`), and working with structures (`struct BankAccount`) containing fields for account number, balance, and account type.

#### Lab 3 — Using Basic Language Constructs
Building a program that converts a day-of-year number into a month–day pair. The work involved replacing a `switch` statement with `enum MonthName`, replacing chained `if` statements with a `foreach` loop, adding exception handling (`ArgumentOutOfRangeException`), and adding leap year support.

#### Lab 4 — Using Methods
Implementing methods with various parameter types:
- `Greater(int a, int b)` — returns the larger of two integers;
- `Swap(ref int a, ref int b)` — swaps two values using reference parameters;
- `Factorial(int n, ref int answer)` — iterative factorial using a `for` loop;
- `RecursiveFactorial(int n)` — factorial using recursion.

#### Lab 6 — Encapsulation and Class Methods
Applying encapsulation principles: converting `struct BankAccount` to a `class`, hiding fields with `private` access modifiers, creating public accessor methods (`GetAccNo`, `GetAccBal`, `GetAccountType`), a `Populate` method, a static `NextNumber` method for auto-generating account numbers, and `Deposit`/`Withdraw` methods for balance management.

---

### Technologies


- **Language:** C# (.NET)
- **IDE:** Microsoft Visual Studio 2022
- **Paradigm:** Object-Oriented Programming
