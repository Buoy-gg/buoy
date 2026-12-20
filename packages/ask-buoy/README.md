<div align="center">

# @buoy-gg/ask-buoy

An AI chat inside your React Native app. It can look at your app and act on it through the Buoy tools you installed. Your rules decide what it may do. Each tool's setup decides what it can reach.

<a href="https://buoy.gg/buoy/latest/docs/tools/ask-buoy"><b>Ask Buoy guide</b></a> &nbsp;·&nbsp; <a href="https://buoy.gg">buoy.gg</a> &nbsp;·&nbsp; <a href="https://github.com/Buoy-gg/buoy">All tools</a>

[![npm version](https://img.shields.io/npm/v/@buoy-gg/ask-buoy?style=flat-square&labelColor=10302a&color=2a9d78)](https://www.npmjs.com/package/@buoy-gg/ask-buoy) [![npm downloads](https://img.shields.io/npm/dm/@buoy-gg/ask-buoy?style=flat-square&labelColor=10302a&color=2a9d78&label=downloads%2Fmonth)](https://www.npmjs.com/package/@buoy-gg/ask-buoy)

<a href="https://buoy.gg/buoy/latest/docs/tools/ask-buoy"><img src="https://raw.githubusercontent.com/Buoy-gg/buoy/main/.github/readme/tools/ask-buoy.png" alt="Watch the Ask Buoy film on buoy.gg" width="640" /></a>

</div>

## Install

```bash
npm install @buoy-gg/core @buoy-gg/ask-buoy
```

Ask Buoy needs Pro, Business or a trial. It runs on Buoy's hosted AI by default. You can also link it to your own AI chats on your Mac or PC through Buoy Desktop (T3 Code, Claude, Codex, Cursor, and OpenCode). Both chats stay in sync live, and messages stay locked end to end. Or pass your own model endpoint to `<FloatingDevTools />` with the `askBuoy` prop. It tells you each action it takes. It offers undo when it can. Some changes can't be undone.

Ask Buoy checks short requests for typos on the device. For example, it can read `go offlne` as `go offline`. Set `context.askFix` to `"off"` to skip this check.

Ask Buoy checks short requests for typos on the device. For example, it can read `go offlne` as `go offline`. Set `context.askFix` to `"off"` to skip this check.

The [Ask Buoy guide](https://buoy.gg/buoy/latest/docs/tools/ask-buoy) covers setup, what it sees and its limits. New to Buoy? Start with the [Quick start](https://buoy.gg/buoy/latest/docs/quick-start).

---

<sub>Part of <a href="https://buoy.gg">Buoy</a>, developer tools that live inside your app. Proprietary software. © Buoy LLC. <a href="https://buoy.gg/terms">Terms</a></sub>
