<div align="center">

# @buoy-gg/images

Inspect image loads observed by Buoy's supported image hooks, including timing, dimensions and estimated decoded memory.

<a href="https://buoy.gg/buoy/latest/docs/tools/images"><b>Images guide</b></a> &nbsp;·&nbsp; <a href="https://buoy.gg">buoy.gg</a> &nbsp;·&nbsp; <a href="https://github.com/Buoy-gg/buoy">All tools</a>

[![npm version](https://img.shields.io/npm/v/@buoy-gg/images?style=flat-square&labelColor=10302a&color=2a9d78)](https://www.npmjs.com/package/@buoy-gg/images) [![npm downloads](https://img.shields.io/npm/dm/@buoy-gg/images?style=flat-square&labelColor=10302a&color=2a9d78&label=downloads%2Fmonth)](https://www.npmjs.com/package/@buoy-gg/images)

<a href="https://buoy.gg/buoy/latest/docs/tools/images"><img src="https://raw.githubusercontent.com/Buoy-gg/buoy/main/.github/readme/tools/images.png" alt="Watch the Images film on buoy.gg" width="640" /></a>

</div>

## Install

```bash
npm install @buoy-gg/core @buoy-gg/images
```

Then make this the first line of your entry file, like `index.js`:

```js
import "@buoy-gg/images/register";
```

It has to come first, so Buoy can see each React Native `<Image>`. expo-image works either way. Images then shows up in the menu. Open it to see the image loads from this session.

The [Images guide](https://buoy.gg/buoy/latest/docs/tools/images) covers setup, what it captures and its limits. New to Buoy? Start with the [Quick start](https://buoy.gg/buoy/latest/docs/quick-start).

Buoy keeps its own images and tool previews out of this view.

---

<sub>Part of <a href="https://buoy.gg">Buoy</a>, developer tools that live inside your app. Proprietary software. © Buoy LLC. <a href="https://buoy.gg/terms">Terms</a></sub>
