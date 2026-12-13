---
title: Assets
seoTitle: "Flutter Assets — list images, fonts and data your app ships"
id: flutter-tools-assets
description: "List every asset your Flutter app ships, with its scale variants, font family and size."
---

Assets lists the files your app ships, like images, fonts and data. It shows each file's scale variants and size.

To add it to the Buoy menu, call `registerBuoyAssetsTool()` before `runApp`. That also lets Buoy Desktop and the MCP see it. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_assets" -->

## Use it

Put `AssetsPanel()` on a debug screen. It reads the list when it opens. Or call it from code:

```dart
final records = await BuoyAssets.instance.scan();
await BuoyAssets.instance.measureSizes();
```

## What it shows

- One row per asset. `badge.png` with a `2.0x` copy is one row, `@1x @2x`.
- What kind it is: image, font, video, audio, data or other.
- The package it comes from, or "app".
- The font family, for font files.
- The size, once you tap **Measure sizes**.
- Buoy's own files are hidden. The top line says how many.

Tap a kind to show only that kind. After you measure, a list shows the size of each package, biggest first. In code, `groupSizes(by: 'kind')` or `groupSizes(by: 'package')` gives the same totals.

## Desktop and the MCP

Desktop and the MCP get real data from your app. The MCP uses `get_assets` and `asset_action`. They see:

- each asset in the app's list, with its kind, scales and folder
- sizes, after a measure or a rescan
- font families
- stats, and three checks: WebP, big GIFs and big fonts

They can scan, measure sizes and save a baseline to check against. The baseline lives in memory. It goes away when the app restarts.

Some parts are not in Flutter yet. Each asset's hash, width, height and uri stay empty. There is no bundle graph. So the MCP says it can't find unused assets. It does not call them unused. The checks for copies, scale gaps, oversize and bad scales stay empty too.

## Known gaps

- It can't tell which assets the app has used yet.
- Sizes are for the main file only, not each scale copy.
