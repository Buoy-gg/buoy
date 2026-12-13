---
title: Lifecycle
seoTitle: "Flutter Lifecycle — deep link trail and app state log"
id: flutter-tools-lifecycle
description: "See each deep link that reached your Flutter app, how it came, and the screen it led to. Log app state changes and fake app events."
---

Lifecycle shows each link that reached your app and where it went. It also keeps a log of app state changes, like going to the background. And it can fake app events, like a phone call or low memory.

To add it to the Buoy menu, call `registerBuoyLifecycleTool()` before `runApp`. That also lets Buoy Desktop and the MCP see it. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_lifecycle" -->

## Set it up

Flutter has no built-in link feed, so you tell Buoy about links and screens:

```dart
final lc = BuoyLifecycle.instance..start(); // starts the state log

// From your link package (app_links, uni_links...):
lc.reportLink(initialLink, cold: true);  // the link that opened the app
lc.reportLink(link, cold: false);        // a link while the app runs

// When the screen changes (a router listener works):
lc.reportRoute('/pokemon/25', params: {'id': '25'});

// What your router reads out of a link (go_router shown):
lc.readLinkParams = (url) =>
    router.configuration.findMatch(Uri.parse(pathFor(url))).pathParameters;

// So Buoy can send a link the way a tap from outside would:
lc.onOpenLink = (url) => router.go(pathFor(url));
```

Then put `LifecyclePanel()` on a debug screen. Type a link and tap **Open link**.

## The link trail

Each link shows how it came:

- **Cold**: it opened the app.
- **Warm**: the app was already running.
- **Simulated**: Buoy sent it.

Then it shows where the app went. A warm link waits 3 seconds for a new screen. A cold link waits 10 seconds from app start. If no new screen shows, it says so. A newer link closes an older one that is still waiting. Buoy keeps the last 20.

Links are shown with their values taken out. Plain words stay. Ids, query values and the part after `#` show as "…". So do a name and password before `@`.

A plain word can be a value too, like `alice` in `/users/alice`. Pass the router's params, and Buoy hides it: `/users/…`.

## The state log

The log notes when the app comes to the front, goes inactive, hides or goes to the background. It also notes each link. It keeps the last 50 lines.

## Relaunch report

Does your app come back to the same screen after it is closed and opened again? Find out:

1. Tap **Get ready to relaunch**, or call `prepareRelaunch()`.
2. Close the app and open it again.
3. After the app settles (2.5 seconds), Buoy says if it came back to the same screen. If not, it says where it landed.

Set `onNavigate` (like `router.go`) and **Go back** takes you to the old screen. The report shows each screen with its values taken out.

## Fake app events

Buoy can fake what the phone does to your app. Desktop, the MCP and Ask Buoy can send these:

- Background: the app hides, then pauses. Pass a time, like `5s`, and it comes back by itself.
- Interrupt: the app goes inactive, like for a phone call.
- Return: the app comes back to the front.
- Memory warning: Flutter tells the app that memory is low. Flutter also clears its image cache.
- Back press, on Android only: Flutter asks your screens to go back. If none do, Buoy says so. It never closes the app.
- Color scheme: light, dark or system.
- Battery: the level, Low Power Mode and the charge state.
- Recipes: a few steps in a row, like "Run low on memory".

Your app hears each one the normal Flutter way. A `WidgetsBindingObserver` or an `AppLifecycleListener` gets each step. Nothing really stops. The next real event from the phone wins.

### Dark mode

Flutter can't change the phone's own look. So put `BuoyLifecycleTheme` above your app:

```dart
runApp(BuoyLifecycleTheme(
  child: MaterialApp(
    theme: ThemeData.light(),
    darkTheme: ThemeData.dark(),
    home: const HomeScreen(),
  ),
));
```

Now `ThemeMode.system` follows Buoy's fake scheme. You can also read `BuoyLifecycle.instance.platformBrightness`.

`BuoyLifecycleTheme` listens to `colorSchemeOverride` for you. If nothing listens to it, a scheme change gives an error. Only mode `js` works. Mode `native` gives an error.

### Battery

Flutter has no battery feed of its own. So read Buoy's fake battery where you read the real one:

```dart
final lc = BuoyLifecycle.instance;
lc.powerOverride.addListener(() {
  final fake = lc.powerOverride.value; // null: use the real battery
  if (fake != null) showBattery(fake.level, fake.lowPowerMode, fake.state);
});
```

With no listener, a battery change gives an error. Plugins like `battery_plus` still give the real values.

### Skip the wait

Two recipes move the app clock so you don't wait: "Come back in 31 minutes" and "Come back the next morning". They need the Clock tool, `buoy_clock`. The error names `@buoy-gg/clock`, which is its React Native name. You can also set `BuoyLifecycle.instance.clockShift` yourself.

### Relaunch

The app can't close and open itself. Set `onRelaunch` to rebuild your app, like with a restart widget. Then `relaunch` saves the screen and rebuilds. Then it checks where the app lands.

With no `onRelaunch`, the app does not relaunch. The MCP says the app has no relaunch hook yet. Then use `lifecycle_action` with `real: true`.

### The chip

A small chip floats on the screen while a fake event is on. It shows what Buoy fakes. While the app is away, it shows a timer and a **Return** button. At other times it has a **Stop** button. Stop ends every fake event.

`registerBuoyLifecycleTool()` turns the chip on. To hide it, send `lifecycle_action settings` with `showChip: false`. Or set `BuoyLifecycle.instance.showChip = false`. This is not saved when the app closes.

In a fake trip away, Flutter stops drawing. So the chip asks Flutter to draw for a short time. That way you can see it and tap Return.

### Reports

Each fake event makes a report with its name. Flutter can't yet show what the app did after it. A back press notes if a screen took it.

## Desktop and the MCP

Desktop and the MCP get real data from your app. The MCP uses `get_lifecycle` and `lifecycle_action`. They see:

- the app state, like in front or in the background
- the platform
- the link trail, with values hidden
- the state log
- the relaunch report
- each fake event and its report

They can send every fake event above. They can also open a link and get ready for a relaunch.

## Known gaps

- You report links and screens yourself.
- Your router does not read the link here, so Buoy can't say which screen it should open.
- Reports don't list what the app did after a fake event.
- You can't set how long a report waits. Reports don't collect events yet, so a report window gives an error.
- The Lifecycle panel on the phone has no buttons for fake events yet. Use Desktop, the MCP or Ask Buoy.
