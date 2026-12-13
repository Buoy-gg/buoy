---
title: Database (Beta)
seoTitle: "Database for .NET MAUI"
id: maui-tools-database
description: "Let the MCP and Ask Buoy read the SQLite files in your MAUI app. See tables and rows. Run one query that only reads."
---

Database is in Beta.
It lets the MCP and Ask Buoy read your app's SQLite files.
They can see each table and its rows.
They can run one SQL query too.
Buoy only reads. It can't change your data.
It needs Buoy Pro and a dev build.

## Set up

`builder.UseBuoy()` turns the tool on.
Then tell Buoy where each file is.
Give it a name and a path.
It uses `using Buoy.Maui;`.
Keep Buoy code in [Debug guards](../release-builds).

```text
var remove = BuoyDatabase.RegisterDatabase(
    "main",
    Path.Combine(FileSystem.AppDataDirectory, "app.db3"));
```

Do you use sqlite-net? Pass the path you gave `SQLiteAsyncConnection`.
Do you use EF Core? Pass the `Data Source` path.

`RegisterDatabase` gives back an action.
Call `remove()` to take the file out of Buoy.
You can also call `BuoyDatabase.UnregisterDatabase("main")`.

Your app needs a SQLite provider.
sqlite-net-pcl and Microsoft.Data.Sqlite both have one.
Buoy opens its own link to the file, and that link only reads.

Did you set `options.AutoTools = false`?
Then call `builder.UseBuoyDatabase()` yourself.

## Where to see it

Open **DATABASE** in the Buoy menu.
Pick a database to see its tables.
Tap a table to page through its rows.
Tap a column name to sort by it.
The SQL tab runs one query that only reads.
The panel needs Pro.

Buoy Desktop has no Database panel yet.
The MCP and Ask Buoy can read it.
They use the actions `getTables`, `getRows` and `runSql`.

Some cells look like a password, a token or a key.
Buoy hides them before rows leave the phone.
The panel on the phone shows every cell.
It is your own phone, so that is the same as React Native.

Screen reads see the column names, but not the cells or the column defaults.
That goes for the MCP's `describe_screen` and for Ask Buoy.
They see one box called "Hidden values" where the cells are.
Each column default shows as one too.
A screenshot still shows the cells.

## Limits

- The file must be on disk.
- A query can be one SELECT, WITH, VALUES, EXPLAIN or a PRAGMA that only reads.
- A query can be up to 20,000 characters long.
- A query gives 100 rows at first, and at most 500.
- A query that runs for more than 10 seconds is stopped.
- Only one query runs at a time.
- A text cell shows its first 1,000 characters. A blob shows only its size.
- A view's row count stops at 10,000.

See [all MAUI tools](../tools).
