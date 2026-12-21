# Flutter & Dart Learning

Flutter and Dart learning notes and practice work by **Muhammad Sohail Abbas**, Computer Science Teacher and Flutter/Dart Developer from Sargodha, Punjab, Pakistan.

## Purpose

A structured record of Flutter/Dart concepts, practice exercises, and lessons learned while building mobile apps for schools, small businesses, and students in Pakistan. Finished portfolio apps live in their own repositories (see Project ladder below); this repository documents the learning path behind them.

## Learning roadmap

| Stage | Topics | Practice output |
|---|---|---|
| 1. Dart basics | Variables, data types, functions, loops, collections | Console exercises (marks calculator, grade checker) |
| 2. Dart OOP | Classes, objects, inheritance, null safety | Student / Book model classes |
| 3. Flutter UI | Widgets, Row/Column, ListView, forms, navigation | Profile screen, calculator UI |
| 4. State | setState, lifting state up, basic state patterns | Counter and to-do list apps |
| 5. Data | Local storage, JSON, forms with validation | Expense entries saved on device |
| 6. Polish | Theming, icons, responsive layout, testing basics | Release-ready portfolio app |

## Dart essentials (quick reference)

```dart
void main() {
  const name = 'Muhammad Sohail Abbas';
  final marks = [78, 85, 92];
  final average = marks.reduce((a, b) => a + b) / marks.length;
  print('$name — average: ${average.toStringAsFixed(1)}');
}
```

Key ideas: `const` for compile-time constants, `final` for values set once, null safety (`String?`, `!`, `??`), collections (`List`, `Map`, `Set`), and arrow functions for short expressions.

## Flutter essentials

- Everything is a widget; compose small widgets instead of one large screen.
- `StatelessWidget` for fixed UI, `StatefulWidget` + `setState` for changing UI.
- Layout with `Column`, `Row`, `Expanded`, `ListView.builder`, and `Scaffold`.
- Navigation with `Navigator.push` / `pop` and named routes for larger apps.
- Validate every form field and show clear error messages.

## Project ladder (portfolio apps)

| Project | What it practises |
|---|---|
| [School Lab Manager](https://github.com/DevSohail26/school-lab-manager) | Inventory, issue/return, fault reports, dashboard |
| [Smart Attendance QR](https://github.com/DevSohail26/smart-attendance-qr) | Attendance marking, codes, percentages |
| [Expense & Bill Tracker](https://github.com/DevSohail26/expense-bill-tracker) | PKR categories, budgets, spending charts |
| [Job Application Tracker](https://github.com/DevSohail26/job-application-tracker) | Status pipeline, deadlines, interview notes |
| [Small Shop Order Manager](https://github.com/DevSohail26/small-shop-order-manager) | Stock, customer orders, low-stock alerts |

Full overview: [Flutter & Dart Projects Showcase](https://github.com/DevSohail26/flutter-dart-projects-showcase).

## Useful commands

```bash
flutter doctor      # check the development setup
flutter pub get     # install project dependencies
flutter analyze     # static analysis / lint checks
flutter run         # run on a connected device or emulator
flutter build apk   # build a release Android APK
```

## Study habits

- Build a small feature every week; commit with a clear message.
- Write down every error and its fix — future me will thank present me.
- Test on a real low-end Android phone, not only an emulator.
- Keep UI simple, readable, and usable in bright classroom light.

## Other interests

Teaching Computer Science (Classes 6–12), manual software testing (SQA), and MS IT research on post-quantum cryptography (PQC) for TLS and quantum-safe cybersecurity — see [PQC TLS Research Notes](https://github.com/DevSohail26/pqc-tls-research-notes).

> Status: Active learning collection. Notes and exercises are added as skills grow; portfolio apps are unpublished practice projects unless stated otherwise.

## Author

Muhammad Sohail Abbas — Sargodha, Punjab, Pakistan

- Email: muhammad.sohail.abbas.kalyar@gmail.com
- LinkedIn: https://www.linkedin.com/in/msohailabbaskalyar/
- Medium: https://medium.com/@sohailabbaskalyar
- GitHub: https://github.com/DevSohail26
