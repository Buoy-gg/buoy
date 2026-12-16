---
title: Overview
seoTitle: "Buoy for Flutter — in-app devtools for Flutter apps"
id: flutter-overview
description: "Meet Buoy for Flutter — in-app devtools for network, state, storage, and performance from your phone, desktop, or AI agent."
---
<!-- ::tool-film id="flutter" -->

Buoy provides tools for inspecting Flutter apps: network requests, storage, state, navigation, and performance. Use the in-app menu or connect the app to [Buoy Desktop](../desktop). An AI editor can access supported tools through the [MCP server](../mcp). Free has the basic MCP. Pro adds the full MCP.

Flutter support is in beta. `BuoyDevTools` runs in debug mode. To run it in a release build, see [Release builds](./buoy-devtools#release-builds).

## Start here

Let your coding agent install Buoy in your app:

<!-- ::agent-install platform="flutter" where="docs-flutter-overview" -->

To install by hand, follow the [Quick Start](./quick-start).

## Who It's For

Developers can inspect a failed request alongside the app state that produced it. QA can use configured tools to edit test data and exercise error states. Support teams can collect debugging context when your app grants them access.

Some tasks need app integration. Impersonation requires your backend to authorize the selected user, and state tools need access to the stores or providers you want to inspect. Buoy does not bypass your app's authentication.

## What You Get

| Tool | What It Does |
|------|--------------|
| **[Network](./tools/network)** | Inspect supported HTTP requests: `package:http`, dio, image loads, GraphQL |
| **[Storage](./tools/storage)** | Browse and edit `shared_preferences` in real-time |
| **[Environment](./tools/env)** | Validate env/config with type checking and a health score |
| **[Console](./tools/console)** | A Chrome-DevTools-style console for every `print` / `debugPrint` / `log` |
| **[Perf Monitor](./tools/perf-monitor)** | Live on-device HUD: FPS, jank, CPU, and memory |
| **[Images](./tools/images)** | Captured image loads with cache verdict, timing, oversize audit & failure diagnosis |
| **[Riverpod](./tools/riverpod)** | Inspect provider state, live values, diffs, and history |
| **[Route Inspector](./tools/routes)** | Track go_router navigation and browse your route structure |
| **[Events Timeline](./tools/events)** | Unified timeline across all tools with LLM-ready export |
| **[Impersonate](./tools/impersonate)** | Inject configured headers for backend-authorized impersonation |
| **[Image Overlay](./tools/image-overlay)** | Overlay design mockups on your app for pixel-perfect comparison |
| **[Ask Buoy](./tools/ask-buoy)** | AI chat that reads and changes app state through your tools, with Undo |
| **[Database](./tools/database)** (Beta) | See your SQLite tables and rows. It only reads. |
| **[Clock](./tools/clock)** | Fake the time in your app. Stop it, jump ahead or speed it up. |
| **[Time Machine](./tools/time-machine)** | Save your `shared_preferences` data. Put it back later. |
| **[Scenarios](./tools/scenarios)** | Save a test setup. Turn it on or off with one tap. |
| **[Location](./tools/location)** | Fake where the phone is. Make the signal weak or turn location off. |
| **[Permissions](./tools/permissions)** | Fake the answer to a permission ask. Then test each answer. |
| **[Notifications](./tools/notifications)** | List each alert you log and each tap on one, in order |
| **[Lifecycle](./tools/lifecycle)** | See each link that came into your app. Log app state changes and fake app events. |
| **[Sentry](./tools/sentry)** | See what your app sends to Sentry. Flag private data, like an email. |
| **[Assets](./tools/assets)** | List the files your app ships and how big they are |
| **[Highlight Updates](./tools/highlight-updates)** | Flash a box where a widget rebuilds |
| **[Debug Borders](./tools/debug-borders)** | Draw a box around each widget to check the layout |
| **[Focus Inspector](./tools/focus-inspector)** | See where key focus goes. Find spots where it gets stuck. |
| **Bug Links** | Save a bug with one tap and copy a link to it. Open a teammate's bug link. |

## Why Buoy

Install the tools you need and inspect the running app without adding a separate debug screen for each task. Desktop gives those tools more screen space, and MCP exposes supported actions to your AI editor. Follow each tool's setup instructions for app-specific configuration.

## Quick Start

```dart
import 'package:buoy/buoy.dart';

MaterialApp(
  builder: (context, child) => BuoyDevTools(
    child: child ?? const SizedBox.shrink(),
  ),
)
```

The umbrella registers its bundled tools. If you add tools one by one, call each one's register function. Sign in with `npx --package=@buoy-gg/core buoy login`, or in Buoy Desktop. Keep Desktop or the MCP open, and a debug build in a sim gets a dev token by itself. On an iPhone or a phone on Wi-Fi, run `buoy login` in your app folder. Then run `flutter run --dart-define-from-file=.env.local`. See [Sign In](./installation#sign-in).

## Build Your Own Tools

Need something specific to your app? Add custom tools via the `tools` prop on `BuoyDevTools`. Build internal debugging utilities, feature flag toggles, or team-specific inspectors that integrate with the floating menu.

## Next Steps

- [Installation](./installation) — Add Buoy to your project
- [Quick Start](./quick-start) — Install and inspect your first request
- [AI / MCP Server](../mcp) — Let AI agents drive your running app
- [Custom Tools](./custom-tools) — Build your own debugging tools
- [Tools Reference](./tools/network) — Detailed docs for each tool
