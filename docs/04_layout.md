# Layout

Flutter uses a **composition model** for layout — you nest layout widgets inside each other to build complex UIs. The most commonly used layout widgets are `Row`, `Column`, `Container`, `Padding`, `Expanded`, and `ListView`.

---

## Row

A `Row` arranges its children **horizontally** (left to right):

```dart
Row(
  children: [
    Icon(Icons.star),
    Text('Star'),
    Icon(Icons.favorite),
    Text('Favorite'),
  ],
)
```

### Controlling Alignment in a Row

| Property | Controls |
|---|---|
| `mainAxisAlignment` | Horizontal alignment of children |
| `crossAxisAlignment` | Vertical alignment of children |

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
  crossAxisAlignment: CrossAxisAlignment.center,
  children: [
    Icon(Icons.home),
    Icon(Icons.search),
    Icon(Icons.person),
  ],
)
```

`MainAxisAlignment` options: `start`, `end`, `center`, `spaceBetween`, `spaceAround`, `spaceEvenly`

---

## Column

A `Column` arranges its children **vertically** (top to bottom):

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  children: [
    Text('Line 1'),
    Text('Line 2'),
    Text('Line 3'),
  ],
)
```

The same `mainAxisAlignment` and `crossAxisAlignment` properties apply — but for a `Column`, the main axis is **vertical** and the cross axis is **horizontal**.

---

## Container

`Container` is a versatile box widget. It can control size, padding, margin, color, borders, and shape.

```dart
Container(
  width: 200,
  height: 100,
  margin: EdgeInsets.all(16),
  padding: EdgeInsets.symmetric(horizontal: 12, vertical: 8),
  decoration: BoxDecoration(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(12),
    border: Border.all(color: Colors.black, width: 2),
  ),
  child: Text('Inside Container', style: TextStyle(color: Colors.white)),
)
```

!!! warning "Don't mix `color` and `decoration`"
    If you use `BoxDecoration`, put the color **inside** the decoration: `BoxDecoration(color: Colors.blue)`. Setting both `Container(color: ...)` and `Container(decoration: BoxDecoration(...))` at the same time will throw an error.

---

## Padding

`Padding` is a dedicated widget for adding space around a child widget. It is often cleaner than using `Container` when you only need padding:

```dart
Padding(
  padding: EdgeInsets.all(16.0),
  child: Text('Padded text'),
)
```

`EdgeInsets` options:

```dart
EdgeInsets.all(16)                          // All sides equal
EdgeInsets.symmetric(vertical: 8, horizontal: 16)  // Vertical and horizontal
EdgeInsets.only(top: 8, left: 12)           // Individual sides
EdgeInsets.fromLTRB(12, 8, 12, 4)          // Left, Top, Right, Bottom
```

---

## Expanded

`Expanded` makes a child of a `Row` or `Column` fill the remaining available space. This is essential for responsive layouts:

```dart
Row(
  children: [
    Text('Label'),
    Expanded(
      child: TextField(),  // TextField will fill the rest of the row
    ),
  ],
)
```

Use the `flex` property to distribute space proportionally between multiple `Expanded` widgets:

```dart
Row(
  children: [
    Expanded(flex: 2, child: Container(color: Colors.red)),   // Takes 2/3
    Expanded(flex: 1, child: Container(color: Colors.blue)),  // Takes 1/3
  ],
)
```

---

## SizedBox

`SizedBox` is the simplest way to add a fixed gap between widgets, or to give a widget a specific size:

```dart
Column(
  children: [
    Text('First'),
    SizedBox(height: 16),   // 16px vertical gap
    Text('Second'),
  ],
)

// Also useful for fixed-size boxes
SizedBox(width: 80, height: 80, child: Icon(Icons.star, size: 48))
```

---

## ListView

Use `ListView` when you have a list of items that may extend beyond the screen. It is scrollable by default.

### Basic ListView

```dart
ListView(
  children: [
    ListTile(leading: Icon(Icons.home),    title: Text('Home')),
    ListTile(leading: Icon(Icons.search),  title: Text('Search')),
    ListTile(leading: Icon(Icons.person),  title: Text('Profile')),
  ],
)
```

### ListView.builder (for dynamic/long lists)

`ListView.builder` is efficient for large lists — it only builds the widgets that are currently visible on screen:

```dart
final List<String> items = ['Apple', 'Banana', 'Cherry', 'Date', 'Elderberry'];

ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) {
    return ListTile(
      leading: const Icon(Icons.circle),
      title: Text(items[index]),
    );
  },
)
```

!!! tip "Always use `ListView.builder` for long or dynamic lists"
    `ListView` with a fixed `children` list builds all items at once. `ListView.builder` is lazy — it only builds visible items, making it much more performant for large datasets.

---

## GestureDetector and Buttons

### ElevatedButton

The most common Material Design button:

```dart
ElevatedButton(
  onPressed: () {
    print('Button tapped');
  },
  child: const Text('Tap Me'),
)
```

### TextButton and OutlinedButton

```dart
TextButton(
  onPressed: () {},
  child: const Text('Text Button'),
)

OutlinedButton(
  onPressed: () {},
  child: const Text('Outlined Button'),
)
```

### GestureDetector

Wraps any widget and makes it respond to gestures:

```dart
GestureDetector(
  onTap: () {
    print('Widget tapped');
  },
  child: Container(
    color: Colors.blue,
    padding: const EdgeInsets.all(16),
    child: const Text('Tap this box', style: TextStyle(color: Colors.white)),
  ),
)
```

---

## Nesting Layout Widgets

Real Flutter UIs are built by nesting these widgets together:

```dart
Scaffold(
  appBar: AppBar(title: const Text('Layout Example')),
  body: Padding(
    padding: const EdgeInsets.all(16),
    child: Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        const Text('Header', style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold)),
        const SizedBox(height: 12),
        Row(
          children: [
            Expanded(child: Container(height: 80, color: Colors.blue)),
            const SizedBox(width: 8),
            Expanded(child: Container(height: 80, color: Colors.red)),
          ],
        ),
        const SizedBox(height: 12),
        const Text('Below the row'),
      ],
    ),
  ),
)
```
