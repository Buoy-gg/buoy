---
title: Clock
seoTitle: "Flutter Fake Clock — freeze, jump and reset app time"
id: flutter-tools-clock
description: "A fake clock for Flutter apps. Freeze the time, jump ahead a day, speed it up, and go back to real time, without changing the phone's clock."
---

Clock gives your Flutter app a fake time. You can stop the time, jump ahead, or speed it up. The phone's own clock does not change.

Call `registerBuoyClockTool()`, and Buoy Desktop and the MCP can read and change the clock too. The MCP uses `get_clock` and `clock_action`.

## Installation

<!-- ::pub package="buoy_clock" -->

## Read the time

Dart can't swap out `DateTime.now()` for the whole app. So read the time from Buoy where it matters:

```dart
import 'package:buoy_clock/buoy_clock.dart';

final now = buoyNow(); // same as BuoyClock.instance.now()
```

With nothing changed, `buoyNow()` is the real time.

Do you use `package:clock`? Point it at Buoy:

```dart
withClock(Clock(() => BuoyClock.instance.now()), () => runApp(const App()));
```

## Change the time

```dart
final clock = BuoyClock.instance;

clock.freeze();                 // stop the time where it is
clock.freeze(DateTime(2026, 12, 31, 23, 59, 50)); // stop at a set time
clock.jump('+1d');              // move ahead one day ("-2h30m", "90s" work too)
clock.jump(const Duration(hours: 3));
clock.setTime(DateTime(2030, 1, 1));  // go to a time and keep running
clock.setRate(60);              // one real second is one fake minute
clock.resume();                 // start a stopped clock again
clock.reset();                  // back to the real time
```

A stopped clock stays stopped when you jump. `reset()` also clears the speed.

## Show the controls

`BuoyClockPanel` puts the Clock controls on any screen. It shows the app's time and how far off it is. It has Jump ahead, Freeze, Speed and Use Real Time.

You can also type a time, like `2026-12-31 23:59`, or a move, like `+3d`. Tap **Set**. Three buttons go to just before midnight, the month's end or the new year. You land 10 seconds early, so you can watch the change.

```dart
const BuoyClockPanel()
```

Place it on a debug screen of your own. Or call `registerBuoyClockTool()` before `runApp` to add it to the Buoy menu.

## Timers that a jump can fire

A jump does not run your normal Dart timers. Make the timer with Buoy when a jump should count. A sign-out timer is a good use:

```dart
BuoyClock.instance.timer(const Duration(hours: 1), signOut);
BuoyClock.instance.periodic(const Duration(minutes: 5), (_) => refresh());
```

Jump ahead an hour, and `signOut` runs right away, once. Timers still run on real time too. A stopped clock does not stop them. To move the time without running them, use `jump('+1h', fireTimers: false)`.

## Redraw on change

`BuoyClock` is a `ChangeNotifier`. Listen to it to redraw when the time is changed. It does not tick by itself, so use your own timer to show a running clock.

```dart
ListenableBuilder(
  listenable: BuoyClock.instance,
  builder: (context, _) => Text('${buoyNow()}'),
)
```

## Known gaps

- Desktop and the MCP can't run token checks yet. Flutter doesn't read sign-in tokens.
- They can't keep the time after a restart or show the clock chip. Asking for those gives an error.
- Plain `Timer` and `Future.delayed` don't jump. Use `BuoyClock.instance.timer`.
- The fake time is not kept after the app restarts.
