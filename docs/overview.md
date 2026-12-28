---
title: Overview
seoTitle: "React Buoy — in-app devtools for React Native & Expo"
id: overview
description: "Meet React Buoy, the in-app devtools platform for React Native — debug network, state, storage, and performance from your phone, desktop, or AI agent."
---
<!-- ::tool-film id="react-native" -->

Buoy puts devtools inside your React Native app. Inspect requests, storage, state and performance on the phone, in Buoy Desktop or from your coding agent.

## Start here

The quickest way in is to let your coding agent install it:

<!-- ::agent-install where="docs-overview" -->

To install by hand, follow the [Quick Start](./quick-start). It goes from install to your first captured request.

## Where it runs

- **In your app.** A floating button opens the tools over your app, so QA and support can use them on the device that hit the bug. See [FloatingDevTools](./floating-devtools).
- **On your desktop.** [Buoy Desktop](./desktop) shows every connected app in one window. It's free with a Buoy account.
- **In your coding agent.** The [MCP server](./mcp) lets Claude Code, Cursor or Codex read and control the running app. Free has the basic MCP, Buoy Optimize, the [Sim Farm](./tools/sim-farm), the [Chrome Farm](./tools/chrome-farm) and [Phone Control](./tools/phone-control). Pro adds the full MCP. [Design Review](./tools/design-review) puts each Figma frame next to the real app. Your designer checks it.
- **In a chat inside the app.** [Ask Buoy](./tools/ask-buoy) (beta) drives the other tools in plain English. It runs on Buoy's hosted AI, or on your own model. It needs Pro, Business or a trial.
- **On the web.** [Buoy Web](./buoy-web) lets your AI use Chrome for you, with real clicks. Use Ask Buoy in Chrome's side panel, or your AI coding tool. The coding-tool part is free.

## Pick your framework

- **[React Native and Expo](./quick-start)** has the full tool set.
- **[Flutter](./flutter/overview)** is in beta. It runs in debug builds only, and tool coverage differs from React Native.
- **[Web](./web/overview)** is in beta for React, [Angular](./web/angular), [Solid](./web/solid) and [Vue and Nuxt](./web/vue).
- **[TV](./tv/overview)** is in beta for Apple TV and Android TV. Nothing renders on the TV screen; the desktop dashboard is the interface.

## What you can do

- **Inspect** requests, storage, React Query, Redux, Zustand and Jotai state, navigation, console output, image loads and re-renders.
- **Change** the running app: edit storage, refetch queries, dispatch actions, restore a [Time Machine](./tools/time-machine) snapshot, move the app to another date with [Clock](./tools/clock), put it in the background or relaunch it with [Lifecycle](./tools/lifecycle), move it to another place or along a route with [Location](./tools/location), make it see a denied or limited permission with [Permissions](./tools/permissions), or switch to a test user through [Impersonate](./tools/impersonate).
- **Measure** FPS, CPU, memory and JavaScript thread time with [Bench](./tools/perf-monitor) and [JS Top](./tools/js-top).
- **Profile** native CPU work with [Native Profiler](./tools/native-profiler). It finds hot functions and long main-thread work. Use MCP or Desktop with a Pro app. Trace an iOS Simulator with Xcode, or Android with adb.
- **Find leaks** with [Memory Leaks](./tools/memory-leaks). It checks what stays alive when a screen leaves. See suspects and byte growth per loop. Checks need Pro and a native dev build.
- **See updates** with [OTA Updates](./tools/ota-update-inspector). It shows which Expo update runs. This new tool is in test.
- **Look at 3D** with [Scene (Beta)](./tools/three). It inspects a three.js scene.

App tools have their own packages. Install just the ones you need. Host tools need no added app package. [Installation](./installation#available-packages) lists them all.

Some tools need app integration. Impersonation needs your backend to authorize the selected user, and state tools need access to the stores you want to inspect. Buoy doesn't bypass your app's authentication.

## For AI agents

- [buoy.gg/install.md](https://buoy.gg/install.md) holds the install instructions the prompt points to.
- [llms.txt](https://buoy.gg/llms.txt) indexes the docs, and [llms-full.txt](https://buoy.gg/llms-full.txt) has every page in one file.
- Add `.md` to any docs URL to get the page as Markdown.
- The [MCP server](./mcp) gives your agent tools to call against the running app.
- [Buoy Flows](./tools/flows) save how you do a job, step by step. Your agent follows them, and asks before it sends anything.

## Build your own tools

Register any React component as a [custom tool](./custom-tools), such as a feature-flag panel or an order-state switcher. It appears in the same menu as the built-in tools.

## Next steps

- [Quick Start](./quick-start): install Buoy and inspect your first request
- [Installation](./installation): packages, sign-in and troubleshooting
- [AI / MCP Server](./mcp): connect your coding agent
- [Custom Tools](./custom-tools): build a tool for your app
