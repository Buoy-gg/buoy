---
title: Sim Farm
seoTitle: "Sim Farm — try many speed fixes at once on iOS simulators and Android emulators with Buoy Optimize"
id: tools-sim-farm
description: "Run Buoy Optimize on many slim iOS simulators or Android emulators at once. Your AI agent gives each speed idea its own sim, checks looks and memory on all of them, then times the best on one quiet sim."
---

The Sim Farm runs many slim iOS sims and Android phones on one computer. Use it to split slow test suites across many phones, or to test many speed ideas at once with [Buoy Optimize](../optimize). It is free with a Buoy account.

<!-- ::tool-film id="sim-farm" -->

## How it works with Buoy Optimize

Name the slow screen or component. Ask your agent:

```text
Use buoy optimize and the sim farm on our slow feed screen.
```

That's all you need to say. You don't pick how many ideas. The skill tells the agent to find as many as it can and test them all. Then it goes like this:

1. **Ideas.** The agent writes down every way it can think of to make it faster. That's at least 20 ideas.
2. **Build.** It builds the most likely ones first. Each one is its own version of the screen.
3. **Look.** The farm gives each idea its own sim. The agent opens each idea and takes a picture. An idea that crashes or draws the wrong thing is out.
4. **Memory.** Each sim acts like a real phone: an iPhone SE, or a 3 GB Android phone. An idea that uses more memory than the phone allows is out too. On a plain sim, you'd never see it.
5. **Speed.** The ideas that are left get timed on one quiet sim. The agent holds a lock, so no other test runs then. It times the old code in every batch too. If the Mac got too busy, the farm marks the run unfair, and the agent runs it again.
6. **Again.** The agent keeps what was faster and still looks right. It mixes the best ideas, builds new ones and tests again. It keeps going until it can't make it faster, or your time runs out.

Why only one sim for speed? All sims share the Mac's CPU. Ten sims timed at once would slow each other down. So many sims check looks and memory, and one sim checks speed.

You can watch it all in Buoy Desktop. Its **Sims** panel shows each sim live, with the idea on it and how it's going.

More prompts to try:

```text
Use buoy optimize and the sim farm on our slow map screen.
Use buoy optimize and the sim farm on the PriceChart component.
Use buoy optimize and the sim farm on the chat screen. Stop after 30 minutes.
```

## Start

1. Set up the [Buoy MCP](../mcp) in your editor. Run `npx -y @buoy-gg/mcp@latest init` in your app's folder. It adds the `buoy-sim-farm` and `buoy-optimize` skills.
2. Add [Bench](./perf-monitor) (`@buoy-gg/perf-monitor`) to your app. Optimize uses it to time each idea.
3. Build your app as a development build: for the iOS simulator (the farm needs the `.app` file), or for Android (a debug `.apk`, see [Android](#android)).
4. Ask your agent to use buoy optimize and the sim farm on your slow screen or component.

The agent makes a template sim with your app on it. It takes the sims it needs and gives them back when it's done.

For iOS, you need a Mac with Xcode and an iOS sim runtime. For Android, you need the Android tools (see [Android](#android)). Buoy Desktop is not needed, but it lets you watch.

## Why slim iOS sims

A normal sim uses about 5 GB of memory. Most Macs can only run a few at a time. That's too few to try many ideas.

Farm sims are slim. Each one turns off phone services a test doesn't need. On our test Mac, that changed a lot:

| | Normal sim | Slim sim |
|---|---|---|
| Memory | 4.7 to 5.8 GB | 1.4 to 1.6 GB |
| Programs running | 210 to 257 | 77 to 84 |
| Start time | 39 s | 12 s |

Each new sim is a copy of the template, made in about 4 s. Ten slim sims started at once took 94 s and used 15.4 GB in all.

## What slim turns off

Slim sims have no push, purchases (StoreKit), app links, widgets or Spotlight. The Contacts, Photos and Calendar pickers may act odd. If your test needs one of these, the agent can make a normal ("stock") template instead.

The farm never touches a sim it didn't make. Your own sims stay as they are.

## How many sims fit

It depends on your Mac's free memory and disk space. The farm checks both before it makes a sim. It keeps room free for the Mac, so small Macs get sims too. `sim_farm_status` says how many more will fit.

Sims share the Mac's CPU. Many sims can sit open, but only a few can work hard at the same time. Each busy one slows the rest.

## Fair speed tests

A busy Mac can make a good fix look slow. So a speed test on the farm holds a lock while it runs. The farm watches the Mac the whole time. It marks a run as unfair if the Mac got hot, ran low on memory or had too few free cores. The agent runs those again and doesn't rank on them.

Farm numbers come from a slim sim on your Mac. Check the winner on a real phone before you ship it.

## Every iOS app acts like a real iPhone

A sim app is a Mac program, so it sees all of the Mac's memory. In our test, one app grew to 20 GB. A real iPhone SE closes an app at about 2.1 GB.

For Optimize, that hides a big problem. An idea can be fast because it keeps everything in memory. On a sim it looks great. On a real phone, the app gets closed.

So the farm starts each app as an iPhone SE (2nd generation):

- The app sees the phone's memory (2,957 MB) and 6 cores.
- It gets a memory warning near where the phone would warn (1,707 MB).
- Past the phone's limit (2,098 MB), it keeps running, and the farm notes that a real phone would have closed it. `sim_farm_status` shows the app's peak memory and `overLimit: true`.
- At a safety cap, the farm closes the app. The cap is the limit plus 1 GB, and never less than 3 GB. This stops one app from eating your Mac's memory.

We checked these numbers on a real iPhone SE. A test app grew until the phone closed it, and the sim matched. Real apps on the sim read 35 to 70 MB higher than on the phone. The point where the phone first warns can move a lot between runs.

The profile never stops a launch. If it can't load, the app starts as a plain sim app, and `sim_farm_status` says why.

## What works where

| OS | iOS sims | Android phones | Notes |
|---|---|---|---|
| macOS (Apple Silicon and Intel) | Yes (needs Xcode) | Yes (Apple Metal GPU) | Use macOS 27+ for iOS 26.5 sims; use iOS 26.3 on macOS 26 |
| Windows 10 and Windows 11 | No | Yes (WHPX or AEHD, shared `ram.img`) | Needs Windows Hypervisor Platform or AEHD |
| Linux | No | Yes (KVM, shared `ram.img`) | Auto software drawing on headless servers with no GPU |

## Run tests on many sims

You do not need Optimize to use the farm. Ask your agent to split a slow test suite across many phones:

```text
Use the buoy sim farm to run our e2e tests across 8 Android phones.
```

The `buoy-sim-farm` skill tells the agent how to queue test files, give each worker its own sim id or Android serial, retry flakes, and close every phone when done.

## Android

<!-- ::tool-film id="sim-farm-android" -->

The farm runs Android on Mac, Windows, and Linux. Ask your agent the same way:

```text
Use buoy optimize and the sim farm on our slow feed screen on Android.
```

The agent makes a template from your app's `.apk`. The template boots a slim Android phone once. It installs your app and saves the phone. Each copy then starts from that save in about 1 to 2 s, with your app ready. A copy drops its changes when it closes, so every run starts clean.

- **Phone presets.** Pick the phone size that fits the job:
  - `android-3gb` (default): a real 3 GB low-end phone for speed and memory tests.
  - `android-slim-1536` (or `slim`): 1.5 GB RAM, 2 cores, 30 Hz screen. Great for running tests on many copies.
  - `android-slim-1024` (or `ultra-slim`): 1 GB RAM, 2 cores, 540x960, 30 Hz screen. Packs many light copies.
  - `android-slim-360` (or `compact`): 1 GB RAM, 2 cores, 360x800 at 160 dpi, 30 Hz screen. Keeps the normal app layout with the fewest pixels and fastest shots (tested up to 68 smooth live copies on a 128 GB Mac). Never time fps on slim presets because their 30 Hz screen caps frame rate.
- **Pause and wake.** Call `farm android pause --all` (or `sim_farm_action` `pause`) to freeze idle copies at near-zero CPU. Wake them in under a second with `resume`.
- **GPU.** Copies use your computer's GPU when present, and fall back to software drawing on headless Linux or Windows hosts with no GPU.
- **Shared memory on Windows and Linux.** Copies share one copy-on-write `ram.img` file so each copy uses about 1 GB of real RAM.
- **Your other tools.** The farm runs its own adb server (port 5137), so `adb kill-server` in another tool can't drop a copy. Android Studio doesn't list them.

First, get the Android tools once. The farm can use Android Studio's SDK, or download its own (about 1.2 GB). Without Android Studio, this shows Google's license and the line to accept it:

```bash
npx -y @buoy-gg/mcp@latest farm android setup
```

Then you can also run copies yourself:

```bash
npx -y @buoy-gg/mcp@latest farm android template --apk app-debug.apk --phone android-slim-1536 --reverse 8081:8081
npx -y @buoy-gg/mcp@latest farm android up 4      # four copies in a few seconds
npx -y @buoy-gg/mcp@latest farm android pause --all
npx -y @buoy-gg/mcp@latest farm android resume --all
npx -y @buoy-gg/mcp@latest farm android list
npx -y @buoy-gg/mcp@latest farm android down --all
```

`--reverse 8081:8081` links each copy to Metro, so a dev build loads its JS.

## Farm commands

You can run these yourself in a terminal:

```bash
npx -y @buoy-gg/mcp@latest farm status        # sims, memory and what's in use
npx -y @buoy-gg/mcp@latest farm phone list    # phones a sim can act like
npx -y @buoy-gg/mcp@latest farm phone use off # start apps as plain sim apps
npx -y @buoy-gg/mcp@latest farm phone measure # read the iPhone plugged into this Mac
npx -y @buoy-gg/mcp@latest farm doctor        # check Xcode, disk and memory
npx -y @buoy-gg/mcp@latest farm stop          # stop the farm and turn off free sims
```

To close apps at the phone's limit, like a real phone does, run `farm settings phoneOnLimit=kill`. A new phone setting counts the next time the farm starts an app.

## Measure your own phone

`farm phone measure` reads the iPhone plugged into your Mac. It puts a tiny app on the phone for a few seconds. The app reads the phone's memory, cores and app limit. Then the farm removes it and saves the phone. Use it with `farm phone use <id>`.

The phone must be unlocked and trust your Mac. The tiny app needs a paid Apple Developer team. Free Apple accounts can't install it.

## Limits

- iOS sims need a Mac with Xcode. Android copies run on macOS, Windows 10/11, and Linux.
- Buoy Desktop shows pictures of Android copies, but they have no window to open.
- The farm reads each copy's Buoy id from a debug build. A release build can join Buoy, but the farm can't tell which copy runs it.
- Slim Android presets (`android-slim-1536`, `android-slim-1024`, `android-slim-360`) turn off GPS and cap refresh at 30 Hz. Use `android-3gb` for speed or GPS tests.
- The phone profile doesn't make the app slower. Speed still comes from your computer.
- Web views in your app run in their own process, and the phone profile doesn't cover them.
- Compare fixes inside one run. Numbers from an older run may not match.

## From an agent

| Tool | What it does |
|---|---|
| `sim_farm_status` | Host OS and warnings, sims, free memory and disk, room per preset, what's in use |
| `sim_farm_setup` | Makes a template from your `.app` or `.apk` (auto-picks iOS runtime; supports slim Android presets), or resizes iOS pool |
| `sim_farm_acquire` | Takes sims or Android copies for a run, with a goal, labels, targeting hints, and cleanup reminder |
| `sim_farm_action` | Resets, rebuilds, launches, opens a URL, takes a picture, installs an `.apk`, or pauses/resumes Android copies |
| `sim_farm_lock` | Holds the speed-test lock (`perf-slot`) |
| `sim_farm_report` | Sends a short note and test counts you can read in Desktop |
| `sim_farm_extend` | Asks for more time on a run |
| `sim_farm_release` | Gives sims back inside a run |
| `sim_farm_finish` | Ends a run with a result and closes/frees all held sims |

The `buoy-sim-farm` and `buoy-optimize` skills tell the agent when to use each tool.
