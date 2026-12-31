---
title: Database (Beta)
id: tools-database
description: "Look at the tables and rows in your Expo SQLite database. It only reads."
---

Database lets you look inside your app's Expo SQLite database. You can see each table and its rows. It never changes your data.

This tool is in Beta. It may still change.

## Install

<!-- ::PM npm="npm install @buoy-gg/database" yarn="yarn add @buoy-gg/database" pnpm="pnpm add @buoy-gg/database" bun="bun add @buoy-gg/database" -->

Your app also needs `expo-sqlite`. The tool shows up in the Buoy dial. It needs Pro and a dev build.

## Show your database

Buoy does not look for databases on its own. You tell it which one to show. Pass the handle you got from `openDatabaseAsync` or `openDatabaseSync`:

```tsx
import * as SQLite from "expo-sqlite";
import { registerDatabase } from "@buoy-gg/database";

const db = await SQLite.openDatabaseAsync("app.db");
registerDatabase("app", db);
```

Do you use Drizzle? Pass the same handle you gave to `drizzle()`:

```tsx
import { openDatabaseSync } from "expo-sqlite";
import { drizzle } from "drizzle-orm/expo-sqlite";
import { registerDatabase } from "@buoy-gg/database";

const expoDb = openDatabaseSync("app.db");
export const db = drizzle(expoDb);
registerDatabase("app", expoDb);
```

`registerDatabase` gives back a function. Call it to take the database out of Buoy. You can add more than one database. Give each one its own name.

## What you can see

- Every table and view, with its columns and types.
- Which columns are keys, and which can't be empty.
- Each index and its columns.
- How many rows each table has. A view stops counting at 10,000.
- The rows of one table, 50 at a time. Tap a column name to sort by it. Tap it again to flip the order.

A blob shows as its size. Text over 1,000 letters is cut short.

## The SQL box

The **SQL** tab runs one query that only reads. You can use `SELECT`, `WITH`, `VALUES` or `EXPLAIN`. You can also use a PRAGMA that only reads, like `PRAGMA table_info(users)`.

Two checks keep it safe:

1. Buoy checks the query first. It blocks words that change data, like `INSERT`, `UPDATE`, `DELETE`, `DROP` and `ATTACH`. It also blocks a second statement.
2. Buoy runs the query on its own new link to the file. That link has `query_only` turned on. So SQLite itself says no to any write.

The SQL box needs a database file. It does not work on `:memory:` or a libSQL database. You can still look at their tables and rows.

A query shows up to 100 rows by default. Buoy stops reading once it has enough rows.

A query can run for 10 seconds. After that, Buoy stops waiting and shows an error. The query still runs in SQLite until it ends. Buoy can't stop it. Until then, Buoy won't start a new query. When it ends, Buoy closes its own link to the file. Your app's link is not touched.

If your database does not use WAL mode, keep queries short. While a long query runs, a write from your app may have to wait, or it may fail.

## Release builds

The tool does nothing in a release build. `registerDatabase` keeps nothing, and every read says it needs a dev build.

## AI and MCP

Buoy MCP has three tools for this. All of them only read.

- `get_database_tables` lists tables, columns, indexes and row counts.
- `get_database_rows` reads one page of rows. It takes `table`, `limit`, `offset`, `orderBy` and `direction`.
- `run_sql_readonly` runs one query that only reads. It uses the same two checks as the SQL box.

Each one takes `database` when your app has more than one.

These tools can read every table in your app's local database.

### Hidden cells

Buoy hides some cells before rows leave the phone. Some column names look secret, like `password` or `session_token`. Their cells are hidden. So is a value that looks like a token or a key. You see `[hidden by Buoy]` in its place.

The answer has a `hidden` part. It says how many cells were hidden, and where. Ask Buoy gets the same rows. You can still see every cell in the Database tool on the phone.

Hiding is a best guess. The name check reads the name the query gives back. A query can rename a column with `AS`. It can also change a value with `hex()` or `substr()`. Then Buoy may not know the cell is secret. It may show it.

`get_database_tables` hides some things too. A column's default is hidden when its name looks secret. It is also hidden when the value looks like a token. The `CREATE` text stays on the phone, so `sql` is `null`.

The Database tool on the phone shows every cell. Screen reads see the column names. They don't see the cells or the column defaults. That goes for the MCP's `describe_screen` and for Ask Buoy. A screenshot still shows the cells.
