---
title: Notifications
seoTitle: "Flutter Notifications — record deliveries and taps in order"
id: flutter-tools-notifications
description: "Record each notification your Flutter app gets and each tap on one, in order and across restarts, so you can see what really happened."
---

This tool keeps a list of each alert your app got. It also notes each tap on one. The list stays in order, even when a tap opens the app from closed.

To add it to the Buoy menu, call `registerBuoyNotificationsTool()` before `runApp`. That also lets Buoy Desktop and the MCP see it. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_notifications" -->

## Record from your plugin

Call it from your push plugin:

```dart
final r = NotificationRecorder.instance;

// A notification came in:
r.record(NotificationEventKind.received, message.toMap(),
    notificationId: message.id, title: message.title);

// The person tapped it, or a button on it:
r.record(NotificationEventKind.response, response.toMap(),
    notificationId: response.id, actionIdentifier: response.actionId,
    dedupeKey: '${response.id}:${response.actionId}');

// A tap that opened the app from closed:
r.record(NotificationEventKind.startupResponse, initial.toMap(),
    notificationId: initial.id);
```

Then put `NotificationsPanel()` on a debug screen.

## What it keeps

- Each line gets a number and the time. It notes what the app was doing and which button was tapped.
- A `dedupeKey` stops the same tap from being counted twice.
- It starts on its own and runs for 30 minutes. `setCaptureSession` starts or stops it.
- It keeps the last 200 lines. A payload over 16 KiB is swapped for a note.
- The list stays after a restart. It is saved under Buoy's own keys, so Time Machine leaves it alone.

## Fake one

You can send a fake alert. No push token or server is needed. Buoy hands it to your own code, just like the phone would:

```dart
final fake = BuoyFakeNotifications.instance;
fake.onDeliver = (draft, payload) => handleMessage(payload);
fake.onTap = (draft, action) => openFrom(draft, action);

final d = fake.draft(title: 'Sale', body: '20% off');
await fake.deliver(d);
await fake.tap(d);                   // a tap on the alert
await fake.tap(d, action: 'reply');  // a tap on a button
```

Each fake shows up in the list too, marked as from Buoy. `composeSimulatorPayload` gives the same alert as push JSON. You can use it with a phone simulator.

## Desktop and the MCP

Desktop and the MCP use the same tool as React Native: `push-notifications`. They get real data. That is the list, the capture session and push tokens. Some fields have no data yet. They get the same empty values as on React Native.

Four actions need a notification plugin: `getPermissions`, `listPresented`, `refreshToken` and `scheduleLocal`. For now, they give an error. They never make up data.

## Known gaps

- You call `record` yourself. Buoy does not hook into push plugins yet.
