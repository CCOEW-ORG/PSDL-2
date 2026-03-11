# Widgets

In Flutter, **everything is a widget**. Widgets are the basic building blocks of the UI. A button is a widget. A block of text is a widget. Even padding and alignment are widgets. You build a Flutter UI by composing widgets inside other widgets — this creates the **widget tree**.

There are two fundamental kinds of widget: `StatelessWidget` and `StatefulWidget`.

---

## StatelessWidget

A `StatelessWidget` is a widget that **never changes** after it is built. Its appearance is determined entirely by the arguments passed to it (its constructor parameters). It has no internal state and no way to trigger a rebuild on its own.

**Use a `StatelessWidget` when:**

- The UI is fixed and does not depend on any data that changes
- You are displaying static content (text, images, icons)
- You are building a reusable UI component that receives all its data from a parent widget

```dart
class WelcomeBanner extends StatelessWidget {
  final String username;

  const WelcomeBanner({super.key, required this.username});

  @override
  Widget build(BuildContext context) {
    return Text(
      'Welcome, $username!',
      style: const TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
    );
  }
}
```

The `build()` method is called once (or again if the parent rebuilds) and returns the widget's UI. The `BuildContext` parameter gives you access to information about the widget's position in the widget tree — for example, you use it to access the theme or navigate to another screen.

**Typical uses:** logo screens, welcome pages, static info cards, reusable layout components.

---

## StatefulWidget

A `StatefulWidget` is a widget whose UI **can change over time**. It maintains a `State` object that can hold mutable data. When that data changes and you call `setState()`, Flutter rebuilds the widget with the new values.

**Use a `StatefulWidget` when:**

- A value on screen can change (e.g., a counter, a toggle, a form field)
- The widget reacts to user input
- Data is loaded asynchronously and the UI updates when it arrives

A `StatefulWidget` is always written as **two classes**:

```dart
// Class 1: The widget itself (immutable)
class CounterWidget extends StatefulWidget {
  const CounterWidget({super.key});

  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

// Class 2: The State (mutable)
class _CounterWidgetState extends State<CounterWidget> {
  int _count = 0;   // mutable variable

  void _increment() {
    setState(() {
      _count++;     // Update inside setState to trigger rebuild
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        Text('Count: $_count', style: const TextStyle(fontSize: 32)),
        ElevatedButton(
          onPressed: _increment,
          child: const Text('Increment'),
        ),
      ],
    );
  }
}
```

### The State Lifecycle

| Method | When it is called |
|---|---|
| `initState()` | Once, when the widget is inserted into the tree. Override to do one-time setup (e.g., start a timer, subscribe to a stream). |
| `build()` | Every time the widget needs to render — on first build and after every `setState()` call. |
| `dispose()` | When the widget is permanently removed from the tree. Override to release resources (e.g., cancel a timer, close a stream). |

```dart
@override
void initState() {
  super.initState();
  // Initialization code here
}

@override
void dispose() {
  // Cleanup code here
  super.dispose();
}
```

---

## Comparison Summary

| Feature | StatelessWidget | StatefulWidget |
|---|---|---|
| Can change after build | No | Yes |
| Has a `State` object | No | Yes |
| Uses `setState()` | No | Yes |
| Performance | Slightly cheaper | Slightly more overhead |
| Use when | UI is fixed | UI changes over time |

---

!!! tip "Start StatelessWidget, Upgrade if Needed"
    A good habit is to always start with a `StatelessWidget`. If you later realize the widget needs to react to changing data, convert it to a `StatefulWidget`. This keeps your widget tree simpler by default.
