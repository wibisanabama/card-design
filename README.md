# card_design

Flutter web application showcasing five reusable card UI components (`CardDesign`, `FoodCard`, `LoremCard`, `AwanCard`, and `TitleCard`).

## Prerequisites

- Flutter SDK (Dart SDK `>=3.4.4 <4.0.0`)
- Chrome or another Flutter-supported web browser

## Getting Started

Install dependencies:

```sh
flutter pub get
```

Run the application in Chrome:

```sh
flutter run -d chrome
```

## Build

Generate a production web bundle in `build/web`:

```sh
flutter build web
```

## Code Analysis

Run static analysis:

```sh
flutter analyze
```

## Project Structure

- `lib/` — Application entry point (`main.dart`) and card widget implementations (`awan_card.dart`, `food_card.dart`, `lorem_card.dart`, `menu_card.dart`, `title_card.dart`)
- `assets/` — Static image assets declared in `pubspec.yaml`
- `web/` — Web entrypoint and platform configuration
