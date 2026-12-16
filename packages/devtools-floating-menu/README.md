<div align="center">

# @buoy-gg/core

A floating menu of dev tools for your app. Add tools to check web calls, state and storage. You can check speed too.

<a href="https://buoy.gg/buoy/latest/docs/quick-start"><b>Quick start</b></a> &nbsp;·&nbsp; <a href="https://buoy.gg">buoy.gg</a> &nbsp;·&nbsp; <a href="https://github.com/Buoy-gg/buoy">All tools</a>

[![npm version](https://img.shields.io/npm/v/@buoy-gg/core?style=flat-square&labelColor=10302a&color=2a9d78)](https://www.npmjs.com/package/@buoy-gg/core) [![npm downloads](https://img.shields.io/npm/dm/@buoy-gg/core?style=flat-square&labelColor=10302a&color=2a9d78&label=downloads%2Fmonth)](https://www.npmjs.com/package/@buoy-gg/core)

<a href="https://buoy.gg"><img src="https://raw.githubusercontent.com/Buoy-gg/buoy/main/.github/readme/film.png" alt="Play the 53-second Buoy film on buoy.gg" width="640" /></a>

</div>

Capacitor / Ionic (Beta) uses this package through `/web`.
See the [setup guide](https://buoy.gg/buoy/latest/docs/capacitor) for steps and limits.

## Install

```bash
npm install @buoy-gg/core @buoy-gg/network
npx --package=@buoy-gg/core buoy login
```

Put `<FloatingDevTools />` inside your app's providers. The login command signs in your computer. Or sign in from Buoy Desktop. Keep Buoy Desktop or the MCP open. Then dev builds in sims, emulators, Android phones on USB and on `localhost` get a dev token by themselves. You don't need a key file. Sign out on your computer, and your test apps sign out too. In an app folder, the command also writes a dev token for dev builds. Use that on a real iPhone on USB or a phone on Wi-Fi. On Expo, the token goes in `.env.development.local`. Buoy reads it by itself. React Native CLI apps get `BUOY_KEY` in `.env.local`. Pass it to `Buoy.init` with your own env setup. A key from buoy.gg still works as a backup, for CI and release builds too. See [Sign in with Buoy](https://buoy.gg/buoy/latest/docs/sign-in).

The [Quick start](https://buoy.gg/buoy/latest/docs/quick-start) walks through the full setup, and [every tool](https://buoy.gg/buoy/latest/docs/overview) has its own guide.

## Three.js on web

Use `mountBuoy(options)` from `@buoy-gg/core/web` in plain Three.js. It takes the same props as `<FloatingDevTools>`. Call its return value to remove Buoy. Load `@buoy-gg/core/web/register` before your app. See the [Three.js guide](https://buoy.gg/buoy/latest/docs/web/three) for setup and limits.

---

<sub>Part of <a href="https://buoy.gg">Buoy</a>, developer tools that live inside your app. Proprietary software. © Buoy LLC. <a href="https://buoy.gg/terms">Terms</a></sub>
