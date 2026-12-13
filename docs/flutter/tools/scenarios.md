---
title: Scenarios
seoTitle: "Flutter Scenarios — save a mocked web call and apply it in one tap"
id: flutter-tools-scenarios
description: "Save a test setup, like a web call that fails, as a scenario. Apply it in one tap and undo it just as fast."
---

A scenario is a test setup you save. Say you want to see your app when checkout fails. Save that once. Then turn it on with one tap, and off with one more.

To add it to the Buoy menu, call `registerBuoyScenariosTool()` before `runApp`. That also lets Buoy Desktop and the MCP see and run it. See [Desktop and the MCP](#desktop-and-the-mcp).

## Installation

<!-- ::pub package="buoy_scenarios" -->

It uses `buoy_network` too.

## Save one

```dart
await BuoyScenarios.instance.save(Scenario(
  id: 'checkout-500',
  name: 'Checkout fails',
  steps: [
    ScenarioStep.overrideRule(
      id: 's1',
      urlPattern: '/api/checkout',
      status: 500,
      body: {'error': 'boom'},
    ),
  ],
));
```

Then put `ScenariosPanel()` on a debug screen. Tap **Apply**.

To pause between steps, add `ScenarioStep.wait(id: 'w1', ms: 500)`. One wait lasts 10 seconds at most.

## What Apply does

- Each step adds a fake answer for one web call.
- Buoy turns fake answers on, so the rule can work.
- If another scenario is on, Buoy turns it off first.
- **Deactivate** takes out the rules this scenario added. Your own rules stay.
- A scenario stays on after a restart. You can still turn it off.
- Buoy skips a step it can't run yet, and says so.

## Desktop and the MCP

Desktop and the MCP see your scenarios. They can preview, run and stop one. They can delete one or put it in a folder. They use the same names and shapes as React Native.

- A draft can't run.
- A run stops before it starts if a step can't run on Flutter.
- A step over 8 KB is sent without its params.
- If you delete the scenario that is on, Buoy turns it off first.

Some parts are empty for now. These are the team list, variables and run progress. Saving from Desktop or the MCP gives a plain error. Flutter has no draft inbox yet.

## Known gaps

- Only web call and wait steps for now.
- No variables or team sharing yet.
- The panel has no folders yet. Desktop and the MCP can put a scenario in one.
