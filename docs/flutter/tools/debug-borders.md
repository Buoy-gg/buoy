---
title: Debug Borders
seoTitle: "Flutter Debug Borders — outline every widget and label test ids"
id: flutter-tools-debug-borders
description: "Draw a border around every widget in your Flutter app, colored by depth, and label the ones with a test id or a name."
---

Debug Borders draws a box around each widget. The color shows how deep it sits. In **Labels** mode, some widgets get a tag. These are the ones with a test id or a name.

You can put it in the Buoy menu. Then Buoy Desktop, the MCP and Ask Buoy can turn it on and off too. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_debug_borders" -->

## Set it up

Wrap your app, or one screen, in the overlay:

```dart
MaterialApp(
  builder: (context, child) => DebugBordersOverlay(child: child!),
);

BuoyDebugBorders.instance.setMode(DebugBordersMode.labels);
```

## Add it to the Buoy menu

Call this once, before `runApp`:

```dart
registerBuoyDebugBordersTool();
```

A tap on its icon moves to the next mode. It goes Off, then Borders, then Labels. Labels needs Buoy Pro. On a free plan, a tap just turns borders on and off.

This also lets Buoy Desktop, the MCP and Ask Buoy change the mode. They use the `debug-borders` tool, the same one as React Native. You still need the overlay above to see the borders.

## The three modes

- **Off**: nothing is drawn.
- **Borders**: a thin box around each widget. Each level deeper gets a new color.
- **Labels**: borders, plus tags on widgets a test can find.

A tag comes from, in this order:

- **test:** a String key, like `ValueKey('save-button')`, or a Semantics `identifier`.
- **a11y:** a Semantics `label`.

A widget with neither gets a box but no tag. So you see what a test can't find. Long tags are cut short. Taps still reach your app. The mode stays after a restart.

## Fewer lines

A deep screen gets a lot of lines. You can show just the outer ones:

```dart
BuoyDebugBorders.instance.setMaxDepth(2); // null shows every level
```

Buoy keeps the limit after a restart.

## Desktop and the MCP

Desktop, the MCP and Ask Buoy see the real mode. It is off, borders or labels. They can go to the next mode. They can also set one mode. A bad mode gives an error.

Labels needs Buoy Pro here too. On a free plan, going to the next mode skips Labels. Setting Labels does nothing.

## Known gaps

- The menu icon stays one color. In React Native, it changes color with the mode.
- It draws at most 600 boxes.
- It checks sizes twice a second, so a moving widget can lag a bit.
