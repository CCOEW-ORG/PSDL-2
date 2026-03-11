# User Input

## TextField

`TextField` is the standard widget for accepting keyboard text input from the user.

```dart
TextField()
```

This creates a simple text input box with default styling. In practice you will almost always customize it.

---

## Reading TextField Input with `TextEditingController`

To actually read what the user has typed, you need a `TextEditingController`. This is a controller object that is linked to the `TextField` and gives you access to its current text value.

### Step 1: Create the Controller

Declare the controller as a field in your `State` class:

```dart
final TextEditingController _controller = TextEditingController();
```

### Step 2: Connect It to the TextField

Pass the controller to the `controller` property of the `TextField`:

```dart
TextField(
  controller: _controller,
)
```

### Step 3: Read the Text

Access the current text value via `_controller.text`:

```dart
String userInput = _controller.text;
```

### Full Working Example

```dart
class InputExample extends StatefulWidget {
  const InputExample({super.key});

  @override
  State<InputExample> createState() => _InputExampleState();
}

class _InputExampleState extends State<InputExample> {
  final TextEditingController _controller = TextEditingController();
  String _displayedText = '';

  @override
  void dispose() {
    _controller.dispose();  // Always dispose the controller!
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Input Example')),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            TextField(
              controller: _controller,
              decoration: const InputDecoration(
                labelText: 'Enter your name',
                hintText: 'e.g. Arun',
                border: OutlineInputBorder(),
              ),
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: () {
                setState(() {
                  _displayedText = _controller.text;
                });
              },
              child: const Text('Submit'),
            ),
            const SizedBox(height: 16),
            Text('Hello, $_displayedText!', style: const TextStyle(fontSize: 20)),
          ],
        ),
      ),
    );
  }
}
```

!!! warning "Always call `_controller.dispose()`"
    `TextEditingController` holds resources. You must release them by calling `_controller.dispose()` inside the widget's `dispose()` method. Forgetting this causes memory leaks.

---

## Customizing TextField Appearance with `InputDecoration`

`InputDecoration` controls the label, hint text, icons, border style, and error messages of a `TextField`:

```dart
TextField(
  controller: _controller,
  decoration: InputDecoration(
    labelText: 'Email',           // Floating label above the field
    hintText: 'you@example.com',  // Ghost text inside the field
    prefixIcon: Icon(Icons.email),
    suffixIcon: Icon(Icons.clear),
    border: OutlineInputBorder(),
    errorText: _hasError ? 'Enter a valid email' : null,
  ),
)
```

---

## Controlling the Keyboard Type

Use `keyboardType` to show the appropriate keyboard for the kind of input expected:

```dart
// Numeric keyboard
TextField(keyboardType: TextInputType.number)

// Email keyboard (shows @ key)
TextField(keyboardType: TextInputType.emailAddress)

// Phone keyboard
TextField(keyboardType: TextInputType.phone)
```

---

## Password Fields

Use `obscureText: true` to hide input characters (for passwords):

```dart
TextField(
  controller: _passwordController,
  obscureText: true,
  decoration: const InputDecoration(
    labelText: 'Password',
    border: OutlineInputBorder(),
  ),
)
```

---

## Reacting to Input Changes

Instead of reading the value on a button press, you can react immediately every time the user types using `onChanged`:

```dart
TextField(
  onChanged: (value) {
    setState(() {
      _searchQuery = value;
    });
  },
  decoration: const InputDecoration(
    hintText: 'Search...',
    prefixIcon: Icon(Icons.search),
  ),
)
```
