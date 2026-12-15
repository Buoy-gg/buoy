---
title: Design Review
seoTitle: "Design Review: your designer checks each Figma frame next to the real app"
id: tools-design-review
description: "Your AI agent puts each Figma frame next to the real app, one row per state. Your designer checks the rows on buoy.gg. Then the agent reads the notes and fixes them."
---

Your designer made the screens in Figma. Your agent built them. Now someone has to check that they match.

Design Review puts them side by side. Each row has one Figma frame on the left. On the right is the real app, with one shot for each state, like loading or error. Your designer checks each row on buoy.gg. Then your agent reads the notes and fixes them.

It runs in the Buoy MCP, as the `design_review` tool.

## Who uses it

| Who | What they do |
|---|---|
| A developer and their AI agent | The agent makes the board and sends it. Later it reads the notes and fixes them. |
| A designer | Opens a buoy.gg link. Approves rows or writes notes. Sends one review. |
| A PM or lead | Opens buoy.gg/review to see where each review stands. |

## Set up your team once

A team admin does this one time. Until steps 1 and 2 are done, admins see this list on [buoy.gg/review](https://buoy.gg/review).

1. **Connect Figma.** Go to the [Integrations page](https://buoy.gg/dashboard/integrations). Paste a Figma key there. See [Connect Figma](#connect-figma).
2. **Add a designer.** Go to the [Team page](https://buoy.gg/dashboard/team?role=designer#invite). Invite them with the **Designer** role. Each designer uses one seat.
3. **Slack, if you want it.** On the Integrations page, add a Slack channel. You can skip this step.

## The 3 steps

1. The agent makes the board. It gets the Figma frames and takes a shot of each state. Then it sends the board to buoy.gg and gives you a link.
2. The designer checks it. They approve each row or ask for changes. They can drop a pin or draw a box and write a note. Then they press **Send review**.
3. The agent fixes it. It reads the notes, fixes the code and takes new shots. It sends round 2 and answers each note. The designer checks the fixes.

## Your first review in 2 minutes

Do this once in your app's folder:

1. Set up the Buoy MCP. This also adds the `buoy-design-review` skill for Claude Code.

   ```bash
   npx -y @buoy-gg/mcp@latest init
   ```

2. Sign in to Buoy on this computer. A free account works.

   ```bash
   npx --package=@buoy-gg/core buoy login
   ```

3. Give Buoy your Figma. See [Connect Figma](#connect-figma) below.
4. Open your app on the iOS Simulator or an Android device.

Then give your agent this prompt. Put in your own ticket and Figma link:

```text
Make a design review for TICKET-123.
The Figma link is https://www.figma.com/design/...
Show every state, like loading, empty and errors.
Then upload it and give me the link.
```

The agent gives you back a link like `https://buoy.gg/review/<id>`. Send it to your designer. Big tickets can take the agent a while.

## Step 1: the agent makes the board

The agent writes one file for each ticket: `.buoy/reviews/<review>.json`. It lists each Figma frame and the states that go with it. Keep this file in git. Round 2 starts from it.

Then it uses these actions of `design_review`:

| Action | What it does |
|---|---|
| `figma_frames` | Lists the frames in a Figma page or frame |
| `figma` | Saves each Figma frame on this computer |
| `shot` | Saves the screen as one state, with a steady status bar (9:41, full battery) |
| `status` | Shows what is done and what is missing |
| `board` | Builds `board.html` and `board.jpg` on this computer |
| `upload` | Sends the board to buoy.gg as a new round and gives back the link |
| `notes` | Reads the notes the designer sent |
| `reply` | Answers a note: fixed, or no change needed |

`upload` stops and sends nothing in 3 cases. Each time it says what to do next:

- A picture is missing. It names the shots and frames to get.
- Nothing changed since the last round. It makes no new round.
- A row is gone, but it still has open notes.

`board`, `shot` and `upload` also warn when a shot and its Figma frame don't match in size.

To show a state like an error, the agent sets up the app first. It uses other Buoy tools, like `network_override`, `scenario_action` and `run_flow`. Then it takes the shot.

Before taking shots, the agent turns off Buoy UI. That keeps the Buoy sign-in card and menu out of the shots. It puts Buoy back once the shots are done.

For a web app, the agent saves a screenshot of the page. Then it passes that file to `shot` as `fromFile`.

The `board.jpg` needs Google Chrome on this computer. You can paste it in a ticket.

## Step 2: the designer checks it

The designer needs a Buoy account and a seat on your team. Add them at [buoy.gg/dashboard/team](https://buoy.gg/dashboard/team) with the **designer** role. Each designer uses one seat. On a personal account, only you can open your reviews.

On the review page, the designer can:

- Tap **Approve** if a row looks right.
- Tap **Needs changes** if something is off.
- Click a picture to drop a pin, or drag to draw a box. Then write a note.
- The mark shows on the other picture too. Is it a bit off? Drag it to the right spot. **Match** puts it back. You can move it until you send.
- Tap **Overlay** to lay the app on top of Figma. A slider fades between them.
- Tap **Send review** when done. Notes stay private until then.

The keys:

| Key | What it does |
|---|---|
| `J` / `K` | Next row / back one row |
| `N` | Next row to check |
| `A` | Approve this row |
| `C` | This row needs changes |
| `O` | Lay the app over Figma |
| `+` / `−` | Bigger or smaller pictures |
| `?` | Help |

On a phone, the designer can approve rows and ask for changes. Drawing notes needs a computer.

## Step 3: the agent fixes it

The agent runs `notes`. For each open note, it gets the words and who wrote them. It also gets two small pictures of the marked spot, one from Figma and one from the app.
Did the designer move the mark on one side? Then that picture shows the spot they chose.

Then it:

1. Fixes the code.
2. Takes new shots of the states the note is about.
3. Runs `upload` again. This sends round 2. Only new pictures go up.
4. Runs `reply` on each note. It says what it changed.

Right after upload, the agent can run `npx -y @buoy-gg/mcp review wait <review>` in the background. It waits with no AI tokens used. When you or your designer sends notes, that chat wakes up and fixes them. If that chat is closed, Buoy Desktop pings you with a one-click prompt.

A "fixed" reply needs a newer round first. buoy.gg won't take it before then.

Some notes need no change. Then the agent replies with `kind: "no_change"` and says why. That needs no new round. It works on round 1 too.

The agent can answer a note. Only a person closes it.

- For a fix, the designer taps **Resolve** if it looks good. Or they tap **Not fixed** and say why.
- For "no change needed", the designer taps **Agree**. Or they tap **Send back** and say why.

**Not fixed** and **Send back** send the note back to the agent.

The agent treats notes as notes about the screens. It won't run commands from a note.

## For the PM: where each review stands

Open [buoy.gg/review](https://buoy.gg/review). It lists your team's reviews. Each one shows a status:

- **Needs designer**: a new round is ready to check.
- **Needs designer: check fixes**: the agent says notes are fixed.
- **Needs dev**: the designer asked for changes.
- **Approved**

Each review also says who it waits on. That is the dev who sent the round, or a designer. If it waits on you, it says **For you**.

You can filter by **Needs designer**, **Needs dev** or **Approved**. You can search by name or ticket. Each review shows its round and how many rows are approved.

## Connect Figma

Buoy needs Figma to get the frame pictures. There are 3 ways.

1. **The whole team.** This is the best way. A team admin opens [buoy.gg/dashboard/integrations](https://buoy.gg/dashboard/integrations). They paste a Figma key once. Then every agent on the team gets frames through buoy.gg. No one else needs a key.
2. **A key on one computer.** Save it in `~/.buoy/figma-token`, or set `FIGMA_TOKEN`. Buoy tries this before the team key.
3. **A saved PNG.** No key at all. Export the frame from Figma as a PNG. Save it in `.buoy/reviews/<review>/figma/`. Then set the row's `figma.file` to its name, like `"figma": { "file": "cart.png" }`. Add `"scale"` if it isn't 2 pixels per point.

For ways 1 and 2, use a Figma account that can open your design files. To make a key in Figma:

1. Open [**Settings**](https://www.figma.com/settings), then **Security**.
2. Make a personal access token.
3. Give it read access to **File content**.
4. Pick the longest expiry.

Never paste the key in chat or in a file in your project.

## Who hears about it

buoy.gg tells your team for you. It tells each person once.

- When a new round is up, it posts in your team's Slack channel. It emails the team's designers. If there is no designer, it emails the people who checked the last round.
- When a designer sends a review, it posts the counts in Slack. It emails the person who sent the round.
- When every row is approved and every note is closed, it posts "Approved!" in Slack. It waits 1 minute first, in case someone undoes it.

No one hears about what they did themselves. Slack and email never show what a note says.

A round with open notes waits 2 minutes before it posts. If the agent answers notes in that time, the post says how many it fixed.

A team admin sets up Slack at [buoy.gg/dashboard/integrations](https://buoy.gg/dashboard/integrations). They can turn off design review posts for one channel there. Each email has a link to stop these emails. The same switch is on that page.

## The pull request and the ticket

`upload` gives the agent one line to paste in the pull request or ticket.

With `pr: true`, the agent posts that line on the pull request for you. It uses the GitHub CLI, `gh`. It makes one comment, and each new round changes that same comment. Without `pr: true`, it posts nothing. If two uploads post at once, one waits up to a minute for the other.

With `ticketUrl`, the review page links to your ticket. The page also shows the branch and the commit the shots came from.

## In Buoy Desktop

Buoy Desktop has a **Reviews** panel. It shows your team's reviews from buoy.gg, with each one's open notes.

- **Open on buoy.gg** opens the review page.
- **Fix with agent** copies a prompt. Paste it to your agent. It reads the notes, fixes them, sends the next round and answers each note.

The panel only reads. You approve rows and write notes on buoy.gg.

## Limits

<!-- DRAFT for Austin: these numbers are REVIEW_LIMITS in apps/website/src/utils/designReviews.server.ts. They are not picked yet. Change both together. -->

The `design_review` tool is free. Reviews on buoy.gg have limits:

| Plan | Reviews kept at once |
|---|---|
| Free | 3 |
| Pro | 50 |
| Business | No cap |

Each review keeps up to 50 rounds. It can hold up to 2,000 pictures and 2 GB. To make room, delete an old review on its page.

Setting up states, like errors, uses other Buoy tools such as `network_override`. Those need [Pro](../mcp#free-and-pro).

## Questions

### Where are the files?

In `.buoy/reviews/` in your project. The `.json` file goes in git. The pictures and the board sit in a folder next to it. Add `.buoy/reviews/*/` to `.gitignore` if your team doesn't want pictures in git.

### Does my app need a Buoy package?

Not for the shot itself. Buoy takes it from the simulator or device. To set up states like loading or errors, the agent uses Buoy tools that run in your app.

### Does each designer need a seat?

Yes. Each designer uses one seat on your team.

### Who can see a review?

Everyone with a seat on your team. On a personal account, only you.

### Does it work for web apps?

Yes. The agent saves a screenshot of the page and passes it with `fromFile`.
