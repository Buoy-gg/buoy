---
title: Permissions
seoTitle: "Flutter Permissions — fake grant, deny and block to test every path"
id: flutter-tools-permissions
description: "Fake a permission state or a prompt answer in your Flutter app, so you can test granted, denied and blocked paths without the OS."
---

Permissions lets you fake what the phone says about a permission. Then you can test each answer. You don't have to reset the phone.

To add it to the Buoy menu, call `registerBuoyPermissionsTool()` before `runApp`. That also lets Buoy Desktop and the MCP see and change it. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_permissions" -->

## Ask through Buoy

Ask for each permission through Buoy. Pass your real check too. Buoy uses it when nothing is faked:

```dart
final p = BuoyPermissions.instance;
final state = await p.status('camera', real: readRealCamera);
final after = await p.request('camera', real: askRealCamera);
```

Then put `PermissionsPanel()` on a debug screen. For each permission you pick:

- **A fake state**, like granted, denied or blocked. **Real** gives it back to the phone.
- **An answer** for the next prompt. **ask** shows Buoy's own prompt.

## Gate a screen

`PermissionGate` shows your screen when the app may use the camera. If not, it shows your "no access" view:

```dart
PermissionGate(
  id: 'camera',
  real: readRealCamera,
  child: const CameraView(),
  blocked: (context, b) => b.canAsk
      ? TextButton(onPressed: b.request, child: const Text('Allow camera'))
      : const Text('Turn on the camera in Settings'),
)
```

Set Camera to denied or blocked, and the "no access" view shows right away. `canAsk` says if the phone would still ask.

## It acts like the phone

- iOS asks once. After a no, the app can't ask again.
- Android asks twice. A second no is blocked for good.
- Limited means a rough location, some photos or quiet alerts.
- iOS has no blocked state. Android has no restricted state. Buoy picks the one each phone would show.

Fake states stay after a restart. **All back to the system** clears them.

## Desktop and the MCP

Desktop and the MCP get real data. The MCP uses `get_permissions` and `permission_action`. They see:

- the fake state of each permission
- what the app saw when it read one
- how many times it asked, and when
- a list of recent reads
- the answer used when the app asks

They have the same 8 actions as on React Native. Only permission names and states go out.

Some parts are not in Flutter yet. These give a clear error: the real system prompt (`requestReal`), coming back from Settings, the chip and failing native calls. Nothing is faked.

## Known gaps

- Your app must ask through Buoy. Buoy can't see calls to other plugins.
- There is no fake Settings page yet.
