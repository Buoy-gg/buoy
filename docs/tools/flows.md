---
title: Buoy Flows
seoTitle: "Buoy Flows: save how you work, and your AI agent follows it"
id: tools-flows
description: "Tell your AI agent once how you do a job, step by step. It saves that as a flow and follows it each time. It asks you before anything is sent."
---

You tell your AI agent how to review a PR. The next day, you tell it again.

With Buoy Flows, you say it once. Your AI saves your steps in a small text file. The next time you ask for that job, it follows them.

You can have one flow for tickets and a different one for reviews. Flows are free, and you don't need an account.

## Set it up

1. Run this once. It adds Buoy to the AI apps on your computer.

   ```bash
   npx -y @buoy-gg/mcp@latest flow setup
   ```

2. Do you use Codex? Open it and type `/hooks`. Trust the ones that say `.buoy`.
3. Open a new chat in your repo.

## Flows that come with Buoy

You don't have to write any to start. Buoy comes with four.

| What you ask | What your AI does |
|---|---|
| "Add a checkout" | Writes down what must be true, builds it, uses it like a person, and tries to break it. |
| "Test checkout", "find bugs" | Uses it, breaks it, and shows you each bug it could make happen two times. |
| "The cart is empty after I reopen the app" | Sees the bug first, finds the cause, fixes it, and does the same steps again. |
| "This list is laggy" | Measures it, finds the slow part, fixes that one thing, and measures again. |

There is none for PR reviews. In our tests, a good AI found as many bugs with no flow from us. If you like your reviews done your way, make your own below.

Just ask the way you always do. Your AI looks at the screen, the web calls, the saved data and the server. When it is done, it puts your app back how it was. On a free account Buoy can't do that part, so your AI undoes its test data by hand. Then it tells you what it did not test.

- They only turn on in a repo that uses Buoy.
- They stay out of small jobs, like a new button name.
- If you made a flow for the same job, yours is used.
- They never push or post.
- To skip one, say "just do it quick". To turn one off for good, say "stop using Buoy's build steps".
- To change one, say what you want: "When you build, check Spanish too." Your AI saves your own copy, and an update to Buoy won't touch it.
- Some checks use tools that need Buoy Pro. If you don't have it, your AI tests that part another way or tells you it did not.

## Make your own flow

Say how you want the job done. Messy is fine.

```text
Here's how I want PRs reviewed from now on. Read the ticket and the PR,
then pull the branch. If the UI changed, force the edge cases and take
pictures. If not, run the tests and try odd input. Show me the bugs first.
I pick which ones get posted. When they push a fix, only check what
changed and the old bugs. Approve it when I say so.
```

Your AI writes the flow and shows you the steps. After that, just ask for the job:

```text
Review PR 40
```

You don't have to name the flow. Each flow says when to use it, and your AI picks the one that fits. It tells you which one it picked, so you can say no.

## Change a flow

Say what you want to change.

```text
In my review flow, run the linter before you test it.
```

The next review uses the new steps.

## Pick up in a new chat

Your AI notes each step as it goes, and what it found. Buoy keeps those notes on your computer, inside the repo's `.git` folder. They never show up in a commit.

So if a chat ends halfway, open a new one and say:

```text
Go on with the review of PR 40
```

The new chat sees which steps are done. You can have more than one job open at once. To drop one, tell your AI. Buoy also drops a job after 30 days with no new notes.

To see your flows and open jobs, run this in your repo:

```bash
npx -y @buoy-gg/mcp@latest flow list
```

## It asks before it sends

Your AI needs your yes to do these:

- Push code, open a PR or merge one.
- Post a PR review or a chat message.
- Publish a package or deploy.

If it tries one without your yes, Buoy stops it. Small PR chores go through with no ask. Those are a plain comment, a new title or adding a reviewer.

Your yes is for the work you saw. If the files change after that, Buoy asks for a new yes.

Do you want something to go out with no ask? Send this once, in your repo, with nothing else in the message:

```text
always merge
```

You can also send `always push`, `always open PRs`, `always post` or `always publish`. If you mix it with other words, Buoy does not save it. This way it never has to guess.

- It works for that one repo.
- To hold it in a chat, say "don't merge yet". Other chats can still merge.
- To let it go again in that chat, send `always merge` once more.
- To end it, ask your AI to drop that rule.
- Buoy does not check that a PR was approved. If your flow says to merge after that, your AI does the check.

## Rules for all your work

A flow is for one kind of job. A rule is for all of them, like this:

```text
From now on, never add a package without asking me.
```

Your AI saves it for that repo, and sees it with each message you send. To read your rules, run this in your repo:

```bash
npx -y @buoy-gg/mcp@latest flow rules
```

## What a flow looks like

A flow is a text file, so you can edit it by hand too. Here is one for tickets.

```markdown
# Ship a ticket
Use when: I give you a ticket.

## Plan it
Read the ticket and write a small plan.

## Build it
Do the plan, with tests.

## Test it
Run the tests. Try it with no data, bad data and a lot of data.
If something broke: go back to Build it
Else: go to Show me

## Show me
Show me the work and the PR text. Wait for my answer.
If I ask for a change: go back to Build it
If I say yes: go to Send it

## Send it
Push the branch and open the PR.
```

- `Use when:` tells your AI which jobs the flow is for.
- Each `##` line is a step.
- `If ...: go to` is a choice. It can also go back, and that makes a loop.
- After a loop, your AI skips the steps that are still good.

If a choice goes to a step that isn't there, your AI tells you.

Your flows are in `~/.buoy/flows/saved`. To share one with your team, put it in your repo, in `.buoy/flows`. If two flows have the same name, the one in the repo is used, and your AI tells you. Read a repo's flows before you trust them, like any code you clone.

## Take it out

```bash
npx -y @buoy-gg/mcp@latest flow setup --undo
```

To take it out of just one app, name the app: `flow setup --undo codex`.

Your flows, your rules and a copy of your old settings files stay in `~/.buoy/flows`.

## Good to know

- We tested flows with Claude Code, Codex and Antigravity (Gemini).
- Setup also works with Cursor. We have not run flows in it yet.
- A flow does not save tokens. It costs about as much as pasting your steps in the chat.
- The flows that come with Buoy test more than your AI would on its own. In our tests, a job cost about 1.2 to 2.5 times as much.
- Claude Code and Codex skip a whole settings file if it has a comment in it. Setup tells you if yours does.
- Buoy keeps your last 60 messages from each chat on your computer for 30 days. It needs them to check for your yes. Taking Buoy Flows out deletes them.
- An AI can still slip. Check the work before you say yes.
- Buoy knows the usual commands that send things. It may not know a script of your own.
- Use it in a Git repo. Each repo has its own rules and open jobs.
- `flow run` is a different tool. It replays [taps you saved in your app](../mcp.md).
