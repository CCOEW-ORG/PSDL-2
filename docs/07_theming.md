# Theming

A **theme** defines the consistent visual style of your entire app — colors, fonts, button shapes, AppBar appearance, and more. Applying a theme centrally means you change one value and it reflects everywhere, rather than styling each widget individually.

---

## Setting a Theme in `MaterialApp`

Pass a `ThemeData` instance to the `theme` property of `MaterialApp`:

```dart
MaterialApp(
  title: 'My App',
  theme: ThemeData(
    colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
    useMaterial3: true,
  ),
  home: const MyHomePage(),
)
```

!!! info "Material 3 is the default since Flutter 3.16"
    From Flutter 3.16 onwards, Material 3 is enabled by default. You do not need to explicitly set `useMaterial3: true`, but doing so is clear and recommended for readability.

---

## `ThemeData`

`ThemeData` is the class that holds your entire app's visual configuration. Its most commonly used properties are:

| Property | What it controls |
|---|---|
| `colorScheme` | The full palette of colors used throughout the app |
| `textTheme` | Default text styles for headlines, body text, labels, etc. |
| `appBarTheme` | Default AppBar color, text style, icon theme |
| `elevatedButtonTheme` | Default style for all `ElevatedButton` widgets |
| `inputDecorationTheme` | Default decoration for all `TextField` widgets |
| `useMaterial3` | Whether to use Material 3 design system |

---

## `ColorScheme`

`colorScheme` is a property of `ThemeData` that defines a coordinated palette of colors for your app. Instead of specifying every color individually, Flutter's Material 3 uses a set of named *roles*:

| Role | Used for |
|---|---|
| `primary` | Primary buttons, AppBar, active indicators |
| `onPrimary` | Text and icons drawn on top of `primary` |
| `secondary` | Secondary/accent elements |
| `onSecondary` | Text/icons drawn on top of `secondary` |
| `surface` | Cards, bottom sheets, dialogs |
| `onSurface` | Text/icons on surfaces |
| `error` | Error states and validation messages |
| `onError` | Text/icons on error color |

---

## `ColorScheme.fromSeed()`

`ColorScheme.fromSeed()` is a factory constructor that automatically generates a complete, harmonious color palette from a single **seed color**. This is the recommended way to define colors in Material 3:

```dart
theme: ThemeData(
  colorScheme: ColorScheme.fromSeed(seedColor: Colors.lightBlue),
  useMaterial3: true,
),
```

Flutter derives all the required color roles from the seed color, ensuring good contrast and visual consistency automatically.

---

## Dark Theme

You can provide a separate theme for dark mode using the `darkTheme` property. Flutter automatically applies it when the device is in dark mode:

```dart
MaterialApp(
  theme: ThemeData(
    colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
    useMaterial3: true,
  ),
  darkTheme: ThemeData(
    colorScheme: ColorScheme.fromSeed(
      seedColor: Colors.indigo,
      brightness: Brightness.dark,
    ),
    useMaterial3: true,
  ),
  themeMode: ThemeMode.system,  // Follow the device setting
  home: const MyHomePage(),
)
```

`ThemeMode` options: `ThemeMode.system`, `ThemeMode.light`, `ThemeMode.dark`.

---

## Customizing Specific Widget Themes

You can override the default style of any widget type globally by setting the corresponding theme in `ThemeData`:

```dart
ThemeData(
  colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal),
  appBarTheme: const AppBarTheme(
    backgroundColor: Colors.teal,
    foregroundColor: Colors.white,   // Icon and title color
    elevation: 2,
  ),
  elevatedButtonTheme: ElevatedButtonThemeData(
    style: ElevatedButton.styleFrom(
      backgroundColor: Colors.teal,
      foregroundColor: Colors.white,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(8)),
    ),
  ),
  inputDecorationTheme: const InputDecorationTheme(
    border: OutlineInputBorder(),
    contentPadding: EdgeInsets.symmetric(horizontal: 12, vertical: 8),
  ),
)
```

---

## Reading the Theme from a Widget

Inside any widget's `build()` method, you can access the current theme using `Theme.of(context)`:

```dart
@override
Widget build(BuildContext context) {
  final theme = Theme.of(context);
  final colorScheme = theme.colorScheme;

  return Text(
    'Themed text',
    style: TextStyle(
      color: colorScheme.primary,
      fontSize: 18,
    ),
  );
}
```

This is the correct way to style widgets based on the app's current theme, because it automatically adapts to both light and dark mode.
