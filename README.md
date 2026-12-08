# Cedi Tracker

**A personal expense tracker for Ghana cedis (GH₵), with a local SQLite database so your data stays on your phone.**

Cedi Tracker is designed to answer a simple question: *where did my money go this month?* Record what you spend, group it by category, and see your habits clearly, all without needing an account or an internet connection.

> **Status: work in progress.** The data layer is in place; the screens are next. `lib/main.dart` is still the default Flutter starter app.

---

## Why this app exists

Most people can tell you roughly what they earn but not what they spend on transport, food, data bundles or airtime. Small daily expenses add up, especially on a tight student or early-career budget. Tracking them is the first step to controlling them.

Cedi Tracker is built around a few principles:

- **Local-first.** Expenses are stored in a SQLite database on the device, so it works offline and keeps financial data private
- **Simple records.** Each expense has a title, category, amount and date, which is enough to answer most budgeting questions
- **Built for cedis.** Designed around everyday Ghanaian spending

## What it will be used for

- Tracking daily spending and seeing it by category
- Spotting where small costs are quietly draining a budget
- Preparing for a monthly or semester budget
- A reference example of SQLite persistence in Flutter

## What is done

- `Expense` model with `toMap` and `fromMap` for converting to and from database rows
- `DatabaseHelper`, a singleton that opens `expenses.db` and creates the `expenses` table (id, title, category, amount, date)
- Dependencies configured: `sqflite` and `path`

## What is next

- [ ] Add, list and delete methods on `DatabaseHelper`
- [ ] Add-expense screen (title, amount, category, date)
- [ ] Expense list with total spent
- [ ] Category breakdown (for example a simple chart)
- [ ] Monthly budget and overspend warning
- [ ] Edit an expense and export to CSV

## Project structure

```
lib/
  main.dart             Entry point (still the default starter screen)
  expense.dart          Expense model and map conversion
  database_helper.dart  SQLite setup and table creation
```

## Tech stack

- Flutter and Dart (version constraint is in `pubspec.yaml`)
- [`sqflite`](https://pub.dev/packages/sqflite) for local SQLite storage
- [`path`](https://pub.dev/packages/path) for building the database file location

## Getting started

**Prerequisites:** the [Flutter SDK](https://docs.flutter.dev/get-started/install) and an Android or iOS emulator or device. `sqflite` does not run on the web by default.

```bash
git clone https://github.com/AnnieWK/cedi-tracker.git
cd cedi-tracker
flutter pub get
flutter run
```

## What this project demonstrates

- Modelling data as a class and mapping it to and from database rows
- The singleton pattern for a shared database connection
- Asynchronous database setup with `async`, `await` and `Future`
- Planning a project in stages and being clear about what is finished
