# BMI Calculator

A clean and modern **BMI (Body Mass Index) Calculator** mobile application built with Flutter.

This project is done following **Dr. Angela Yu's Complete Flutter Development Bootcamp** — one of the best Flutter courses.

---

## Features

- **Dark Theme** with elegant UI design
- Gender selection (Male / Female) with interactive cards
- Adjustable **Height Slider**
- Weight and Age with custom **+ / -** round buttons
- **Custom Reusable Widgets** instead of default components
- Real-time BMI calculation
- Detailed result screen with interpretation and recommendation
- Fully responsive and smooth user experience

---

## What I Built From Scratch Without Using Ready-made Widgets

- Custom reusable components:
    - `ReusableCard`
    - `IconContent`
    - `RoundIconButton`
    - `BottomButton`
- Clean project structure following course standards
- Proper state management using `setState()`

---

## Purpose

This project helped me deeply understand:
- Building custom widgets from scratch
- Managing state in Flutter
- Working with `GestureDetector` and `Slider`
- Clean code organization and constants
- Navigation between screens

---

## Tech Stack 

- **Flutter** + **Dart**
- Custom Widgets Architecture
- `font_awesome_flutter` (originally used, adapted with Material Icons)
- Dark Theme with custom colors

---

## Project Structure

```bash
lib/
├── main.dart
├── constants.dart
├── calculator_brain.dart
├── components/
│   ├── reusable_card.dart
│   ├── icon_content.dart
│   ├── round_icon_button.dart
│   └── bottom_button.dart
└── screens/
    ├── input_page.dart
    └── results_page.dart