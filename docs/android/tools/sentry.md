---
title: Sentry
seoTitle: "Sentry for Android"
id: android-tools-sentry
description: "See what your Android app sends to Sentry, what it may cost and what it dropped."
---

See each envelope your app sends to Sentry.
See what it costs, and why an event went missing.

## Set up

Add the `buoy-sentry` module to your app.
Then call `BuoySentry.register()` once when the app starts.
Put it next to `Buoy.start`.

```kotlin
Buoy.start(this)
BuoySentry.register()
```

Next, hook Buoy into Sentry's init callback.
Set your own `beforeSend` first, then call Buoy last.

```kotlin
SentryAndroid.init(this) { options ->
    options.dsn = "your dsn"
    options.beforeSend = yourCallback
    BuoySentryHook.install(options)
}
```

Buoy does not add the Sentry SDK to your app.
Your app brings its own Sentry SDK, version 7 or newer.

Do envelopes reach you some other way?
Pass their raw bytes to `BuoySentry.record(bytes)`.
Zipped (gzip) bytes work too.

## The panel

Open SENTRY in the Buoy menu.
It has four tabs: Feed, Cost, Drops and Audit.

### Feed

The top card counts envelopes, events and drops.
User feedback does not count as an event.
A pill shows how Buoy is doing:

- **Attached**: Buoy is hooked in and watching.
- **Searching…**: Buoy is waiting for `BuoySentryHook.install`.
- **SDK not found**: your app has no Sentry SDK.
- **No client**: the SDK is there, but no hook came after 30 seconds.

Below the card, each envelope gets one row, newest first.
A row shows the time, the item types and a short line.
Tap Clear to empty the list.

### Cost

This tab guesses what Sentry will bill you.
Pick a plan at the top: Developer (free), Team or Business.
Each card shows one thing Sentry bills for.
That is errors, spans, replays, logs and attachments.
After about 30 seconds of use, it guesses a month.
The bar fills up as you get close to the plan's limit.
At the bottom, it lists what costs the most.

### Drops

This tab shows events that never reached Sentry.
Each one says why.
For example, your `beforeSend` returned `null`.
Or a sample rate threw it away.
Tap a row to read what the reason means.

### Audit

This tab checks your Sentry settings.
It looks for things that cost too much or leak data.
For example, a trace rate of 1.0, or `sendDefaultPii` turned on.

It also looks for personal data in what your app sent.
That is emails, login tokens, card numbers, phone numbers and places.
It shows where it found each one, like `user.email`.
It never shows the whole value.
You see a short piece, like `ada.…rg`.
It checks the 20 newest envelopes.

### Desktop and the MCP

Desktop and the MCP see the same data as from React Native.
The MCP tools are `get_sentry_envelopes`, `get_sentry_cost` and `get_sentry_drops`.
The cost guess counts each span on its own.
This is a guess from one run.
Your Sentry bill is the real number.

## How it works

Buoy reads each envelope just before the SDK sends it.
The SDK still sends the same envelope.
Buoy does not change what Sentry gets.

Buoy hides secrets in the copy it keeps.
A `password`, `apiKey` or `Authorization` value shows as `[hidden by Buoy]`.
So does a login token.
The short line for each item hides them too.
Emails stay as they are.

Buoy also wraps your `beforeSend` and `beforeSendTransaction`.
It notes when they return `null`.
Your callback's answer always goes through as it was.
When yours returns `null`, Buoy does not read that event.
It keeps only the reason and a count.

Buoy keeps the last 500 envelopes and the last 300 drops.
The list starts fresh each time the app starts.

## What it can't see

- Buoy only sees envelopes sent after `install` runs.
- The Audit tab checks the settings Sentry lets Buoy read.
  It can't always read every setting.

See [all Android tools](../tools).
