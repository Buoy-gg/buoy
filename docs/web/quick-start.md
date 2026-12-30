---
title: Quick Start
seoTitle: "React Web DevTools Setup — install Buoy in a React web app"
id: web-quick-start
description: "Get Buoy running in a React web app: install the web entries, register your tools, and open the floating menu in the browser."
---

Add Buoy to a React web app and open the floating menu. The examples use Vite; any bundler that reads the `browser` export condition works. [Frameworks](./frameworks) has the setup for Next.js, React Router and TanStack Start.

## Let your agent do it

Your coding agent can set up Buoy for you.
Use Claude Code, Cursor or Codex. Copy the prompt and paste it into your agent. Then review its changes.

<!-- ::agent-install platform="web" where="docs-web-quick-start" -->

To install by hand, follow the steps below.

## 1. Install

<!-- ::PM npm="npm install @buoy-gg/core @buoy-gg/network @buoy-gg/storage react-native-web@0.21" yarn="yarn add @buoy-gg/core @buoy-gg/network @buoy-gg/storage react-native-web@0.21" pnpm="pnpm add @buoy-gg/core @buoy-gg/network @buoy-gg/storage react-native-web@0.21" bun="bun add @buoy-gg/core @buoy-gg/network @buoy-gg/storage react-native-web@0.21" -->

For plain Markdown readers, the command is:

```bash
npm install @buoy-gg/core @buoy-gg/network @buoy-gg/storage react-native-web@0.21
```

Add other tools the same way. Your app doesn't need React Native or Expo.

## 2. Sign in

Open [Buoy Desktop](../desktop) on your computer and sign in. Or run this in any folder:

```bash
npx --package=@buoy-gg/core buoy login
```

Keep Desktop or the MCP open. Then a dev server on `localhost` gets a dev token from it by itself. You don't need a key file. Your dev server must set `NODE_ENV` to `development`. Vite does this, so don't set `NODE_ENV=production` in your shell. See [Sign in once on your computer](../sign-in#sign-in-once-on-your-computer).

To put a token in a file instead, run the same command in the app directory. In a Vite app, the CLI writes a dev token as `VITE_BUOY_KEY` in `.env.development.local`. Restart the dev server afterward. The token works in dev builds for 30 days. Keys still work too: see [Sign in with Buoy](../sign-in#keys-still-work).

## 3. Add the Vite plugin

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { buoy } from '@buoy-gg/core/vite';

export default defineConfig({
  plugins: [react(), buoy()],
});
```

The plugin finds the Buoy tools you installed and loads them.
It also adds Buoy's early hook to `index.html`.
The hook lets render tools see React.
It also lets Network show calls from page load.
Not using Vite? See [Installation](./installation#without-the-vite-plugin).

## 4. Mount Buoy

```tsx
import { BuoyDevTools } from '@buoy-gg/core/web/auto';

export function App() {
  return (
    <>
      {/* your app */}
      <BuoyDevTools />
    </>
  );
}
```

`BuoyDevTools` reads the `VITE_BUOY_KEY` that `buoy login` wrote. With no key, it asks Desktop or the MCP for one.
It shows Buoy in dev builds.
Release builds don't load Buoy's tools or menu.
They still load the early hook.
It stays off unless Buoy ran in that browser in the last week.
Mount it inside the providers your tools read.
Examples are `QueryClientProvider` and the Redux `Provider`.

Reload the page. The floating menu appears, and Network lists the page's requests, including the ones made before Buoy loaded.

## 5. Connect Buoy Desktop or your AI (optional)

```bash
npm install @buoy-gg/external-sync
```

The plugin adds it like any other tool.
Open [Buoy Desktop](../desktop) and the tab appears in the device switcher.
The [MCP server](../mcp) needs this package too. It lets your AI see the app.

More detail, including the setup for each tool, is in [Installation](./installation).
