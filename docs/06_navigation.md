# Navigation

Flutter uses a **Navigator** to manage a stack of screens (called *routes*). Pushing a route moves forward to a new screen; popping returns to the previous one.

---

## Method 1: Direct Navigation (without named routes)

This is the simplest approach and works well for small apps. You navigate directly to a widget without defining routes upfront.

### Moving to a New Screen

```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => const SecondScreen(),
  ),
);
```

`MaterialPageRoute` provides the standard Android slide-in transition animation.

### Going Back

```dart
Navigator.pop(context);
```

This removes the current screen from the stack and returns to the previous one.

### Full Two-Screen Example

```dart
// main.dart
import 'package:flutter/material.dart';
import 'second_screen.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: FirstScreen());
  }
}

class FirstScreen extends StatelessWidget {
  const FirstScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Screen 1')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => const SecondScreen()),
            );
          },
          child: const Text('Go to Screen 2'),
        ),
      ),
    );
  }
}
```

```dart
// second_screen.dart
import 'package:flutter/material.dart';

class SecondScreen extends StatelessWidget {
  const SecondScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Screen 2')),
      body: Center(
        child: ElevatedButton(
          onPressed: () => Navigator.pop(context),
          child: const Text('Go Back'),
        ),
      ),
    );
  }
}
```

!!! tip "Separate screens into separate files"
    For anything more than one or two screens, put each screen in its own file inside a `lib/screens/` folder. This keeps `main.dart` clean and easy to navigate.

---

## Method 2: Named Routes

Named routes let you define all your routes in one place and navigate using string identifiers. This is useful when your app has many screens.

### Defining Routes in `MaterialApp`

```dart
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Flutter App',
      initialRoute: '/screen1',     // The route to show on startup
      routes: {
        '/screen1': (_) => const Screen1(),
        '/screen2': (_) => const Screen2(),
      },
    );
  }
}
```

### Navigating with Named Routes

```dart
// Go forward
Navigator.pushNamed(context, '/screen2');

// Go back
Navigator.pop(context);
```

### Full Named Route Example

```dart
class Screen1 extends StatelessWidget {
  const Screen1({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Screen 1')),
      body: Center(
        child: ElevatedButton(
          onPressed: () => Navigator.pushNamed(context, '/screen2'),
          child: const Text('Go to Screen 2'),
        ),
      ),
    );
  }
}

class Screen2 extends StatelessWidget {
  const Screen2({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Screen 2')),
      body: Center(
        child: ElevatedButton(
          onPressed: () => Navigator.pop(context),
          child: const Text('Back to Screen 1'),
        ),
      ),
    );
  }
}
```

---

## Passing Data Between Screens

### Passing data forward (via constructor)

```dart
// Navigate and pass data
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => DetailScreen(itemName: 'Flutter'),
  ),
);

// Receive data in the target screen
class DetailScreen extends StatelessWidget {
  final String itemName;
  const DetailScreen({super.key, required this.itemName});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(itemName)),
      body: Center(child: Text('Showing: $itemName')),
    );
  }
}
```

### Returning data to the previous screen

```dart
// In the second screen — pop with a result
ElevatedButton(
  onPressed: () => Navigator.pop(context, 'User selected this item'),
  child: const Text('Select and Go Back'),
)

// In the first screen — await the result
final result = await Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => const SecondScreen()),
);
print('Result: $result');
```

---

## Navigator Methods Summary

| Method | Description |
|---|---|
| `Navigator.push()` | Push a new route onto the stack |
| `Navigator.pushNamed()` | Push a named route |
| `Navigator.pop()` | Remove the current route, return to previous |
| `Navigator.pushReplacement()` | Replace the current route (no back button) |
| `Navigator.pushAndRemoveUntil()` | Push and clear history (e.g., after login) |
