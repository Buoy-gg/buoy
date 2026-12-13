---
title: Time Machine
seoTitle: "Time Machine for .NET MAUI"
id: maui-tools-time-machine
description: "Save your MAUI app's state as a restore point. Put it back with one tap."
---

Save how your app is right now.
Later, put it back with one tap.
So you can test the same spot again and again.

## Set up

Add this call beside `UseBuoy` in your app setup.
Builder calls must come before `builder.Build()`.
They use `using Buoy.Maui;`.
Keep Buoy code in [Debug guards](../release-builds).

```text
builder.UseBuoyTimeMachine();
```

## What it saves

Each part of your app it can save is a source.

- **Storage** saves your Preferences keys.
  It also saves the SecureStorage keys you added to Buoy.
  This needs [Storage](./storage) set up.
- **Route** saves the screen you were on.
  This needs [Routes](./routes) set up with a Shell.
- **Your own data** can be a source too.
  See the last part of this page.

Buoy never saves its own keys.
So a restore point never holds another one.

Each source has a switch in the list.
Turn one off, and Time Machine leaves it alone.
It is not saved, and it is not put back.

## Save a restore point

Type a name and tap **Capture**.
With no name, Buoy names it for you.
It uses the screen and the time.

Restore points stay saved after the app closes.
The free plan keeps 1 restore point.
Pro keeps as many as you want.

## Put it back

Tap **Restore** on a row.
Your data comes back.
The app also goes back to the saved screen.
Then the tool gets out of the way.

If a source could not come back, a card tells you why.

Swipe a row to see more:

- **Bar** puts it on the action bar.
- **Dup** makes a copy.
- **Delete** removes it.
  You get 8 seconds to undo.

## Look before you restore

Tap a row to see what would change.
Each source shows how many items differ.
Open one to see each item, old and new.
Tap an item to see the full change.

Uncheck an item to leave it alone.
Buoy saves your choice on the restore point.
So every later restore skips it too.

You can also rename the point here.
And you can turn off the trip back to its screen.

## The action bar

Tap **Action bar** at the top.
A small bar floats over your app.
It holds one restore point.

- Tap **Restore** to put it back.
- **Undo** shows for 10 seconds after.
  It puts back what you had just before.
- Tap **+** to save a new point and use it.
- Tap the arrow to pick a different one.

The arrow also has a switch.
Turn it on to reload the app after each restore.
Use it for screens that read saved data only once.

## Start over

**Wipe All App State** deletes your app's saved keys.
Then the app reloads, like a fresh install.
Your restore points stay.

## Reload the app

**Reload app** builds your main page again.
Your saved data shows up fresh.
Data in your own objects does not reset.
To change what a reload does, set `Reload`.

```text
builder.UseBuoyTimeMachine(options =>
    options.Reload = () => RestartMyAppAsync());
```

## Test old data

Did a new build break data from an old one?
The old-data test can show you what changed.

1. Run the old build and capture a restore point.
2. Run the new build. Tap that point to open it.
3. Under **Restore**, tap **Test old data**.
4. Buoy asks **Test old data?** Tap **Load & reload**.

This replaces your app's data with the point, like Restore.
Only Storage loads from the point.
Items you unchecked are left out of the test.

Then the app reloads, and your new code runs.
Buoy waits up to 15 seconds for the data to stop changing.

A card at the top of the list shows the result.
Each store gets a line of counts, like "1 added, 2 changed".
Below that it lists up to 4 key names.
The card never shows the value of a key.
Tap the **x** on the card to close it.

Other stores show how they rebuilt from the old Storage.

The test needs Storage on in the list of sources.
The point must have saved Storage too.
If one is missing, the card says why.

Some builds can't reload on their own.
Then the card asks you to reload by hand.
Do it within 2 minutes to finish the test.

The full report stays in memory only.
Buoy saves a copy that has no values.
After a restart, that copy shows one more time.

### Desktop and the MCP

Desktop and the MCP run the test with three actions.

- `migrationTest` starts it. Pass the point's `id`.
  You can also pass `settleMs`, `maxWaitMs`, `excludeKeys` and `restoreRoute`.
  It replies with the restore outcome and a `bootedAt` time.
- `migrationResult` gives the state and the report.
  Ask again until it sends a new `bootedAt`.
  Pass `waitMs` to wait for a check still running.
- `migrationDismiss` closes the card.

This report can hold values.
Some keys have names like "token" or "password."
Buoy hides the values of those keys.
It also hides any value that looks like a token.

## Save your own data

Data that only lives in memory needs its own source.
Make a class with `IStateSnapshotSource`.
It saves your data as JSON and puts it back.
Then add it once, when the app starts.

```text
using Buoy.Core.TimeMachine;

StateSnapshotRegistry.Register(new CartSource());
```

Your source shows up in the list like the others.

See [all MAUI tools](../tools).
