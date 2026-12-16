---
title: FloatingDevTools
seoTitle: "FloatingDevTools API — props, config & tool registration"
id: floating-devtools
description: "API reference for FloatingDevTools, the draggable floating button that opens React Buoy's in-app debugging menu in your React Native or Expo app."
---

The `FloatingDevTools` component is the entry point for React Buoy. It renders a draggable floating button that opens a menu containing all your installed debugging tools.

<!-- ::floating-menu-live-demo -->

The dial shows the most recently opened tool first. Tools you haven’t opened keep their registration order. The order updates when you reopen the dial.

## Basic Usage

```tsx
import { FloatingDevTools } from "@buoy-gg/core";

function App() {
  return (
    <>
      <YourApp />
      <FloatingDevTools />
    </>
  );
}
```

First, sign in on your computer. Open Buoy Desktop and sign in, or run `npx --package=@buoy-gg/core buoy login`. Keep Desktop or the MCP open. Then a dev build in a sim, an emulator or an Android phone on USB gets a dev token by itself. You don't pass a key.

A phone on Wi-Fi or an iPhone on USB can't ask your computer. For one, run `buoy login` in your app's folder. It writes a dev token to a file. On Expo, Buoy reads it by itself. Other apps pass it in with the `licenseKey` prop. Your account key works there too.

Then install the tools you need. Keep `FloatingDevTools` inside the providers those tools use. See [Sign in with Buoy](./sign-in).

Without a verified account, the launcher shows **Sign in**. Open it to copy `npx --package=@buoy-gg/core buoy login`. Run it in any folder, or sign in to Buoy Desktop. Then tap **Check connection**. It checks again and tells you if your account is still not linked. The sign-in card and launcher share their design across native and web.

## Sign in with a code

TestFlight, QA and store builds have no dev token. Pass `signIn` so your testers can sign in with a code:

```tsx
<FloatingDevTools signIn />
```

When Buoy isn't open, it shows **Sign in**. Tap it to see a QR code and a short code. Then a person signed in to buoy.gg allows it at buoy.gg/activate.

Buoy reads the app id from your Expo config. If it can't, pass it in: `signIn={{ appId: "com.acme.shop" }}`. Add `app:` and that id at [buoy.gg/dashboard/sites](https://buoy.gg/dashboard/sites). Only show `FloatingDevTools` to your own admins and testers.

On a live web site, `signIn` shows a Sign in button instead. See [Sign in with Buoy](./sign-in).

## Environment Badge

The floating button automatically displays your current environment based on `NODE_ENV`, helping your team instantly know where they are. No configuration needed.

You can override it explicitly if your environment name doesn't match `NODE_ENV`:

```tsx
<FloatingDevTools environment="qa" />
```

Supported values: `"local"`, `"dev"`, `"staging"`, `"qa"`, `"prod"`

## How Tools Auto-Register

When you install a Buoy tool package (like `@buoy-gg/network` or `@buoy-gg/storage`), it automatically registers itself with the floating menu. Some tools need additional registration or app configuration.

```bash
npm install @buoy-gg/network
```

Restart Metro after installing the package, then open Network to confirm discovery.

## Custom Tools

Need something specific to your app? Add your own tools:

```tsx
import { FloatingDevTools } from "@buoy-gg/core";
import { View, Text } from "react-native";

const FeatureFlagTool = () => (
  <View>
    <Text>Toggle feature flags here</Text>
  </View>
);

function App() {
  return (
    <FloatingDevTools
      apps={[
        {
          id: "flags",
          name: "Flags",
          component: FeatureFlagTool,
          icon: "🚩",
          modal: { title: "Flags" },
        },
      ]}
    />
  );
}
```

See [Custom Tools](./custom-tools) for more details on building your own debugging tools.

## Draggable Button

Buoy starts tucked at the right edge. Only a small grip shows. Tap the grip to bring Buoy out.

Buoy stays tucked each time the app opens, until you tap or drag it. After that, it opens the way you left it. Leave it out and it starts out. Tuck it and it starts tucked.

You can drag the button anywhere on screen. It remembers the spot.

In a live build, the "Sign in to Buoy" button waits behind the same grip.

## Hide Buoy

Need Buoy out of the way? Open the menu and tap Settings. Then find **Hide Buoy** and pick how long:

- 5 minutes
- 1 hour
- Rest of today
- Until I turn it back on

Buoy hides on this device only. Your tools keep running, so Buoy Desktop and the MCP server still work.

To bring Buoy back early, tap the top left corner 5 times. On the web you can also press `Alt+Shift+B`. In a dev build, React Native's own dev menu gets a **Show Buoy** item too.

You can hide and show Buoy from code:

```tsx
import { hideBuoy, showBuoy } from "@buoy-gg/core";

hideBuoy("1h"); // "5m", "1h", "today" or "forever"
showBuoy();
```

### Hide Buoy in all your apps

You can also hide Buoy from the web. Sign in at [buoy.gg](https://buoy.gg) and open **Dashboard**, then **Settings**. Turn **Show Buoy** off.

Buoy then hides in every app you are signed in to. Each app picks this up when you open it again, or within 15 minutes. Your tools keep running.

Turn the switch back on to show Buoy again. You can also bring it back inside an app with 5 taps in the top left corner. That turns the switch back on for all your apps.

## Tips show once

Buoy shows a few tips the first time you use it. No tip shows while Buoy is tucked. The welcome tip waits until you bring Buoy out. When you close a tip, Buoy saves that to your account. The tip then stays closed on your other devices and apps. To turn every tip off, pass `disableHints`.

## Beyond the in-app menu

`FloatingDevTools` is also the source of truth for Buoy's other surfaces. The same tools you see in the menu sync out over a local broker, after you install `@buoy-gg/external-sync` and configure the connection. You can then:

- open the [Buoy Desktop](./desktop) dashboard and inspect the same live app on a full screen, or
- point an AI agent at your app with the [MCP server](./mcp).

Just connect either one to your running app. The broker address is derived automatically from the Metro dev server that served the bundle, so physical devices reach your machine with zero config (Android over USB: Desktop and the MCP run `adb reverse` for you); pass `socketURL` in the `externalSync` prop only for tunnels or a broker on another machine. The current sync target and connection state show up in the menu's Settings tab under **DESKTOP SYNC**. Each install identifies itself with a per-device id minted on first connect, so a phone and a simulator (or a whole QA team) on the same build show up as separate devices; pass `deviceName`/`deviceId` in `externalSync` only to pin a label, and never the same `deviceId` on two devices. Sync is dev-only unless you ask for it — see [release builds](./desktop#release-builds) to profile a release build you own.

## Headless (sync-only) mode

For builds that ship to non-developers — field or associate builds where the desktop dashboard is the only debugging surface — mount the tools with no on-device UI at all:

```tsx
<FloatingDevTools headless />
```

`headless` keeps every tool's sync adapter and route tracking running (so Buoy Desktop and the MCP server see the full session) but renders no floating button, dial, or overlays. Headless mode still requires a verified account. It shows no sign-in screen, so sign in on your computer first. With Desktop or the MCP open, a dev build gets a dev token by itself. This works in a sim, an emulator or an Android phone on USB. On an iPhone or a phone on Wi-Fi, run `buoy login` in your app's folder first. On Expo, Buoy reads that dev token by itself in dev builds. Other apps pass a token or key with `Buoy.init` or `licenseKey`. `requireLicense: false` does not bypass account admission. Sync still follows the same rule as any other build: on in dev, and in a release build only with [`externalSync.enableInRelease`](./desktop#release-builds) plus a Pro license, which is what a field build wants.

## Next Steps

- [Custom Tools](./custom-tools) — Build team-specific debugging tools
- [Buoy Desktop](./desktop) — Inspect the same app on a full dashboard
- [AI / MCP Server](./mcp) — Drive your app from your AI editor
- [Quick Start](./quick-start) — Full setup walkthrough

## Web support

Register this package’s /web namespace in FloatingDevTools modules to use its shared panels and actions in a browser app. Import it from the package's `/web` entry (7.0.41 or later). See [Web installation](./web/installation#tool-setup) for registration, dependencies, and browser boundaries.

The browser dial supports Tab, arrow keys between tools, Enter to activate controls, and Escape to close. Its center button opens settings. Drag panel backgrounds or handles to move them; tabs and inputs keep their normal mouse behavior. Minimized tools stay above the floating bar and scroll when needed. They open below only when there is not enough room above for one row.

The web dial follows the shared Background selection in Settings, including changes made while the dial is open.

For plain Three.js, use `mountBuoy` from `@buoy-gg/core/web`. See [Three.js](./web/frameworks#threejs) for the boot file and full screen rules.
