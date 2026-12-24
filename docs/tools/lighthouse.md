---
title: Lighthouse
seoTitle: "Buoy Lighthouse: run Google Lighthouse on every page of your web app"
id: tools-lighthouse
description: "Run Google Lighthouse on every page of a web app. Buoy finds the pages, tests many at once in Chrome, and gives each page four scores. Use it from Buoy Desktop, your AI agent or a terminal."
---

Buoy Lighthouse runs Google Lighthouse on every page of your web app. You give it your site. It finds the pages and tests each one.

Each page gets four scores from 0 to 100. They are for speed, access, best practices and SEO. You also see which checks failed on each page.

It's free with a Buoy account. It runs on your computer, in regular Chrome. No window opens, and your own tabs are left alone.

## What you need

- Node 22.19 or newer. Google Lighthouse needs it.
- Google Chrome. Don't have it? The first run gets a copy for you. It is about 200 MB.

## Use it in Buoy Desktop

1. Open the Lighthouse tab.
2. Type your site, like `localhost:3000` or `example.com`.
3. Press Scan site.

Pages show up in the table as each one ends. Click a page to see its failed checks. Pick an older run to see what changed.

## Use it from your AI agent

The Buoy MCP has six tools.

| Tool | What it does |
|---|---|
| `lighthouse_run` | Tests a page, a list of pages or a whole site |
| `lighthouse_status` | Shows how far a run is, and lists saved runs |
| `lighthouse_page` | Shows what failed on one page |
| `lighthouse_compare` | Shows what changed between two runs |
| `lighthouse_stop` | Stops the run this session started |
| `lighthouse_app` | Scores the screens of a connected phone app |

The first scan gets the Lighthouse engine. It is about 90 MB and is saved in `~/.buoy/lighthouse`. Later scans start at once.

You can ask your agent in plain words:

```text
Run Lighthouse on http://localhost:3000 and fix the three worst pages.
```

## Use it from a terminal

```bash
npx --package=@buoy-gg/lighthouse buoy-lighthouse run http://localhost:3000
```

Then look at your saved runs.
Not installed? Put `npx --package=@buoy-gg/lighthouse` in front of each one.

```bash
buoy-lighthouse list                      # saved runs
buoy-lighthouse show <run id>             # every page of a run
buoy-lighthouse compare <old id> <new id> # what changed
```

Run `buoy-lighthouse help` for every option.

## Phone apps

Google Lighthouse can't test a native app, so Buoy brings its own checks for those. They work on a connected React Native app.

In Buoy Desktop, pick the app in the device list. Open the Lighthouse tab and press Scan app.

A dash means there’s no score. A zero is a score. Each score lists what was not tested, and why.

Or ask your agent to run `lighthouse_app`.

```text
Run lighthouse_app on my app and fix what fails on the most screens.
```

Buoy goes to each screen the app's router lists. It waits until the screen stops loading. Then it scores the screen for speed, access and best practices. At the end it goes back to the screen you were on. It also puts back the screens under it. If it can't, the report says what is missing. Most screens take about 7 seconds on a newer iPhone. An old Android phone can take 10 to 15. Like Google, Buoy waits for five quiet seconds, so it can catch slow work that starts late. Your agent waits up to 10 minutes for a scan. A longer one keeps going, and `lighthouse_status` shows how far it is.

It works with Expo Router and with plain React Navigation.

Add these packages to your app for the full set of checks.

```bash
npm install @buoy-gg/core @buoy-gg/external-sync @buoy-gg/route-events @buoy-gg/highlight-updates \
  @buoy-gg/js-top @buoy-gg/console @buoy-gg/network @buoy-gg/images @buoy-gg/lifecycle \
  @buoy-gg/permissions @buoy-gg/storage
```

Start with the first four. The rest fill in more checks. If one of those is missing, the scan still runs and names it.

Do you use React Navigation? Put `<FloatingDevTools />` inside your `NavigationContainer`. From there, Buoy can find and open your screens. See [Routes](./routes#react-navigation) for the other way. Expo Router needs no extra step.

An app with no Expo may show up as "Buoy Device". Give it a name:

```tsx
<FloatingDevTools externalSync={{ deviceName: "My App (ios)" }} />
```

### How it lines up with Google

Speed uses Google's five numbers and Google's weights.

| Number | Share of the Speed score |
|---|---|
| Total Blocking Time | 30% |
| Largest Contentful Paint | 25% |
| Cumulative Layout Shift | 25% |
| First Contentful Paint | 10% |
| Speed Index | 10% |

Google has one score scale for phones and one for computers. The phone scale is for a test that slows the phone and its web link down on purpose. Buoy slows nothing down. So it uses the computer scale. The report keeps both scores.

Speed Index is an estimate. Google films the page for it. Buoy works it out from when each thing showed up.

Sometimes Buoy can't tell the exact draw time. Then you see a range, like "0.5 to 0.7 s". If the score is the same at both ends, you get a score. If not, that number has no score. Speed then shows a range too, like "61 to 93".

A check that Google also has keeps Google's name, rule and weight where the rule fits an app. Phone checks that Google does not have come with their own weight, or show up as tips.

Buoy also does some work inside your app as it scans. That work is left out of your blocking time. The report shows how much there was.

### What it checks

There are about 90 checks. Here are some of them.

- Buttons with no name, no role or a small tap target. `hitSlop` counts. So do buttons that open a menu, and those in the phone's own top bar.
- A button that is turned off, or a switch that is on, and does not say so to a screen reader.
- A slider or a progress bar you draw yourself that does not say its value.
- An icon button that is hard to see. It needs 3 to 1 against what is behind it.
- Text that is hard to read against its background, too small, or can't grow. Words typed in a box count when your app sets their colour.
- Text that is cut off, or bigger than its button. Text that may run into other text is listed as a tip.
- Text the app has that can't be seen on screen. This is a tip, and it needs `pictures: true`.
- A blocked JS thread and heavy React renders.
- Web calls that fail or skip HTTPS, and secrets in addresses, logs or plain storage.
- A permission prompt as the screen opens. On Android, Buoy reads the phone's log to find it. If Buoy can't be sure, it asks you to check by hand. Your phone may have an answer saved, so no prompt comes up. A new user still gets one. So an ask for location or notifications fails each time.
- A text box that may end up under the keyboard. This one is a tip, since Buoy does not open the keyboard.

Some checks are tips. A tip is a list for you to look at, and it never moves a score. These are the newer ones.

- Buttons on one screen that share a name, like five that say "Edit".
- A screen with no heading. The phone's own top bar counts as one.
- Placeholder text that is hard to read, when your app sets its colour.
- A screen that is slow to be ready, still loading, or makes the same web call twice.
- A row that opens and shuts and does not say which it is.
- A sheet your app draws that lets a screen reader reach what is behind it.
- A screen that keeps moving by itself.
- An app that stays upright when the phone is on its side.
- A video with no text tracks.
- A row with swipe actions and no other way to do them.
- Things you can tap that tests and AI can't find. They have no `testID`, no label and no text.

Some things need your eye. Text on a photo is one. Buoy lists these under **Additional items to manually check**. They count as not tested, so they take no points. If Buoy could test less than 75% of a score, it gives no score.

Some checks look at the whole app, not one screen. They have their own list and never change a screen's score. They need a sim, or a phone linked to this computer.

- How long the app takes to start.
- Secrets in the phone's log or in plain app files.
- Plain HTTP that the app allows.
- iOS permission prompts with no real reason, and the privacy manifest.
- On Android, the target SDK, 16 KB pages, open components and smooth scrolling.

Expo Go runs your code in its own app. So this list is left out there.

A phone screen can stop a scan in ways a web page can't. Buoy handles these.

- A system dialog opens over the app. Buoy taps "Don't Allow" and goes on. On a real iPhone it finds the button by reading a picture of the screen. Where it can't tap, it starts the app again. A real iPhone needs Buoy's phone driver for Buoy to see each prompt. Without it, the scan says that it can have missed one. A simulator needs `idb`. Run `buoy_doctor` to see if you have it.
- Android's box says that your app keeps stopping. Buoy does not tap it. It starts the app again and tells you. A screen under a box from the phone gets no scores.
- iOS asks if your app may use the local network. A dev build needs that. Buoy leaves it to you. The scan stops and tells you to tap Allow.
- Expo Go opens its own menu over your app the first time. On a simulator, Buoy closes it and tells you. If it can't, the first note warns you that the scores can be wrong.
- Your app opens Safari on top of itself. On a simulator, Buoy gives that screen no scores. Then it starts the app again and goes on. If Safari stays, the run says so.
- Your app shows its own alert. Buoy taps a safe button, like "Cancel" or the only one, and then reads the screen. A note tells you what it said. It never taps a "destructive" button. With no safe button, it starts the app again and does not score that screen.
- A screen asks again each time Buoy says no. After four times, Buoy starts the app again and tells you. A person who says no would be stuck there too.
- A screen crashes the app. Buoy saves the error, starts the app again and goes on.
- A screen throws as it draws. Buoy names it, reloads the app and goes on. If the error may come from some other screen, the screen is scored and gets a note.
- A screen throws since it was opened with no value, like an order ID. Buoy names the value it needs. It lists this apart from other errors, as it may be no bug. Give the value in the path, like `/order?id=42`, and scan again.
- A screen crashes in native code. Buoy reads the phone's crash log and tells you why.
- Android closes your app because the phone ran low on memory. Buoy tells you, and says how much memory the app held.
- Buoy loses its link to your app, like when Buoy Desktop restarts. The scan waits up to 3 minutes, then reads that screen again. After 20 seconds, `lighthouse_status` says that it waits. If you are signed out, it waits one minute. A note tells you. If the link stays down, the scan ends and keeps the scores it has. If the link is back within 10 minutes, Buoy puts your app back. It leaves your app alone if you moved it or began a new scan.
- A path has no screen. Buoy sees the app's not-found page and does not score it.
- Two paths show the same screen. Buoy scores it once. The other path says "Same as" and names it. A sign-in page that covers many screens works this way too. Sign in to your app, then scan again.
- A form won't close, like one with a draft in it. Buoy leaves the draft alone. It does not start the app again to get past it.
- Three screens in a row can't open, since a screen won't close. Buoy ends the scan there. You keep the scores it has. The report says **Scan ended early**.
- An error box was open before the scan. Buoy notes it, so you know it was not the screen's fault. If it can read the box, it tells you the first line.
- A screen stays blank for 30 seconds. Then it gets no score at all.
- A screen needs a value, like `/item/[id]`. Buoy uses one from the app's history. With none, it leaves the screen out and tells you.
- A screen breaks when a value is missing. In a dev build, Buoy reads the code that broke. It tells you which values to pass.
- Your app holds a screen back to check something first, like Face ID. Buoy waits a moment for it. If it still won't open, Buoy tells you.
- A screen sends you to a sign-in wall. Buoy does not score it, and tells you where the app went.
- No web call ever finishes. The app may be offline or stuck. Buoy tells you, since those scores are for screens with no data.
- A screen says sign out or delete. Buoy leaves it out unless you ask.

Good to know for apps:

- Speed numbers are true for that phone and that build only. A dev build is slower.
- A hot phone runs slower. On Android, a note tells you if the phone was hot, or if other apps kept it busy. Let it cool, then scan again.
- Speed needs React Native 0.83 or newer. An older app still gets the other scores.
- An app keeps some screens open. When Buoy goes to one again, that is a return visit, and it can be faster. The report names those screens.
- In a very long list, Buoy checks the rows on screen and those near it. It counts the rest and tells you how many.
- Update the Buoy packages in your app for the full set of checks. An older Buoy can't report text colours, roles or `hitSlop`.
- It works on iOS and Android, on sims and on real phones.
- With plain React Navigation, give a screen its params in the path, like `/Profile?name=sam`.
- Ask for `fresh: true` to time each screen as a first visit. Buoy reloads your app once before the first screen, so your app loses what is open or typed in it. The screen your app starts on is still timed as a return visit.
- Ask for `appearance: "dark"` to scan in dark mode. Ask for `textSize: "large"` to scan with big text. Buoy sets the phone, reloads your app, scans, and puts it all back. The reload lays each screen out fresh, the way a person with that setting sees it. If Buoy can't read the old setting, it changes nothing. This works on an iOS sim, on Android and on a real iPhone.
- Ask for `motion: "reduce"` to scan with Reduce Motion on. A screen that still moves is then listed. Buoy puts the setting back after. This works on an iOS sim, on Android and on a real iPhone.
- Buoy turns the phone on its side once in each scan, to see if your app turns too. Then it turns it back. Pass `turn: false` to skip that.
- A spinner you draw yourself should have `accessibilityRole="progressbar"` and `accessibilityState={{ busy: true }}`. Then Buoy waits for it, the way it waits for React Native's own spinner.
- No tool finds every access problem. Buoy does not check the order a screen reader reads in, or where focus lands. Try your app with VoiceOver and TalkBack too.
- Tokens and passwords that Buoy can spot are taken out of the report before it is saved. Buoy also learns them as it scans. A token it saw in a web call is then hidden as plain text on a screen too.
- A card, a code or a wallet's words on a screen are hidden in the report too, part by part. Names, emails and phone numbers stay.
- Set `BUOY_LIGHTHOUSE_KEEP_DATA=1` to keep the raw facts of each app screen, for a bug report. It is off by default. The file is `pages/*.data.json` in the run's folder. It can hold names, emails and phone numbers, so read it before you share it. On a Mac or Linux, only you can read the files of an app run.
- Buoy knows where the words of a text end. It asks React Native, so it does not guess from the text's box.
- Ask for `pictures: true` to save a small picture of each screen. It stays on this computer, in the run's folder. It can show names, emails or phone numbers. Buoy looks for secrets first. A screen with a password, a card, a code, a PIN or a key gets no picture. A help page that says "recovery phrase" gets none too. Buoy also reads the words in each picture. It needs a Mac for that. If it can't read them, it does not save the picture. It also lists text the app has that can't be seen. This adds about a second a screen.
- Each score says how much of it was tested. A Buoy tool your app lacks leaves a hole, and Buoy tells you how big it is.
- An open Buoy panel can slow your app. So Buoy hides its panels while it times a screen, and then brings them back. Words you typed in a panel's search box are lost.

## How it finds pages

It looks in four places, in this order:

1. The pages you list.
2. The sitemap. It reads `robots.txt` to find it.
3. The app's own router. This works for Vue Router today.
4. Links on each tested page.

It follows the rules in `robots.txt`. Pages that look alike are sampled. `/blog/a` and `/blog/b` are one group, and it tests 8 pages from each group. It stops at 200 pages. Your agent can change these numbers.

## Pages behind a sign-in

Your agent can pass cookies, headers or `localStorage` values to `lighthouse_run`. Buoy sets them before each page loads. They are not saved with the run.

## Speeds

| Speed | What it does |
|---|---|
| Exact | Waits as Google does, in real time. It is the slowest. |
| Smart | The default. A page gets the same wait as Google gives it, on a fast clock. |
| Quick | Like Smart, but it skips the back and forward cache test. It gives up sooner on a page that never goes quiet. |

Smart and Exact both test the back and forward cache. Buoy leaves the page, comes back and tells you what went wrong.

## How to check a speed score

Run one page at a time on the same host.
Try five scans. Take the middle score and check the times.
Look at the page, too. A lost image can raise the score.

## Why it is fast

A page spends most of its time waiting for Lighthouse to see it go quiet. A page that waits needs almost no CPU. So Buoy keeps a few Chromes open and lets only some of the pages load at the same time. This leaves more CPU time for each page.

We tested saved copies of 27 real sites. We ran each one three times, one page at a time. The middle site ran 1.7 times as fast as it did in Google's Lighthouse. The best one ran 17 times as fast. Google waits a long time for that site to go quiet. On average, the speed scores were 0.05 points apart. Google's own scores moved by that much from run to run.

Pages that run at the same time can slow each other down a little. Heavy pages do it the most. So Buoy opens fewer Chromes for them. On the heaviest site we tried, that cost 2 to 4 points of speed score. For the best numbers, test one page at a time.

## Good to know

- Smart and Quick read a page as soon as it is quiet. A pop-up that opens many seconds later can be missed. Exact is better for that page.
- Speed scores from a dev server are much worse than from a real build. Test a production build for true speed numbers.
- Each Chrome draws on the CPU. That keeps numbers steady when many Chromes run. Pages built on WebGL draw slowly this way.
- A site that routes with `#` in the address is tested as one page.
- Runs are saved in `~/.buoy/lighthouse/runs`. Buoy Desktop and your agent see the same runs. The newest 30 are kept.
