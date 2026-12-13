<div align="center">

# @buoy-gg/perf-monitor

Measure available frame-rate, CPU and memory metrics on a device. Record comparable runs to investigate performance changes.

<a href="https://buoy.gg/buoy/latest/docs/tools/perf-monitor"><b>Bench guide</b></a> &nbsp;·&nbsp; <a href="https://buoy.gg">buoy.gg</a> &nbsp;·&nbsp; <a href="https://github.com/Buoy-gg/buoy">All tools</a>

[![npm version](https://img.shields.io/npm/v/@buoy-gg/perf-monitor?style=flat-square&labelColor=10302a&color=2a9d78)](https://www.npmjs.com/package/@buoy-gg/perf-monitor) [![npm downloads](https://img.shields.io/npm/dm/@buoy-gg/perf-monitor?style=flat-square&labelColor=10302a&color=2a9d78&label=downloads%2Fmonth)](https://www.npmjs.com/package/@buoy-gg/perf-monitor)

<a href="https://buoy.gg/buoy/latest/docs/tools/perf-monitor"><img src="https://raw.githubusercontent.com/Buoy-gg/buoy/main/.github/readme/tools/bench.png" alt="Watch the Bench film on buoy.gg" width="640" /></a>

</div>

Capacitor / Ionic (Beta) uses this package through `/web`.
See the [setup guide](https://buoy.gg/buoy/latest/docs/capacitor) for steps and limits.

## Install

```bash
npm install @buoy-gg/core @buoy-gg/perf-monitor react-native-reanimated react-native-worklets react-native-performance-toolkit react-native-nitro-modules
```

Bench appears in the menu with a live HUD and a recorder. On web it runs without the native modules.

The [Bench guide](https://buoy.gg/buoy/latest/docs/tools/perf-monitor) covers setup, what it captures and its limits. New to Buoy? Start with the [Quick start](https://buoy.gg/buoy/latest/docs/quick-start).

## Web

Web case fields fit side by side on small screens.
Live numbers fit their text and leave room for hints.
On web, Bench leaves its own views out of render counts.
Capacitor apps can copy and paste case lists.
Install `@capacitor/clipboard`, then run `npx cap sync`.
Bench uses that plugin when it is present.

## Counts from other tools

Scene sends render counts to this panel. Counts are not bytes. Fields with no data show as unknown.

Other tools can use `registerPerfSeries(source)`. Call `update(rows)` with `id`, `label`, `value`, and `unit` for each row. A row can have a `note` too. Updates are sent at most four times per second. Each source has at most 32 rows. Call `dispose()` when the source stops.

---

<sub>Part of <a href="https://buoy.gg">Buoy</a>, developer tools that live inside your app. Proprietary software. © Buoy LLC. <a href="https://buoy.gg/terms">Terms</a></sub>
