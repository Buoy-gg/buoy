---
title: Sign in with Buoy
id: sign-in
---

# Sign in with Buoy

<!-- ::tool-film id="sign-in" -->

Your Buoy account turns on Buoy, the same way a key does.

## Sign in once on your computer

Sign in one time on your computer. Pick one way:

- Open Buoy Desktop and click **Sign in with buoy.gg**.
- Or run this in any folder:

```bash
npx --package=@buoy-gg/core buoy login
```

Your browser opens buoy.gg. Click Allow.

Buoy Desktop, the CLI, the MCP and Buoy Web share this one sign-in. They all show the same account. Sign out in any of them, and the sign-in ends on buoy.gg. Then all of them are signed out on this computer. Buoy Web needs the small helper that comes with the MCP. Set it up once with `npx -y @buoy-gg/mcp@latest init --web`. `buoy login` sets it up too, if the MCP is installed next to it.

### Apps on this computer get Buoy by themselves

Keep Buoy Desktop or the MCP running. Then run a dev build of your app. Buoy turns on by itself in:

- iOS sims
- Android emulators
- Android phones on USB
- web dev servers on `localhost`

The app asks Desktop or the MCP for a dev token. So you don't need an env file, a key in your Xcode scheme, `local.properties`, `--dart-define` or `BUOY_KEY`. Does your app already have a working key or file token? Buoy uses that one first.

Only dev builds ask. A release build never does.

On the web, a page asks only when its dev server sets `NODE_ENV` to `development`. `vite`, `next dev`, webpack in dev mode and Expo do this. A package you linked from another folder gets it too. Does your shell set `NODE_ENV=production`? Then the page won't ask. Unset it and start the dev server again. `vite preview` and a built site never ask.

An Android phone on USB reaches your computer through `adb reverse`. Emulators can use it too. Buoy Desktop runs it for you. The MCP runs it too, when Desktop is not open. To stop the MCP from doing it, set `BUOY_ADB_REVERSE=0`.

An iPhone on USB, or any phone on Wi-Fi, can't ask your computer for a token. On those, sign in one time with the QR code card, like before. See [Phones and test builds](#phones-and-test-builds). Or run `buoy login` in your app's folder, so the token goes in a file.

### Sign out or switch accounts

Your test apps follow the sign-in on your computer. They check with Desktop or the MCP when they start. They check when you come back to the app. They also check every 15 seconds.

- Sign out of Desktop, and your test apps sign out too. `buoy logout` does the same.
- Sign in as someone else, and your test apps switch to that account.
- Sign in again, and your apps turn Buoy back on by themselves.

This counts for a token from Desktop or the MCP. It counts for a dev token in a file, too. That holds even when your code passes it in. An account key or bot key in code stays on.

Is Desktop closed, or is the phone unplugged? Then the app keeps its token. So it still works with no Desktop to ask. When Desktop and the MCP don't answer, React Native and web apps check less often. They slow down to once every 2 minutes.

### How long a dev token lasts

A dev token lasts 30 days. While Desktop or the MCP runs, apps get a new one before it runs out. You don't do a thing.

A token in a file gets new days too. Buoy keeps a list of the files it wrote, in `~/.buoy/projects.json`. When a token in one has less than 10 days left, Buoy writes a new one. `buoy login` and `buoy whoami` do this. Desktop and the MCP do it when they start, and every 12 hours.

This keeps working after you sign out and sign in again. A file made for a different account stays as it is. Buoy gives it no new days.

Does a token have less than 5 days left, with no new one? Then the app shows a note: "Your dev token runs out in 4 days. Open Buoy Desktop, or run buoy login."

A dev token only works in dev builds and sims. If one ends up in a shipped app, it opens nothing there.

### See which apps got Buoy

In Buoy Desktop, click the button next to the Wi-Fi button at the bottom. It opens **Apps given Buoy**. You see each app that asked, its platform and when it last asked.

- Click **Stop** next to an app, and Desktop stops giving it a token. Click **Allow** to undo that.
- Turn off **Give apps on this computer a Buoy token**, and no app gets one. Then apps ask you to sign in.

Desktop keeps these choices after a restart. An app tells Desktop its own name, so **Stop** is there to keep things tidy. It can't keep out an app that lies about its name.

The MCP follows these choices too, even when Desktop is closed. They live in `~/.buoy/desk-settings.json`. A company can lock the switch off. Use a [company policy file](./desktop#lock-it-for-a-whole-company) with `"allowDevTokenDesk": false`.

### Put a token in one app

Run `buoy login` in your app's folder to write a dev token there too. This helps on an iPhone on USB, or when a build reads its key from a file.

In your home folder, or a folder with no app, `buoy login` only signs in your computer. It writes no file, and it says so.

In a monorepo's root folder, it lists the apps it finds. Pick one with `--project <name>` or `--dir <path>`. In a terminal, it asks you to pick a number.

The CLI prints the full path of the file and the name it wrote. It never prints the token.

Where the token goes depends on your project:

| Project | Where it goes | What you do next |
|---|---|---|
| Expo | `EXPO_PUBLIC_BUOY_KEY` in `.env.development.local` | Nothing. Buoy reads it in dev builds. |
| Next.js | `NEXT_PUBLIC_BUOY_KEY` in `.env.development.local` | Restart `next dev`. Buoy reads it. |
| Vite | `VITE_BUOY_KEY` in `.env.development.local` | `BuoyDevTools`, `FloatingDevTools` from `@buoy-gg/core/web`, Vue and Solid read it. |
| Angular | `BUOY_KEY` in `.env.development.local` and `src/environments/buoy.ts` | Restart `ng serve`. The builder reads it. |
| .NET MAUI | `BUOY_KEY` in `.env.development.local` | Rebuild. The build reads it. |
| Flutter | `BUOY_KEY` in `.env.local` | Run with `--dart-define-from-file=.env.local`. |
| Xcode | `BUOY_LICENSE_KEY` in `.env.local` | Add it to your Run scheme. |
| Android | `buoy.key` in `local.properties` | Pass it in as `BuildConfig.BUOY_LICENSE_KEY`. |
| Other | `BUOY_KEY` in `.env.local` | Pass it in with your own env loader. |

The CLI prints the next step for your project too.

Two more commands:

```bash
npx --package=@buoy-gg/core buoy whoami   # are you signed in?
npx --package=@buoy-gg/core buoy logout   # sign this computer out
```

`whoami` checks two things. It tells you if this computer is signed in. It also tells you which env file holds a key for this project.

### Sign in from the page

A web dev build can also sign in from the page. Click "Sign in" in the corner of your app. The card shows a link, a QR code and a short code. Click "Open buoy.gg", or scan the QR code with a phone. Then click Allow. Buoy opens on the page a few seconds later.

Add your page's address at [buoy.gg/dashboard/sites](https://buoy.gg/dashboard/sites) first, like `http://localhost:5173`. The whole address has to match, with its port.

The card needs an https page, or a page on `localhost` or `127.0.0.1`. Any other page shows the `buoy login` command. You can get to that command from the card too. Click "Set up with a key instead".

### If login can't reach buoy.gg

Some VPNs and proxies let your browser reach buoy.gg but block Node. Then `buoy login` says it could not reach buoy.gg. Your browser still signs in the project. The CLI writes your account key to your env file. In Expo, a Pro or Business key goes in `.env.local`. In Vite and Next.js, every key goes in `.env.development.local`, so it stays out of your live site.

This computer stays signed out, so `whoami` says so. It also names the file that has the key. To sign in this computer too, run `buoy login` again when Node can reach buoy.gg.

## Desktop and the MCP

Desktop and the MCP use the same sign-in as `buoy login`. Sign in with one, and the other is signed in too. You don't need a key in your project for the MCP.

Not signed in yet? The MCP opens the sign-in page in your browser the first time a tool needs it. Click Allow, then try again. It saves the same sign-in `buoy login` does. It won't open a browser in CI, over SSH, on Linux with no screen, or with `BUOY_NO_BROWSER=1`.

Is this computer not signed in? Then the MCP looks for a key in the env files of its folder. It checks that key with buoy.gg, so Node must be able to reach buoy.gg.

Your settings follow you to Desktop as well.

## Your live site

A live site can turn on Buoy for your own admins and testers, with no key in the build.

1. Add your site at [buoy.gg/dashboard/sites](https://buoy.gg/dashboard/sites). Use its address, like `https://app.example.com`.
2. Add `signIn` to `FloatingDevTools`:

```tsx
<FloatingDevTools modules={modules} signIn />
```

A "Sign in to Buoy" button shows in the corner. It opens a buoy.gg window that asks to let your site use Buoy. After that, Buoy opens, and it stays open after reloads.

Only show `FloatingDevTools` to your own people. Your app decides who sees it, the same as before.

Buoy on a live site needs a Pro or Business plan. A free account sees a note that asks for a plan.

## Phones and test builds

A phone app can't open a sign-in window. So it shows a code instead, as a QR code and as text. Use it for TestFlight, QA and store builds, where no key is in the app.

1. Add your app at [buoy.gg/dashboard/sites](https://buoy.gg/dashboard/sites). Type `app:` and then its id, like `app:com.acme.shop`. That is the iOS bundle id or the Android package.
2. Add `signIn` to `FloatingDevTools`:

```tsx
<FloatingDevTools signIn />
```

Tap "Sign in" in the corner. Tap "Open buoy.gg" to allow it on this phone. Or scan the QR code with any phone that is signed in to buoy.gg. Or go to buoy.gg/activate and type the code. Check the code, then tap Allow. Buoy opens in the app a few seconds later.

Buoy reads the app id from your Expo config. If it can't, pass it in: `signIn={{ appId: "com.acme.shop" }}`.

A code lasts 10 minutes and works once. Only allow a code shown on a device in your hand. If someone sends you a code, don't type it in.

The same plan rule applies: Buoy in a test or store build needs Pro or Business.

### Flutter

```dart
BuoyDevTools(
  signIn: const BuoySignIn(appId: 'com.acme.shop'),
  child: child,
)
```

On Flutter, Buoy runs in debug builds. So on a phone, this lets you skip `buoy login`.

### Swift

```swift
var config = BuoyConfig()
config.signIn = BuoySignInConfig()
Buoy.start(config)
```

Swift reads the app id from your bundle id.

### Android

```kotlin
Buoy.start(this, BuoyConfig(signIn = BuoySignInConfig()))
```

Android reads the app id from your package name.

### .NET MAUI

```csharp
builder.UseBuoy(options =>
{
    options.SignIn = new BuoySignInOptions();
});
```

MAUI reads the app id from your bundle id or package name.

## How long you stay in

You stay signed in until you sign out. Buoy renews your sign-in in the background. A sign-in ends only if no one uses it for 365 days.

On a Mac, Buoy keeps your sign-in key in Keychain. Other users can't read it. A backup of your Buoy files won't have it. Apps you run can still read the key.

On other computers, Buoy saves the key in `~/.buoy`. Only your user can read that file.

With no internet, Buoy keeps working for 7 days. Then the tools lock until it can check in.

If someone leaves your team, or you remove a site, Buoy stops for them within 12 hours.

## Your settings follow you

Sign in on two devices. Change a setting on one, and it shows up on the other. This works with a sign-in or a dev token. Plain keys and bot keys don't sync.

Only your settings move. Web calls you saved and other data Buoy caught stay on the device.

A new setting goes out a few seconds after you change it. Other devices get it when they start, or within 15 minutes.

## Teams

Business teams are run from the [Team page](https://buoy.gg/dashboard/team). A team admin can:

- invite people by email, up to the seats you bought;
- give each person a role, like dev or qa;
- pick which Buoy tools each role sees;
- see and remove the scenarios people shared with the team;
- remove people, which frees their seat;
- list the team's live sites, which every member then uses;
- list web calls to hide for the whole team;
- list React Query queries to hide, or the only ones to show.

Team lists add to each person's own lists. In the app, team items show a TEAM badge.

A role can see all tools, or just the tools on its list. A hidden tool only leaves the menu. It is not locked. Your app's own tools always show. When Buoy adds a new tool, it starts off for a role with a list.

People get a tool change at their next refresh, within 12 hours. To get it now, sign out and sign back in.

## Keys still work

You don't have to switch. A key you already use keeps working everywhere, and keys are staying. Use one if you'd rather not sign in, or for a build where no one can sign in.

One warning: don't build a key into a live website. A site's code is public, so anyone can copy the key and use your plan. For a live site, use [sign-in](#your-live-site). No key is in the build then.

A key turns Buoy on, but it does not say who you are. Some tools need to know. Ask Buoy on Buoy's AI needs your sign-in. So do Bug Links, team Scenarios and saved settings. In a build with a key, open the dial's settings and go to the Pro tab. Tap Sign in. You get a code, the same as in [Phones and test builds](#phones-and-test-builds). The key stays on. Buoy still opens for people who don't sign in.

To change accounts on a phone, open the dial's settings and go to the Pro tab. Tap Sign out. This ends your sign-in on this device, and it turns off any key too. A key built into the app stays off, even after a restart. Then sign in with a code, or tap "Turn Buoy back on". The code sign-in needs `app:` plus your app's id at buoy.gg/dashboard/sites.

After any sign-out, the app stops using dev tokens. This counts when you sign out of just the sign-in, too. A token in a file stays there, but the app doesn't use it. Dev tokens come back when you sign in again, tap "Turn Buoy back on" or set a key.

The web works the same way. After you sign out, click "Sign in" in the corner of the page. Sign in there, or click "Turn Buoy back on".

## Keys for bots and CI

Bots and CI can't click a sign-in button. On the Team page, a team admin can make a bot key. It starts with `bsk1_`. You see it once, so copy it right away.

Put the bot key where a license key goes, such as a CI secret that sets `EXPO_PUBLIC_BUOY_KEY`. Buoy trades it for a pass that lasts a day. Delete the key on the Team page, and the bot stops within a day.
