---
title: Installation
seoTitle: "Install React Native TV DevTools — Buoy setup for Apple TV & Android TV"
id: tv-installation
description: "Full install guide for Buoy on React Native TV: requirements, packages, headless mount, host tooling (adb and idb), device connection, and sign-in."
---

Buoy on TV is the ordinary React Native install with one prop changed. This page is the complete
version of [Quick Start](./quick-start).

## Requirements

| | |
|---|---|
| React Native | `react-native-tvos` (the TV fork) |
| Architecture | New Architecture / Fabric |
| App type | Expo TV (`@react-native-tvos/config-tv`) or bare RN TV — both verified |
| Native deps added by Buoy | **None** — no podspecs, no gradle changes, no prebuild |
| Host tooling | `adb` for Android TV; `idb` for the Apple TV simulator (remote injection only) |

Expo Go cannot run a TV app at all — TV is always a prebuild + `expo run:*` app. That is a property
of TV, not of Buoy.

## Install with your agent

Paste the prompt into Claude Code, Cursor or Codex. Your agent reads your app and picks the tools. Review its changes before you commit them.

<!-- ::agent-install platform="tv" where="docs-tv-installation" -->

## Packages

Install the core, then any tools you want. Installed tools register themselves; there is no list to
maintain.

<!-- ::PM npm="npm install @buoy-gg/core @buoy-gg/external-sync" yarn="yarn add @buoy-gg/core @buoy-gg/external-sync" pnpm="pnpm add @buoy-gg/core @buoy-gg/external-sync" bun="bun add @buoy-gg/core @buoy-gg/external-sync" -->

For plain Markdown readers, the command is:

```bash
npm install @buoy-gg/core @buoy-gg/external-sync
```

Sign in on your computer. Open Buoy Desktop and sign in, or run `npx --package=@buoy-gg/core buoy login`. Keep Desktop or the MCP open. Then a dev build in a sim or emulator gets a dev token by itself.

On a real TV, run `buoy login` in your app's folder. It writes a dev token to a file. On Expo, Buoy reads it by itself in dev builds. React Native CLI apps pass it in with the `licenseKey` prop, from their own env setup.


The two TV-specific tools:

<!-- ::PM npm="npm install @buoy-gg/tv-remote @buoy-gg/focus-inspector" yarn="yarn add @buoy-gg/tv-remote @buoy-gg/focus-inspector" pnpm="pnpm add @buoy-gg/tv-remote @buoy-gg/focus-inspector" bun="bun add @buoy-gg/tv-remote @buoy-gg/focus-inspector" -->

Everything else installs exactly as it does on a phone — [Network](../tools/network),
[Storage](../tools/storage), [Console](../tools/console), [Env](../tools/env),
[Routes](../tools/routes), [Events](../tools/events), [React Query](../tools/react-query),
[Redux](../tools/redux), [Zustand](../tools/zustand), [Jotai](../tools/jotai) are all
device-verified on both TV platforms.

## Mounting

```tsx
import { FloatingDevTools } from "@buoy-gg/core";

export default function App() {
  return (
    <>
      {/* your app */}
      <FloatingDevTools
        headless
        externalSync={{ deviceName: "Living Room Apple TV" }}
      />
    </>
  );
}
```

`headless` is required on TV in practice: without it the floating bubble renders, and on Android TV
its focusable views join your app's D-pad focus order. See
[Overview](./overview#why-there-is-no-floating-menu-on-tv).

`deviceName` is what shows in Buoy Desktop's switcher. Give each TV a distinct one — an Apple TV
simulator and an Android TV emulator running the same app are otherwise hard to tell apart.

## Connecting to the desktop

| Device | What it needs |
|---|---|
| Apple TV simulator | Nothing — it connects on its own. |
| Android TV emulator | `adb -s <serial> reverse tcp:42831 tcp:42831`, once per boot. |
| Physical TV device | A `socketURL` pointing at your machine's LAN address. |

Pass `-s <serial>` to `adb` explicitly. A physical phone is often attached alongside the emulator,
and an unqualified `adb reverse` forwards the wrong device.

## Host tooling for the TV Remote

Replay is injected from your machine, so the binaries have to be findable:

- **Android** — `adb`, part of the Android SDK platform-tools.
- **Apple TV simulator** — `idb`, which does **not** ship with Xcode:

  ```sh
  brew tap facebook/fb && brew install idb-companion
  pipx install fb-idb
  ```

Buoy looks for both on your `PATH` and in the usual install locations, so the packaged desktop app
finds them even though a GUI app inherits a minimal `PATH`. If `idb` is missing, the Apple TV lane
is disabled and the panel says so rather than failing silently.

Recording needs none of this — capture is pure JavaScript and works on retail hardware.

## Sign in

A verified Free or Pro account is required. Desktop is free to use. Production access requires Pro. Free has the basic MCP, and Pro adds the full MCP.

**Headless has no sign-in screen.** So sign in on your computer before you run the app. Keep Desktop or the MCP open, and a dev build in a sim or emulator gets a dev token by itself. On a real TV, run `npx --package=@buoy-gg/core buoy login` in your app's folder. It writes a dev token for dev builds. On Expo, Buoy reads it by itself. React Native CLI apps pass it with `Buoy.init` or the `licenseKey` prop.

A release build can't use a dev token. Headless can't show a sign-in code either. So a headless release build needs a Pro key, passed the same way.

The desktop dashboard works at the free tier. The [MCP server](../mcp) needs an account too. It refuses a TV device with no admitted account.

Plans are at [buoy.gg/pricing](https://buoy.gg/pricing).
