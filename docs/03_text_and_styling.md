# Text & Styling

## Displaying Text

The simplest way to display text in Flutter is the `Text` widget:

```dart
Text('Hello Flutter')
```

---

## Styling Text with `TextStyle`

To control the appearance of text, pass a `TextStyle` to the `style` property:

```dart
Text(
  'Hello Flutter',
  style: TextStyle(
    fontSize: 20,
    color: Colors.blue,
    fontWeight: FontWeight.bold,
    fontStyle: FontStyle.italic,
  ),
)
```

### Common `TextStyle` Properties

| Property | Type | Description |
|---|---|---|
| `fontSize` | `double` | Size of the text in logical pixels |
| `color` | `Color` | Text color |
| `fontWeight` | `FontWeight` | Thickness — `FontWeight.bold`, `FontWeight.w400`, etc. |
| `fontStyle` | `FontStyle` | `FontStyle.italic` or `FontStyle.normal` |
| `letterSpacing` | `double` | Extra space between characters |
| `decoration` | `TextDecoration` | `underline`, `overline`, `lineThrough` |
| `shadows` | `List<Shadow>` | Drop shadows behind the text |

---

## Text Alignment

Use the `textAlign` property to control horizontal alignment within the widget's bounding box:

```dart
Text(
  'Hello Flutter',
  textAlign: TextAlign.center,
)
```

Available options:

- `TextAlign.left` — aligns text to the left edge (default)
- `TextAlign.right` — aligns text to the right edge
- `TextAlign.center` — centers the text
- `TextAlign.justify` — stretches lines to fill the full width

!!! note
    `textAlign` only has a visible effect when the `Text` widget is wider than its text content. Wrap it in an expanded container or use it inside a full-width widget to see the difference.

---

## Limiting Lines and Handling Overflow

Use `maxLines` and `overflow` to control what happens when text is too long to fit:

```dart
Text(
  'This is a very long piece of text that will not fit on one line.',
  maxLines: 2,
  overflow: TextOverflow.ellipsis,
)
```

`TextOverflow` options:

| Value | Behaviour |
|---|---|
| `TextOverflow.ellipsis` | Truncates with `...` |
| `TextOverflow.clip` | Cuts off sharply at the boundary |
| `TextOverflow.fade` | Fades the text out at the edge |

---

## Text with a Shadow

```dart
Text(
  'Shadow Text',
  style: TextStyle(
    fontSize: 24,
    shadows: [
      Shadow(
        blurRadius: 4.0,
        color: Colors.grey,
        offset: Offset(2.0, 2.0),
      ),
    ],
  ),
)
```

---

## Text Inside a Container

Wrapping `Text` in a `Container` lets you add padding, background color, and other decoration:

```dart
// Text with padding
Container(
  padding: EdgeInsets.all(20),
  child: Text('Hello Flutter'),
)

// Text with a colored background
Container(
  color: Colors.yellow,
  padding: EdgeInsets.all(10),
  child: Text(
    'Text with background',
    style: TextStyle(fontSize: 18),
  ),
)
```

---

## Container with Decoration and Shaped Background

When using `BoxDecoration`, you must not use the `color` property directly on the `Container` — put the color inside the `BoxDecoration` instead:

```dart
Container(
  margin: EdgeInsets.all(30),
  padding: EdgeInsets.all(30),
  decoration: BoxDecoration(
    color: Colors.purple,
    shape: BoxShape.circle,
  ),
  child: Center(
    child: Text(
      'Circle',
      textAlign: TextAlign.center,
      style: TextStyle(
        fontSize: 20,
        fontWeight: FontWeight.bold,
        fontStyle: FontStyle.italic,
        color: Colors.white,
      ),
    ),
  ),
)
```

`BoxShape.rectangle` (the default) also supports `borderRadius` for rounded corners:

```dart
decoration: BoxDecoration(
  color: Colors.blue,
  borderRadius: BorderRadius.circular(12),
),
```

---

## Displaying an Image

### Network Image

```dart
Image.network('https://picsum.photos/200')
```

!!! warning "Use a working image URL"
    Always use a URL that you know is live and returns an image. A reliable placeholder service is `https://picsum.photos/` (e.g., `https://picsum.photos/200` returns a 200×200 random photo).

### Asset Image

To display a local image bundled with your app:

1. Place the image file in an `assets/images/` folder at the root of your project.
2. Declare it in `pubspec.yaml`:

```yaml
flutter:
  assets:
    - assets/images/
```

3. Use it in code:

```dart
Image.asset('assets/images/my_photo.png')
```
