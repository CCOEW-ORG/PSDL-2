# Flutter Project Structure

## How a Flutter App Starts

Every Flutter application begins execution at the `main()` function in `lib/main.dart`. This is the entry point that the Flutter engine calls when the app launches.

```dart
void main() {
  runApp(const MyApp());
}
```

`runApp()` takes a widget and makes it the root of the **widget tree** — the hierarchy of widgets that describes your entire UI. Everything in Flutter is a widget, from a simple piece of text to a full screen layout.

---

## The Default main.dart Structure

A freshly created Flutter project gives you three key classes in `main.dart`:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

// 1. Root widget — configures the app
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'My App',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
      ),
      home: const MyHomePage(),
    );
  }
}

// 2. A StatefulWidget for the first screen
class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key});

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

// 3. The State class that holds data and logic
class _MyHomePageState extends State<MyHomePage> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Home')),
      body: Center(
        child: Text('Count: $_counter'),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

---

## What Each Part Does

### `MyApp` (Root Widget)

`MyApp` extends `StatelessWidget` and is the root of the widget tree. It returns a `MaterialApp`, which sets up Material Design support, the app title, the global theme, and the first screen to show (`home`).

### `MaterialApp`

`MaterialApp` is a convenience widget provided by Flutter that sets up navigation, theming, and localization for a Material Design app. Its most commonly used properties are:

| Property | Purpose |
|---|---|
| `title` | The app's name (shown in the task switcher) |
| `theme` | The global visual theme |
| `home` | The widget shown on the first screen |
| `routes` | A map of named routes for navigation |
| `debugShowCheckedModeBanner` | Set to `false` to hide the debug banner |

### `MyHomePage` (StatefulWidget)

`MyHomePage` is the first real screen of the app. It extends `StatefulWidget` because its UI changes over time (e.g., a counter that increments).

A `StatefulWidget` is always split into **two classes**:

1. The widget class itself (`MyHomePage`) — immutable, holds configuration
2. A separate State class (`_MyHomePageState`) — holds mutable data and contains `build()`

### `_MyHomePageState` (State Class)

This is where all the logic lives. It holds variables (like `_counter`), defines methods that change state, and contains the `build()` method that describes the UI.

Calling `setState()` tells Flutter that something has changed and that the widget needs to be rebuilt:

```dart
setState(() {
  _counter++;   // Update the data inside setState
});
```

!!! warning "Always mutate state inside `setState()`"
    If you change a variable outside of `setState()`, Flutter will not know the UI needs to update, and the screen will not refresh.

### `Scaffold`

`Scaffold` implements the basic Material Design visual layout. It provides slots for common UI elements:

| Property | What it shows |
|---|---|
| `appBar` | The top bar with a title |
| `body` | The main content area |
| `floatingActionButton` | The circular button (bottom-right by default) |
| `drawer` | A slide-out side menu |
| `bottomNavigationBar` | A bar at the bottom of the screen |

---

## The `pubspec.yaml` File

Every Flutter project has a `pubspec.yaml` file at the root. This file manages your project's metadata, dependencies, and assets.

```yaml
name: my_app
description: A Flutter application.

dependencies:
  flutter:
    sdk: flutter
  # Add third-party packages here, e.g.:
  # http: ^1.2.0

flutter:
  uses-material-design: true

  # Declare image assets here:
  assets:
    - assets/images/

  # Declare custom fonts here:
  fonts:
    - family: Roboto
      fonts:
        - asset: assets/fonts/Roboto-Regular.ttf
```

After editing `pubspec.yaml`, always run:

```bash
flutter pub get
```

This downloads the declared packages into your project.

---

## Recommended Project Folder Structure

As your app grows, keep your `lib/` folder organized:

```
lib/
├── main.dart           # Entry point
├── screens/            # One file per screen
│   ├── home_screen.dart
│   └── detail_screen.dart
├── widgets/            # Reusable custom widgets
│   └── my_card.dart
└── models/             # Data classes
    └── user.dart
```

This separation makes your code easier to read, test, and maintain.
