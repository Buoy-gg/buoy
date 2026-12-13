---
title: Focus Inspector
seoTitle: "Flutter Focus Inspector — find focus dead ends and traps"
id: flutter-tools-focus-inspector
description: "Watch keyboard and TV remote focus move in your Flutter app. Find dead ends, traps and focus that sits on nothing."
---

Focus Inspector shows where focus goes when you press keys. It helps with TV apps and key use. Buoy logs each arrow press and where focus went. Then it flags spots where focus gets stuck.

Call `registerBuoyFocusInspectorTool()` before `runApp`. That puts it in the Buoy menu. Then Buoy Desktop and the MCP can read it too. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_focus_inspector" -->

## Hook it up

Open the tool, or start it in code:

```dart
BuoyFocusInspector.instance.attach();
```

You can also put `FocusInspectorPanel()` on a screen. Then press the arrow keys.

## What you see

- **Focus**: what has focus now, and for how long.
- **Visited**: how many stops you got to, out of all.
- **Dead end**: you pressed one way three times, and focus did not move. If nothing is past it, Buoy calls it the edge.
- **Trap**: focus can't leave a group, but there is more to reach.
- **No highlight**: focus sat on a scope. Nothing looks focused.
- **Lost**: focus left your app.
- The last 15 moves, with the arrow you pressed.

Turn on **Show focus ring** to see a ring around what has focus, over the whole app. It shows the name too. It helps on a TV, where focus can be hard to see.

Tap **Rescan** after you change screens. Tap **Clear** to start over.

## Good to know

- In the app, it only watches. It never moves focus. Only Desktop or the MCP can. The panel adds no focus stops.
- Buoy's own screens are left out.
- In Flutter, arrow keys stay inside one `FocusScope`. So a row in its own scope can trap focus.

## Desktop and the MCP

Desktop and the MCP see the same data as on React Native. They can scan again, clear the list, pause it or move focus. A move really moves focus. If it can't, it says why.

Some parts are not in Flutter, so they get the React Native default. A Flutter focus scope shows up as a React Native focus guide. Its guide settings are all off. Each stop only says that it can take focus.

## Known gaps

- It can't tell where focus would go. It only sees where it went.
