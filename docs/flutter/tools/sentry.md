---
title: Sentry
seoTitle: "Flutter Sentry — see each envelope and the personal data in it"
id: flutter-tools-sentry
description: "See each Sentry envelope your Flutter app sends, what is in it, and any personal data it carries, with no Sentry account needed to look."
---

This tool shows what your app sends to Sentry. You see each batch and what is in it. Buoy also flags private data, like an email or a token.

To add it to the Buoy menu, call `registerBuoySentryTool()` before `runApp`. That also lets Buoy Desktop and the MCP see it. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_sentry" -->

## Hook it up

Add one line to your Sentry setup:

```dart
await SentryFlutter.init((options) {
  options.beforeSend = BuoySentry.instance.wrapBeforeSend(
      (event, hint) => event, toJson: (event) => event.toJson());
});
```

Do you have your own `beforeSend`? Put it in place of `(event, hint) => event`.

Buoy then sees each event your hook keeps. It reads what your hook gives back, so you see what Sentry gets. Buoy's hook gives back the same thing yours does. When yours says no, Buoy logs a drop. Buoy does not read that event. It keeps only the reason and a count.

Buoy does not import `sentry_flutter`. Your app only uses Sentry if you add it.

Do you send it your own way? Pass the raw bytes to `recordEnvelope(bytes)`. Zipped bytes are fine. Sentry zips them by default.

You can also put `SentryPanel()` on a debug screen.

To check your setup, pass your options in:

```dart
BuoySentry.instance.setConfig({
  'dsn': options.dsn,
  'release': options.release,
  'dist': options.dist,
  'tracesSampleRate': options.tracesSampleRate,
  'sendDefaultPii': options.sendDefaultPii,
}, isDev: kDebugMode);
```

## What you see

- How many batches, error events and items went out.
- A short line for each item, like `Exception: charge declined`.
- Each spot with private data, like an email, a card, a phone, a token or a place. Buoy shows where it is and a hidden bit, like `mia@…om`. It never keeps the value.
- Buoy hides secrets in the copy it keeps. A value under a key like `password`, `token` or `Authorization` shows as `[hidden by Buoy]`. So does a login token. The short line for each item is hidden the same way.
- Long text is cut short in the copy Buoy keeps. It keeps the last 500 batches.

There are four tabs:

- **Sent**: each batch, as above.
- **Cost**: a guess at a month of use, per plan. It needs 30 seconds of use first. It also lists what sends the most.
- **Dropped**: events that never left. It says why, like your hook said no or a rate cut it. Sentry's own count of lost events shows here too. One loss is not counted twice. It keeps the last 300.
- **Setup**: things to fix in your options. A missing DSN or a high trace rate are two of them.

## Desktop and the MCP

Desktop and the MCP get the same data as on React Native. They see:

- each batch and what is in it
- a guess at what Sentry may bill now, and for a month
- why events were dropped

`clearEnvelopes` clears the batches and the drops. Secrets stay hidden. A dropped event keeps only a reason and a count.

Two things work a bit differently. `status` says `searching` until you add the hook or the app records something. Then it says `attached`. `origin` is always `js`. That is because Flutter only sees the Dart side.

## Known gaps

- You add the hooks yourself.
- The cost view is a guess. Plan prices were last checked in Sep 2026.
