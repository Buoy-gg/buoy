---
title: Tools
seoTitle: "Buoy for Android tools — network, storage, console and more"
id: android-tools
description: "What each Buoy tool does in a native Android app, how to connect it to your app, and what the Android version does not do yet."
---

`Buoy.start` turns on every tool.
Some tools see your app right away.
Others need a line of code to reach your app's data.
Each part below says how to connect the tool, and what Android leaves out next to React Native.

## Network

Add `BuoyNetwork.interceptor` to your OkHttp client:

```kotlin
OkHttpClient.Builder().addInterceptor(BuoyNetwork.interceptor).build()
```

Retrofit, Coil and Glide run on OkHttp, so their calls show up too.
`HttpURLConnection` and Ktor's CIO engine are not seen.

To see WebSockets, open them with Buoy's wrapper:

```kotlin
val sockets = BuoyNetwork.webSockets(client)
val ws = sockets.newWebSocket(request, listener)
```

They show on the Sockets screen in Network.
Your app still gets each message.
Until Buoy starts, the wrapper does nothing.
Buoy hides keys in the link and in the data.

Fake answers can change how the app acts.
Try them on a call you can throw away.
Turn them off when you are done.

Slow-network modes live in Network's menu.
They work while Network is shrunk or capture is paused.

A GraphQL server can say 200 and still fail.
Buoy reads the `errors` list in the reply.
That row turns red and shows a "GQL ERR" tag.
It shows "PARTIAL" when some data came back too.
These rows count as failed in the filter and the counts.
Open a row to read each error, its path and its code.
A batch shows how many of its parts failed.
Buoy only looks when the call looks like GraphQL.
A plain JSON reply stays normal.
This stays on the phone. Desktop and the MCP see the same data as before.

## Console

Console shows the app's own log lines from `Log` and `println`.
It reads them with `logcat` for the app's own process, so it needs no permission.
Android's own system lines are left out.

`BuoyConsole.log(...)` keeps the values you pass and where the call came from, like `console.log` in React Native.

## Storage

Storage shows the app's default SharedPreferences file.
Add other files by name:

```kotlin
BuoyStorage.registerSharedPreferences("settings")
```

For MMKV, hand over a small adapter with `BuoyStorage.registerMMKVInstance(...)`.
For a secure store, use `BuoyStorage.registerSecureStore(store, keys)`.
`BuoySecureStore.of(prefs)` turns an `EncryptedSharedPreferences` into one.
Buoy adds no MMKV or security library to your app.

`BuoyStorage.configure(requiredKeys = ...)` lists the keys your app expects.

## Env

```kotlin
BuoyEnv.configure(
    vars = BuoyEnv.buildConfigValues(BuildConfig::class.java),
    required = listOf(BuoyRequiredEnvVar.type("API_URL", "url")),
)
```

`buildConfigValues` reads the fields in your `BuildConfig`.
`BUOY_LICENSE_KEY` is always hidden.

## Impersonate

`BuoyImpersonate.configure(onSearchUsers = ...)` lets Buoy search your users.
Buoy adds a header to calls that go through its interceptor.
Your server must check that the change is allowed.

Buoy can't clear your app's saved data for it.
Pass `onClearData` and your app does that part.

## Image Overlay

Lay a design image over the app.
To line it up with a view, tag the view with `Modifier.testTag("image-target:Profile photo")`.
Or drag the image anywhere.

## Images

Use `BuoyAsyncImage` to test load, fail, retry, blank and swap states:

```kotlin
BuoyAsyncImage(model = imageUrl, contentDescription = "Avatar", modifier = Modifier.size(64.dp))
```

`BuoyAsyncImage` uses Coil 3.
Your app needs `io.coil-kt.coil3:coil-compose` and `io.coil-kt.coil3:coil-network-okhttp` to load web images.

To see plain Coil images too, add Buoy's hook to your `ImageLoader`:

```kotlin
ImageLoader.Builder(context)
    .components { add(BuoyImagesCoil.interceptor) }
    .eventListenerFactory(BuoyImagesCoil.eventListenerFactory)
    .build()
```

Per-image buttons, like reload or force an error, only work on `BuoyAsyncImage`.
Coil doesn't report download progress.

## Notifications

```kotlin
BuoyNotifications.install(this)                       // Application.onCreate
BuoyNotifications.observeDeviceToken(token)           // FirebaseMessagingService.onNewToken
BuoyNotifications.observeRemoteMessage(id, title, body, data)  // onMessageReceived
BuoyNotifications.notify(context, id, notification)   // in place of NotificationManager.notify
```

Buoy can't see a direct call to `NotificationManager.notify`.
A test alert set for later is lost if the app is killed first.

## Routes

Routes works with no setup.
Buoy reads the screens your app has open.
Each activity counts. So does the fragment that fills it.
A `NavHostFragment` gives its whole back stack.
Each screen gets its name from its class.
So `ArticleActivity` shows as `/article`.
A Navigation screen uses its route.
So `pokemon/{name}` shows as `/pokemon/pikachu`.
The title comes along as a `title` param.
Back and "go to the first screen" both work.

Can your app open a path itself, like a link router? Hand that over too:

```kotlin
BuoyRoutes.openPaths(
    open = { path, replace -> router.open(path) },
    routes = listOf("/main", "/article", "/settings"),
)
```

Now Buoy can open `/article`.
It still reads the screens for you.
Return `false` when there is no screen for the path.
A path not in `routes` is turned down first.

Do you use a Compose `NavHost`? Add one line:

```kotlin
import gg.buoy.routes.track

val nav = rememberNavController()
LaunchedEffect(nav) { BuoyRoutes.track(nav) }
```

To turn this off, set `BuoyRoutes.trackAndroidScreens = false` before `Buoy.start`.

For your own route names, give Buoy your routes and your navigation:

```kotlin
BuoyRoutes.configure(
    routes = listOf("/", "/pokemon/[name]", "/settings"),
    navigate = { href, replace -> router.go(href, replace); true },
    goBack = { router.back() },
    stack = { router.entries.map { BuoyRoutes.stackItem(it.id, it.href) } },
)
```

`navigate` returns `true` when it moved the app.
Call `BuoyRoutes.refreshStack()` when your stack changes.
With no stack to hand over, call `BuoyRoutes.screenAppeared(path)` on each screen.
Once you call either one, Buoy stops reading your screens.

## Scenarios

Ship a QA menu of saved app setups:

```kotlin
BuoyScenarios.configure(currentBuild = BuildConfig.VERSION_NAME)
BuoyScenarios.defineAll(assets.open("scenarios.json").reader().readText())
```

Recording a new scenario is not on Android yet.

On a Business team, you can share a scenario with your whole team.
See [Share with your team](../tools/scenarios#share-with-your-team).
Buoy keeps a team list for each app.
It uses your package name, or the `appId` in `BuoyConfig.signIn`.

## Time Machine

Time Machine saves SharedPreferences, MMKV, secure keys and the current screen.
Add your own state with a provider:

```kotlin
BuoyTimeMachine.registerProvider(BuoySnapshotProvider(id = "cart", label = "Cart", capture = { ... }, restoreItem = { ... }))
```

A reload builds the screen again. The app process keeps running.
Pass your own reload to `BuoyTimeMachine.configure(onReload = ...)` for a full restart.

Did a new build change how you save data? Test it on old data.
Open an old restore point and tap "Test old data".
Buoy puts the old data back and reloads the app.
Your new code then runs on it.
A card shows what your code added, removed or changed.
It lists key names only, not values.
If the app can't reload, open it again within 2 minutes.

## Events

Events shows network, storage, route and socket activity in one list.
It has no Redux, Zustand, Jotai, React Query or render source.

Sockets add a row when one opens, closes or fails.
A message Buoy pushed into the app gets a row too.
Other messages stay in the Sockets screen.
A socket row never holds the message text.

## Assets

Assets reads the installed APK.
It shows sizes, copies and baselines.

The Images tool marks assets it sees load.
Mark anything else with `BuoyAssets.markLoaded(...)`.
Load fonts with `BuoyAssets.loadFont(context, path)` so they show as loaded.

## Clock

Android can't change the system clock for you.
Read time through Buoy, and the Clock tool can move it:

```kotlin
val expired = BuoyClock.nowMs() >= session.expiresAt
BuoyClock.after(60.0) { showReminder() }
```

System time stays real, and so do animations.

## Lifecycle

Hand over the hooks where real and fake events both land:

```kotlin
BuoyLifecycle.configure(
    appState = { state -> session.onAppState(state) },
    deepLink = { url -> router.open(url) },
    colorScheme = { scheme -> theme.override = scheme },
)
```

Leaving the app sends "inactive" and then "background", like iOS.
A reload builds the screen again. The app process keeps running.

The Links list shows each deep link that reached the app.
Buoy reads the link that opened the app and each new one after.
"Open a link" in the tool adds a row too.
If your app gets a link some other way, pass it in:

```kotlin
BuoyLifecycle.receiveDeepLink(url)
```

Each row shows the link's shape, not its values.
So `myapp://reset/Xk9?code=abc` shows as `myapp://reset/…?code=…`.
The row then shows the next screen the app went to.
Buoy waits 3 seconds for a warm link and 10 for a cold start.
If no screen change comes, the row says so.
Screens come from the Routes tool.
The list stays on the phone. It is not sent to Desktop or the MCP.

## Location

Read location through `BuoyLocationProvider`:

```kotlin
val location = BuoyLocationProvider(context)
location.onLocations = { fixes -> map.show(fixes.last()) }
location.startUpdatingLocation()
```

With the tool off, every call goes to the device.
Real fixes still need your app's own location permission.
Heading comes from the fix's bearing, not a compass.

## Permissions

Check and ask through Buoy:

```kotlin
when (BuoyPermissions.check("camera")) {
    "granted", "limited" -> openCamera()
    "undetermined" -> if (BuoyPermissions.request("camera") == "granted") openCamera()
    else -> showSettingsButton()
}
```

Android can't tell "never asked" from "blocked".
Buoy remembers the asks that go through it.

## Bench

Bench shows a speed HUD and saves test runs you can compare.
Batch runs move through the app with `BuoyRoutes.configure`.

Android has no Reanimated, so that row is gone.
Compose gives no render times.

## Highlight

Mark the views you want counted:

```kotlin
Column(Modifier.buoyTrackRenders("CartTotal", props = mapOf("total" to total)))
```

Only marked views are counted. React Native sees every view.
Render times and hook details are not there.

## Debug Borders

Press BORDERS in the floating row.
It cycles through outlines, labels and off.
Borders show on views that have a test tag or a label.

## Database

Database is in Beta.
It shows the SQLite files in your app.
It needs Buoy Pro and a dev build.
Here, a dev build means a debuggable app.
Buoy only reads. It can't change your data.

`Buoy.start` turns it on.
Each SQLite file in your app's `databases` folder shows up by its file name.
Room keeps its files there, so they show up too.

Is a file somewhere else? Add it by name:

```kotlin
val remove = BuoyDatabase.registerDatabase("cache", File(cacheDir, "cache.db"))
```

Call `remove()` to take it out again.
You can also call `BuoyDatabase.unregisterDatabase("cache")`.
Did your app just make a new database? Call `BuoyDatabase.refresh()` to update the list.
In a release build, `registerDatabase` does nothing.

Open DATABASE in the Buoy menu.
Pick a file if you have more than one.
Tap a table to see 50 rows at a time.
Tap a column name to sort by it.
Use Back and Next to move pages.
Tap Show columns to see each column.
Open the SQL tab to type a query, then tap Run.

Buoy opens its own link to the file, and that link only reads.
SQLite also turns down writes on it.
Some cells look like a password, a token or a key.
Buoy hides them, in the panel too.
The MCP and Ask Buoy never see them.

Limits:

- A query can be one SELECT, WITH, VALUES, EXPLAIN or a PRAGMA that only reads.
- A query can be up to 20,000 characters long.
- A query gives 100 rows at first, and at most 500.
- A query that runs for more than 10 seconds is stopped.
- A text cell shows its first 1,000 characters. A blob shows only its size.
- A view's row count stops at 10,000.
- There is no Desktop panel yet. The MCP and Ask Buoy can read it.

## Sentry

Sentry shows each envelope your app sends to Sentry.
It needs the `buoy-sentry` module and one line in Sentry's init.
See the [Sentry page](./tools/sentry) to set it up.

## Ask Buoy

Ask Buoy runs on Buoy's AI by default.
You don't set anything. `Buoy.start` turns it on.
You need no AI key and no server.
The person must be [signed in](./installation#sign-in) with Buoy.
Before the first ask, the chat says where the question goes.
The person taps **Got it** to agree.

To set options, call `hostedAskBuoy`. It stays on Buoy's AI:

```kotlin
BuoyAskBuoy.configure(hostedAskBuoy(policy = AskBuoyPolicy(readOnly = true)))
```

It takes `context`, `policy`, `appName` and `maxTokens`.
Older code that calls `hostedAskBuoy()` still works.

Want to use your own AI? Set `endpoint` and `model`:

```kotlin
BuoyAskBuoy.configure(AskBuoyConfig(endpoint = "https://ai.example.com/v1/messages", model = "your-model"))
```

Then nothing goes to Buoy's AI.
To go back to Buoy's AI, call `BuoyAskBuoy.configure(null)`.

The AI gets the full tool list by default, like in React Native.
You can send a short list instead.
Set `toolLayout` to two-level:

```kotlin
BuoyAskBuoy.configure(AskBuoyConfig(toolLayout = ProviderToolLayout(layout = "two-level")))
```

`ProviderToolLayout` comes from `gg.buoy.agentcore`.
With no `endpoint`, this still runs on Buoy's AI.
Network, storage and console stay in full.
The AI finds the rest with `buoy_list_tools`, `buoy_describe_tool` and `buoy_call_tool`.

Ask Buoy can't take real files yet, on Android or React Native.
Its "Choose a file" button sends a stand-in name.
