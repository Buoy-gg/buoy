---
title: Location
seoTitle: "Flutter Location — fake a place, weak signal or location off"
id: flutter-tools-location
description: "Give your Flutter app a fake location. Pin a place, make the signal weak, or turn location off, without moving."
---

Location gives your app a fake place to be. You can also make the signal weak or turn location off. You don't have to move.

To add it to the Buoy menu, call `registerBuoyLocationTool()` before `runApp`. That also lets Buoy Desktop and the MCP see and change it. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_location" -->

## Ask through Buoy

Read the position through Buoy. Pass your real GPS call, so Buoy can hand off when nothing is faked:

```dart
final loc = BuoyLocation.instance;
try {
  final fix = await loc.currentPosition(real: readRealGps);
} on LocationUnavailable catch (e) {
  // e.reason is "servicesOff" or "noSignal"
}

loc.watch(real: realGpsStream).listen(onFix, onError: onError);
```

Then put `LocationPanel()` on a debug screen.

## What you can fake

- **A place**: pick one of the built-in places, or paste "48.8584, 2.2945" or a maps link.
- **Null Island** is at 0, 0. It finds code that treats 0 as "no location".
- **Signal**: Good, Weak (±65 m with drift), No signal, or Off.
- **Approximate**: the place snaps to a grid a few km wide, like coarse location.
- **A route**: Walk, Run, City Drive, Highway, Tunnel or Block Loop, starting where you are. The fix moves along it with a heading and speed. You can pause it. The Tunnel loses the signal for 600 m.

With No signal or Off, the call fails even if the app uses the real GPS. Your fake stays after a restart. **Use Real Location** clears it.

## Desktop and the MCP

Desktop and the MCP use the same tool as React Native, with all 18 actions. They get real data:

- the fake place
- the route, and how far along it is
- the signal and services switches
- the fix your app gets now

They can stop a route, jump along it and change its speed. They can tune the signal too. Your real GPS spot is never sent.

Some parts are empty for now. These are permission, watches, geofences, the log and app places. Geofence actions give a clear error.

## Known gaps

- No custom routes in the panel yet. In code, pass your own `Route` to `startRoute`.
- No geofences yet.
- Your app must ask through Buoy. Buoy can't see calls to other plugins.
