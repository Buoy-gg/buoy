---
title: Database (Beta)
seoTitle: "Flutter SQLite Viewer — browse tables and rows on-device"
id: flutter-tools-database
description: "Look at your Flutter app's SQLite database in the Buoy menu. See tables and row counts, page and sort rows, and run one read-only query."
---

The Database tool shows your app's SQLite database. It works with sqflite, sqlite3 and drift. It only reads. It never writes.

It is in Beta. It needs a dev build and Buoy Pro.

## Installation

<!-- ::pub package="buoy_database" -->

## Registration

Turn on the tool once. Then hand Buoy each database.

```dart
import 'package:buoy_database/buoy_database.dart';
import 'package:sqflite/sqflite.dart';

registerBuoyDatabaseTool();

final db = await openDatabase('app.db');
registerBuoyDatabase(
  'app',
  query: db.rawQuery,
  path: db.path,
  // Optional. Turns on the SQL box.
  openReadOnly: (path) async {
    final ro = await openReadOnlyDatabase(path, singleInstance: false);
    return BuoyCallbackConnection(query: ro.rawQuery, close: ro.close);
  },
);
```

`registerBuoyDatabase` gives back a function. Call it to take the database out of Buoy. In a release build it does nothing.

## The panel

Open **DATABASE** in the Buoy menu.

- **Pick a database.** If you gave Buoy more than one, tap its name at the top.
- **Tables.** Each table and view shows its row count, columns and indexes. If Buoy can't read one, it says why.
- **Rows.** Tap a table to see 50 rows at a time. Use **Back** and **Next** to move pages. Tap a column name to sort by it. Tap it again to flip the order.
- **Show columns.** See each column's type, key, and default.
- **SQL.** This tab shows up only when you passed `openReadOnly` and the database is a file. Type one SELECT, WITH, EXPLAIN or read-only PRAGMA. Buoy blocks writes. It also runs your query on a second link with `query_only` on, so SQLite blocks writes too. You get up to 100 rows.

Big text is cut at 1000 characters. Blobs show their size.

## AI and MCP

The Buoy MCP and Ask Buoy can read the same database. Buoy Desktop has no Database panel yet. They use the actions `getTables`, `getRows` and `runSql`. Before rows leave the phone, Buoy hides cells that look like passwords or tokens. The panel on the phone shows them, since it is your own device.

Screen reads see the column names, but not the cells or the column defaults. That goes for the MCP's `describe_screen` and for Ask Buoy. They see one box called "Hidden values" where the cells are. Each column default shows as one too. A screenshot still shows the cells.
