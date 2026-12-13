---
title: Ask Buoy
seoTitle: "Ask Buoy in Flutter"
id: flutter-tools-ask-buoy
description: "Chat with Buoy inside your Flutter app. It reads live state through your Buoy tools, and you can undo most changes."
---

Ask Buoy is an AI chat inside your Flutter app.
It uses the Buoy tools you set up.
It can read app data, like web calls and storage.
It can also make changes, like a fake web call.
It needs Pro, Business or a trial.
It is in beta.

It runs on Buoy's hosted AI by default.
You can use your own model instead.

## Set up chat

Ask Buoy comes with the `BuoyDevTools` you already have.
You do not need to pass `askBuoy`.
Hosted AI needs `signIn`.

```dart
MaterialApp(
  builder: (context, child) => BuoyDevTools(
    signIn: const BuoySignIn(appId: 'com.example.app'),
    child: child ?? const SizedBox.shrink(),
  ),
)
```

To set options, pass `hostedAskBuoy(...)` as `askBuoy`.
It still uses Buoy's hosted AI.

```dart
BuoyDevTools(
  signIn: const BuoySignIn(appId: 'com.example.app'),
  askBuoy: hostedAskBuoy(
    policy: {'readOnly': true},
  ),
  child: child ?? const SizedBox.shrink(),
)
```

`readOnly` lets it look but not change things.
Remove it once you trust what it does.

It shows up in the dial as **ASK BUOY**.
Each person signs in with Buoy in your app first.
See [Sign in with Buoy](../../sign-in).

## What it can do

Chat can use these tools when you set them up:

- Network: read web calls, fake a reply, make a call fail.
- Storage: read and edit saved keys.
- Routes: read the screen stack and go to a route.
- Env, Console and Events: read values, logs and the timeline.
- Impersonate: see the app as one test user.
- Images and Perf Monitor: read image loads and app speed.
- Riverpod: read providers. It can't change them.
- The screen: read what's on it, tap buttons, type and flip switches. This needs no setup.

Each tool needs its own [setup](./network).
Image Overlay is not in the chat.

Try one safe ask first: *"List the installed tools."*
Nothing in the app should change.

## Changes and Undo

Normal changes run right away.
Big changes, like wiping storage, wait for your tap.
The changes bar at the top counts what changed.
Tap **Undo** to put most of it back.
A change it can't undo is marked **permanent**.

You can shrink the chat to watch your app.
It keeps working.
If it needs your tap, its icon gets a **!**.
A green dot means it is done.
A red dot means it failed.

To ask before every change, use this:

```dart
hostedAskBuoy(
  policy: {'requireApproval': ['write', 'destructive']},
)
```

## Pick a model

Hosted AI uses Claude first.
If Claude is down, Luna answers instead.
Pick Luna first in Ask Buoy's settings.
You can also pick it on buoy.gg, in the Ask Buoy tab.
The pick follows you to each device.

Settings also show your credits for the week.

## Send a short tool list

The AI gets the full tool list by default, like in React Native.
You can send a short list instead:

```dart
hostedAskBuoy(
  toolLayout: const ProviderToolLayout(layout: 'two-level'),
)
```

`AskBuoyConfig` takes `toolLayout` too.
Network, storage and console stay in full.
The AI finds the rest with `buoy_list_tools`, `buoy_describe_tool` and `buoy_call_tool`.

## Use your own model

Point Ask Buoy at your own server.
Pass an `AskBuoyConfig` with your `endpoint` and `model`.
Then the chat goes only to your server.

```dart
BuoyDevTools(
  askBuoy: AskBuoyConfig(
    endpoint: 'https://ai.acme.com/v1/messages',
    protocol: 'anthropic', // or 'openai'
    model: 'YOUR_MODEL_ID',
    policy: {'readOnly': true},
    headers: (meta) async => {
      'Authorization': 'Bearer ${await auth.getToken()}',
    },
  ),
  child: child ?? const SizedBox.shrink(),
)
```

`headers` runs before each web call, so short tokens work.
Your server must check the token and the user.
Keep your AI key on the server.

## What it saves

The chat is saved, so it comes back after a restart.
Tool results are not saved.
The undo list is saved, so Undo still works.
Turn saving off with `persistTranscript: false`.

The full rules on what each ask sends are in [Ask Buoy](../../tools/ask-buoy#what-it-sends-and-what-it-saves).
