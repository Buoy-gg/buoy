---
title: Highlight Updates
seoTitle: "Flutter Highlight Updates — see which widgets rebuild"
id: flutter-tools-highlight-updates
description: "See which widgets rebuild in your Flutter app. A box flashes where a widget rebuilt, and a list shows the busiest widgets."
---

Highlight Updates shows which widgets rebuild. A box flashes where one did. The box gets warmer the more that spot rebuilds. A list shows the widgets that rebuild most.

It works in debug builds only. Buoy Desktop, the MCP and Ask Buoy can see it too. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_highlight_updates" -->

## Hook it up

Call `registerBuoyHighlightUpdatesTool()` before `runApp`. Then open **Highlight** in the Buoy menu. Boxes show over the whole app. In a release build the call does nothing.

No menu? Put the overlay above your app:

```dart
MaterialApp(
  builder: (context, child) => HighlightUpdatesOverlay(child: child!),
  home: const HomeScreen(),
);
```

Then turn it on in the tool, or in code:

```dart
BuoyHighlightUpdates.instance.enabled = true;
```

Is some of your own debug UI busy? Wrap it in `HighlightUpdatesIgnore` to leave it out. The tool's own panel does this.

Boxes show only inside the overlay. A rebuild outside it still counts in the list.

## What you see

- A box where a widget rebuilt. It fades in one second.
- One rebuild is teal. Ten or more is gold. These are the React DevTools colors.
- Turn on **Show counts** to see each box's count.
- A list of widgets by name. The most rebuilds come first. A text key shows too, like `Card (cart)`.
- Each row says why: the widget asked to rebuild (its own state, or a theme it reads), or its parent made it.
- Type in the search box to find a widget. Tap **Clear** to start over.

## Desktop and the MCP

`registerBuoyHighlightUpdatesTool()` also lets Buoy Desktop, the MCP and Ask Buoy see this tool. It is the same tool as on React Native, `highlight-updates`.

`measure_renders` works. It counts each widget's builds and says why they ran. Flutter has no build times, so times show as 0. The `renders` list stays empty. That is because Flutter has no view tags. The screen actions still work: `describeScreen`, `tapElement` and `waitFor`.

Some actions are not in Flutter yet. They give a plain error. These are freeze, spotlight, find a widget, tap recording and map reads.

## Known gaps

- Debug builds only. Other builds don't report rebuilds.
- A first build is not counted. Only rebuilds are.
- Buoy's own screens are left out.
- It can't say which value changed. It only says who started the rebuild.
