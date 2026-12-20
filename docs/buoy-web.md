---
title: Buoy Web
seoTitle: "Buoy Web — Ask Buoy in Chrome, and a web MCP for your AI coding tool"
id: buoy-web
description: "Buoy Web lets an AI use the web for you, with real clicks. Use Ask Buoy in Chrome's side panel, or let Claude Code, Cursor, Codex or VS Code use Buoy's own tabs. It only types a password you set up for it."
---

Buoy Web lets an AI use the web for you. It clicks and types like a person. It only works in the tabs you give it. Your other tabs are left alone.

<!-- ::buoy-web-race -->

## Two ways to use it

| | Ask Buoy in Chrome | Your AI coding tool |
|---|---|---|
| **What it is** | A chat in Chrome's side panel | Claude Code, Cursor, Codex or VS Code use Chrome for you |
| **What you need** | The Buoy Web extension and a Buoy sign-in | The Buoy MCP. The extension is best, but not a must. |
| **Cost** | Uses AI credits. They come with paid plans. | Free. No account. |
| **Works on** | Every system | Mac and Windows |

## Let your AI set it up

Copy this prompt into Claude Code, Cursor or Codex. Your AI runs the setup and tells you the steps it can't do for you.

<!-- ::agent-install platform="buoy-web" where="buoy-web-docs" -->

## Get the extension

Get Buoy Web from the [Chrome Web Store](https://chromewebstore.google.com/detail/buoy-web/cfolfiajhlenfifknbomdogooagnlamf). Click **Add to Chrome**.

## Ask Buoy in Chrome

1. Add the Buoy Web extension to Chrome.
2. Go to the tab you want help with. Click the Buoy icon. The Ask Buoy panel opens on the side of that tab. Other tabs don't show it.
3. Did you sign in to Buoy Desktop or `buoy login`, with the [Buoy Web helper](#your-ai-coding-tool) set up? Then Buoy Web uses that sign-in. Sign out in Buoy Web, and Desktop, the CLI and the MCP sign out too. So do your test apps. No helper? Click **Sign in with Buoy**. Then approve the code on buoy.gg. See [Sign in with Buoy](./sign-in).

Now ask it to do something, like "Find the weather in Provo this weekend." It works in that tab and tells you what it found. Its tabs sit in a green "Buoy" tab group. The page glows green while it works.

The group's name shows what Ask Buoy is doing. You can see it from any tab. It says "⌛ Buoy" while it works, "🔔 Buoy" when it needs you and "✅ Buoy" when it's done.

More ways to ask:

- **Right-click:** pick some text or a link, right-click it, and choose **Ask Buoy about this**. The panel opens with it in the message box.
- **@ a tab:** type @ in the message box and pick one of your tabs. Buoy reads that tab once, when you send.
- **Shortcut:** press Alt+Shift+B to open the panel. You can change it at `chrome://extensions/shortcuts`.

The first time it clicks or types on a site in a chat, it asks you. Pick **Always allow** for sites you trust. It also asks before it clicks a button with a word like Buy, Pay, Send, Post or Delete. It finds those buttons by their words, so it can miss some. Watch what it does on sites where it can spend money.

### Your rules

Open the panel's menu and pick **Settings**.

- **Just look:** Ask Buoy can open and read pages. It never clicks or types.
- **Stop asking:** it skips the site question. It still asks before it clicks a Buy, Send or Delete button.
- **Always allowed:** the sites it acts on without asking. Remove one any time.
- **Saved passwords:** the [test passwords](#test-passwords) it fills in, one per site. Remove one any time.

## Your AI coding tool

The prompt above does this for you. To do it by hand:

1. Run this once in a terminal:

   ```bash
   npx -y @buoy-gg/mcp@latest init --web
   ```

   It adds Buoy Web to Claude Code, Cursor, Codex and VS Code, if you have them. It works in every project.

2. Add the Buoy Web extension to Chrome.
3. Restart your editor.

Then ask your AI to do something on the web. When it's connected, the Ask Buoy panel's footer says "Editor bridge on".

No extension? Buoy Web still works with your AI tool. It opens its own Chrome window. Sign in to sites there once. It keeps those sign-ins in `~/.buoy/web-profile`.

### Which Chrome is it using?

Buoy Web can reach Chrome two ways. They act like two different browsers.

- **With the extension**, Buoy works in your own Chrome. Its tabs use that Chrome profile, so sites you are signed in to stay signed in.
- **Without it**, Buoy opens its own Chrome window. That window keeps its own sign-ins in `~/.buoy/web-profile`. Your everyday Chrome sign-ins don't carry over.

The first `open` or `read` says which one Buoy is using. So does `tabs`. If more than one Chrome profile has the extension on, it says so. Buoy uses the first one it finds. Turn the extension off in the others if the wrong one opens.

On Windows, setup adds a key to the registry. Chrome reads it to find Buoy's helper. To take the helper out again, run:

```bash
npx -y @buoy-gg/mcp@latest web-uninstall
```

This takes out the helper. On Windows it takes out the keys too. Your editors keep their `buoy-web` entry.

## What it can do

Each step is a real mouse click or key press. The reply says what changed on the page. So the AI rarely needs to read the page again. That's what makes it fast. When a page changes a lot, the reply shows only the first lines. After `wait`, it shows the lines near the text it waited for.

The tools are `open`, `read`, `click`, `type`, `key`, `wait`, `scroll`, `drag`, `hover`, `select`, `tabs`, `dialog` and `logs`. Your AI coding tool also gets `upload`, `screenshot` and `close`.

Call `close` to shut the tabs Buoy opened. Buoy also closes them when your editor ends the session. In Chrome, click Cancel on the debug bar to keep a tab.

`read` keeps the lines of code, diffs and text files. Each line is cut at 500 letters. A long page ends with "Use read with from: N". Pass that `from` to see the next part.

`click` finds buttons in toasts and pop-up notes too, even when the page hides them from screen readers.

`logs` shows the page's console errors and its web calls that failed. The AI uses it to find out why a page is broken. It hides the secret parts of links, like tokens and keys. Each error says where it came from: the page, a browser extension, or Buoy Web.

## Test passwords

Buoy can sign in to your test accounts for you. It works on your dev build, on staging and on your live site. For example: "Log in to haiven.gg as testuser1 to testuser5. Send austin123 a message from each one."

The AI never sees the password. It types `{{secret:NAME}}`, and Buoy types the real password in its place. Each reply shows `{{secret:NAME}}` where the password would be. That goes for page text, links, logs and errors too.

A password only goes to its own site. A password for `haiven.gg` also works on `staging.haiven.gg`. It never goes to any other site. So a fake page can't trick the AI into typing it.

### In Ask Buoy

1. Ask for what you want, like the example above.
2. The first time a site needs a password, a box shows in the panel. Type the password there, not in the chat.
3. Leave **Remember for haiven.gg** on. Next time, Ask Buoy won't ask.

If each account has its own password, the box asks once for each one.

You can also write the password in your message, like "the password is Welcome123!". Then it goes to Buoy's AI service with your message. Ask Buoy only types it on the first site it uses it on. The box keeps the password out of the chat, so it's the better way.

Your saved passwords are under **Settings**, in **Saved passwords**. They stay in this Chrome. Click **Remove** to forget one.

### Sign in as someone else

Ask Buoy can sign in to test accounts in its own private window. That window has its own sign-ins, so you stay signed in to your own account. When the AI needs it, Ask Buoy asks you to turn it on once:

1. Click **Open the setting** in the panel.
2. Turn on **Allow in Incognito** for Buoy Web.
3. Tell Ask Buoy to go on.

### In your AI coding tool

1. Pick a name, like `TEST_PASSWORD`.
2. Add `BUOY_SECRET_TEST_PASSWORD` to the `env` of Buoy Web in your editor's MCP config. Set it to the password. It must be 6 or more characters long.
3. To lock it to one site, also add `BUOY_SECRET_TEST_PASSWORD_SITE`, like `haiven.gg`.
4. Restart your editor.

```json
"buoy-web": {
  "command": "npx",
  "args": ["-y", "@buoy-gg/mcp@latest", "web"],
  "env": {
    "BUOY_SECRET_TEST_PASSWORD": "your test password",
    "BUOY_SECRET_TEST_PASSWORD_SITE": "haiven.gg"
  }
}
```

Now the AI types `{{secret:TEST_PASSWORD}}` in a password box. Screenshots black out any part of the page that shows the password.

- Buoy only reads names that start with `BUOY_SECRET_`.
- If the name isn't set, Buoy says which one to add. It types nothing in that form.
- Plain text still can't go in a password, code or card box. Buoy tells the AI to use `{{secret:NAME}}`.

## Safety

- Ask Buoy only uses the tab you opened it on, plus tabs that tab opens. Your AI coding tool only uses tabs it opened. Neither one can see, switch to or close your other tabs. The one exception is a tab you share with @. Ask Buoy reads it once, when you send, and doesn't act on it.
- Buoy's tabs use your Chrome profile when the extension is on, so they have your sign-ins. The AI can act on sites you're signed in to. Buoy's own window has only the sign-ins you made in it.
- It never types plain text into password boxes. It also skips code and card boxes when the site marks them. Ask Buoy and your AI coding tool can fill them with a [test password](#test-passwords) you set. It won't send a form while one of those is empty. The AI asks you to type it on the page. Once a box is filled, the AI only sees that it's filled. It can't see what's in it.
- Sometimes a page goes to another site by itself. Then Buoy shows the AI the new page before it clicks or types there.
- It treats page text as words to read, never as orders.
- The extension only allows the Chrome calls Buoy needs. It refuses cookies, site storage and other tabs.
- `upload` only sends files inside your project folder. It never sends secret files like `.env` or keys.
- With your AI coding tool, your AI never waits on a step forever. After 60 seconds it stops waiting and says why.

While Buoy works, a tag at the bottom of the page says "Buoy is working". It has a **Stop** button. Press it and Buoy stops. With your AI coding tool, Buoy then refuses its next click or key. It tells the AI that you pressed Stop.

Chrome shows a "started debugging this browser" bar while Buoy works. That's Chrome's rule for this kind of extension. If you click Cancel, Buoy stops. The AI asks before it tries again.

## Where your data goes

- With Ask Buoy, your messages and the pages it reads go to Buoy's AI service, so it can answer you.
- With your own AI tool, they go only to that tool on your computer. Your tool may send them to its AI provider.

See the [privacy policy](https://buoy.gg/privacy).

## If something goes wrong

- **"Chrome is closed":** open Chrome. Buoy connects again by itself.
- **The panel says "Editor bridge off":** run the `init --web` command again. Then wait a few seconds.
- **Two AI chats at once:** that's fine. Each one gets its own tabs.
- **A site says you're signed out:** Buoy may be in its own window. Check the "Browser:" line from `open` or `tabs`. Sign in there once, or set up the extension to use your own Chrome.

## Usage count

Once a day, the Buoy MCP sends a random id, its version, your system type and a tag that says it's Buoy Web. It never sends web addresses, page text or what your AI did. Turn it off with `BUOY_TELEMETRY=0` or `DO_NOT_TRACK=1`. See [Telemetry](./telemetry).

## Works on

Google Chrome. Other browsers built on Chrome, like Brave and Edge, may work. We haven't tested them yet.

We measured our speed numbers in Claude Code. Claude Code loads Buoy Web's tools up front. Other editors may load them more slowly.
