<div align="center">

# @buoy-gg/mcp

Connect an MCP client to supported Buoy tools in a running app. Read captured state, invoke tool actions, and run configured benchmarks.

<a href="https://buoy.gg/buoy/latest/docs/mcp"><b>MCP guide</b></a> &nbsp;·&nbsp; <a href="https://buoy.gg">buoy.gg</a> &nbsp;·&nbsp; <a href="https://github.com/Buoy-gg/buoy">All tools</a>

[![npm version](https://img.shields.io/npm/v/@buoy-gg/mcp?style=flat-square&labelColor=10302a&color=2a9d78)](https://www.npmjs.com/package/@buoy-gg/mcp) [![npm downloads](https://img.shields.io/npm/dm/@buoy-gg/mcp?style=flat-square&labelColor=10302a&color=2a9d78&label=downloads%2Fmonth)](https://www.npmjs.com/package/@buoy-gg/mcp)

<a href="https://buoy.gg/buoy/latest/docs/mcp"><img src="https://raw.githubusercontent.com/Buoy-gg/buoy/main/.github/readme/tools/optimize.png" alt="Watch the buoy-optimize film on buoy.gg" width="640" /></a>

</div>

## Install

Sign in first. You can run this in any folder:

```bash
npx --package=@buoy-gg/core buoy login
```

Your browser opens buoy.gg. Click Allow. This signs in your computer. The MCP uses that sign-in, so it needs no key. Buoy Desktop and Buoy Web share it too. Sign out in any of them, and all of them sign out. Not signed in yet? The MCP opens the sign-in page for you the first time a tool needs it.

When Desktop is not open, the MCP gives dev tokens to dev builds. This works in sims, emulators, Android phones on USB and web dev servers on `localhost`. It runs `adb reverse` for USB phones and emulators too. Set `BUOY_ADB_REVERSE=0` to turn that off. Your test apps follow your computer's sign-in. Sign out, and they sign out within about 15 seconds. As a backup, the MCP reads a key from the env files in the folder it runs in. See [Sign in with Buoy](https://buoy.gg/buoy/latest/docs/sign-in).

Then set up the MCP:

```bash
npx -y @buoy-gg/mcp@latest init
```

Run it from your app's directory. It registers a `buoy` server in your MCP configs and adds the `buoy-optimize` skill. Your React Native app also needs `@buoy-gg/external-sync`. A free account gets the basic tools and Buoy Optimize, and Pro adds the full MCP. Restart your editor, open your app, and start with `list_devices`.

The [MCP guide](https://buoy.gg/buoy/latest/docs/mcp) covers setup, what it captures and its limits. New to Buoy? Start with the [Quick start](https://buoy.gg/buoy/latest/docs/quick-start).

## Buoy Web

Let your AI use the web in its own Chrome tabs. It's free and needs no account.

```bash
npx -y @buoy-gg/mcp@latest init --web
```

This adds a `buoy-web` server for all your projects. Then add the Buoy Web Chrome extension and restart your editor. It only uses tabs it opened. Call `close` to shut them when the task ends. It only types a password or card number that you set up for it as a secret. See the [Buoy Web guide](https://buoy.gg/buoy/latest/docs/buoy-web).


## Read screens

Use `native_inspect` to read a point without a tap.
Pass `pointX` and `pointY` in iOS Sim points.
Other hosts use pixels. On a real iPhone, this reads the app view.
The `x` and `y` fields still use screen fractions.

Use `screenshot_component` with `compareTo` to view a saved PNG
next to the live screen. The saved file comes first.
Use a full path, or start at the project root.
The saved file stays as it is.

## Do more in one call

`run_flow` can tap, type and swipe in one call.
A `swipe` step with `untilEnd: true` goes to the end of a list.
Pass `real: true` to make each tap a real touch.
`screen_recording` can take `steps`. It records them, then stops and saves.

## Test, then put it back

Use `test_session` to see what each step did.

For a PR, read the diff first. Pass `touches` to `start`, like `["saved data", "web calls"]`.
Buoy lists tests to try. Call `start` again to change your picks. Send the full list. Buoy keeps your notes.
With picks, `end` may pause twice. The second pause shows calls to try.
Try what fits. List what you skipped and why in `notTested`.
The third `end` skips all test tips.

- `start` notes how your app is now.
- `step` shows what the last step did, in time order. It shows web calls, saved keys, stores, screens and errors.
- `end` puts your app back, and then checks it.

While a session is open, the replies of `tap_element`, `run_flow`, `navigate` and `reload_app` show the same report.
`end` only turns off fakes that were added after `start`. Your own web call rules stay.
It can't undo a write that went to your server. It lists each one.
The notes are in `~/.buoy/test-sessions`, so a new chat can call `end` too.
Free apps see the screen, the web call list and the console. Pro adds the rest.

## Many sims at once

The `sim_farm_*` tools run many slim iOS sims and Android phones on one Mac. They make Buoy Optimize faster. Ask your agent:

```text
Use buoy optimize and the sim farm on our slow feed screen.
```

The agent finds as many ideas as it can and tests them all. Each idea gets its own sim. The agent checks how each one looks and how much memory it uses. Each app acts like a real phone (an iPhone SE, or a 3 GB Android phone), so an idea that uses too much memory is out. Then the best ideas are timed on one quiet sim. You can run the farm yourself too:

```bash
npx -y @buoy-gg/mcp@latest farm status
npx -y @buoy-gg/mcp@latest farm phone use off
```

See the [Sim Farm guide](https://buoy.gg/buoy/latest/docs/tools/sim-farm).

## Many Chromes at once

The `chrome_farm_*` tools run many slim Chromes on one computer. Each one runs your web app with its own storage and its own debugging address. Your tests and your agent can drive them all at once:

```bash
npx -y @buoy-gg/mcp@latest farm chrome up 8 --url http://localhost:3000
npx -y @buoy-gg/mcp@latest farm chrome run 8 --url http://localhost:3000 -- node my-test.mjs
```

See the [Chrome Farm guide](https://buoy.gg/buoy/latest/docs/tools/chrome-farm).

## The whole phone

Your agent can drive a whole test phone from your Mac. It can tap Apple's pop-ups, open Settings, unlock the phone and use other apps. It works with no Buoy app on the phone. Pair a phone once:

```bash
npx -y @buoy-gg/mcp@latest phone-pair <udid or serial>
```

See the [Phone Control guide](https://buoy.gg/buoy/latest/docs/tools/phone-control).

## Buoy Proof

Use `proof_sheet` to save a check in Buoy Desktop.
Set `runKind` to `review` to check a PR.
Use `pr` to make one from your branch.
Use `showSteps` on `proof_issue` or `proof_web` to pick the shots.
For a lost draft, type, leave, then come back.
Pass `[1, 2]` to show the first two steps.
Proof adds the last shot. Pass `[]` if that shot says it all.
See the [Proof guide](https://buoy.gg/buoy/latest/docs/tools/proof).

## Design review

The `design_review` tool puts each Figma frame next to the real app, one row per state. Your agent sends the board to buoy.gg. Your designer checks each row there and writes notes. Then your agent reads the notes and fixes them. `init` adds the `buoy-design-review` skill. Ask your agent:

```text
Make a design review for this ticket. The Figma link is <link>.
```

See the [Design Review guide](https://buoy.gg/buoy/latest/docs/tools/design-review).

## Native Profiler

Use `native_profile` to start, stop, or take a timed iOS Simulator or Android trace. Use `get_native_profile` to read it by ID. Start a trace, run a flow, then stop in a `finally` step. Needs a Buoy Pro app. iOS needs Xcode on macOS. Android needs adb on Mac or Linux. The report shows hot functions, hot threads, and busy spans. Each span names its source. RSS and frame counts stay unknown when absent. Under 30 frames means too few to judge. Samples cannot find sleeping hangs. [Read the guide](https://buoy.gg/buoy/latest/docs/tools/native-profiler).

## Memory checks

`memory_check` starts or stops a route loop. `get_memory_leaks` reads its report. Checks need Pro and a native dev build with `@buoy-gg/memory-leaks`. Clock is optional for timer counts. Routes needs a mounted `RouteTracker` for loops.

Start returns a `runId`. Poll for results. The report shows suspects, GC proof and byte growth. A suspect is a clue. An empty list without GC proof does not prove clean. See the [Memory Leaks guide](https://buoy.gg/buoy/latest/docs/tools/memory-leaks).

---

<sub>Part of <a href="https://buoy.gg">Buoy</a>, developer tools that live inside your app. Proprietary software. © Buoy LLC. <a href="https://buoy.gg/terms">Terms</a></sub>
