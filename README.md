# LINQ Practice — Football Matches

Навчальний проєкт на C# (.NET / Visual Studio та LINQPad), виконаний у межах практичної роботи з об'єктно-орієнтованого програмування на тему **«Мова інтегрованих запитів (LINQ)»**. Предметна область — **аналіз результатів міжнародних футбольних матчів збірних з 2010 року** (`data/results_2010.json`, 13049 записів).

## ⚡ Що реалізовано в проєкті

- **Модель даних (`FootballGame.cs`):**
  - клас `FootballGame` із властивостями `Date`, `Home_team`, `Away_team`, `Home_score`, `Away_score`, `Tournament`, `City`, `Country` та `Neutral`.
- **Завдання 1 — консольний застосунок (`Program.cs`):**
  - десеріалізація JSON-файлу у колекцію `List<FootballGame>` через `Newtonsoft.Json` (`ReadFromFileJson()`) та вивід контрольного значення `Test value = 13049.`;
  - реалізація методів `Query1()`–`Query15()` із викликом кожного методу розширення з нового рядка:
    - фільтрація та логічні умови (`Query1`–`Query5`);
    - сортування й обмеження вибірки (`Query6`, `Query7`, `Query10`, `Query11`);
    - проєкція в анонімні типи (`Query8`, `Query9`);
    - групування та агрегація (`Query12`–`Query15`, зокрема `GroupBy`, `Count`, `Average`, `Concat`).
- **Завдання 2 — реалізація в LINQPad (`FootballLinq.linq`):**
  - режим `Program` із десеріалізацією через `System.Text.Json` та виводом кожного результату методом `.Dump("QUERY N")`.

## 🛠 Технологічний стек

- **Мова програмування:** C# (.NET)
- **Робота з даними:** LINQ, `Newtonsoft.Json` (консольна версія), `System.Text.Json` (LINQPad)
- **Інструменти:** Visual Studio, LINQPad
- **Тип додатка:** Console Application + LINQPad Script (`.linq`)

## 🚀 Швидкий запуск

1. Клонуйте репозиторій та перейдіть у теку проєкту:

```bash
git clone [https://github.com/PolinaTsygankova/LINQ_Practice.git](https://github.com/PolinaTsygankova/LINQ_Practice.git)
cd LINQ_Practice
