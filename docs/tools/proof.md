---
title: Buoy Proof
seoTitle: "Buoy Proof: your AI agent proves each bug on the real app"
id: tools-proof
description: "Your AI agent plays each bug on the running app two times. Each bug gets a picture with a circle on it. You pick which bugs to post to the PR. After a fix, the same steps run again and show Before and Now."
---

Your AI agent says it found a bug. Is it real? Your agent says it fixed it. Did it?

Buoy Proof checks both on the real app. The agent plays each bug two times. If code sees it both times, the bug gets a card. The card has a picture with a hand-drawn circle on the bug. You keep or drop each card in Buoy Desktop. Then you post the ones you kept to the PR. After a fix, the same steps run again. The picture shows Before and Now.

It runs in the Buoy MCP. The tools all start with `proof_`.

## What you get

- **One simple picture.** Each bug gets a number and title, one plain line and a picture with a circle on it.
- **A deck in Buoy Desktop.** Swipe right to keep a bug. Swipe left to drop it. Only kept bugs get posted.
- **A short post.** It is just "**4 bugs**" and the picture, from your own GitHub login.
- **A Before and Now picture.** After a fix, each bug says Fixed, Still broken or Can't tell.
- **A green Verified sheet.** You get this when no bug shows on the screens it checked.
- **A video, if you ask.** It is one new take of the bug, or of the fix.

Only code sets each answer. The agent can't mark a bug real or fixed by hand.

## Your first proof in 2 minutes

Do this once in your app's folder:

1. Set up the Buoy MCP. This also adds the `buoy-proof` skill for Claude Code.

   ```bash
   npx -y @buoy-gg/mcp@latest init
   ```

2. Open your app on the iOS Simulator or an Android device.

Then give your agent a PR link:

```text
buoy review https://github.com/acme/app/pull/412
```

No link? It uses the PR for the branch you are on.

Your agent gets the PR's app running, the way it always does. Buoy tests what is open. The agent picks what to test from the PR and from what you say.

The first time, Buoy asks 3 quick questions. Each one has a default picked. After that it uses your picks and says so in one line.

When it is done, open the **Proof** tab in Buoy Desktop. Keep or drop each bug, then tap **Post**. On your own PR, say "fix them", or "fix 1 and 3". The agent fixes the code and makes the Before and Now picture.

## How a card is proved

The agent writes a small recipe for each bug:

- **ready**: checks that the screen is set to go. Both `ready` and `end` take one check or a list.
- **steps**: the taps and typing that show the bug.
- **bug**: a yes or no check that is true when the bug shows.
- **good**: a yes or no check that is true when it works.

Text checks ignore case by default. For copy bugs, `{expect, matchCase: true}` or `{expectGone, matchCase: true}` matches capitals. To catch a line shown twice, `{count: {text, atLeast, atMost}}` counts separate copies on screen. Views that overlap for one copy count once. A duplicate bug is `{count: {text: "Member since", atLeast: 2}}`. Its good check is `{count: {text: "Member since", atLeast: 1, atMost: 1}}`.

Each try starts the app fresh. Code runs the steps, then reads the checks. A bug is **Reproduced** only when it shows in 2 of 2 tries. A quick check runs 1 try. It can only say **Likely**.

After a fix, `proof_recheck` runs the same steps again. It says **Fixed** only when all of this is true:

- the code changed,
- it ran on the same device and screen size,
- the bug did not show in 2 tries,
- and the good check passed.

If any read fails, it says **Can't tell**. It never guesses Fixed.

## The tools

| Tool | What it does | Plan |
|---|---|---|
| `proof_issue` | Plays one bug on the app and saves its card | Free |
| `proof_recheck` | Runs saved cards again after a fix | Free |
| `proof_sheet` | Makes the sheet as HTML, PNG and markdown | Free |
| `proof_dismiss` | Drops a card with a short note, or brings it back | Free |
| `proof_amend` | Fixes a card's title, note, expected text, severity or code links | Free |
| `proof_pick` | Keeps or drops a card for the post, when you say so in chat | Free |
| `proof_settings` | Reads and saves your review picks | Free |
| `proof_post` | Posts the kept cards to your GitHub PR | Free |
| `proof_watch` | Lists, adds or stops the PRs Buoy watches | Free |
| `proof_close` | Closes a run when you are done, opens it again, or deletes it | Free |
| `proof_video` | Films one new take of a card | Pro |

The MCP also has 3 prompts: `proof-review`, `proof-quick` and `proof-fix`.

## What the picture shows

- The top line says how many bugs, like "2 bugs in Haiven".
- It shows only the cards you kept.
- Each card has a kind tag, like Serious or Nit. Then come its number and title, then one plain line.
- If you added a note, it shows as a "Note:" line.
- Then comes the screen, with a red hand-drawn circle on the bug.
- A `count` bug check gets one circle for each copy.
- Text fields that hold text are blacked out. Password fields always are.
- After a fix, each title ends with **Fixed**, **Still broken** or **Can't tell**.
- "Before" has a red circle. "Now" (or "After" on a new-PR run) has a green circle for **Fixed**. It has a red circle for **Still broken** or **Can't tell**.
- Portrait and square comparison pairs (Before / After, Before / Now, Before step / After step) sit side-by-side automatically (`layout: "auto"`). Wide desktop and web screenshots stack at full width so text stays sharp. Pass `layout: "side_by_side"` or `"stacked"` to `proof_sheet` to override.
- A long picture is split into more files, like `sheet-2.png`.
- In the HTML sheet, click a picture to see it big. Hold Ctrl or Cmd and scroll to zoom. You can also use the + and - buttons. Scroll or drag to move the picture.

Each run saves its files in `.buoy/proof/<run>/`.

## Not checked

Pass `planned` to `proof_sheet` with the screens you meant to test. Pass `notChecked` with the ones you skipped and why. Each one takes the place of the saved list, so pass the whole list each time. Pass `[]` to clear one. Leave one out to keep it. Buoy adds each planned screen that had no check.

## Picking screens from a diff

`get_routes` can map changed files to screens. Pass `forFiles` with the changed file paths. It finds each Expo Router screen that uses those files. A file that the root layout uses can change every screen. The answer names the layout instead of listing every screen. It works with no app open.

## Starting fresh each try

Each try reloads the app's code first. If a reload fails, Buoy closes the app and opens it again. The card notes when that happened.

`overrides` can fake a web call on each try. It needs Buoy Pro, even on a recheck.

## Videos

Ask for a video with "make a video". `proof_video` films one new take. It says if the bug showed in that take.

- `which: "before"` films the bug.
- `which: "now"` films it after the fix.

Videos don't black out typed text. Look before you share one. Videos never type secrets. `proof_video` refuses a card if `setup`, `setupPreset` or `steps` type a `{{secret:...}}`. Secret filling is also blocked while any recording runs. Web apps can't be filmed yet.

## Picking what to post

Every run shows up in the **Proof** tab in Buoy Desktop. It stays on your Mac. Nothing goes to buoy.gg.

- Swipe right, or press → or K, to keep a bug.
- Swipe left, or press ← or D, to drop it.
- N adds a note under that bug. E fixes the title or the line. Z undoes. G shows all cards.
- Pinch or use Cmd and the wheel to zoom in on a picture. Drag to move it. Double-click zooms in and out. The bar on the picture has full screen.

Each card has a kind. Serious, Major and Minor bugs start kept. Nits and Old bugs (there before this PR) start dropped. A bug seen 1 time out of 2 is "flaky". It starts dropped too. You can swipe any card either way. The run list shows the kinds, like "2 serious · 1 nit".

No Buoy Desktop? Ask your agent to list the cards. Say which to keep, like "drop 3".

## Closing a run

Done with a run? Tap **Close run** at the top of the deck, or **Close** on its row. After you post, tap **Close this run**. You can also say "close this run" in chat.

A closed run moves to the **Closed** list under your open runs. Nothing is deleted, and Buoy stops watching its PR. Tap **Reopen** to bring it back. Tap **Delete** to remove its pictures and report for good. When a PR merges, Buoy Desktop closes its run for you.

## Posting to a PR

Tap **Post 4 to GitHub** on the last screen. Or say "post it" in chat.

The post is just a bold title and the picture:

- **4 bugs** (1 serious, 3 major) when it finds bugs.
- **4 bugs fixed**, or **3 of 4 bugs fixed**, after a fix.

Buoy's code writes the post, not the agent. It takes out lines like "Generated with" and "Co-Authored-By". It posts with your own `gh` login, so the post is from you. It never uses a bot or a GitHub app.

- **Your own PR** gets a comment. GitHub won't let you do more.
- **Someone else's PR** gets a review. By default it is "Changes requested". You can pick Comment, or "Ask me each time".

Posting is free. It works in 2 steps. First you see the exact post and pictures. Nothing goes to GitHub yet. Then you say yes, and it posts that exact post. If anything changed in between, it stops and shows the new post. A second post on the same run edits the same post. It won't post a quick check. It won't post a run made with unsaved changes unless you say so.

Posting needs `gh` 2.99.0 or newer. Run `gh auth login` first. GitHub keeps posted pictures for good, so check them before you say yes.

## Checking again after a fix

Buoy watches each PR it posts on. When the author asks for your review again on GitHub, Buoy Desktop pings you. Then it hands the check to the same AI chat. It plays only the bugs it found, and shows Before and Now. A second ping tells you when the new picture is ready.

This works with chats in Claude Code, Codex and Cursor. If Buoy can't reach the chat, the ping tells you to say "buoy check again".

You can change when this happens:

- **When they ask for my review again** (the default).
- **Every push.** It waits 3 quiet minutes, so quick pushes count as one.
- **Ask me first.** You get a ping, and you tap Check.

You can always say "buoy check again" too. When every bug is fixed, the last screen offers **Approve PR**. On your own PR, GitHub can't ask you for a review, so say "buoy check again". Buoy Desktop must be open to watch.

## Your review picks

Buoy saves your picks in `~/.buoy/review.json`. Chat and Buoy Desktop share it.

| Pick | Choices | Default |
|---|---|---|
| Post on other people's PRs | Changes requested, Comment, Ask me each time | Changes requested |
| How hard to test | Quick, Standard, Deep | Standard |
| Starts kept | Serious, Major, Minor, Nit, Old | Serious, Major, Minor |
| Check again | When they ask for my review again, Every push, Ask me first | When they ask |

Say a pick in plain words to change it, like "buoy review 412 deep" or "with nits". Buoy uses it and saves it as your new default.

What to test, screens to skip and team rules are not picks. Your agent works those out from what you say and from your repo.

## Websites in Buoy Web

For a plain website, use `proof_web` in [Buoy Web](../buoy-web). Open the page first. Each try loads the page fresh in Buoy's tab. Web cards go on the same sheet as app cards. After a fix, call `proof_web` with `recheck: true`.

Web steps are `click`, `type`, `key`, `wait` and `waitMs`. `matchCase`, `count` and `state` checks work in `proof_web` too. Web counts copies in the page text.

### Buoy Web or Chrome Farm?

Your agent picks the one that fits:

- **Buoy Web** with `proof_web`: for a site that needs your sign-in or cookies. Also for sites with bot checks, like Walmart or GitHub, and sites with no Buoy SDK.
- **Chrome Farm** with `proof_issue`: for a local web app with the Buoy SDK. Use it when a test needs a clean start, fresh storage, many tabs or speed numbers.

If one is not set up, the agent uses the other one. It doesn't stop.

## Good to know

- Sign-in and test data go in `.buoy/proof/setup.json` as a `setupPreset`. Test passwords use `{{secret:NAME}}`.
- The PNG sheets need Google Chrome on this computer. The HTML sheet works without it.
- Buoy says "seen during the steps" for web calls and errors. It does not say they caused the bug.
