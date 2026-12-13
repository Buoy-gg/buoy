---
title: Sentry
seoTitle: "React Native Sentry Inspector — see what your app sends, before it bills you"
id: tools-sentry
description: "Inspect captured Sentry envelopes, reported drops and usage estimates. Local capture does not confirm delivery or billing."
---

<!-- ::platform-badge platform="both" -->

Inspect JavaScript Sentry envelopes and captured drop reasons before or as the SDK sends them. Use the tool to review payloads, resolved SDK configuration, and estimated quota usage.

<!-- ::tool-film id="sentry" -->

## Why this exists

A missing event can be caused by client configuration or processing before ingestion. Buoy helps inspect that part of the path. Its cost view estimates usage from observed envelopes; your Sentry plan and billing records determine actual charges.

## Installation

<!-- ::PM npm="npm install @buoy-gg/sentry" yarn="yarn add @buoy-gg/sentry" pnpm="pnpm add @buoy-gg/sentry" bun="bun add @buoy-gg/sentry" -->

The tool auto-appears in your `FloatingDevTools` menu and starts watching automatically:

```tsx
import { FloatingDevTools } from "@buoy-gg/core";

export default function App() {
  return (
    <>
      {/* your app */}
      <FloatingDevTools />  {/* Sentry tool auto-detected */}
    </>
  );
}
```

`@sentry/react-native` is an optional peer — without it the tool simply reports "SDK not found". Capture installs when your bundle evaluates, not when you open the tool, so the traffic `Sentry.init` sends during startup is already there the first time you look.

In a monorepo where Metro may resolve the SDK from package source rather than your app's copy, attach explicitly:

```tsx
import * as Sentry from "@sentry/react-native";
import { SentryRoot } from "@buoy-gg/sentry";

<SentryRoot getClient={Sentry.getClient} />
```

---

## What You Can Do

- **Inspect captured envelopes** — item types (`event`, `transaction`, `log`, `session`, `client_report`, `attachment`, `replay_event`), byte sizes, span counts, and available post-processing payloads. Capture does not confirm transport success or server ingestion.
- **See what a session costs** — errors, spans, replays, log and attachment volume, projected against a plan quota. Spans are the surprise: Sentry bills each one individually, so a single transaction is many units.
- **Find out where your event went** — a `beforeSend` that returned `null`, a sample-rate roll, dedupe, React Native tracing discarding an empty transaction, or a native rate limit.
- **Grade the config you're actually running** — the options `Sentry.init` resolved, not the ones you typed, flagged for quota risk, privacy, and correctness.
- **Catch personal data before it ships** — payloads are scanned for emails, tokens, card numbers and sensitive fields, reported by JSON path with the value redacted.

---

## How it works

The tool subscribes to the Sentry client's public `beforeEnvelope` hook — the same tee point Sentry's own Spotlight integration uses. It only observes: the envelope is never modified and your transport is untouched. To attribute drops it also wraps your `beforeSend` callbacks, passing their result through unchanged; your callback keeps full authority over what is sent.

When your `beforeSend` returns `null`, Buoy logs a drop. Buoy does not read that event. It keeps only the reason and a count.

Buoy hides secrets in the copy it keeps. A value under a key like `password`, `apiKey` or `Authorization` shows as `[removed:secret]`. So does a login token. The short line for each item hides them too. Emails stay, so the Audit tab can still find them.

Native rate limits and big payloads only show up in native SDK logs. Buoy does not hook those logs for you. To see them in Drops, set `debug: true` and pass each line to `noteNativeLog`:

```tsx
import * as Sentry from "@sentry/react-native";
import { noteNativeLog } from "@buoy-gg/sentry";

Sentry.init({
  dsn: "...",
  debug: __DEV__,
  onNativeLog: ({ message }) => noteNativeLog(message),
});
```

The inspector observes the SDK without changing its outgoing envelopes. Your Sentry SDK still sends its normal traffic. If you connect Desktop or MCP, captured data can also be read through that connection.

---

## Read it from your AI

With the [MCP server](../mcp), an agent can call `get_sentry_envelopes` to read the real exception, breadcrumbs and contexts **without waiting for ingestion; this does not prevent the SDK from sending the event**, `get_sentry_cost` for the billing picture, and `get_sentry_drops` when an event is missing.

Sentry's own MCP server reads issues that already reached sentry.io. This one reads the error on the device in front of you — along with the network request, storage, and state that caused it.

---

## What's Next

- [Network Monitor](./network) — the requests behind an error
- [Console](./console) — the logs around it
- [AI / MCP Server](../mcp) — let an agent read all three

---

## FAQ

### Does this send my data anywhere?

Your Sentry SDK sends its usual envelopes. Buoy displays its captured copy locally, and connected Desktop or MCP clients can read that copy. See [Telemetry](../telemetry) for separate Buoy account and telemetry traffic.

### Will it change what Sentry receives?

No. The envelope tee is read-only, and the `beforeSend` wrapper returns your callback's own answer untouched.

### Why does my transaction count as more than one unit?

A transaction can contain several spans. The Cost tab counts observed units to estimate usage; verify current billing rules and quotas against your Sentry plan.

### Can it see native crashes?

Not yet. Native crashes, release-health sessions and Session Replay uploads are sent by the native SDK and never pass through the JavaScript layer this tool observes.

## Web support

Pass your browser SDK's `getClient` to the `sentryGetClient` prop on `FloatingDevTools`. Envelope capture and the panels use the same code as on React Native. [Web installation](../web/installation#tool-setup) shows how to set it up. It also lists what else to install and what a browser can't do.
