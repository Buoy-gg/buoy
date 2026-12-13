---
title: Lifecycle
seoTitle: "React Native Lifecycle Simulator: test background, interruptions and relaunch"
id: tools-lifecycle
description: "Send your React Native app to the background, interrupt it like a phone call, send a memory warning or a deep link, change battery and dark mode, or relaunch it, then see what your code did in response."
---

<!-- ::platform-badge platform="both" -->

On a real phone your app gets interrupted all the time. People switch apps, take a call, come back an hour later, or the system kills the app and they open it again. Lifecycle lets you do those things to your app from inside it, then shows you what your code did.

Lifecycle is part of Buoy Pro.

## Install

<!-- ::PM npm="npm install @buoy-gg/lifecycle" yarn="yarn add @buoy-gg/lifecycle" pnpm="pnpm add @buoy-gg/lifecycle" bun="bun add @buoy-gg/lifecycle" -->

Lifecycle shows up in your `FloatingDevTools` menu on its own. To see what the app did after each test, also install the [Events tool](./events). The 31-minute and next-morning tests need [Clock](./clock).

## How to use it

Open Lifecycle and pick a moment under Test a moment:

- Take a phone call. The app pauses for 20 seconds, then comes back.
- Switch apps for a moment. The app goes to the background for 5 seconds.
- Come back in 31 minutes, or the next morning (9 hours). These need [Clock](./clock). It moves the app clock forward, so you don't wait. This is how you test "sign in again after 30 minutes away".
- Run low on memory. A memory warning, then 10 seconds in the background.
- Battery almost empty. 5% with Low Power Mode on. This only shows when your app has `expo-battery`, `react-native-device-info` or `@capacitor/device`.
- Close and reopen the app. Restarts the app's JavaScript and checks that it reopens on the screen you were on.
- Open a link. The field starts with your app's own scheme. The app gets the link while it's running, the same way it would from a notification or another app.

While the app is away, the Lifecycle sheet gets out of the way, so you can see what your app shows, like a privacy cover or a lock screen. A small strip at the top counts the time and has a Return button. When the app comes back, the sheet opens on the result.

For anything else, open Custom. There you can leave the app for a set time, send a memory warning, switch between System, Light and Dark appearance, set the battery, or press the Android back button. The back button never closes the app; the result tells you if a real press would have.

## The result

After each test, the top of the tool says what happened first, then shows the evidence:

- "Kept making requests in the background" when the app kept working after its first second away. If the requests come from React Query, it tells you to connect `focusManager` to AppState.
- "Nothing in your app listens for …" when your code never reacts to that event.
- For Close and reopen, whether the app came back to the screen you were on, with a button to go back there if it didn't.

Under that, the network requests, React Query updates, route changes and storage or store writes are listed for while the app was away and after it came back. Repeats are grouped, like `GET /api/offers ×3`. The list needs the [Events tool](./events).

While anything is simulated, like Dark mode or a low battery, a Stop Simulating button puts the real values back.

## Links that came in

Lifecycle keeps a list of each link that reaches your app. It shows under Links that came in, newest first. Each link shows four things:

- How it came in. "Opened the app" means the link started the app. "App was open" means the app was already running. "Sent by Buoy" means it came from Open a link.
- Who read it. With Expo Router or React Navigation, Buoy asks your router which screen the link goes to. It only asks; the app does not move. If Buoy can't ask the router, it reads the link as a plain URL and says so.
- The parts of the link: scheme, host, path and query.
- Where the app went. This is the first screen change Buoy sees within 3 seconds. For a link that opened the app, it is the first screen in the first 10 seconds. If the screen does not change, it says "No route change seen". Buoy never guesses a screen.

Buoy shows the shape of each link, never its values. Links can hold sign-in codes and reset tokens, so no value leaves the phone.

- Each param shows its name, and its value shows as "…". So `myapp://reset?code=abc&next=/home` shows as `myapp://reset?code=…&next=…`.
- A part with no `=`, like `?abc123`, can be a code. So it shows as "…" too.
- This goes for the query, the part after `#` and route params.
- A path part stays if it is a plain lowercase word or slug, like `about`, `posts` or `my-first-post`. Any other part shows as "…".
- When the router knows the screen, Buoy shows its pattern, like `/reset/[token]`.

Buoy checks where the app went using the real link. That check stays on the phone. Then only the shape is kept.

Where the app went needs the [Routes tool](./routes). With React Navigation, put Buoy's tools or `<RouteTracker />` inside your `NavigationContainer`. Then Buoy can read your `linking` setup.

A reload lists the link that opened the app again. React Native still reports it after a reload. In a release build, Lifecycle starts when you first open it. Links that came in before then are not listed, except the one that opened the app. On the web, only links sent by Buoy are listed.

## What a simulation can't do

The tool sends your app the same events the phone sends, so your own code runs the way it would on a phone. It doesn't pause anything, though. Timers, requests, animations and native code keep running while the app is "in the background". If you really leave the app during a test, the real event wins and the simulation ends.

Relaunch restarts JavaScript only. The native app keeps running, so it tests what your JavaScript saves and restores. To test a real cold start, use the MCP server's `real` option below.

## FAQ

### Does my app know it's a test?

No. It gets the same events it gets on a phone. Buoy's own tools ignore simulated events, so they keep running.

### Can I cause the real events?

On an iOS simulator or Android, yes. The [MCP server](../mcp)'s `lifecycle_action` takes `real: true` for background, return, relaunch, color scheme and deep links. It uses `xcrun simctl` or adb, so relaunch really kills the app. It can also `quit`, `launch` and `reinstall` the app. Memory warnings are simulated only for now.

### Can AI agents use it?

Yes. The MCP server has `get_lifecycle` and `lifecycle_action`. `get_lifecycle` lists the links that came in too, and `lifecycle_action` with `clear_links` empties the list. [Ask Buoy](./ask-buoy) can run it when you ask, like "check what happens if I leave checkout for 31 minutes". Buoy Desktop has a Lifecycle panel too.
