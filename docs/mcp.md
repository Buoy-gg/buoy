---
title: AI / MCP Server
seoTitle: "React Native MCP Server — let AI agents debug your app"
id: mcp
description: "Let AI agents like Claude Code and Cursor read your React Native or Flutter app's live network, state, and storage — and take actions — via the Buoy MCP server."
---

Drive your Buoy dev tools from an AI coding assistant. The Buoy MCP server lets Claude Code, Cursor, and other MCP clients read your app's live runtime — network requests, storage, routes, console, and framework state — and take actions against your running app.

Works with React Native, web, Flutter, Swift, Android and .NET MAUI apps on the same broker. Some features below work only in React Native. Each one says so.

Want your AI to use websites in Chrome instead? That's [Buoy Web](./buoy-web). It comes in the same package. Set it up with `npx -y @buoy-gg/mcp@latest init --web`. It's free and needs no account.

<!-- ::mcp-showcase -->

## Requirements

- **A Buoy account**, signed in on this computer. Run `buoy login` once, or sign in to Buoy Desktop. If not, the MCP opens the sign-in page for you when it needs it. Then apps get Buoy from the MCP by themselves. That works in sims, emulators, Android phones on USB and web pages on `localhost`. Free works. Pro unlocks every tool (see [Free and Pro](#free-and-pro)). Device discovery is still subject to broker admission.
- **Node.js 18+** on the machine running your editor.
- **A running app** with Buoy devtools open on a device, simulator or browser. It can be React Native, web, Flutter, Swift, Android or MAUI.
- **macOS + Xcode, or adb** — only for tools that work the simulator or phone from your computer: screenshots, real touches and app control. iOS needs Xcode. Android needs adb. Camera and TV input have their own needs; check their tool pages.

## Free and Pro

A free account gets the basic MCP. Your AI can use the app the way a person does:

- Read the screen: `describe_screen`, `native_inspect`
- Tap, swipe and type: `tap_element`, `native_tap`, `native_swipe`, `native_type`, `native_pinch`
- Run steps in a row: `run_flow`. Turn saved steps into a Maestro test: `export_flow`
- Take pictures and videos: `screenshot_component`, `screen_recording`
- Work the device: `device_control`, `reload_app`, `navigate`, `get_routes`
- Read a whole test phone: `phone_driver` (see [Phone Control](./tools/phone-control))
- Read logs: `get_console`
- See web calls: `get_network_requests` (the list, not the bodies)
- Get a quick summary: `get_triage` (storage key names, not values)
- Test the app and leave it as it was: `test_session`. `start` notes how the app is. After that, each tap tells your AI what it did. `end` turns off your AI's fakes and puts the app back. It then says what it could not undo. Did a chat leave an old test open? `discard` drops it and leaves your app as it is now. Saved data, stores and fakes need Pro. See [Test a PR](#test-a-pr).
- Find out why Buoy itself is not working: `buoy_doctor`. It reads the Desktop log and versions, and works even before you sign in. In Buoy Desktop, **Report a problem** copies a prompt that asks your AI to run it.

Free also gets [Buoy Optimize](./optimize), with no cap on speed tests or sims. Free shows what is faster. Pro shows why.

- Speed tests: `run_benchmark_batch`, `get_batch_report`, `compare_reports`, `get_benchmark_settings` and the other Bench tools
- Web speed tests: `run_web_benchmark`, `find_web_ceiling`, `screenshot_web_variants`
- The [Sim Farm](./tools/sim-farm): every `sim_farm_*` tool
- The [Chrome Farm](./tools/chrome-farm): every `chrome_farm_*` tool
- [Buoy Lighthouse](./tools/lighthouse): every `lighthouse_*` tool
- JS thread totals: `get_js_thread_top` gives busy % and freezes

Free results have fps, CPU, memory, jank, frame gaps, time totals and render totals. They leave out the names: which components re-render and why, which scripts ran in slow frames, and which code used the JS thread. A free result ends with a short note that says what Pro would show for that run.

Pro adds the rest. Your AI can see inside the app and change it:

- State: Zustand, Redux, Jotai and React Query
- Storage values and edits
- Web call bodies, mocks and network conditions
- Clock, location, permissions and app lifecycle
- Time Machine and scenarios
- Why a screen is slow: render names and causes, slow-frame scripts, the JS thread table (`get_js_thread_origin_detail`), `measure_renders` and Chrome traces (`traceDir`)
- Sentry, images, assets, three.js and camera
- `get_snapshot`, `call_action` and `get_events`

When a free app calls a Pro tool, the tool says it needs Pro. Nothing reaches the app.

Every Saturday and Sunday, a free account gets everything Pro does. This is the [Weekend Pass](https://buoy.gg/pricing).

## Install

First, sign in. You can run this in any folder:

```bash
npx --package=@buoy-gg/core buoy login
```

Your browser opens buoy.gg. Click Allow. This signs in your computer, and the MCP uses that sign-in.

You can also skip this step. The first time a tool needs an account, the MCP opens the sign-in page in your browser. Click Allow, then ask your AI to try again. The reply has the link too, if no page opens. The MCP opens it one time at most each run. If you close it without signing in, it can open again after 10 minutes. It never opens a browser in CI, over SSH, or on Linux with no screen. Set `BUOY_NO_BROWSER=1` to stop it. Then run `buoy login` by hand. Buoy Desktop uses the same one. You don't need a key for the MCP. If this computer isn't signed in, the MCP looks for a key in the env files of the folder it runs in. That is the backup. See [Sign in with Buoy](./sign-in#desktop-and-the-mcp).

Run setup from the app project. Use a trusted development network for the broker.

> Installed Buoy with the [agent prompt](./quick-start)? Ask the same agent for "the Desktop and MCP step" — the install instructions it followed cover `@buoy-gg/external-sync` and `npx @buoy-gg/mcp init`.

One command wires the server into your editor and installs the Buoy skill:

```bash
npx -y @buoy-gg/mcp@latest init
```

Setup writes `.mcp.json` and `.cursor/mcp.json`, and updates `.vscode/mcp.json` when `.vscode` exists. Other server entries are preserved; rerunning replaces the Buoy entry, including customizations. It copies the bundled `buoy-optimize` skill, overwriting matching files on reruns. Save skill customizations before updating. Existing debugging-guide blocks are preserved and need separate review.

Then restart your editor (or reconnect the MCP server) and open your app with Buoy devtools running:

- **Web:** install `@buoy-gg/external-sync` and restart your dev server. Set up Buoy in the app first with the [web quick start](./web/quick-start).
- **React Native:** install `@buoy-gg/external-sync`, restart Metro, and mount `<FloatingDevTools />`. In a sim, the app gets a dev token from the MCP, so no key file is needed. Buoy gets the broker address from Metro, so a real phone usually finds it on its own. Profiling a **release build**? Sync is off there unless you opt in. See [release builds](./desktop#release-builds).
- **Flutter:** mount `BuoyDevTools` and run a debug build. In a sim, the app gets a dev token from the MCP. On a real phone, pass `--dart-define-from-file=.env.local` with the token `buoy login` wrote, or sign in with a code. Sims connect on their own. A real phone passes `socketUrl: 'http://<lan-ip>:42831'`.

### Apps get a dev token from the MCP

When Buoy Desktop is not open, the MCP runs its own broker. Then it gives dev tokens to apps on this computer, like Desktop does. Each one shows as a line in the MCP log. See [Sign in once on your computer](./sign-in#apps-on-this-computer-get-buoy-by-themselves).

Your test apps follow this sign-in too. Run `buoy logout`, and they sign out within about 15 seconds. See [Sign out or switch accounts](./sign-in#sign-out-or-switch-accounts).

Its broker also runs `adb reverse` for each Android phone on USB and each emulator. It checks every 5 seconds. So they find the MCP with no Desktop. If the port already has a rule, Buoy leaves it alone. Set `BUOY_ADB_REVERSE=0` to turn that off.

The MCP also renews the dev tokens that `buoy login` wrote into your apps. It does this when it starts, and every 12 hours.

The generated npx entry launches `@buoy-gg/mcp@latest` and may need registry access. Review package updates and verify the connected device after restarting your editor.

### Corporate / private npm registries

If your machine's `.npmrc` points npm at a private registry that isn't reachable (common on work laptops, e.g. off-VPN), `npx @latest` would hang trying to download the package on every editor launch. `init` probes that registry first and, when it's unreachable, automatically installs a **pinned local copy** from public npm and writes a `node <path>` config instead. Package download is removed from the local server launch path; account and broker connections can still use the network. You can also force the behavior:

```bash
npx -y @buoy-gg/mcp@latest init --local             # install a pinned local server
npx -y @buoy-gg/mcp@latest init --npx               # launch through npx @latest
npx -y @buoy-gg/mcp@latest init --registry <url>    # registry the local install pulls from
```

`--registry` does not turn on local mode by itself. It is only used when `init` makes a local copy. Add `--local` to be sure that happens.

To update the local server, run `npx -y @buoy-gg/mcp@latest init --local`.

## Updating

To refresh configuration, rerun setup. Matching skill files are overwritten, while existing debugging blocks are preserved. Save skill customizations and review debugging-guide updates separately:

```bash
npx -y @buoy-gg/mcp@latest init
```

The server also checks npm about once a day and, when a newer version is out, includes a one-line notice in the `list_devices` result so your assistant can prompt you to update.

## Manual configuration

If you'd rather wire it by hand, add this to your MCP config:

```json
{
  "mcpServers": {
    "buoy": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@buoy-gg/mcp@latest"],
      "env": { "BUOY_VERIFY": "auto" }
    }
  }
}
```

`BUOY_VERIFY` controls the reminder to check a change on the device before
calling it fixed — see [Confirming a fix actually worked](#confirming-a-fix-actually-worked).

## Usage

Ask your assistant to start with `list_devices` to see connected devices and the tools each exposes. From there it can:

- **Inspect runtime** — `get_events` (network, state changes, route changes, storage writes, …), `get_snapshot`, and per-tool readers. Available sources depend on which packages the app installed (Flutter includes Riverpod; React Native includes Redux/Zustand/Jotai/React Query/renders when those packages are present). On React Native and web, `get_events` starts to record when your AI first uses the app. No panel has to be open. For what came before, use `get_network_requests`, `get_console` and `get_storage`.
- **Work a single HTTP request** — `get_network_requests` lists requests *with their ids* and marks which are pinned/saved. `get_network_request` reads one in full: status, headers and the whole body. `network_action` pins or saves one (see below).
- **Work a WebSocket** *(React Native)* — `get_sockets` lists each socket and its messages. It also lists the problems Buoy found, like a request with no reply. `socket_action` pushes a fake server message into the app. It can also drop, freeze or block the socket. Then the agent sees what the app does. See [Sockets](./tools/network#sockets).
- **Take the app offline, or slow it down** *(React Native, development builds)* — `network_conditions` applies offline or added latency to the whole device; [response overrides](./tools/network) cover one specific URL (see below).
- **Take actions** — navigate routes, edit storage, and more via `call_action` or the tool-specific wrappers. React Native also exposes dispatch Redux / set Zustand/Jotai / invalidate React Query when those tools are installed.
- **Drive the UI** *(React Native)* — `describe_screen` and `tap_element` let the agent read what's on screen and interact with it, no screenshots (see below). `run_flow` runs several steps in one call. Pass `save` to keep a passing flow in `.buoy/flows`, and `flow` to replay it later. A flow tap with no app handler, like a native tab, gets a real touch. Pass `real: true` to make every tap a real touch. A `swipe` step with `untilEnd: true` scrolls to the end of a list. For real touches, `native_tap`, `native_type` and `native_swipe` press native-only controls (like native tab bars), type on the keyboard and swipe. They work on the iOS Simulator, a physical iPhone and Android. On iOS, Buoy taps the way Xcode does. Old Xcode uses [idb](https://fbidb.io) instead. Android needs adb. A real tap won't go through a Buoy panel by mistake. If Buoy's panel covers the spot, the tap stops and tells you. `list_devices` shows where each app runs and which of these work there.
- **Benchmark performance** *(React Native and web Bench)* — `run_benchmark_batch` and the perf-monitor tools.
- **Find out why a web page is slow** *(web)* — `run_web_benchmark` opens your running app in its own hidden Chrome. It scrolls, types and taps, and says how it feels. It tells you if code, styles, layout or paint took the time, and what to look at. Each run gets a fresh page. It can slow the CPU 4x or 6x. It counts the frames Chrome really showed and dropped. It reports frame gaps, long tasks and the scripts behind slow frames. It also reports Chrome's own script, style and layout time. The app needs no Buoy setup, and there is nothing to install. It uses the Chrome on your computer, or your project's Playwright if it has one.
- **Profile the JS thread** *(React Native)* — `get_js_thread_top` returns a live "Task Manager" of which timers, Promise chains & callbacks eat JS-thread time (with freeze attribution); `get_js_thread_origin_detail` drills into one origin's scheduling site and stats.
- **Take a screenshot** — `screenshot_component` with no query takes the whole screen, on the iOS Simulator or Android. The picture is made small so it costs few tokens. Give it a testID or name to crop one component instead (React Native, iOS Simulator).
- **Check what changed on screen** — give `screenshot_component` a `baseline` name. The first call saves the screen in `.buoy/baselines`. Later calls compare against it. You get the share of the screen that changed, the components that changed (by name), the text that changed, appeared or went away, and a picture with the changes in red. The status bar, the Dynamic Island and Buoy's own overlay are left out. If the app has the Clock tool, its clock is frozen at the baseline's moment while the picture is taken, so countdowns don't count as changes. Pass `ignore` with testIDs (or `ignoreAreas`) for parts that change on their own. In `run_flow`, a `snapshot` step does the same check and fails the flow when the screen changed, so a saved flow guards its screens.
- **Physical iPhones** — on Xcode 26 or newer, screenshots, recording, quit, launch, open a link and reinstall also work on a plugged-in, unlocked iPhone running a development build. So do real taps, typing, swipes and pinches. Tapping by native `label` needs a simulator or the phone driver.
- **See what's under a finger** — `native_inspect` lists every native element on screen. That includes native tab bars, alerts and system sheets that `describe_screen` can't see. Give it `x` and `y` to see what a tap there would hit. You see the native view and your app's React view. It also says if a Buoy panel is in the way. It works on the iOS Simulator and Android. On a physical iPhone, it lists the whole screen when the phone driver is on (see [Phone Control](./tools/phone-control)). Without it, you see only your app's side.
- **Pinch and turn** — `native_pinch` uses two real fingers. Use it to zoom a map or photo in or out, or to turn it. After a map pinch, Buoy asks the map how far it turned and zoomed. For other views, it says how much changed and shows it. It works on the iOS Simulator and a physical iPhone. Android can't send two fingers yet.
- **Long press, drag, rotate, shake and paste** — `native_tap` takes `holdMs` for a long press. `native_swipe` takes `drag`, or `untilEnd` to scroll to the end of a list and name its last row. With no app to ask, Buoy compares pictures of the screen to see when it stops. `device_control` rotates the device, shakes it (iOS Simulator and Android emulator), puts text on the clipboard so you can paste it for real, and passes or fails Face ID, Touch ID or a fingerprint. It can also change how the device looks, like dark mode or big text. `reset_poses` puts those settings back. `add_media` adds test photos. See [Phone Control](./tools/phone-control).
- **The whole phone** — Buoy can drive more than your app. It can tap Apple's pop-ups, open Settings, unlock the phone and use other apps. It works on a physical iPhone and an Android phone, even with no Buoy app on it. Pair the phone once with `npx @buoy-gg/mcp phone-pair <udid or serial>`. Then `list_devices` shows it as `phone:<id>`. On an iPhone, `phone_driver` lets Buoy read every button on the screen. `device_control` can press `home` and `lock`, and `unlock` types a saved passcode. Buoy won't tap pay, buy or subscribe. Outside your app, it also won't tap send, delete, erase, reset or call. See [Phone Control](./tools/phone-control) for each step.
- **Expo SecureStore values** — AI tools see each key name and if it is set. They never see the value. A person still sees values in the app and in Buoy Desktop, like before. Screenshots and recordings can show a value on the screen.
- **Type passwords without showing them** — write `{{secret:NAME}}` in text you type. Buoy types the value of `BUOY_SECRET_NAME` from the MCP server's environment (set it in your editor's MCP config; at least 6 characters). Buoy hides the value in what it sends back, blacks out any field that shows it in pictures, and keeps it out of saved recordings. Typing a secret waits until no recording is running, because a video can't hide it. A saved flow's name can't hold one. Buoy Web's `type` tool works the same way (see [Buoy Web](./buoy-web#test-passwords)).
- **Find a component's code** *(React Native)* — `get_component_source` shows where a component on screen is used and where its own code starts, with its parent components. It needs a dev build and `@buoy-gg/highlight-updates`.
- **Run flows in CI** — `npx @buoy-gg/mcp flow run` replays every saved flow in `.buoy/flows` (or the ones you name) against a running app and exits with code 1 when one fails. Snapshot steps fail it too. Add `--update-snapshots` to accept new screens. Add `--device <id>` to pick the app. It waits up to 60 seconds for the app to show up. Change that with `--wait <seconds>`. Add `--json` for JSON output.
- **Export a flow to Maestro** — `export_flow` writes a saved flow, or `run_flow` steps, as a Maestro flow file. It fills in your app's `appId` from the saved flow, the bug link or the connected app. Pass `appId` when it can't tell. It saves the file in `.buoy/flows/maestro`. Steps Maestro can't play, like `snapshot` or `set`, are written as comments, and the reply lists them. Steps that work a little differently, like `reload`, are listed too. Maestro does not scroll on its own. So before each tap, typing step and check, the file scrolls down, then up, to find it. A timed wait and a Gone check do not scroll. A check needs only part of the text, like `run_flow`. So it can match more than one thing, and a test ID is the safest target. A tap needs all of the text. It can also export the taps from a [bug link](./tools/bug-links). Bug links never keep typed text, so it types x's in its place. Typed text is not put in the file. Each piece becomes `${INPUT_1}`, `${INPUT_2}` and so on. A comment names the field for each one. The top of the file lists them to pass with `-e`, like `-e INPUT_1=...`. A secret typed as `{{secret:NAME}}` becomes `${NAME}`. To put the typed text in the file, pass `keepTypedText: true`. It may hold passwords, so use it only for safe text. With it, typed text with `${` in it is left out, since Maestro would run it as code. Buoy does not run the file for you. Run it with `maestro test`.
- **Record the screen** — `screen_recording` with `start`, then `stop`. You get an MP4 and a viewer page in `.buoy/recordings`. The viewer plays the video next to what the app did at each moment: web calls, query fetches, screen changes, store writes and console errors. Click an event to jump the video there. Each real touch shows as a dot on the video. With ffmpeg, you also get a copy of the MP4 with the dots drawn in. Share that one where the viewer page can't go. Pass `steps` with `start` to record a set of taps in one call: Buoy records, runs them, then stops and saves. It works on the iOS Simulator, a real iPhone and Android, for up to 3 minutes. Recordings are kept out of git, and secrets in logs are hidden.
- **Quit, open and reinstall the app** *(iOS Simulator / Android)* — `lifecycle_action` can `quit` the app and `launch` it again, even while it is closed. `reinstall` puts a fresh build on with no app data, like a new user. On iOS it keeps your Buoy sign-in. Its `boot_simulator` action starts an iOS Simulator.
- **Reload the app** *(React Native)* — `reload_app` restarts the JS bundle (see below). If the app is not connected, it asks the dev server to reload it. If the app had closed, it opens it again.

A good starting prompt on React Native: **"buoy optimize"** starts a guided performance pass with the bundled skill. See [Buoy Optimize](./optimize).

## Test a PR

Ask your AI: **"Test this PR with Buoy."**

A small change can break things far from it. So your AI does more than open the new screen:

1. It reads the change and picks what it touches, like `saved data` or `web calls`.
2. It calls `test_session` with `start` and sends those picks as `touches`.
3. Buoy sends back a short question for each pick. It also names the tools that can set it up.
4. Your AI picks which tests fit, and runs them in your app.
5. It calls `end`. Buoy looks at its log of the test. If a pick was not tried, it says so.
6. Your AI tries it, or says why not in `notTested`. Buoy may ask twice. The third `end` always works.
7. Buoy puts your app back and lists what it could not undo.

Picks can be saved data, web calls, cached server data, app state, or screens and links. They can also be live messages, a local database, images, permissions, time, or app updates.

Did the change only touch docs? Then there is nothing to test.

Some things can't be set up by Buoy, like an old release of your app. On a free account, that goes for saved data and web call fakes too. Your AI still gets the question. It can test another way, or tell you it was not tested.

## Confirming a fix actually worked

After changing app code, repeat the interaction that exposed the problem. Record the device, build, interaction, and observed result. A successful tool call is not proof that the user-visible problem is fixed.

For render work, compare the same interaction before and after with `measure_renders`. Check both the metrics and the UI, and repeat other affected interactions to catch regressions.

`BUOY_VERIFY` controls reminders based on selected source-file edits and tool calls. The watcher does not detect every kind of project change, and clearing a reminder does not prove correctness.

| Value | Behaviour |
| --- | --- |
| `auto` (default) | Reminds once per observed edit burst. |
| `always` | Repeats while observed edits remain unaccounted for by the tool-call policy. |
| `never` | Disables reminders. |

Report actual verification separately. Documentation-only edits generally need static checks; behavior changes need suitable behavioral evidence.

## Driving the UI (React Native)

Two tools let your agent operate a React Native app the way a user would — **without screenshots or pixel coordinates**, so it's fast and works on physical devices too:

- **`describe_screen`** walks the live React fiber tree and returns the on-screen elements as a compact, accessibility-style list — each with its label/text, `testID`, a normalized tap point, and (for controls) its type and current value, e.g. `Switch {toggle=true}`, `Slider {slider=75}`, `TextInput {text="Ada"}`. Inactive/covered navigator screens are pruned, so you see what's actually in front of the user. When text on screen matches app state, the row says where it lives. For example, `Text "1,337" = live state: member store, member.crowns`. It works with Zustand, Redux and Jotai.
- **`tap_element`** interacts with an element found by `testID`, `nativeTag`, or a fuzzy `query`. It invokes the element's handler directly in JS: tap a button (`onPress`), flip a switch or move a slider (`value`), or type into a field (`text`). Off-screen targets are scrolled into view first.

Use `describe_screen` to find the right button. Tap by `testID` or `nativeTag`. Read the screen again to check the tap.

More than one button can share a `testID`. A pop-up can leave just one match in reach. Buoy can tap that one. If two still match, pick one by `nativeTag`. Use `native_tap` for a system button. In a flow, try `real: true`. This tie check needs new MCP and app packages. If just one side is new, Buoy still picks the first match.

## Short replies

`get_storage` shows just the keys by default. Pass `includeValues: true` to see what they hold. Buoy hides secrets and cuts long values. SecureStore shows if a key is set. Use `pattern` to find keys left out of the list.

Long screen and storage replies end at a full row. Buoy tells you how many rows it left out. When an event list is too long, Buoy keeps the newest events. Use the tip in the reply to read more. Buoy can read more of a cut log if the app lists `getEntry`.

## Pinned requests as a handoff

`get_events` is the right tool for skimming activity, but it deliberately emits no request ids — so it can't be used to act on a specific call. **`get_network_requests`** covers that: the same compact one-line-per-request style, but each row leads with the id that every network action is keyed by, and marks which requests are 📌 pinned or 🔖 saved. Narrow it with `status: "errors"`, a URL `pattern`, or `includeBodies` when you need payloads. List bodies are cut short, so read one request in full with `get_network_request({ id })`.

**`network_action`** pins, saves, or clears. Pinned and saved requests ([RN](./tools/network) · [Flutter](./flutter/tools/network)) keep a snapshot subject to storage and body-size limits. They are separate from the live list, and availability after restart depends on successful persistence. Use retained records for handoffs:

- **You → your agent.** Pin the request that's broken, then ask the assistant to look at "the pinned request". `get_network_requests({ flagged: "pinned" })` reads available retained records, including earlier sessions when persistence succeeded.
- **Your agent → you.** An assistant that finds a failing call can pin it, so it's waiting at the top of your Network list when you next open the tool.

```
get_network_requests({ status: "errors" })   → 3. `fetch_1021` ❌ 500 POST /api/checkout …
network_action({ action: "pin", id: "fetch_1021" })
```

Requests kept from an earlier run of the app come back with ids prefixed `saved:` — they're snapshots, not live requests, so they can't collide with a fresh capture.

## Network conditions

**`network_conditions`** reads or sets the speed and link state for new web calls. The speeds are `normal`, `offline`, `slow` (+500 ms), `verySlow` (+2000 ms), `slow3g`, `slow4g` and `fast4g`. `slow` and `verySlow` only add a wait. The 3G and 4G ones also cap speed. Pass `connection` to set the link state the app reads: `auto`, `real`, `offline`, `wifi`, `cellular` or `noInternet`. That needs a NetInfo or Expo Network hook. Offline stops web calls before they are sent. So your AI can walk the app's error and retry paths. It needs no proxy and never touches the server. See [Network](./tools/network) for the details.

```
network_conditions({ action: "set", profile: "offline" })
tap_element({ testID: "checkout-submit" })
describe_screen()                                   → the error state the app actually renders
network_conditions({ action: "set", profile: "normal" })
```

The condition lives in memory on the device. It resets on a full JS reload and is never persisted, so an agent that sets one should clear it when it's done rather than leave the next session offline. Setting a condition needs a development build. A release build refuses anything except `normal`. Through the MCP, `network_conditions` needs Buoy Pro. This control is a development preview, and native transports that bypass global fetch and React Native XHR are not affected by it.

## Reloading the app (React Native)

`reload_app` restarts the app's JS bundle from your editor — the same thing as shaking the device and hitting Reload, and the same primitive [Bench](./tools/perf-monitor) uses between benchmark cases. Use it when Fast Refresh didn't pick a change up, to clear leaked in-memory state before a measurement, or to re-run app startup.

In dev builds (including Expo Go and RN CLI) it uses React Native's `DevSettings.reload()`; otherwise it falls back to `expo-updates`, if your app installs it. By default the tool waits for the app to come back and reports how long the reload took, so your assistant can inspect the reconnection result — pass `wait: false` for fire-and-forget. All in-memory state is lost, so anything the assistant read before the reload is stale.

It ships with `@buoy-gg/core` itself, with supported app reload mechanisms. A failed or timed-out reload requires checking the app and connection.

## The buoy-optimize skill (React Native)

For a new skill installation, `init` adds a workflow for investigating rendering performance with [Bench](./tools/perf-monitor) and render measurements. Rerunning setup overwrites matching skill files; save customizations first. Ask your assistant for "buoy optimize" to compare a baseline and selected variants on the target device. [Buoy Optimize](./optimize) walks through a round, with a film and a worked example.

Keep device, build mode, workload and interaction comparable. Review failures, missing metrics and visual behavior before selecting a change. Simulator measurements do not establish results on physical hardware, and a ranking is not proof that the feature works correctly.

## How it works

Buoy tools run inside your app and sync to a local broker over the external-sync protocol. The MCP server connects to that broker as a "Dashboard" client — the same role the Buoy desktop app plays — or spawns its own broker in-process when no desktop app is running, so it works standalone. It proves it's a dashboard with the token the broker writes to `~/.buoy/broker-token`, so it must run as the same user as Buoy Desktop. An MCP version older than Desktop's broker is refused; update both together.

React Native and Flutter devices appear together in `list_devices`.

## What's Next

- [Buoy Desktop](./desktop) — The full desktop dashboard on the same broker
- [React Native Quick Start](./quick-start) — Wire MCP against an RN app
- [Flutter Quick Start](./flutter/quick-start) — Wire MCP against a Flutter app
- [Network Monitor](./tools/network) · [Flutter Network](./flutter/tools/network) — Pin & save for agent handoffs

---

## FAQ

### How do I let Claude Code or Cursor debug my React Native app?

Run `npx -y @buoy-gg/mcp@latest init` from the app project, review the configuration changes described above, and restart the editor. Sign in with `npx --package=@buoy-gg/core buoy login`. Then set up app integrations and the broker connection, and inspect `list_devices`. Configuration alone does not establish a working app connection.

### Do I need Buoy Pro for the MCP server?

No. A free account gets the basic MCP: reading the screen, taps, flows, screenshots, logs and the web call list. It also gets Buoy Optimize, the Sim Farm, the Chrome Farm and Buoy Lighthouse, without the names that say why. Pro adds state, storage values, request bodies, mocks and the other tools. See [Free and Pro](#free-and-pro). The MCP process and the app both need a Buoy account.

### Does the MCP server work with Flutter?

Yes — React Native and Flutter apps connect to the same broker and the same server. A few capabilities are React Native–only today, and those are called out inline in the docs.

## Memory checks

`memory_check` starts or stops a route loop. `get_memory_leaks` reads the report. Checks need Pro and a native dev build. Start returns a `runId` at once. Poll for suspects and byte growth. Missing reads stay `null`. An empty list without GC proof does not prove clean. See [Memory Leaks](./tools/memory-leaks) for fields and setup.
