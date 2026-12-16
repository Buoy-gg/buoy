---
title: BuoyDevTools
seoTitle: "BuoyDevTools API — Flutter floating devtools menu, props & tool registration"
id: flutter-buoy-devtools
description: "API reference for BuoyDevTools, the draggable floating button that opens Buoy's in-app debugging menu in your Flutter app — the Flutter analog of React Native's FloatingDevTools."
---

The `BuoyDevTools` widget is the entry point for Buoy on Flutter — the analog of React Native's `FloatingDevTools`. It wraps your app and renders a draggable floating button that opens a menu containing all your registered debugging tools.

<!-- ::floating-menu-live-demo-flutter -->

## Basic Usage

```dart
import 'package:buoy/buoy.dart';

MaterialApp(
  builder: (context, child) => BuoyDevTools(
    child: child ?? const SizedBox.shrink(),
  ),
)
```

The [`buoy` umbrella](./installation) registers its bundled tools when it mounts. To sign in, run `npx --package=@buoy-gg/core buoy login`, or sign in to Buoy Desktop. Keep Desktop or the MCP open. Then a debug build in a sim, an emulator or an Android phone on USB gets a dev token by itself. On an iPhone or a phone on Wi-Fi, run `buoy login` in your app folder. Then run the app with `flutter run --dart-define-from-file=.env.local`. The widget reads the token by itself. See [Sign In](./installation#sign-in).

Mount it from `MaterialApp.builder` (or `MaterialApp.router`) so it sits above your Navigator and survives every route change.

## Props

| Prop | Type | Default | Notes |
|------|------|---------|-------|
| `child` | `Widget` | required | Your app (usually the `MaterialApp` builder child) |
| `licenseKey` | `String?` | `BUOY_KEY` dart-define | Leave unset to use the `buoy login` token. Or pass your account key. Widget stays debug-only |
| `signIn` | `BuoySignIn?` | `null` | Sign in with a code instead: `BuoySignIn(appId: 'com.acme.shop')`. Debug builds only |
| `deviceName` | `String?` | auto | Label in Buoy Desktop / MCP. Default: `'Flutter App (ios · 2c1d)'` — the app, the platform, and the last 4 of the install id |
| `deviceId` | `String?` | auto | Leave unset: each install mints `flutter-app-ios-<8 hex>` once and keeps it. If you pin one it MUST be unique per device — two devices under one id look like one device to the broker |
| `socketUrl` | `String?` | auto | LAN broker URL for physical devices |
| `tools` | `List<BuoyTool>` | `[]` | Extra custom tools beyond self-registered ones |

## How Tools Register

React Native discovers tools by optional-require; Dart has no equivalent, so Flutter tools register explicitly — but with the umbrella package you never write the call yourself:

- **Umbrella** — `package:buoy` calls the registration functions for its bundled tool list when `BuoyDevTools` mounts. Adding a separate dependency does not extend that list. Install and it shows up:

  ```bash
  flutter pub add buoy
  ```

- **À la carte** — depend on the individual packages instead, call `registerBuoyNetwork()` (etc.) yourself before `runApp`, and mount `BuoyDevTools` from `buoy_core`.

A few tools still need one app-owned hook — the router for Routes, a `ProviderScope` observer for Riverpod, `BuoyImage` for Images, a search callback for Impersonate. The umbrella can't supply those, so each tool page notes its one line.

## Custom Tools

Need something specific to your app? Pass your own `BuoyTool`s via the `tools` prop (or `Buoy.registerTool` before mount):

```dart
import 'package:buoy/buoy.dart';
import 'package:flutter/material.dart';

MaterialApp(
  builder: (context, child) => BuoyDevTools(
    tools: [
      BuoyTool(
        id: 'flags',
        name: 'Flags',
        color: const Color(0xFF34D399),
        icon: (size, color) => Icon(Icons.flag, size: size, color: color),
        screenBuilder: (context) => const FeatureFlagDebugger(),
      ),
    ],
    child: child ?? const SizedBox.shrink(),
  ),
)
```

See [Custom Tools](./custom-tools) for the full schema and desktop-sync adapters.

## Draggable Button

Buoy starts tucked at the right edge. Only a small grip shows. It stays tucked each time the app opens, until you tap or drag it. After that, it opens the way you left it.

You can drag the button anywhere on screen. It remembers the spot. It tucks out of the way while the dial or a tool is open. Tools you minimize dock above it and come back with a tap.

## Beyond the in-app menu

`BuoyDevTools` is also the source of truth for Buoy's other surfaces. The same tools you see in the menu sync out over a local broker, so once this is set up you can — with no extra code — also:

- open the [Buoy Desktop](../desktop) dashboard and inspect the same live app on a full screen, or
- point an AI agent at your app with the [MCP server](../mcp).

Simulators and emulators connect automatically. Physical devices take one `socketUrl` pointing at your machine:

```dart
BuoyDevTools(
  socketUrl: 'http://192.168.1.20:42831',
  child: child ?? const SizedBox.shrink(),
)
```

The current sync target and connection state show up in the menu's Settings tab under desktop sync.

### How the MCP finds your Android app

The MCP has to know which app on which phone is yours. On Android it reads the app's install id with `run-as`. That needs a debug build.

Buoy keeps the id in shared_preferences. On Android it also writes a copy to a file. It does this in debug and profile builds. The file is `files/react-buoy/@react_buoy_sync_device_id.json`, and the MCP reads it. The id and the `deviceId` do not change.

- An app update keeps the same id.
- `reinstall` with `keepBuoy` wipes the app data but puts this file back. Buoy reads the id from it, so the same `deviceId` still works. You still need to sign in to Buoy again.
- A new install gets a new id.
- A `deviceId` that does not match the file is turned down. Nothing is done to the app.

iOS does not have this copy yet.

### Lighthouse on Flutter

The MCP's `lighthouse_app` reads your screen. It checks that each thing you can tap has a name. A button with text has a name. An `IconButton` needs a `tooltip`. A bare `GestureDetector` around an icon needs a `Semantics(label: ...)`.

Some checks need facts Flutter does not send yet, like colors and text size. Those checks are skipped. They do not cost you points.

## Debug builds by default

`BuoyDevTools` renders your child and nothing else outside a debug build — no button, no dial, no sync, no capture. [Release builds](#release-builds) has the flag to change that. This describes initialization managed by the widget; separately initialized code has its own behavior.

Two React Native options have no Flutter counterpart today:

- **`environment`** — the RN floating button prints an environment badge (`local`, `dev`, `staging`, `qa`, `prod`). The Flutter bubble doesn't.
- **`headless`** — RN can mount sync-only with no on-device UI.

Both are on the Flutter roadmap.

## Release builds

A release build has no Buoy tools by default. To keep them in a test build, add this flag:

```bash
flutter build apk --release --dart-define=BUOY_ENABLE_IN_RELEASE=true
```

Without the flag, Buoy's tools are left out of your app.

That build needs a Pro or Business plan. A `buoy login` dev token won't work there, so testers sign in with a code:

```dart
BuoyDevTools(signIn: const BuoySignIn(appId: 'com.acme.shop'), child: child)
```

First, add `app:` and your app id at [buoy.gg/dashboard/sites](https://buoy.gg/dashboard/sites).

If you guard your own Buoy setup with `kDebugMode`, use `buoyCompiledIn` instead. It is true in debug builds, and in release builds with the flag.

Network rules, slow and offline modes, and Bug Links loading also need the Buoy menu on screen. With no paid plan or no menu, saved rules do nothing. An amber FAKE NETWORK pill shows while a rule or a speed setting is on. Press and hold it to stop.

Keep the flag out of your store build. Android also needs the `INTERNET` permission in your main manifest, which a real app that makes web calls already has.

## Next Steps

- [Custom Tools](./custom-tools) — Build team-specific debugging tools
- [Buoy Desktop](../desktop) — Inspect the same app on a full dashboard
- [AI / MCP Server](../mcp) — Drive your app from your AI editor
- [Quick Start](./quick-start) — Full setup walkthrough
