---
title: Tools
seoTitle: "Buoy for Swift tools — network, storage, console and more for iOS"
id: swift-tools
description: "What each Buoy tool does in a native iOS app, how to connect it to your app's state, and what the Swift version does not support yet."
---

Network and Console start with `Buoy.start`. The other tools need a line of configuration or a view modifier to reach your app's state. Each section below lists how to connect the tool and what the native version leaves out compared with React Native.

## Network

Network capture uses URLProtocol registration and hooks for the default and ephemeral URLSession configurations. Install it before creating sessions or configurations that should be inspected. Libraries built on those configurations are captured too; check the client your app actually uses.

WebSocket tasks are excluded. Network's Sockets screen shows `URLSessionWebSocketTask` sockets instead. Do not assume coverage for background sessions, WebKit networking or other native transports. Body and history limits can affect the data available in a request's detail view or a remote snapshot.

Response overrides can change app behavior. Test with a disposable request, check the matching rule, and turn the override off when you finish. A captured request does not by itself prove the backend received it.

Network reads GraphQL replies too. A GraphQL server often says 200 when a query failed. The failure is in an `errors` list in the reply. Buoy reads that list. The row gets a red GQL ERR tag. If some data came back too, the tag says PARTIAL and turns orange. These rows count as errors. They show in the Errors filter and the error count. Tap a row to see each error with its path and code. For a batch, it says which call failed. Buoy only looks when the call looks like GraphQL. A plain JSON reply with its own `errors` list stays normal. Buoy skips a reply that was cut for size. Desktop and the MCP get the count of errors in each row. They also see if some data came back. The error words go out only with the body.

Network throttling offers No throttling, Slow (+500 ms), Very slow (+2000 ms) and Offline. Open it from Network's menu. The floating controls stay active when Network is minimized or capture is paused; Close turns throttling off. Profiles reset when the app restarts. Slow profiles delay dispatch without limiting bandwidth, and Offline takes priority over response overrides. Overrides and throttling stay inactive until account access is established.

## Console

Console keeps `print` output from the moment `Buoy.start` runs, and reads the app's own `Logger`, `os_log` and `NSLog` entries for the whole process lifetime. Log entries from Apple's system frameworks are left out.

## Storage

Storage shows UserDefaults and keychain items you register. `BuoyStorageModule.configure(requiredKeys:)` declares the keys your app expects, with their backend, type and description.

To include MMKV, register existing instances with `BuoyMMKVRegistry.shared.register(...)`. Supply an instance ID, encryption and read-only flags, a typed `read` closure, and throwing `write` and `remove` closures. Values are `BuoyMMKVValue.string`, `.number`, `.boolean` or `.buffer`. Keep your app's type schema, because native MMKV needs the matching getter for each stored value.

Call `refresh(instanceId:)` after host writes, or from your storage-change observer, to record changes and update an open browser. Writes made through Buoy refresh automatically. Read-only instances reject writes, and binary values show their byte count without editing. History undo and jump work for UserDefaults only. The SDK does not add an MMKV dependency to apps that do not use it.

## Env

`BuoyEnv.configure(vars:required:)` supplies the values to show and the rules to check them against.

## Impersonate

`BuoyImpersonate.configure` supplies user search and host callbacks. Buoy adds the impersonation header to captured requests; your backend must authenticate and authorize the change. Data-clearing options are passed to your app's callbacks.

## Image Overlay

Mark targets with `.buoyImageOverlayTarget("Profile photo")`, or place the image freely. Settings cover opacity, scale, offsets, visibility, lock, flips, outline and automatic tracking. `loadImage` downloads an HTTP(S) image; check the snapshot's `loading` and `error` fields for the result.

## Images

Use `BuoyAsyncImage` to exercise loading, failure, retry, blank and replacement states. `.buoyImage(url:)` measures an existing view without controlling its content.

```swift
BuoyAsyncImage(url: imageURL) { phase in
    switch phase {
    case .empty: ProgressView()
    case .success(let image): image.resizable().scaledToFit()
    case .failure: Text("Image unavailable")
    @unknown default: EmptyView()
    }
}
```

Native image records group by URL. Expo disk-cache operations are not available.

A savings report needs a WebP encoder. iOS has none built in, and Buoy doesn't ship one. To get savings reports, give Buoy your own encoder. It gets the image and a quality from 0 to 1. It returns WebP bytes.

```swift
#if DEBUG
ImageSavings.encodeWebP = { image, quality in
    try MyWebPEncoder.encode(image, quality: quality)
}
#endif
```

With no encoder, `proveSavings` says "No WebP encoder is set up."

## Notifications

Capture starts when you call `BuoyNotifications.install()`. Call it early, in your app's initializer or `didFinishLaunching`, after your app sets its own `UNUserNotificationCenter` delegate, or pass that delegate to it:

```swift
#if DEBUG
BuoyNotifications.install()
#endif
```

Forward the APNs registration callback to `BuoyNotifications.observeDeviceToken(_:)`. Buoy records received notifications, your app's presentation decisions and user responses, and forwards every delegate call to your app unchanged. Sending a local test notification still needs notification permission.

## Routes

A UIKit app gets Routes with no setup. Buoy reads the screens you can see from your view controllers. That covers the selected tab, the navigation stack and anything shown on top. Each screen is named after its class, so `ArticleViewController` reads as `/article`. Its title comes along as a `title` param. Going back and going to the first screen work. Opening a path like `/user/42` needs your own setup, below. To turn this off, set `BuoyRoutes.trackUIKitScreens = false` before `Buoy.start`.

For your own route names, or a SwiftUI app, supply route patterns and navigation callbacks with `BuoyRoutes.configure`, and mark screens with `.buoyRoute(...)`. Once you do either, Buoy stops reading your view controllers.

For accurate duplicate pushes and pops, pass `stack:` to `BuoyRoutes.configure`. Return `[RouteStackItem]` from root to top, with a stable, unique `key` for each entry, and call `BuoyRoutes.refreshStack()` whenever that navigation state changes. Tracking screen appearance alone cannot reliably tell apart two stack entries with the same path.

## Scenarios

`BuoyScenarios.define(...)` registers a scenario from app code. Scenarios saved remotely, for example by an AI agent over MCP, arrive as drafts that you review and accept before running. The runner checks that the needed actions and variables are available before the first step, records the effects it applies, and supports explicit undo recipes. Library entries and active effects survive a restart.

**Record a flow** captures supported taps and text in your app, adds waits for observed navigation, and opens a review before saving. Buoy's own controls and secure text fields are excluded. It also records long presses, switches and sliders. Scroll gestures and state-store shortcuts are not supported.

In a release build, running a scenario needs a paid plan and the Buoy menu on screen. Recording needs a development build. See [Release Builds](./release-builds#tools-in-a-release-build).

## Time Machine

Time Machine captures UserDefaults and registered MMKV instances and keeps their value types. It supports previews, item exclusions and scopes, named restore points, duplication and live restore. Each restore saves a safety point first. The floating bar supports capture, choosing a point, live restore and a ten-second Undo.

Register additional state with `BuoyTimeMachine.registerProvider(BuoySnapshotProvider(...))`. A provider returns keyed `BuoySnapshotItem` values and implements `restoreItem`; a nil payload removes the item. Payloads must be JSON compatible.

An MMKV instance ID can have a `/` in it. Each item still gets its own name. So instance `a` key `b/c` and instance `a/b` key `c` stay apart. Points saved by older builds still open and restore. Keys you chose to skip stay skipped.

**Test old data** checks what your app does to old data when it starts. Open a restore point and tap it. Buoy loads that point's storage, like Restore does. Then the app reloads. Set a reload hook, or reload the app by hand within 2 minutes. Buoy waits until the data stops changing. Then a card lists each key your app added, removed or changed. The card shows key names only, never values. The MCP and Ask Buoy can run this test too. They use `migrationTest`, `migrationResult` and `migrationDismiss`. They also get each old and new value. Buoy hides a value if its name or text looks secret. Keychain values stay hidden. A very big value shows a short note. After a restart, they get key names only.

Time Machine can save the Keychain keys you set up in Storage. It skips keys that need a face or fingerprint check. For reload restores, fresh-install baselines and wipe-all, set a reload hook with `BuoyTimeMachine.setReloadHandler(...)`.

## Lifecycle

Lifecycle can list the links that come into your app. Pass each link to Buoy in `onOpenURL`:

```swift
.onOpenURL { BuoyLifecycle.receiveDeepLink($0) }
```

Buoy adds the link to the list. Then it sends the link on to your `deepLink` hook. You see the list under **Links that came in**. Each row says if the link opened the app or came while it was open. It shows how Buoy read the link and which screen came next. Buoy waits 3 seconds for a new screen. For a link that opened the app, it waits 10 seconds from the start. The first link in the first 5 seconds counts as the one that opened the app. Pass `cold:` to say for sure.

Buoy never shows what is in a link. Each value turns into `…`. So `myapp://reset/Xk9f?code=abc` shows as `myapp://reset/…?code=…`. Plain words like `orders` stay. Turn on Routes to match links to your screens. Desktop and the MCP get the list too. They see the same hidden shapes.

## Events

Events combines captured Network, UserDefaults and MMKV, and Routes activity in one timeline, with source filters, search, pause, clear, copy and JSON detail. Exports support JSON, Markdown, plain text and Mermaid. Highlight's draws show up as a Render source. It starts off, like React Native. Turn on Sockets. Then you see a socket open, close or fail. You also see each test message Buoy sent in. You never see what a message says. React store events are not there.

## Assets

Assets scans loose resources in your app bundle, measures their size, finds duplicate content and saves a comparison baseline. Register other resource bundles with `BuoyAssets.registerBundle(...)`, `UIImage(named:)` marks its files as loaded on its own. SwiftUI's `Image("name")` does not go through UIImage, so call `BuoyAssets.markLoaded(url)` after those loads.

Compiled `Assets.car` files appear as a single record each, and loaded status comes from `UIImage(named:)` and your `markLoaded` calls; a resource never marked as loaded is not necessarily unused. Read `scanStatus.coverage` and `warnings` before acting on the inventory.

## Ask Buoy

Ask Buoy is an AI chat inside your app. See [Ask Buoy](../tools/ask-buoy) for what it can do.

It runs on Buoy's hosted AI by default. You do not pass an Ask Buoy config. You need no AI key and no server. Hosted AI needs `signIn`, so each person can sign in with Buoy.

```swift
#if DEBUG
var config = BuoyConfig()
config.signIn = BuoySignInConfig()
Buoy.start(config)
#endif
```

To set options, pass `hostedAskBuoy` with them. It stays on Buoy's AI.

```swift
Buoy.start(config, askBuoy: hostedAskBuoy(.init(policy: .init(readOnly: true))))
```

`readOnly` lets it look but not change things.

To use your own model, set `endpoint` and `model`. Then nothing goes to Buoy's AI.

```swift
Buoy.start(config, askBuoy: AskBuoyConfig(
    endpoint: "https://ai.acme.com/v1/messages",
    protocol: .anthropic,
    model: "YOUR_MODEL_ID"
))
```

A config with no `endpoint` also runs on Buoy's AI. Buoy drops `apiKey`, `headers`, `requestOverrides` and `anthropicVersion` from it first. Older code that passes `hostedAskBuoy()` still works.

The AI gets the full tool list by default, like in React Native. You can send a short list instead. Set `toolLayout` to two-level:

```swift
Buoy.start(config, askBuoy: hostedAskBuoy(.init(toolLayout: ProviderToolLayout(layout: "two-level"))))
```

`AskBuoyConfig` takes `toolLayout` too. Network, storage and console stay in full. The AI finds the rest with `buoy_list_tools`, `buoy_describe_tool` and `buoy_call_tool`.

## Database

Database is in Beta. It lets you look at the SQLite files in your app. You can see each table, page through its rows, and run one SQL query. Buoy only reads. It can't change your data. It needs Buoy Pro and a dev build. In a release build it reads nothing.

Tell Buoy where the file is. Give it a name and a file URL or a path:

```swift
#if DEBUG
try BuoyDatabase.registerDatabase("main", url: storeURL)
try BuoyDatabase.registerDatabase("cache", path: "/path/to/cache.sqlite")
#endif
```

For Core Data, pass the store URL. You can get it from your container:

```swift
let storeURL = container.persistentStoreDescriptions.first?.url
```

For GRDB, pass the path of your queue or pool: `dbQueue.path`.

`registerDatabase` gives back something you can call. Save it as `remove`. Then call `remove()` to take the file out of Buoy. You can also call `BuoyDatabase.unregisterDatabase("main")`. If you add a name twice, the new path wins.

Open DATABASE in the Buoy menu. Pick a file if you have more than one. Tap a table to see its rows. Tap a column name to sort by it. Use Back and Next to move 50 rows at a time. Tap SQL to type a query and tap Run.

Buoy opens its own link to the file. It does not touch your app's link. That link is read only, and SQLite also turns down writes on it. So you can't hurt your data from here.

Some cells look like a password, a token or a key. Buoy hides those. Tap Show hidden to see them on the phone. Desktop, the MCP and Ask Buoy never see them.

Limits:

- The file must be on disk. An in-memory database won't work.
- A query can be one SELECT, WITH, VALUES, EXPLAIN or a PRAGMA that only reads. It can be up to 20,000 characters long.
- A query shows 100 rows at first, and at most 500.
- A query that runs for more than 10 seconds is stopped.
- A text cell shows its first 1,000 characters. A blob shows only its size.
- A view's row count stops at 10,000.
- There is no Desktop panel yet. The MCP and Ask Buoy can read it.

## Sentry

Sentry shows what your app sends to Sentry. Each batch Sentry sends is called an envelope. Buoy counts the envelopes, the events and the lost events. It shows one row for each envelope.

`BuoySentry` comes inside Buoy. It is in Buoy-Swift 0.1.18 and later. You don't add a new package. Just use `import Buoy`. The tool stays hidden until you call `BuoySentry.register()`. Buoy does not pull in the Sentry SDK.

Set it up where you start Sentry:

```swift
import Buoy

SentrySDK.start { options in
    options.dsn = "…"
    options.beforeSend = BuoySentry.beforeSend { event in event }
    options.urlSession = BuoySentry.urlSession()
}
BuoySentry.register()
```

`beforeSend` wraps your own hook. It gives back just what yours gives back. If yours gives back `nil`, Buoy counts a lost event. Buoy does not read that event. It keeps only the reason and a count.

`urlSession()` lets Buoy read each envelope as it goes out. Then it sends the envelope on as it was. To keep your own session setup, pass it to `urlSession(configuration:)`. `tap(_:)` adds the reader to a setup you already have.

Does your Sentry SDK have no `urlSession` option? Or do you get the bytes some other way? Pass them to `BuoySentry.record(envelope:)`. Zipped bytes work too.

`BuoySentry.register()` adds SENTRY to the Buoy menu. It also lets Desktop and the MCP see the data. Call it once at launch.

The panel shows how many envelopes, events and lost events there are. Below that is one row per envelope, newest first. Tap Clear to empty the list.

Buoy hides secrets in the copy it keeps. A value under a key like `password`, `apiKey` or `Authorization` shows as `[hidden by Buoy]`. So does a login token. The short line for each item is hidden the same way. Long text is cut short. Buoy keeps the last 500 envelopes and the last 300 lost events. It saves none of them when the app closes.

Desktop and the MCP get the same data as on React Native. Use `get_sentry_envelopes`, `get_sentry_cost` and `get_sentry_drops`. `sentry_action` clears the envelopes and the lost events. `status` says `searching` until you add a hook or something comes in. Then it says `attached`. `origin` is always `native`.

Limits:

- You add the hooks yourself.
- The panel on the phone is small. It has no Cost, Dropped or Setup tabs. Desktop and the MCP show the cost and the lost events.
- There is no setup check and no scan for private data yet.

## MCP

Follow the [MCP setup guide](../mcp) to connect your editor. Free includes the basic MCP. Pro adds the full MCP. Start with device discovery, then check the capabilities your Swift app advertises.

The UIKit interaction adapter lets an agent inspect and act on supported UI elements. Coverage depends on the view and accessibility information your app exposes, so check the result in the app after an action. Swift advertises only the actions it implements; React render tracking, Expo cache controls and in-process app reload are absent.
