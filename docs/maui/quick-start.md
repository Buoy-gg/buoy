---
title: Quick start
seoTitle: "Add Buoy to a .NET MAUI app"
id: maui-quick-start
description: "Add Buoy to your MAUI app. Then check a web call in the app."
---

This guide adds Buoy and checks one web call.
Start with a Debug build of your MAUI app.
See [Install](./installation) for the .NET and OS floors.

## Let your agent do it

Copy this prompt to your coding agent.
Review its edits when the setup is done.

<!-- ::agent-install platform="maui" where="docs-maui-quick-start" -->

## 1. Add the package

Run this in the folder with your app's `.csproj`.

```sh
dotnet add package Buoy.Maui --prerelease
```

This also brings in `Buoy.Core`.
Keep the resolved version in your project file.
Make its package entry Debug-only as shown in [Release builds](./release-builds).

## 2. Sign in

Open [Buoy Desktop](../desktop) on your computer and sign in.
Or run this in any folder:

```sh
npx --package=@buoy-gg/core buoy login
```

Your browser opens.
Sign in with your Free or Pro account, then click Allow.
Keep Desktop or the MCP open.
Then run a Debug build in an iOS sim or an Android emulator.
It gets a dev token by itself.
You don't need `BUOY_KEY`.

An iPhone, or a phone on Wi-Fi, needs one more step.
An Android phone on USB does not.
Run the same command in your app folder.
It writes a dev token to a local env file.
Buoy reads that file when the app builds.
Keep that file out of source control.

## 3. Start Buoy

Add these lines to your app's `MauiProgram.cs`.
Keep your app's own setup and service calls.
Call `UseBuoy` just once, before `Build`.

```text
#if DEBUG
using Buoy.Maui;
#endif

var builder = MauiApp.CreateBuilder().UseMauiApp<App>();

#if DEBUG
builder.UseBuoy();
#endif

return builder.Build();
```

`UseBuoy` turns on each tool that needs nothing from your app.
Buoy adds its own view to your app window.
You do not need to wrap or replace pages.
Clients from `AddHttpClient` show in Network on their own.
For other clients, see the [Network guide](./tools/network).

## 4. Check a web call

Build and run your app in Debug mode.
Open Buoy once your account has access.
Have your app make a fresh call through that client.
Open Network and find its URL and status.

A plain `new HttpClient()` does not use Buoy.
Clients from `AddHttpClient` do.
If the call is missing, check the app's client first.
Then check your account and the tool's capture switch.
The package alone does not prove calls are captured.

## 5. Add more tools

A few tools need your app's input, like Routes and Scenarios.
The [tool guide](./tools) shows how to add each one.
To give any tool options, call its setup before `UseBuoy`.
For in-app chat, see [Ask Buoy](./ask-buoy).
To link your phone, see [Devices and Desktop](./devices).
