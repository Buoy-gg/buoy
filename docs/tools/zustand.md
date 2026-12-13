---
title: Zustand DevTools
seoTitle: "Zustand DevTools for React Native: State and Diffs"
id: tools-zustand
description: "Watch Zustand stores change in your React Native app. Use Buoy to see state and diffs, jump back to a saved state, or reset a store."
---

<!-- ::platform-badge platform="both" -->

Inspect registered Zustand stores, current values, and recorded changes. Use the diff to find which keys changed, then test a retained state with Jump or restore the initial state with Reset.

<!-- ::tool-film id="zustand" -->

<!-- ::zustand-live-demo -->

## Installation

<!-- ::PM npm="npm install @buoy-gg/zustand" yarn="yarn add @buoy-gg/zustand" pnpm="pnpm add @buoy-gg/zustand" bun="bun add @buoy-gg/zustand" -->

---

## Setup

Pass your stores directly to `FloatingDevTools` via the `zustandStores` prop — no separate setup call needed.

```tsx
import { FloatingDevTools } from '@buoy-gg/core';
import { useCounterStore } from './stores/counter';
import { useAuthStore } from './stores/auth';
import { useCartStore } from './stores/cart';

const stores = {
  counterStore: useCounterStore,
  authStore: useAuthStore,
  cartStore: useCartStore,
};

export function DevTools() {
  return <FloatingDevTools zustandStores={stores} />;
}
```

---

## State Change List

Every state update is captured with rich metadata:

- **Store Name** — Which store changed, color-coded for quick identification
- **Category Badge** — SET, REPLACE or HYDRATE. HYDRATE marks a saved value coming back from disk.
- **Changed Keys** — Top-level keys that changed in this update
- **Diff Summary** — Quick overview of additions, removals, and modifications
- **Timestamp** — When the change happened
- **Duration** — How long the update took (middleware mode only, flags >16ms)

Free shows the 25 newest changes. Your search and filters run first.

---

## Detail View

Tap any state change to see three tabs:

### Change Tab
See the store, the time, the keys that changed and the value passed to `set`. The Jump, Reset Store and Copy State buttons are here too.

### State Tab
Look through the full state after this change. Each part of the tree opens and closes.

### Diff Tab
See what changed, side by side. Added keys are green, removed keys are red and changed keys are yellow. Pick the tree view or the split view.

To see a store's current state, open its card on the Stores tab.

---

## Advanced: `buoyDevTools()` middleware

For precise partial state capture and timing data, wrap individual stores:

```tsx
import { create } from 'zustand';
import { buoyDevTools } from '@buoy-gg/zustand';

const useCounterStore = create(
  buoyDevTools(
    (set) => ({
      count: 0,
      increment: () => set((s) => ({ count: s.count + 1 })),
    }),
    { name: 'counterStore' }
  )
);
```

Works with middleware chaining (persist, immer, etc.):

```tsx
import { persist } from 'zustand/middleware';

const useAuthStore = create(
  buoyDevTools(
    persist(
      (set) => ({ user: null, login: (u) => set({ user: u }) }),
      { name: 'auth-storage' }
    ),
    { name: 'authStore' }
  )
);
```

---

## Performance Monitoring

Catch performance issues before they impact users (middleware mode):

- **Update Timing** — Millisecond-precision duration for every state update
- **Slow Update Detection** — Updates taking >16ms (frame budget) are flagged with warnings
- **State Change Indicators** — Quickly identify updates that actually modified state

---

## Editing a Store

Expand a store's card on the Stores tab and tap **Edit state** — the same full-screen tree editor the Storage tool uses: tap a row to select it, double-tap to type a new value, restructure with the docked actions, then write everything in one save. Works for in-memory and persisted stores alike (a persisted store's `persist` middleware writes the disk copy itself on save — no storage detour).

Saves are **merge-only**. However deep the edit, it is written as `setState({ changedTopLevelKeys }, false)`, which by construction cannot delete a top-level key and cannot touch the action functions your store keeps in state. Two things follow from that:

- **A top-level key can be changed but not removed or renamed.** A zustand merge can't delete, so Remove is disabled on top-level rows, and a raw-JSON edit that drops a key is refused at save with the key named. (For a persisted store, delete the key from its saved copy in the Storage tool and tap "re-read saved value" instead.)
- **Your actions survive, and untouched keys keep the app's value.** The save carries only what you changed — a key the app wrote while you were editing, and you didn't touch, stays the app's.

A store whose state isn't a plain object, or that keeps a function nested inside a data key, says so on the card instead of offering the button. Each save lands in the change log as one ordinary recorded change.

## Features

### Search & Filter
Find state changes by store name or changed keys, or filter to show only updates that modified state.

### Jump to State
Restore any store to a previously captured state — instantly see how your app looked at any point in history.

### Reset Store
Reset any store back to its initial state in one tap — no need to restart the app.

### Rehydration, Told Apart
A store behind zustand's `persist` middleware changes on its own at startup,
when its value comes back off disk. Buoy labels that update **HYDRATE** rather
than drawing it as an ordinary `setState` — so the one change none of your code
made is the one you can pick out of the log, and every later write to the same
store is still marked **PERSISTED**. Only stores passed through `zustandStores`
get the HYDRATE label. A store with only the `buoyDevTools` middleware does not.

### Store Color Coding
Each store gets a consistent color across the UI for easy visual tracking when monitoring multiple stores.

### Persist Awareness
Auto-detects stores using Zustand's `persist` middleware and tags changes accordingly.

### Copy to Clipboard
Export state data or diffs for debugging, bug reports, or test fixtures (Pro).

### Recording Toggle
Pause state capture when you need to focus, resume when ready.

---

## What It Can't Do

**Stores are not auto-discovered.** A Zustand store is a plain function with no registry to enumerate, so Buoy cannot find yours the way it finds a Redux store. Pass them to `FloatingDevTools` via `zustandStores`, or wrap a store with the `buoyDevTools` middleware. If nothing is registered, the tool says so rather than showing an empty list.

**The value passed to `set` and timing need the middleware.** The `zustandStores` route watches state, so it can tell you *what* changed. `buoyDevTools` sits inside the setter, so it also records the value passed to `set` and how long the update took. Neither one records action names.

**A store can use both.** Say a store has `buoyDevTools` and is also in `zustandStores`. Buoy logs each change just once. It shows the store under the middleware's `name`. Calls to `useStore.setState` from outside the store still show up too.

## What's Next

- [Redux DevTools](./redux) — Redux action monitor with state diffing and time-travel
- [React Query DevTools](./react-query) — TanStack Query inspection
- [Network Monitor](./network) — Inspect supported HTTP requests
- [Storage Explorer](./storage) — Browse and edit AsyncStorage & MMKV

---

## FAQ

### How do I debug Zustand state in React Native?

Install `@buoy-gg/zustand` and register your stores — they appear in the on-device browser with live state, an update stream, and diffs. No Redux DevTools bridge or web debugger needed.

### Can I see which store update caused a bug?

Yes — the event stream timestamps every update with the store name and changed key, and each event has a before/after diff.

## Web support

Register live stores with watchStores. The shared browser panel edits the same store objects used by the app. Import it from the package's `/web` entry (7.0.41 or later). See [Web installation](../web/installation#tool-setup) for registration, dependencies, and browser boundaries.
