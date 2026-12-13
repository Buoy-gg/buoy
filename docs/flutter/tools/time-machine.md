---
title: Time Machine
seoTitle: "Flutter Time Machine — save and restore shared_preferences"
id: flutter-tools-time-machine
description: "Save your Flutter app's shared_preferences as a restore point, then put them back with one tap."
---

Time Machine saves your app's data as a restore point. Later you can put it back. For now it saves shared_preferences only.

To add it to the Buoy menu, call `registerBuoyTimeMachineTool()` before `runApp`. That also lets Buoy Desktop and the MCP use it. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_time_machine" -->

## Use it

Put the panel on a debug screen:

```dart
TimeMachinePanel(onRestored: (_) => reloadMyData())
```

Tap **Capture** to save a point. Tap **Restore** on a point to put it back. Or call it from code:

```dart
final point = await TimeMachine.instance.capture(name: 'Full cart');
final changes = await TimeMachine.instance.preview(point.id);
await TimeMachine.instance.restore(point.id);
```

## What a restore does

- Keys that changed get their old value back.
- Keys you removed come back.
- Keys you added since are removed.
- Buoy's own keys are never saved or put back. So your sign-in and device id stay safe.
- Before each restore, Buoy saves what you have now as "Before last restore". Restore that point to undo.
- Tap a point to see what a restore would change. Clear a key's box to skip it. Buoy keeps that choice for every later restore of the point. In code, use `setExcludedKeys`.

Your app sees the old values when it reads them next. A screen that read them already must read them again.

## Test old data

Did a new build break data from an old one? This test shows what your app changed.

1. Run the old build and capture a restore point.
2. Run the new build. Tap that point to open it.
3. Tap **Test old data** at the bottom.
4. Buoy asks **Test old data?** Tap **Load & reload**.

This puts the point's data back, like Restore does. Keys you unchecked are left out.

Then the app must start again on that data. Flutter can't restart itself. Your app can give Buoy a restart hook in `MigrationTester.reloadApp`. With no hook, the card asks you to close and open the app. Do it within 2 minutes.

Buoy waits up to 15 seconds for the data to stop changing.

A card at the top of the list shows the result. Each store gets a line of counts, like "1 added, 2 changed". Below that it lists up to 4 key names. The card never shows the value of a key. Tap the **x** to close it.

The full report stays in memory. Buoy saves a copy with no values. After a restart, that copy shows one more time.

## Desktop and the MCP

Desktop and the MCP get real data. They see your restore points, the last restore and the storage source. The list never has saved values. They see values only when they ask with `inspect`.

They can run the old-data test too. They use `migrationTest`, `migrationResult` and `migrationDismiss`.

The short summary they get has counts only. `migrationResult` sends the full report, and it can hold values. Some keys have names like "token" or "password". Buoy hides the values of those keys. It also hides any value that looks like a token.

Some actions are not in Flutter yet. They give a plain error. These are the fresh-install point, wipe, reload restore, routes, scope, copy and compare.

## Known gaps

- Only shared_preferences. No Riverpod, files or databases yet.
- It does not take you back to the screen you were on.
