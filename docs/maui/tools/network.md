---
title: Network
seoTitle: "Network for .NET MAUI"
id: maui-tools-network
description: "See the web calls your MAUI app makes, with headers, bodies, status and timing."
---

See web calls, headers, bodies, status, and timing.
Mock replies or slow calls to test faults.
GraphQL replies with errors count as failed calls even when HTTP reports 200.
The row badge reads **GQL ERR** or **PARTIAL** for them.
The details card keeps the HTTP status and the error messages.
Desktop and the MCP get the count of errors in each row.
They also see if some data came back.
The error words go out only with the body.

## Set up

Add this call beside `UseBuoy` in your app setup.
Builder calls must come before `builder.Build()`.
They use `using Buoy.Maui;`.
Keep Buoy code in [Debug guards](../release-builds).
Here, `services` is your app's service provider.

```text
builder.UseBuoyNetwork();
```

Do you make clients with `AddHttpClient`?
Then you are done.
Buoy sees every client the factory makes.
That covers named, typed and Refit clients.
Buoy runs after your own handlers.
So it sees the headers they add, like auth.

Do you make a client yourself?
Then make it with `CreateNetworkClient`:

```text
var client = services.CreateNetworkClient();
```

Wire this client into the code that makes calls.
You can pass your own handler to `CreateNetworkClient`.
Keep your auth and other client setup in place.
The [Quick start](../quick-start) shows a service setup.

Does your team share a list of calls to hide on buoy.gg?
Then those calls are hidden here too.
They show a TEAM badge in Filters.
Only a team admin can change them, on buoy.gg.

Buoy sees calls in Debug builds, and in Release builds with a paid plan.
A plain `new HttpClient()` skips Buoy.
Native SDK calls and web views skip it too.
You need account access to capture or change calls.
Some rules need Pro.
A Release build needs a paid plan to capture calls. To change them, it also needs the Buoy menu on screen.

See [all MAUI tools](../tools).
