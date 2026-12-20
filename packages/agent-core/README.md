# @buoy-gg/agent-core

This is the engine behind Ask Buoy. It has no screen of its own. It does not import React, React Native or Node built-ins.

Here is what it holds:

- **Short requests.** Ask Buoy can fix a typo like `go offlne` on the device. Set `context.askFix` to `"off"` to skip this step.
- **Tool list.** All Buoy tool actions come from one source file. Each action has a JSON Schema for its params. The params are checked before the action runs. Each action is marked as a read, a write or a destructive change. Some actions need a dev build. In a release build, the engine turns those down and says why. It never fakes a win.
- **Turn loop.** It streams from the model in the Anthropic or OpenAI wire shape. It uses prompt caching when the provider has it. It runs tools and lets reads that don't depend on each other run side by side. It hides secrets in results by field name and by how the value looks. It drops Buoy's own web calls. It spots loops. It shrinks old history before it drops rounds. It caps steps and time. Every `done` has a `stopReason`. Rounds that hold a change still in place are dropped last. A throttled or too-big request is tried again only if the stream gave nothing back, so nothing runs twice.
- **Evidence store.** It keeps every result in full, after secrets are hidden. Results over 24k get cut for the model. `ask-buoy.retrieve` can read any part of the full result. It can also show what the model saw before a write. It lives in memory for one session and is never saved.
- **Outcome checks.** Twelve actions get checked after they run. These cover storage, store and cache edits, moving to a screen, override rules and taps. They also cover forced query errors, loading states and app lifecycle steps. The result goes in the tool result and on a `tool-verified` event. It is one of three words. `verified` means it worked. `unverified` means it landed but can't be seen yet, and it says what would show it. `failed` gets one fix, never a repeat.
- **Token math.** Budgets are in tokens. The engine turns them into characters at a rate it measures from the provider's own usage reports. It does not guess 4 characters per token.
- **App sketch.** The tools build a small picture of the running app with no values in it. It lists route paths, storage keys and store keys. It lists query keys, with the ones on screen first. It shows the item **shape** of each list in a store that has items. Empty lists are marked as unknown, so the model doesn't guess. The sketch has limits on depth, width and total characters. So a store with a few hundred records can't turn the sketch into the biggest thing in the prompt.
- **Undo list.** It tracks what the agent changed and how to put it back. It reads storage and query cache values before it writes them. So undo puts back the exact old value. A change that can't be undone is marked as lasting. It is never hidden.
- **Rules.** Destructive actions wait for a person to tap yes by default. You can set allow and deny rules, ask on each call, or turn on read-only mode. SecureStore values stay hidden unless you turn that gate on. `requestApproval` may return `{ approved, reason, trust }`. A note sent with a "no" goes to the model word for word. `trust` skips the card for that action for the rest of the session. It only skips the ask. It never gets past your rules.
- **Procedures.** `context.procedures` are your app's playbooks. The prompt has only `id — summary` for each one. The engine serves the full text through `ask-buoy.openProcedure`.
- **Blocks.** `buoy_ui` is a fixed list of UI blocks. The model uses them to build rich answers. The engine also makes receipts from tool results.

A host gives the model endpoint, protocol, model and the actions it can reach. It also gives a `dispatch(toolId, action, params)` function. The host must check account access and sign model requests. It must also handle permissions and app lifecycle events.

## Use it

For a chat screen in React Native, use [`@buoy-gg/ask-buoy`](https://www.npmjs.com/package/@buoy-gg/ask-buoy). It is built on this engine and installs it for you.

Use this package by itself only for a custom host. The code below is a sketch, not a full app. `endpoint`, `model`, `myDispatch`, `myReadSnapshot` and `availableActions` come from your host.

```ts
import { createAskBuoySession } from "@buoy-gg/agent-core";

const session = createAskBuoySession({
  endpoint, protocol: "anthropic", model,
  dispatch: myDispatch,           // (toolId, action, params) => Promise<unknown>
  readSnapshot: myReadSnapshot,   // (toolId) => Promise<unknown>; console, network, route and env reads need it
  availableActions,               // what this host can actually reach
  isRelease: false,
});

for await (const event of session.send("what did the last network call return?")) {
  // text deltas, reasoning, tool starts/ends, blocks, approvals, token usage
}
```

The built-in tool list checks each action and its params. Only list actions your host can run. For rules and custom tools, see the [Ask Buoy guide](https://buoy.gg/buoy/latest/docs/tools/ask-buoy).

## Docs

**[Ask Buoy guide](https://buoy.gg/buoy/latest/docs/tools/ask-buoy)**

## License

See [buoy.gg](https://buoy.gg) for licensing.
