# CHANGELOG

## 1.41.2 - 2026-12-28

### Changed

- Maps: The basemap choice reads "Match theme".
- [Desktop] MCP: Agents that run `dbcode mcp` connect to the open app, which shows who is connected and asks for approvals.
- [Desktop] Tables: Compare Data, Join and Union from a table's menu, with another table from any connection.
- [Desktop] Import: Load rows from a file or another table into a new or existing table, from a table's menu.
- [Desktop] Search: Find a value in a table, a schema, a database or a whole connection, or search names and definitions, from a row's menu.
- [Desktop] ERD: Opens in its own tab from the Tables button in the list, or a table's menu.
- [Desktop] Git: Commit, push and pull, switch branches, and add or remove worktrees.
- [Desktop] Connections: The list shows a connection's logins, roles and jobs.
- [Desktop] Maps: See a table or a query's results on a map, from a table's menu, a grid's toolbar or Explore.
- [Desktop] Monitoring: The Server Monitor opens from a connection's menu, its Monitoring folder or the list's Monitoring line.
- [Desktop] Editor: Functions, procedures and views open their source to edit and apply.
- [Desktop] Git: Pull requests, with checks, comments and merging.
- [Desktop] Query Builder: Opens in its own tab from a table's or database's button in the list, a table's menu, a grid's toolbar, or a query's created table, with results under it.
- [Desktop] Connections: Rename, Truncate, Drop, Export Data, Open with limit and Copy Name from a row's menu, and Create Database from a connection's.
- [Desktop] Security: Open a login, user or role to see its attributes, memberships and grants.
- [Desktop] Table Designer: Create and change tables from a table's Alter and a Tables folder's Create.
- [VS Code] Compare: Asks for key columns when a table has none, and refreshes after Apply Changes.

### Fixed

- BigQuery: Fixed tables not opening. #1315
- Explorer: Fixed dropping or renaming a database that is open.
- DuckDB: Fixed data type mapping and editing for newer and nested types. #1314
- Explore: Fixed a long value running out of its column card.
- Explorer: Fixed filters being lost when a connection moves into or out of a group, or is renamed inside one. Filters on grouped connections need re-applying once.
- Maps: Fixed a failed place-name lookup showing its error as [object Object].
- MCP: Accepting an approval in Claude Code now runs the statement, with no decision to pick first.
- SQL Server: Fixed Apply to Database failing for procedures created with CREATE PROC.
- PostgreSQL, Redshift: Fixed geometry display and editing.
- Saved Filters: Fixed opening or exporting a saved filter not using column types, so exports compared values as text and ignored Match Case.
- Explorer: Fixed a Schemas filter that could not be changed or cleared after reconnecting (Oracle, PostgreSQL, Redshift, Db2).
- Search: Fixed a schema search saying it found nothing when its only matches were in definitions.
- Search: Fixed the results grid's settings menu not opening.
- Tunnels: Fixed SSH tunnels not opening with some types of private key. #1316
- Explorer: Fixed some tables not opening or showing extra folders.
- SQL Server 2014 and older, SAP ASE (Sybase): Apply to Database now changes procedures, views, functions and triggers in place, keeping their permissions.
- SQL Server and SAP ASE (Sybase): Fixed renamed procedures, functions, views and triggers opening with their old name.
- [VS Code] ERD: Fixed a table whose name has a space opening the whole schema's diagram instead of its own.
- [VS Code] Import: Fixed the cards being cut off in a narrow tab, and a long From or Into name not ending in an ellipsis.
- [VS Code] Import: Fixed the locked Execute button skipping the Pro offer.
- [VS Code] Security Inspector: Following a membership now renames the tab.
- [VS Code] Union and Join: Fixed Export.

## 1.41.1 - 2026-12-22

### Changed

- Query Builder: Column filter on long tables, Shift+click to pick a run of columns, and tables that move apart when one grows.
- SQL Server: Procedures and batches with variables now run up to the next GO, as in SSMS.
- [Desktop] Explore: Opens in its own tab from a table's button or menu in the list, a grid's toolbar, or a Column Profiles strip.
- [Desktop] Git: A project folder shows its branch, what is uncommitted or waiting to push or pull, and its worktrees, each with its own tab.
- [Desktop] Files: Browse a project's folders in the list beside its connections.
- [Desktop] Table tabs: Saved filters, Open in Editor, live streams and binary cell editing now work.
- [VS Code] Grid: Reloading or closing a grid closes the editors opened from its binary cells; one with unsaved changes stays open but can no longer be saved to the grid.
- [VS Code] Flows: Optional full table names, and a minimap whenever a step is out of view.
- [VS Code] Flows: Tables between steps in the rail, and New query on this table from any table's panel.

### Fixed

- Grid: Fetching more rows while Quick Search or a filter hides rows no longer drops the loaded rows, and edits now reach the right row.
- Explore: Fixed the chevron drawn over the text of the By, Over, Vs and Split by dropdowns.
- SQL Server: Fixed procedure bodies being cut short when run.
- [VS Code] Grid: An AI query now shows the grid's loading overlay while it runs, as a refresh does.
- [VS Code] Grid: Saving a binary cell opened in an editor after its grid closed now says it could not be saved.
- [VS Code] Grid: Saving a binary cell's editor opened from a detail grid now writes into that detail grid.
- [VS Code] Grid: A JSON cell opened in an editor or saved as a file no longer gets two dots in its name.
- [VS Code] Grid: Saving a binary cell's editor now reaches its result after the result tab was pinned.
- [VS Code] Grid: Saving a binary cell's editor after sorting or filtering the grid now writes to the cell's own row.

## 1.41.0 - 2026-12-21

### Changed

- Editor: Turning Auto-Commit on with a transaction open now asks before committing it.
- Table Designer: BigQuery tables open in the Table Designer.
- CLI: Every database type is supported.
- Drivers: Every downloaded driver is checked before it is installed.
- Flows: Resizable panels, Delete key, double-click to open tables, and default step names.
- Query Builder: Select all, Deselect all and Show all at the top of canvas tables.
- Explorer: Added Script > DROP + CREATE. #1300
- Connections: More API keys can be saved in Secret Storage.
- Tunnels: SSH tunnels check the server's host key.
- [Desktop] Preview: DBCode as its own app for macOS, Windows and Linux, with connections, the SQL editor and table data.
- [VS Code] CLI: Install CLI makes `dbcode` available in the editor's terminals and flow Command steps.
- [VS Code] Flows: A step can open the tables it writes when it finishes.
- [VS Code] Flows: A new step starts on the connection and database it most likely needs.
- [VS Code] Connections: Reads shared connections from `.dbcode/connections.json` in the project.
- [VS Code] History: Table filters are saved to query history.

### Fixed

- Editor: Turning Auto-Commit on no longer asks when nothing ran in the transaction.
- Results: Cancel now stops a query that is still connecting.
- Editor: Cancelling the commit or discard prompt when changing connection or database keeps the uncommitted changes.
- CLI: Asks before opening a folder's connections that can run code.
- ClickHouse: Fixed table rename for users without system table access.
- Editor: Commit and Rollback are offered for any open transaction.
- Connections: Fixed an error when opening a connection to edit, and the focus not landing on its name.
- Explorer: Scripted CREATE statements end with a semicolon. #1300
- Connections: Fixed opening DuckDB and H2 connection strings.
- Flows: Cancelling the Reset session prompt keeps the session and its uncommitted changes.
- Flows: Fixed opening an Output table named with `{timestamp}` after a run.
- Flows: Fixed Escape not closing panels.
- Grid: Show an error when saving a filter or column format fails.
- Grid: Pressing Save twice no longer saves the same edits twice.
- Grid: Save turns off again once every edit is undone.
- Editor: Hover shows comments and names from the database as plain text.
- Editor: No longer shows a "server will not be restarted" error when the SQL language server restarts.
- MySQL: Fixed scripted tables creating their indexes twice. #1300
- Connections: Fixed new authentication profiles and tunnels not being selected in the connection form.
- Authentication: Loopback fix for OAuth2 browser sign-in.
- Editor: PostgreSQL says when a commit was rolled back by the server after a failed statement.
- Results: Tab in the WHERE box moves to the grid.
- Export: XML files are valid whatever the data and column names contain, including several tables in one file.
- [VS Code] Flows: Fixed adding a SQL or Query step after a Command step.
- [VS Code] Flows: Fixed the CLI not reaching a remote window from a Command step.
- [VS Code] Editor: Run marks stay when the file is saved.

## 1.40.3 - 2026-12-15

### Changed

- Flows (preview): Chain SQL scripts, Query Builder designs and commands into a flow that runs step by step on your connections.
- Editor: Go to Definition on a CTE name or table alias jumps to where the statement declares it.

### Fixed

- Connections: Fixed missing icons on some favorites.
- Editor: Fixed slow completion and diagnostics on MySQL and MariaDB statements with many CTEs.
- Connections: Fixed turning off Prefetch Details not taking effect until the schema cache was rebuilt.
- Connections: Fixed SSH config hosts with several names on one Host line missing from the tunnel list. #1297
- PostgreSQL: Fixed TBase schemas failing to load with "column s.synobjschema does not exist". #1299

## 1.40.1 - 2026-12-14

### Changed

- CLI: `dbcode mcp --yes` approves the questions opening a connection would ask on a terminal.
- CLI: Oracle connections that use Instant Client (Thick mode) now work.
- CLI: Install with npm and connect by URL, no editor needed.
- Table Designer: Now available on CockroachDB, YugabyteDB, Kingbase, TiDB, PGlite and Cloudflare D1.
- Explore: New landing page with findings, clearer charts, and measure stats beside the plot.
- Kingbase: Foreign servers, foreign tables, Script > EXECUTE, routine parameter defaults and LISTEN/NOTIFY streaming now work.
- Security: TiDB connections show the Security node.
- YugabyteDB: LISTEN/NOTIFY streaming and Subscribe work when the server enables them.
- YugabyteDB: Routine parameters show their default values.

### Fixed

- Explorer: Two tables whose names differ only in case, such as `teams` and `Teams` on PostgreSQL, now each show their own details.
- Connections: Fixed pasted connection URLs keeping encoded characters in the username and password.
- Table Designer: Creating a table whose name differs from an existing table's only in case is no longer refused as stale at Apply on PostgreSQL, CockroachDB, YugabyteDB, PGlite, KingbaseES in pg mode, ClickHouse, and MySQL or MariaDB with case-sensitive table names.
- Explore: Fixed the table view showing nothing with no breakdown, and its totals for averages.
- SQL Editor: Picking a KingbaseES schema named after a reserved word, such as `level`, as the editor's schema now works.
- SQL Editor: `LISTEN` on CockroachDB, Redshift, QuestDB, RisingWave and Cube now shows the engine's own error, and Greenplum offers Subscribe.
- Table Designer: On MySQL, MariaDB and TiDB, a column change the server refuses while a foreign key uses the column is now refused in the preview.
- Table Designer: On MySQL and MariaDB, a foreign key that names its referenced column in another case now follows a key change on that column.
- Table Designer: Turning a stored generated column into a plain one keeps its values on PostgreSQL 13 and later.
- PostgreSQL: Names that are PostgreSQL reserved words, such as `array`, `only` or `do`, are now quoted.
- TiDB: Expression index parts show their expression in the explorer instead of NULL.

## 1.40.0 - 2026-12-10

### Changed

- Table Designer: ClickHouse Cloud, servers older than 24.8, and Lazy and Memory databases open in the Table Designer.
- Translations: Improved Czech wording and terminology.
- Connections: File paths can be typed or pasted into connection settings, not only browsed. #1289
- Connections: Every connection now uses Progressive Loading. Schemas cached the old way reload on the next connect.
- Monitor: The Long-running count ignores idle sessions.
- Monitor: New Overview tab with live charts; Performance metrics are now real time-series charts.
- Monitor: PostgreSQL sessions show the session blocking them.
- Monitor: Default refresh interval is now 10 seconds.
- Monitor: SQL Server sessions show their run time and the session blocking them.
- Search: Search Data is now Search, with a Schema mode that finds text in the names, columns, comments and definitions of tables, views, procedures, functions and triggers.

### Fixed

- ClickHouse: Servers older than 21.11 show each table's columns, and Data Import creates new tables there and on ClickHouse Cloud the way the Table Designer does.
- ClickHouse: Fixed connections through a tunnel returning an empty error. #1285
- DB2: Fixed opening and scripting a view definition.
- DuckLake: Fixed MySQL catalogs failing on the first statement.
- Excel: Fixed text being lost in a column whose first cell is blank. #1288

## 1.39.6 - 2026-12-08

### Changed

- Grid: Added Column Profiles, a chart and counts under each column header. #1073
- Data: Search Data on a table, schema, database or connection opens one Search Data tab that lists matching tables with their rows in a grid.
- ERD, Query Builder: Tables show their table and column comments.
- Explore: Free for charting one field. Second fields, pivot, trend lines, drill-down and AI remain Pro.
- Monitoring: Free for sessions and system info. Other tabs and kill/cancel remain Pro.
- Connections: Search opens Quick Open, which now finds loaded columns and can reveal results in the explorer.
- PocketBase: Added support for PocketBase.
- Notebooks: Python cells show pandas, polars and Arrow DataFrames, and Spark DataFrames passed to display(), in the results grid. #1283
- Query Builder: Free for single-table queries. Joins, aggregates, saving and AI remain Pro.

### Fixed

- Explore: Text such as "12" or "1/2" no longer counts as a date, and identical documents count as one value.
- Notebooks: Ctrl+Enter keeps the cursor and selection in the cell when Jupyter's keymap is installed.
- PostgreSQL: Search Data and grid "contains" filters no longer fail on tsvector, tsquery, interval, box and other non-text columns.
- Pro: Starting a trial from an in-panel offer no longer asks twice.
- Query Builder: Limit works on Teradata instead of writing LIMIT, which Teradata rejects.

## 1.39.5 - 2026-12-04

### Changed

- Azure Queue Storage: Graduated from Preview.
- ClickHouse: Added Integrated (Kerberos) sign-in. #1284
- Oracle: "Log in as each schema" (was "Connect as the editor's schema") now covers the explorer too. #1264
- Redshift: Added signing in to provisioned clusters as your IAM identity. #1281

### Fixed

- Connections: Fixed authentication profile settings not showing on new connections.
- Azure Queue Storage: Clearer error when Azure refuses a request.
- Explorer: Multi-select actions continue past a failed item.
- CLI: Fixed Integrated (Kerberos) connections.
- ClickHouse: Fixed SSL connections through a tunnel. #1285
- Couchbase: Fixed text containing a backslash being saved with the backslash read as an escape.
- Favorites: Fixed Delete and Purge on favorited queues.
- Query Builder: Row limit uses FETCH FIRST on Oracle, Db2, Derby and Firebird, and TOP on Access.
- Redshift: Fixed overloaded functions and procedures listing as one.
- Editor: Fixed a semicolon or `--` inside a comment or string breaking the statement on Oracle, ClickHouse, Trino and other drivers. #1282
- Editor: No more keyword suggestions while typing inside a string literal, in the editor and the grid WHERE box.

## 1.39.4 - 2026-11-20

### Changed

- Azure Queue Storage: Preview support added.
- Table Designer: ClickHouse tables open in the Table Designer.
- Grid: Subtly highlight the row of the focused cell.

### Fixed

- Cassandra: Fixed WHERE filters with more than one condition, or ending in ALLOW FILTERING, failing with a syntax error. #1280
- ClickHouse: Running an ALTER TABLE UPDATE or DELETE with a WHERE clause no longer asks to confirm a missing WHERE clause.
- Results: Fixed Ctrl+click on row numbers not selecting multiple rows on Windows and Linux.
- H2: Picking an existing `.mv.db` file now opens that database instead of creating an empty `.mv.db.mv.db` next to it. #1278
- Query Builder: IN list values with leading or trailing spaces or commas are kept when picked, and a quoted item such as 'A  ' is used as written.

## 1.39.3 - 2026-11-13

### Changed

- CLI: `dbcode history` prints your query history, and `dbcode open --query-builder` opens a table or view in the Query Builder. #803
- DuckDB: Extension downloads now show progress.
- Table Designer: DuckDB and DuckLake tables open in the Table Designer, and index comments can be edited on DuckDB and PostgreSQL.
- Data Grid: Ctrl/Cmd+X cuts the selected cells, copying them and clearing them as one edit you can undo.
- Hudi: Support added. #519
- Map: Hovering a cluster or heat map shows what is under the cursor, clicking a region or heat map opens its rows, and the side panel has sample maps.
- Query Builder: Views, materialized views, foreign tables and synonyms can be added to the canvas and opened in the Query Builder like tables.
- Editor: Typing a schema name lists its tables even before the schema is expanded.

### Fixed

- AI: Agents ask before changing data or schema on connections with no AI role (the new Ask before changes default), and Copilot no longer asks before reads. #1274
- CLI: Opening a connection to a MySQL server with many tables no longer waits minutes for database sizes.
- Data Grid: Ctrl+Alt+C copies the table name on Windows instead of the cell value, and from the tab title too.
- Editor: Column completion and Expand Star now work for tables not yet loaded, in another database, and after INSERT INTO and UPDATE SET.
- Data Import: New DuckDB tables keep TIMESTAMP_S, TIMESTAMP_MS and TIMESTAMP_NS columns at their own precision.
- DuckDB: TIMESTAMPTZ values in Raw mode now show their own offset across daylight saving changes.
- Firebird: Connecting now stops after the connection timeout instead of hanging when the server drops the login.
- Data Grid: The selected cell keeps the keyboard after leaving the table with F6 and coming back with Shift+F6.
- Grid: Map and Explore show the rows a write returns (such as INSERT ... RETURNING) instead of none.
- MongoDB: findOne, update and delete calls return their result instead of an error, a find applies its projection, and large documents no longer cut a result short of its row limit.
- SQL Server: A view's columns show in their declared order.
- MySQL: Fixed post-connection SQL being skipped on new connections after a server restart.
- Roles: REPLACE, LOAD DATA, COPY ... FROM, SELECT ... INTO a new table and PostgreSQL DO blocks are now checked as the writes they make.
- Trino: Editing and filtering date and time columns in the grid now works.
- Data Grid: Dates and times typed without a time zone in edits, filters and the Query Builder now use your computer's time zone instead of the server's.

## 1.39.2 - 2026-11-10

### Changed

- CLI: `dbcode open --group` opens in a chosen editor group, creating it to the right or, with `--below`, underneath.
- ClickHouse: Added server monitoring: active queries, performance, merges, mutations and system info.
- Results: Copy As > Selection > Only Headers copies the selected column names.
- Results: Ctrl+Alt+C (Cmd+Option+C on Mac) copies the qualified name of the open table, or of the selected rows in the connections tree.
- Connections: A database found in a workspace `.env` file shows a Connect with DBCode link on its line.
- Explore: Rows preview selects a range of cells.
- Connections: Favorites sit in one folder under the connection, labelled with the database.
- Explorer: Tables in Favorites offer the Query Builder.
- Map: Open any result or table on a full map with clusters, paths, lines, regions, heat maps and city/postcode placement.
- MCP: Agents are told to look up the real schema in DBCode instead of guessing it from code.
- Query Builder: HAVING conditions support AND/OR groups, like WHERE.
- Query Builder: The canvas has a minimap and zooms out further.
- Query Builder: Output table names accept {sourcetable}, {database}, {user} and {timestamp} placeholders.
- Query Builder: New queries start with the connection's last Output and Options choices.
- Explorer: Script > EXECUTE writes a ready-to-run call for PostgreSQL, MySQL, MariaDB, SQL Server and Oracle procedures and functions.

### Fixed

- Activity Bar: DBCode icon now matches the size and alignment of the built-in icons. #1273
- CLI: `dbcode query --timeout` stops the query on every database, not only those with a Request Timeout setting.
- ClickHouse: Queries longer than 30 seconds now run to completion, and Request Timeout is removed (cap queries with `max_execution_time` in ClickHouse settings). #508
- Explore: Opening a result of a statement that changes data no longer runs it again.
- SAP HANA: Queries longer than 30 seconds now run to completion, and Request Timeout is removed.
- Monitoring: Long-running query alerts work on every database with monitoring, and their kill button stops the right session or query.
- Explorer: Fixed Script > DELETE USING on SQL Server.
- Inspector: Fixed SQL Server geometry drawing in the wrong place on the map.
- Neo4j, Memgraph: Roles now treat a MATCH that creates, merges, sets or removes as a write.
- Power BI: DAX queries longer than 30 seconds now run to completion, and Request Timeout is removed.
- Query Builder: Join lines no longer disappear when a table is collapsed with Show less.
- Query Builder: Removing the last aggregate now removes the GROUP BY it added.
- Explorer: Overloaded PostgreSQL, PGlite and Snowflake routines now show as separate items, and Drop, Script and Debug act on the chosen one.
- Sybase ASE: Queries longer than 30 seconds now run to completion, and Request Timeout is removed.
- PostgreSQL: Functions and procedures with unnamed arguments now list every argument, so Drop and Execute scripts include them.

## 1.39.1 - 2026-11-09

### Changed

- IBM i: Graduated from Preview.
- Zero Config: Laravel Sail MySQL, MariaDB, PostgreSQL, MongoDB, Redis and Valkey connections now use the forwarded ports on 127.0.0.1, and Valkey uses the Valkey driver. #1272
- Connections: New connections load their schema progressively by default.
- Teradata: Graduated from Preview.
- Keyboard: DBCode panel shortcuts are listed in Keyboard Shortcuts and can be reassigned.

### Fixed

- Table Designer: Fixed drop-downs opening off-screen or showing the wrong choice, and nullable primary key columns failing on Apply.
- Table Designer: Lossy marks only changes that can lose data.
- Zero Config: Fixed Laravel's `REDIS_PASSWORD=null` being sent as the password `null`, which failed the connection.
- Grid: Redo works right after undoing an added row, without clicking back into the grid.
- Inspector: Fixed 0 and false values showing as empty in the form and JSON views.
- Keyboard: Undo and redo in DBCode panels no longer act on the grid or Query Builder while typing in a text box, and Ctrl+Y redoes everywhere.

## 1.39.0 - 2026-11-06

### Changed

- Table Designer: On PostgreSQL, SQL Server, MySQL and MariaDB, changing a key that foreign keys on other tables reference now drops and re-adds those keys instead of failing.
- Table Designer: Reloads when its table changes in the database, and warns first when you have unsaved edits.
- Excel: Opening an Excel 97-2003 (.xls) workbook now says to save it as .xlsx.
- Apache Ignite and GridGain: Moved out of Preview, with server monitoring (running queries, sessions, nodes, transactions and Kill Query) and transactions on 3.x / 9.x.
- Import: Rebuilt as one panel with file options, a live preview, the designer's column grid and the SQL shown before it runs.
- Startup: Moved more modules out of initial loading, so DBCode starts faster.
- Milvus: Graduated from Preview.
- Notebooks: Added Auto-Commit to each SQL cell's status bar, and closing a notebook with uncommitted changes now asks to commit or discard them, including locked cells' changes.
- Results: A successful CREATE TABLE or CREATE VIEW links to the new table or view.
- Query Builder: Added Change table, a HAVING picker, removing a single join pair from the join line, and a Fully qualify names option.

### Fixed

- Auth profiles: OAuth2 Client Credentials now requires a Client Secret, and Entra SSO and Service Principal require a Tenant ID, before the profile saves.
- MCP: DBCode's tools now work in VS Code's Copilot harness, where they showed as unsupported. #1269
- Results: Data Lookup lists the columns of a table not yet expanded.
- Explorer: Dropping a function or procedure now includes its parameter types.
- DuckDB: Queries returning a MAP column no longer fail, and NULL items in a list no longer show blank or get dropped on save.
- Excel: Workbooks whose path contains an apostrophe now open.
- Explorer: Scripts for a table you have not expanded list its columns, and refreshing a folder or schema re-reads the objects you already expanded.
- Apache Ignite and GridGain: Fixed connecting to GridGain 8.x, dates and times on servers not in UTC, TIME values losing their seconds, and query builder filters on GridGain 9.x.
- Editor: INSERT parameter hints now work for views and synonyms.
- Access, Aerospike, Apache Derby, H2, IBM i, Apache Ignite, GridGain and SAP ASE (Sybase): Stopping a query now shows the cancellation error.
- SQL Server: Loading table details no longer waits on, or deadlocks with, schema changes to other tables.
- Notebooks: A parameter defined with a value in one cell (`&{n||3||number}`) now fills in the same parameter used by name (`&n`) in later cells.
- Notebooks: Running a cell from the keyboard keeps the cursor and selection in the cell.
- Auth profiles: OAuth2 Client Credentials in manual mode no longer requires an Authorization Endpoint. #1267
- Query Builder: Having conditions no longer disappear from the panel while still in the SQL.
- Transactions: Changes that ran before a stopped or failed statement now count as uncommitted, so you are asked to commit or discard them.
- Table Designer: Flags too-long names, and Unsigned or Zerofill on a MySQL/MariaDB type that cannot take it, before Apply; keeps MySQL/MariaDB fractional seconds; and reports SQL Server rollbacks correctly.
- Zero Config: Fixed Redshift connections in .env and Spring config files being detected as MySQL or PostgreSQL. #1271

## 1.38.15 - 2026-11-02

### Changed

- AI: The output log now shows why an agent query needs approval, where it asked, and the answer.
- ArcGIS: Moved out of Preview.
- ArcGIS: The service list now includes your organization's feature services and is no longer capped at 100.
- ArcGIS: Added SSL/TLS settings, including a CA certificate and client certificates.
- Auth Profiles: OAuth2 profiles can send the ID token instead of the access token. #1266
- Oracle: Added "Connect as the editor's schema" to the Authentication section of connection settings, for proxy users. #1264
- PostgreSQL: Added DDL scripting for indexes.

### Fixed

- Editor: Column hover and Go to Definition now resolve against the tables in the query, and work on progressively loaded connections.
- Editor: Fixed formatting SQL Server files with @variables before their connection opened.
- Grid: Leaving a cell without changing it no longer marks it as edited.
- Explorer: Fixed empty DDL when scripting indexes and triggers on progressively loaded connections.
- MCP: Fixed approval prompts not showing in VS Code chat, which left agent queries waiting 10 minutes.
- Connections: Re-authenticate now picks up Azure PIM elevation for Azure CLI auth profiles.
- Trino: Auth profile connections now send the connection's Username instead of the OS username. #1265
- Connections: Fixed discovery skipping web.config files that have no <location> element.
- Table: A table opened with a WHERE filter, from a saved filter or `dbcode open --where`, always shows the condition in the WHERE box.
- Table: A WHERE filter loads rows a page at a time, like an unfiltered table.

## 1.38.14 - 2026-10-29

### Changed

- Appwrite: Moved out of Preview.
- Appwrite: Tables now show their indexes and relationship foreign keys.
- Appwrite: Added SSL/TLS settings, including a CA certificate and client certificates.
- CLI: `dbcode open` takes `--where` and `--order` to open a table filtered and sorted.
- CLI: `dbcode connections`, `query`, `open` and `introspect` work from a Dev Container, Remote-SSH or WSL window, including notebooks and scripts started there.
- Convex: Moved out of Preview.
- Convex: Added SSL/TLS settings, including a CA certificate and client certificates.

### Fixed

- Connections: A folder binding or workspace connection without a database now asks you to pick one, instead of leaving the editor with no database. #1263
- Editor: Fixed tables showing as unknown until their schema was expanded in the explorer.
- Convex: Fixed saving, sorting, and filtering 64-bit integers, and saving bytes and values in columns with no loaded data.
- Kafka: Expanding a connection with thousands of topics no longer hangs; message counts load when a topic is expanded or opened.
- MySQL: Connection roles now check a statement hidden in a string that the `NO_BACKSLASH_ESCAPES` SQL mode would run, such as `'a\'; DROP TABLE t; -- '`.
- Transactions: The Auto-Commit status bar and its tooltip show how many rows pending changes affected.
- Table: A saved WHERE filter keeps the primary-key sort when the table opens, and Refresh keeps the filter.
- Table: A table opened sorted by its primary key shows the sort arrow again and keeps the sort when more rows load.
- SQL Server: Connection roles now check a command that follows a query without a semicolon, such as `SELECT * FROM t SHUTDOWN`.
- Transactions: Closing an untitled editor reports how many uncommitted changes it rolled back.
- Transactions: Running BEGIN and COMMIT (or END and ABORT) in your own SQL no longer turns Auto-Commit off or leaves phantom pending statements.
- Explorer: Renaming an object on a progressively loaded connection shows the new name right away.
- Results: Applying a WHERE filter now shows the loading overlay and running timer.

## 1.38.13 - 2026-10-27

### Changed

- CLI: `dbcode open` and `dbcode introspect` work from a Dev Container, Remote-SSH or WSL terminal in VS Code.
- DuckLake, Iceberg: Added the Extensions setting to pre-load DuckDB extensions on connect.
- Connections: A failing startup SQL script now stops the connection from opening.
- Power BI: Moved out of Preview.
- Quick Open: Type at any level to search objects across connections, recently used connections first; schemas not loaded yet can be loaded from the list.
- Connections: New tunnel and authentication profile settings layout.

### Fixed

- Appwrite: Fixed grid filters, sorting and paging returning the wrong rows.
- BigQuery: Fixed BEGIN...END, IF, WHILE, LOOP and FOR blocks being split at their inner semicolons.
- Execution: Fixed SQLite triggers and MySQL procedures containing CASE merging with the next statement.
- Convex: Fixed grid filters, sorting and paging returning the wrong rows.
- Databricks: Fixed BEGIN...END compound statements being split at their inner semicolons.
- Db2: Fixed BEGIN ATOMIC blocks being split at their inner semicolons.
- DuckDB: Fixed $$ strings and CREATE FUNCTION macros splitting into the wrong statements.
- Firebird: Disconnecting no longer hangs on a running query or leaves a connection open.
- Firebird: Added SET TERM support, and fixed EXECUTE BLOCK being split at its inner semicolons.
- Ignite 3, GridGain 9: Writes are now visible right away on other connections.
- DuckLake, Iceberg: SQL editors now find catalog tables without the catalog name.
- MariaDB: Fixed BEGIN NOT ATOMIC blocks being split at their inner semicolons.
- MySQL: Fixed a semicolon inside a # comment splitting the statement.
- Oracle: Fixed compound triggers and TYPE BODY definitions being split at their inner END statements.
- PostgreSQL: Fixed queries hanging when the connection pool is limited to one connection.
- PostgreSQL: Fixed E'' strings and functions with a RETURN or quoted body splitting into the wrong statements.
- Connections: Role permissions now apply to each statement inside a block or batch, not only to the block itself.
- Snowflake: Fixed $$ procedure bodies and Snowflake Scripting blocks being split at their inner semicolons.
- SQL Server: Fixed a ;WITH query running without the variables declared above it.
- SQL Server: Fixed ALTER PROCEDURE, CREATE OR ALTER and PROC bodies without BEGIN...END being cut at the first semicolon.
- SQL Server: Fixed TRY...CATCH, IF...ELSE without BEGIN, GO with a count and [bracketed] names splitting into the wrong statements.

## 1.38.12 - 2026-10-26

### Changed

- Connections: New connection settings layout.
- DuckDB: Updated to version 2.0.
- immudb: Run UPDATE and USE statements, drop indexes and rename tables.
- immudb: Moved out of Preview.
- Timeplus: Moved out of Preview.
- Typesense: Preview support added. #1245

### Fixed

- Meilisearch: Invalid JSON errors underline the exact spot in the editor.
- OpenSearch: SQL `DATE` results show as dates instead of shifted timestamps.

## 1.38.11 - 2026-10-20

### Changed

- Explorer: Choose how a connection's tree is laid out: Standard, Simple, Flat or By object type (SSMS style), per connection or as a default.
- Editor: Join suggestions include tables whose foreign keys point at a table already in the query.
- Meilisearch: Preview support added. #1245
- Oracle: Added an Edition picker for databases that use edition-based redefinition.
- Editor: A subquery's column from the outer query is shown as a hint instead of an unknown-column warning.
- Editor: Column completion offers `alias.column` only for columns shared by joined tables, or once you type a table name or alias.

### Fixed

- Editor: Fixed false syntax errors in Oracle, MariaDB, Databricks, Trino, SQLite and PartiQL.
- Hive: Failed queries now show the server's error message instead of "The operation failed due to an error". #1261
- Hive: Tables and views still list when the server can't load metadata for one of them, such as Spark Thrift Server with an Iceberg table. #1259
- Oracle: Scripted and pasted DDL with EDITIONABLE or NONEDITIONABLE now runs correctly, including non-editionable objects in edition-enabled schemas.
- Explorer: Refreshing a connection or database keeps the tree expanded and the selection in place. #1260
- Editor: Fixed false column warnings for JOIN USING, NATURAL JOIN, upsert and trigger rows, and MariaDB CTEs.
- Editor: Improved SQL completion and error checking for joins, subqueries, CTEs and unfinished statements.

## 1.38.10 - 2026-10-13

### Changed

- Editor: Execute shows the run as Connecting straight away, and an unreachable server reports its error once instead of retrying.
- Oracle: Added a Connect As option (SYSDBA, SYSOPER, SYSBACKUP, SYSDG, SYSKM) for administrative logins such as SYS.
- Connections: Added AWS IAM authentication for Amazon RDS and Aurora PostgreSQL, MySQL, and MariaDB through AWS auth profiles.
- Connections: Re-authenticate runs `az login` for Azure CLI auth profiles.
- Results: Result tabs show the file that ran them, and switching editors selects that file's latest result.

### Fixed

- Auth Profiles: AWS profiles with temporary credentials, such as from aws-azure-login, now pick up refreshed credentials without reconnecting.
- Results: Fixed the panel sometimes showing no tab after running a query.
- CLI: `--app` and editor auto-detection find Antigravity IDE's connections.
- Editor: Fixed CodeLens icons sitting flush against their labels.
- Editor: Fixed a failed connection showing "message must be set" instead of its error.
- Editor: Fixed Execute doing nothing until a window reload after a connection went stale.
- AI: Inline completions no longer use Copilot, so they don't consume Copilot premium requests.
- MCP: `describe-table` now finds views, external tables and system tables. #1258
- AI: Antigravity, Kiro and Windsurf agents keep their DBCode connection after DBCode updates.
- openGauss: Fixed expanding a schema failing with "column s.synlink does not exist".
- PostgreSQL: Fixed backup failing with "server version mismatch" when the installed pg_dump is older than the server (macOS and Windows).
- QuestDB: Fixed Drop and Truncate table failing with "unexpected token [.]".
- Redshift: Fixed IAM authentication with AWS auth profiles failing with "Auth profile did not return a password". #1256
- Redshift: Fixed IAM authentication on Redshift Serverless workgroups.
- Backup/Restore: Fixed MySQL and SQLite restores failing when a database name or file path contains spaces or shell characters.
- MySQL: Fixed table details failing on ShardingSphere with "SQL federation does not support".
- Snowflake: Fixed queries failing with "Unknown role" when a Security Role is set.
- TiDB: Fixed Explain and Analyze failing with "explain format 'json' is not supported now".
- Results: Fixed the cell tooltip covering the right-click menu.

## 1.38.9 - 2026-10-02

## 1.38.8 - 2026-10-02

### Changed

- Authentication Profiles: Added a Test button for command profiles. #1251
- Dameng: Moved out of Preview.
- DuckDB: Updated to version 1.5.5. #1244
- Results: Run tab rows now jump to their statement in the editor and support multi-select copy. #1248
- SAP HANA: Moved out of Preview.
- MariaDB: Added Integrated (Kerberos) authentication, including Windows SSPI. #1249

### Fixed

- Authentication Profiles: Command expiry can be read in seconds, minutes or ISO dates. #1250
- Authentication Profiles: Commands that write warnings to stderr no longer fail.
- MariaDB: Fixed tables not loading on MariaDB 10.0 and 10.1. #1247

## 1.38.7 - 2026-09-23

### Changed

- Results: Column and right-click menus list the active filters, and picking one jumps to its column.
- Results: Grid scroll bars now show only while hovering the grid.
- Results: Shift+Space selects the row, Ctrl+Space selects the column.
- Results: Tab on the last cell of an editable table adds a new row.
- Table Designer: A failed MySQL or MariaDB apply now restores the keys, indexes and constraints it had dropped.
- Table Designer: Oracle tables open in the designer.
- Query Builder: The + button on a Columns row adds the same column to the SELECT again.
- Query Builder: Pick WHERE and ORDER BY columns from a searchable list, and pick a WHERE value from the column's data or another column.
- SAP ASE (Sybase): Added a Character Set connection option.
- Editor: New untitled and unassigned `.sql` files now use the workspace default connection. #1241

### Fixed

- DB2: Fixed z/OS schema introspection failing on index, column, constraint, check, trigger, routine and sequence queries. #1015
- Data: Fixed the inline WHERE filter erroring on tables whose name is a reserved word, like SQL Server `[user]`.
- Results: Fixed the cell tooltip failing to open on number, boolean and JSON values.
- SAP ASE (Sybase): Pasted jdbc:jtds:sybase:// connection strings now import.
- Transactions: Fixed status bar Commit, Rollback and Auto-Commit toggle in non-English VS Code. #1241

## 1.38.6 - 2026-09-21

### Changed

- AI tools: The connection list now includes each connection's default database, and the database list flags the default database.
- ERD: The schema picker now lists every schema and loads a schema's tables on demand when you select it.
- ERD: Auto-layout now sizes tables from their content and groups tables without relationships into a compact block, with a toolbar toggle to hide them.
- Results: JSON messages in the output log (such as a RAISE NOTICE payload) are now syntax-colored.
- Results: Output log messages now show a formatted tooltip on hover, with JSON pretty-printed.
- Query Builder: The aggregate dropdown offers COUNT DISTINCT, SUM DISTINCT and AVG DISTINCT.
- Query Builder: Can be opened from a table's context menu, hover icon or grid toolbar.
- Query Builder: Tables added to the canvas are placed to the right, not below.
- Cloudflare R2 SQL: Moved out of Preview.
- Results: Numeric values in data grid cells are now right-aligned, toggle it in the grid settings menu or with `dbcode.rightAlignNumbers`.
- Stripe: Moved out of Preview.
- Results: Cell values in data grids are now syntax-highlighted (JSON, arrays and XML), toggle it in the grid settings menu or with `dbcode.syntaxHighlighting`.

### Fixed

- ERD: Fixed the schema picker not selecting or deselecting schemas when clicked. #1237
- ERD: Refreshing a table no longer snaps the diagram back to the default schema.
- SQL Server: Fabric and Synapse serverless no longer probe unsupported metadata views, fixing introspection errors and a stall. #1235
- PostgreSQL: Notice messages now keep their raw text so a JSON payload stays intact, and show the severity as the action.
- Query Builder: AI-generated filter values are no longer double-quoted in the SQL.
- Query Builder: Joins on more than one column pair now draw a line for every pair instead of only the first.
- Query Builder: WHERE and ORDER BY column dropdowns follow the table column order, so columns added via Add column no longer sink to the bottom.
- Editor: Fixed qualified table autocomplete disappearing after the first character in MySQL/MariaDB/BigQuery and Oracle. #1238
- Stripe: Deep grid paging no longer refetches from the first page each time.

## 1.38.5 - 2026-09-17

### Changed

- File connections: Parquet, Arrow, and Avro tables now show a Metadata node with the file's embedded key/value metadata.
- Files: CSV, Excel, Parquet and Arrow rows can be edited without selecting key columns, including duplicate rows. #1191
- InfluxDB: Added support for InfluxDB 2.x via a version selector on the connection, using InfluxQL. #1234

### Fixed

- AI: The inline completion sign-in hint now shows once per window instead of on every pause.
- DB2: Fixed z/OS detection so connections no longer fail on the LUW-only SYSIBMADM.ENV_INST_INFO view. #1015
- Connections: Test now opens or reuses the connection's tunnel before connecting. #1232

## 1.38.4 - 2026-09-14

### Changed

- CLI: `dbcode introspect` refreshes a connection's database or schema from the terminal.
- CLI: `dbcode mcp` serves the DBCode MCP tools itself when no editor is running, under the same roles, licence and masking rules.
- CLI: `dbcode open` opens a tab of its own; `--preview` keeps the preview behaviour. New tables are found without a manual refresh.
- Cube: Moved out of Preview.
- Connections: Secondary secrets can now be stored in the OS secret store.
- Oracle: Progressive loading now hides Oracle-maintained schemas and their public synonyms (SYS and similar) by default; enable "Include Oracle Maintained Schemas" to show them.
- Table Designer: The plan now shows its success and failure paths as a branching flow, and a running apply can be cancelled.

### Fixed

- AI tools: Query, schema, and copy tools now require an explicit database when the connection has more than one. #1231
- Oracle: Fixed schema loading failing with ORA-01795 on databases with more than 1000 owners. #1230
- Oracle: Fixed TIMESTAMP and INTERVAL columns showing a doubled precision such as TIMESTAMP(3)(3).

## 1.38.3 - 2026-09-11

### Changed

- CLI: Added Redshift, Greenplum, Timescale, Yugabyte, QuestDB, RisingWave, StarRocks, Doris, TiDB, SingleStore, Azure SQL, ClickHouse, Redis, Trino, Snowflake, Cassandra and Oracle connections to `dbcode query`.
- CLI: `dbcode open -c <connection> <name>` shows a table, view, procedure or other object in the editor.
- CLI: `dbcode query` reports the same anonymous usage event as the editor and follows its telemetry setting.
- CLI: `dbcode uninstall` and "DBCode: Uninstall CLI" take `dbcode` off your PATH; uninstalling the extension does too.
- MCP Server: Allow exposing the HTTP server to your network without authentication, with a confirmation before it starts.
- Pinecone: Moved out of Preview.
- Google Spanner: Moved out of Preview.
- Vertica: Moved out of Preview.

### Fixed

- Qdrant: Honor the configured port instead of always using 6333. #1229

## 1.38.2 - 2026-09-09

### Changed

- ArcGIS: Added preview support for browsing and editing feature services. #901
- ChromaDB: Moved out of Preview.
- CLI: `dbcode` with no command now prints help to stdout and exits 0, and `dbcode help [command]` works.
- CLI: New `dbcode query` and `dbcode connections` commands run saved connections from a terminal; install with "DBCode: Install CLI". #741
- Apache Derby: Moved out of Preview.
- Firebird: Moved out of Preview.
- LanceDB: Moved out of Preview.
- Connections: Groups can be nested, with cascading group colors.
- PGlite: Moved out of Preview.
- Apache Pinot: Moved out of Preview.
- Qdrant: Moved out of Preview.
- Connections: Added Re-authenticate on Microsoft Entra ID connections (auth profiles and built-in sign-in) to reconnect with a fresh login, for picking up elevated Azure PIM rights without restarting.
- ScyllaDB: Moved out of Preview.
- Table Designer: SQLite and libSQL support, including automatic table rebuilds for changes SQLite cannot ALTER.
- Weaviate: Moved out of Preview.

### Fixed

- SQL Server: Fixed Azure connections not recovering after a dropped session (token expiry or network interruption), which previously failed queries until you reconnected manually.
- Grid: Fixed "Count all rows" failing with a `column "count(*)" does not exist` error. #1227
- MCP: OAuth discovery now advertises the host clients connect on, so Dev Container and LAN connections authorize instead of returning 401.
- Editor: Fixed schema-qualified autocomplete dropping the table list after you start typing the table name.

## 1.38.1 - 2026-09-07

### Changed

- Appwrite: Added preview support for browsing and editing Appwrite databases. #831
- Convex: Added preview support for browsing and editing Convex deployments. #479
- LevelDB: Added support for browsing and editing on-disk key/value stores. #809

### Fixed

- AnalyticDB for MySQL: Fixed table columns not loading because introspection referenced the unsupported GENERATION_EXPRESSION column. #363
- Kafka: Non-Pro users can now open a snapshot of a topic.
- SQL Server: Fixed Integrated (Kerberos) authentication on Windows failing with error 18452 by building the SPN in the service/host form SSPI expects. #1223
- PostgreSQL: Schema introspection no longer fails when the connecting role lacks SELECT on pg_enum. #1226
- RabbitMQ: Non-Pro users can now open a snapshot of a queue.
- Timeplus: Non-Pro users can now open a stream as a historical table, with a play control to start live streaming.
- Trino: Table and column comments now show in the tree, autocomplete, and grid headers. #1224

## 1.38.0 - 2026-09-03

### Changed

- Editor: COMMENT ON statements are now classified as DDL for role permissions and schema refresh.
- GridGain: Added Preview support. #564
- Apache Ignite: Added Preview support. #1056
- General: Added a one-time prompt asking for a review.
- Tables: New table designer for PostgreSQL, MySQL/MariaDB, and SQL Server: create and alter with SQL preview and per-statement results.
- Timeplus Proton: Preview support added. #468

### Fixed

- ClickHouse: Schema loading now retries a dropped keep-alive connection instead of failing with "socket hang up". #1214
- Results: Column header filter and menu buttons now toggle their popup closed on a second click instead of reopening it. #825
- Connection Colors: Fixed the color appearing on unrelated editor tabs. #1215

## 1.37.0 - 2026-08-31

### Changed

- AnalyticDB for MySQL: Added support for connecting to Alibaba Cloud AnalyticDB for MySQL. #363
- Arrow: Added support for opening, querying, and exporting Apache Arrow (.arrow) files. #771
- Query Builder: Added support for CSV, Excel, Parquet, Avro, and Arrow file connections.
- Connections: Discovery now reads Spring Boot application.properties/yml, Rails database.yml, and Django settings.py at their conventional paths.
- immudb: Added Preview support for native gRPC connections, database and table browsing, data editing, and supported DDL. #672
- MySQL and MariaDB: New connections now use progressive schema loading (load schema on demand) by default.

### Fixed

- MariaDB: Schema introspection no longer fails when optional metadata (application-time periods, routines, or events) is unreadable. #1212
- PostgreSQL: A single rejected catalog query no longer aborts progressive schema loading (seen on Hologres Oracle-compat builds). #1104

## 1.36.18 - 2026-08-28

## 1.36.17 - 2026-08-28

### Changed

- AI: Mask sensitive data in results returned to AI agents, with per-connection rules and built-in PII detection.
- AI: One-click MCP setup in Antigravity, Windsurf, and Kiro, plus a new "Connect an AI Agent" command for Claude Code and other external MCP clients.
- MongoDB: Nested document and array cells now show and edit as plain JSON instead of Extended JSON wrappers (no more `$numberInt`), while Long, Decimal, ObjectId, and dates keep their exact types.
- Notebook: Added a setting for the default result grid height (drag the grid's bottom border to resize individually).
- Security Inspector: Role/login attributes now show as on/off switches, with account health, password state, and richer grant details across PostgreSQL, SQL Server, and MySQL/MariaDB.
- Getting started: New walkthrough covering connecting a database, the sample database, and AI assistant setup.

### Fixed

- Data grid: Invalid SQL filter errors now appear below the filter bar instead of being hidden.
- MongoDB: Data grid now supports SQL WHERE filtering, including nested document keys like `"a.b.c"`. #851
- Connections: Fixed Copy Connection String for MariaDB, TiDB, SingleStore, Doris and StarRocks.
- Security Inspector: Fixed MySQL "Max Connections" mislabel (it is per-hour) and added the simultaneous-connection limit; roles no longer show account-only fields.
- Results: Refresh now keeps you on the current page instead of jumping back to the first.

## 1.36.16 - 2026-08-27

### Changed

- Activity: New Active section shows in-flight AI and user queries with a cancel action, and history can be grouped by session and filtered by actor.
- AI tools: Added per-connection AI roles with restrictive permissions and reviewable approvals.
- AI Tools: Added a describe-table tool that returns a table's columns, primary key, foreign keys, and indexes.
- Power BI: Refresh (process) semantic models and view refresh history from the explorer; turn off Read Only to enable refresh. #1190
- Explorer: Added a read-only Security node listing server-scoped users, roles, and logins (PostgreSQL, SQL Server, MySQL/MariaDB); click a principal to open an inspector showing its overview, memberships, and server-level grants.
- SQLite: Updated the bundled SQLite engine to 3.53.4 (better-sqlite3 v13, N-API).
- DBCode now requires VS Code 1.101.0 or later.

### Fixed

- Editor: Fixed Go to Definition sometimes leaving an empty editor with a save prompt instead of opening the object. #1208
- Explorer: Filter Items now hides the Monitoring node and connection-scope folders when they are unchecked.
- AI Tools: Fixed schema and table retrieval returning nothing on connections that use progressive introspection.
- Doris: SelectDB Core is now recognized as Doris, so introspection no longer fails with a parser error. #1209

## 1.36.15 - 2026-08-24

### Fixed

- Explorer: Opening a large database without Progressive Loading no longer freezes the extension while indexing object names. #1206

## 1.36.14 - 2026-08-24

### Changed

- ClickHouse: Autocomplete, hover, and signature help for built-in functions and table functions, without listing them in the explorer. #811
- Explorer: Right-click a connection or database and choose Search to search just that subtree; the tree search is now labelled Search instead of Filter.
- Explorer: Connection search now offers to search unopened databases too.
- Explorer: Search now finds objects in unopened schemas, loading as it goes, with progress and cancel.
- Explorer: Color a job's icon red when its last run failed.
- Explorer: Open a job's run history from the history icon on the job or its context menu.
- Postgres: Manage pgAgent jobs in the explorer - browse, enable/disable, drop, and view run history.
- RabbitMQ: Moved out of preview.
- RabbitMQ: Added a server monitoring view with overview metrics, connections, channels, queues, nodes, and cluster info.
- Explorer: Renamed the table Search action to Search Data, matching Export Data, Import Data and Compare Data.

### Fixed

- Results: A single statement that returns multiple results (a DECLARE block, an EXEC of a stored procedure) now groups into the batch summary instead of opening a result tab per rowcount.
- ClickHouse: CREATE FUNCTION and DROP FUNCTION no longer flagged as syntax errors in the editor.
- Oracle: Render INTERVAL columns as readable values instead of [object Object].
- RabbitMQ: The stop button now cancels an in-flight query, and management API requests time out instead of hanging on an unreachable broker.
- RabbitMQ: A JSON null in a message field no longer displays as the string "null".
- RabbitMQ: Apply SSL certificate settings (CA, client cert, verification mode) to both AMQPS and the management API.
- Editor: SQLite table autocomplete no longer disappears after typing a table name prefix. #1207

## 1.36.13 - 2026-08-22

### Changed

- Results: Copy or export a selection as SQL UPDATE statements, using the primary key (or columns you pick) for the WHERE clause. #1205
- Explorer: Filter tables by row count, including hide-empty (right-click a tables container, Filter). #1156
- Explorer: Scheduled job icons are now tinted green when the job is enabled and dimmed when disabled. #1204
- Explorer: Filter scheduled jobs by status (right-click a jobs container, Filter). #1204
- Editor: Hovering a mongosh method (find, aggregate, updateOne, and more) now shows its signature, parameters, and a docs link.
- Synonyms: Added refresh, table-like actions, saved filters, and Drop and Rename support across databases.
- Monitoring: Database-specific Top Queries are now available through PostgreSQL pg_stat_statements and SQL Server Query Store.

### Fixed

- ClickHouse: Added autocomplete, parameter guidance, and return-column details for common built-in table functions. #811
- IBM i: Aliases pointing at a remote database no longer stall schema loading.
- SQL Server: Fixed connecting hanging when a schema has synonyms that point at a linked server or another database. #1206

## 1.36.12 - 2026-08-20

### Changed

- SQL Server: Manage Agent jobs in the explorer.
- AI tools: MongoDB connections now accept native MongoDB syntax (find, aggregate, CRUD) and SQL from MCP and Copilot agents.
- Completions: SQL keyword suggestions now follow the keyword case setting, defaulting to match the case you type.
- Library: Saved SQL is now a real, editable SQL file; existing snippets convert automatically.
- MongoDB: The editor now flags errors in mongosh queries as you type.
- MongoDB: mongosh queries in the editor now have syntax highlighting, including comments.
- Oracle: Manage Scheduler jobs in the explorer on Progressive Loading connections.
- Postgres: Added a Scheduled Jobs container for pg_cron - browse, enable/disable, drop, and script scheduled jobs.
- Snowflake: Manage tasks in the explorer on Progressive Loading connections.

### Fixed

- MongoDB: Regex values now display as /pattern/flags instead of [object Object].

## 1.36.11 - 2026-08-17

### Changed

- History: Shows whether a query came from you or an AI agent, with the client name.
- AI tools: The execute-query tool applies your row-limit setting by default and lets the agent override it (pass 0 for a full result, e.g. a stored procedure); truncated results are flagged.
- AI tools: Team permission roles now apply to MCP and Copilot tools, including data copy.
- Synonyms: Added progressive loading for synonyms and aliases across supported databases.
- MySQL, MariaDB: Manage scheduled events in the explorer on Progressive Loading connections.
- Oracle: Progressive loading always lists Oracle-maintained schemas and all public synonyms; the include toggle now applies to legacy loading only.
- Oracle: new connections enable Progressive Loading by default.
- Oracle: Added private and public synonyms to progressive loading schemas.
- Scratch files: Added per-file deletion to the scratch file picker.

### Fixed

- Derby: Fixed Drop on a synonym sending an invalid statement.
- MySQL: Preserved routine definers and added a warning when they differ from the connected account.
- Scratch files: Prevented connections with matching names and databases from sharing the same file.

## 1.36.10 - 2026-08-12

### Changed

- Elasticsearch, OpenSearch: Query and scratch files now use the .es extension.
- Editor: SQL completion suggests a column's enum values after comparisons, IN lists, and UPDATE SET.
- PostgreSQL: Script DDL for enum, domain and composite types from the schema tree.
- DB Explorer: The new file icon now opens your current query file, with new context menu items to create another query file or browse scratch files.
- Tunnels: RabbitMQ, Apache Pinot, and Weaviate now work through an SSH tunnel.

### Fixed

- Editor: Fixed autocomplete inside bracketed or quoted identifiers containing spaces, dots, or accents. #1200
- Grid: Enum cell editors no longer list the column default alongside the enum values.
- Notebook: Fixed execution plans filling the whole notebook and scrolling endlessly; the plan grid is now resizable like other notebook grids.
- PostgreSQL: Sequences and materialized views no longer appear under Types in the schema tree.
- PostgreSQL: Backup and restore work through SSH tunnels on IPv6-first systems.
- Tunnels: Fixed an error after a dropped tunnel when the next query reached the closed forward.
- Tunnels: SSH reconnect now retries with backoff, and shared tunnels survive closing one of their connections.

## 1.36.9 - 2026-08-10

### Changed

- Power BI: Added DAX autocomplete for functions, tables, columns, and measures.
- Editor: SQL syntax highlighting now follows the connected database's dialect (string escapes, comments, keywords).
- DB Explorer: Partitions and Weaviate tenants now use a distinct icon.
- Power BI: Query and scratch files now use the .dax extension.
- PostgreSQL: Schemas now show a Partitions folder, and partitioned tables report their partition count and total size.

### Fixed

- Redis, Memcached, Firebase: Results in a multi-statement batch now show the statement that produced them.
- PostgreSQL: Fixed partitions being invisible when they live in a different schema from their table.
- Editor: Fixed Go to Definition resolving object names inside SQL comments and strings.
- Inspector: Fixed map view not rendering MULTIPOLYGON and other multi-part geometries. #1199
- SQL editor: Fixed MySQL scripts using DELIMITER directives being treated as one executable statement.
- Power BI: Tables, columns, and measures now list alphabetically. #1190
- Google Cloud Spanner: Fixed connections failing with "Cannot find module 'google-gax'". #1198
- Redis, Firebase, PostgreSQL: Results from statements running before a SUBSCRIBE, snapshot or LISTEN are no longer dropped.
- Panels: Panels that fail to load now link troubleshooting instead of hanging or showing an internal timeout.

## 1.36.8 - 2026-08-03

### Fixed

- Language server: Fixed a crash when loading older cached schemas.
- MariaDB: Fixed execution plans showing a single empty node for INSERT, UPDATE, DELETE, UNION and sorted queries.
- MySQL: Fixed execution plans showing a single empty node.

## 1.36.7 - 2026-08-03

### Changed

- Aerospike: Moved out of Preview.
- Couchbase: Removed the Preview status.
- Security: Added a machine-wide setting to disable DBCode online services and automatic dependency downloads.
- Iceberg: Moved out of Preview.
- Memgraph: Moved out of Preview.
- DB Explorer: Detects Flyway, Prisma, and Rails migrations and shows their status in the connection tree.
- PostHog: Removed the Preview status.
- Power BI: Added Preview semantic model browsing and DAX query execution.
- Query Builder: The SQL panel can now be collapsed and expanded from its toolbar.
- SQLite: Added a Custom Extensions field for loading your own extension files on connect. #1189
- SQLite: Progressive schema loading is now on by default.
- SAP ASE (Sybase): Moved out of Preview.
- TypeDB: Removed the Preview status.

### Fixed

- Connections: Missing transient connections no longer show an error notification after restart. #1193
- Cloud providers: Stop failed tree expansions from reopening the same error repeatedly, and add provider-specific Refresh that discards cached children and reconnects.
- CSV: Opened files directly in the grid without prompts or sidebar changes. #1191
- Explore: Fixed labels not appearing on pie and donut charts. #1187
- Export: Fixed "Invalid string length" when exporting large result sets. #1188
- Results: Very large query results no longer exhaust memory or fail to load.
- Supabase: Reliably connect with temporary pooler credentials and safely report known provisioning failures.

## 1.36.6 - 2026-07-29

### Changed

- Free tier: Visual data editing, transaction control, read-only connections and roles, missing WHERE detection, unlimited history, favorites and library, and the MCP server are now free for everyone.
- Free tier: Query parameters, view and routine definitions, file editing, post-connection SQL, saved filters, authentication profiles, .sql file execution, folder connections and watched folders, notebook connection lock, Python injection, transpose, column expand, formatters, quick script, and scratch files are also now free.
- DB Explorer: Drop and Truncate now offer a cascade option on databases that support it.
- Library: Right-click a saved script, query, or SQL file to open it against a connection you pick.
- Results: Pin copy, export, open, share, select all and clear filters/sorts actions to the results toolbar from its + button.

### Fixed

- Editor: Reuse SQL statement boundaries and ignore stale active-statement updates.
- DB Explorer: Dropping several objects at once now refreshes the tree when part of the batch fails.
- Databricks: Restored fast result downloads on row-limited queries while keeping their memory use bounded.
- DB Explorer: Favorites now only appear under the database they were added in, not every database on the connection.
- Editor: Kept autocomplete focused on the current statement in multi-statement SQL.
- Connections: Editor connection idle timeout no longer releases a connection while a query is still running.
- PostgreSQL: Fixed missing Partitions for tables in schemas outside the search path, and for partitions that are themselves partitioned.

## 1.36.5 - 2026-07-27

### Changed

- CouchDB: Moved out of Preview.
- Databricks: Improved suggestions and validation for joins, DML, and DDL statements.
- DuckLake: Moved out of Preview.
- Exasol: Moved out of Preview.
- Apache Kafka: Moved out of Preview.
- Security: MCP OAuth now only redirects to a URI the client registered.
- MongoDB: Query with plain SQL (SELECT/INSERT/UPDATE/DELETE) alongside the existing shell.
- Oracle: Added Thin-mode debugging for supported standalone procedures and functions.
- Security: Downloaded driver packages can no longer unpack files outside their install folder.
- Salesforce: Moved out of Preview.
- Security: The published SBOM now covers every supported platform rather than the one it was generated on.
- Stripe: Query with SQL (SELECT with pushdown filters).

### Fixed

- Grid: Fixed values containing a backslash breaking PostgreSQL array, RavenDB, and InfluxDB writes.
- Databricks: Prevented capped query results from over-buffering CloudFetch downloads.
- Export: Fixed corrupt Excel files when a sheet name contains a quote.
- Connections: Cloud host detection now matches on the full domain suffix instead of anywhere in the host.
- Editor: Improved SQL completion and diagnostics performance in large files.
- PostgreSQL: Fixed Integrated (Kerberos) authentication failing on Windows when SSPI requires a continuation round. #1178

## 1.36.4 - 2026-07-24

### Changed

- Db2: Added native SQL PL procedure debugging for Db2 LUW connections.
- Apache Druid: Removed from Preview and disabled unsupported datasource DDL scripting.
- PostgreSQL: Added Kerberos/GSSAPI for compatible connections, debugging, table DDL, backup, and restore, plus Windows SSPI for connections and debugging.

### Fixed

- Editor: Stopped SQL analysis that ran for more than five seconds so large stored procedures no longer lock up the editor.

## 1.36.3 - 2026-07-23

### Changed

- Export: Added a setting and export-panel option to omit SQL query sheets from Excel files. #1172
- DB Explorer: Execute SQL files directly from supported connection nodes. #1176
- Editor: Replaced generic VALUES help with positional INSERT column and datatype hints.
- Debugger: Debug PL/pgSQL functions and procedures with breakpoints, stepping, variables, and watches. #1169
- Grid: Added styled HTML output for copy, open, and export.

### Fixed

- Connections: Database picker retries now connect on cache misses and close cleanly on failure or cancellation. #1151
- Connections: The status bar now shows active connection attempts with a cancel option. #1151
- Editor: Fixed autocomplete quoting for identifiers in INSERT, UPDATE, and incomplete SELECT statements.
- Grid: Copy HTML as rich clipboard content.
- Connections: Allowed automatic SSL settings to be changed for recognized database hosts.
- Results: Parameterized queries now group their output-log entries under the SQL instead of the raw execution id.
- Results: Fixed multi-statement queries focusing the wrong result tab.

## 1.36.2 - 2026-07-20

### Changed

- AI: Copilot requests now default to Copilot's Auto model selection instead of gpt-4o-mini.
- Tunnels: SSH libraries now load on first tunnel use instead of at startup.
- Grid: the AI panel now converses about your data - it writes and runs SQL in place when the source can be re-queried, and applies grid or chart actions for presentation requests.

### Fixed

- Connections: Driver initialization failures are now written to the output panel, not just the popup.
- Kafka: Read messages from LZ4, Snappy, and ZSTD compressed topics; previously only gzip worked and compressed topics showed no messages.
- Fixed a "navigator is now a global in nodejs" error logged in the extension host during activation.
- PostgreSQL: Fixed Unix socket connections falling back to a TCP host connection.
- Snowflake: Fixed transient, hybrid, and dynamic tables not appearing in the object tree. #1177

## 1.36.1 - 2026-07-17

### Fixed

- SQL Server: Fixed all connections failing with "Error initializing mssql driver: f is not a constructor". #1174

## 1.36.0 - 2026-07-17

### Changed

- Cloudflare D1: One connection now covers an account; databases are listed under it and picked by name instead of hand-entering IDs.
- DuckDB: Added signature help and hover documentation for DuckDB's built-in functions, generated from DuckDB's own metadata. #1171
- Explore: open the current exploration as SQL, including time grain, split by, calculated fields, and query results.
- SAP HANA: Preview support added.
- Results: Jump to a column by name with Ctrl/Cmd+Shift+O or Ctrl/Cmd+F12. #1157
- Commands: Context-menu-only commands are no longer shown in the command palette.
- Commands: Export Data and Search can now be run from the command palette.
- PostHog: New driver, browse projects and query analytics data with HogQL (Preview).
- Cloudflare R2 SQL: Preview support for querying R2 Data Catalog (Apache Iceberg) tables; one connection per account with catalog buckets as databases, including via the Cloudflare cloud provider.
- Row limit prompt: choices now scale to the configured cap, with keep-default and custom-value options.
- Stripe: Preview support for browsing Stripe data (customers, charges, invoices, subscriptions, and more) with a read-only API key.

### Fixed

- SQL Server: Fabric and Synapse serverless now page with OFFSET/FETCH instead of over-fetching every row up to the offset. #1158
- Explorer: Drop and Truncate again apply to every selected item, not just the right-clicked one. #344
- CouchDB/Couchbase: Dropping a database or bucket, and flushing a bucket, now ask for confirmation first.
- Fabric: Columns created without an explicit NULL/NOT NULL now default to nullable, matching SSMS. #1173
- Import: Fixed "Cannot read properties of undefined" when running Import Data from the command palette; it now prompts for the destination connection. #1164
- JDBC drivers: Fixed "Cannot read properties of undefined (reading 'header')" connection error on Linux.
- Kafka: Unknown or unsupported editor commands now return a clear error instead of echoing the command back.
- Kafka: Topics no longer show empty results when consumer group startup is slow; tail reads wait for the group join and broker errors surface instead of an empty grid.
- PostgreSQL: Fixed introspection failures on PostgreSQL 9.2 and compatible forks such as openGauss and GBase 8a MPP. #1170

## 1.35.9 - 2026-07-09

### Changed

- Explore: Drag across a time chart to zoom into a date range; double-click to reset.
- LanceDB: Added S3 and S3-compatible database URI connections.

### Fixed

- SQL Server: Fixed DECLARE variables and temp tables being split into separate batches at each semicolon on Fabric and Synapse. #1158
- Impala: Fixed introspection failing with "Restarting of fetch requires enabling of query result caching". #1162

## 1.35.8 - 2026-07-06

### Changed

- Connections: Added a cancel action while a connection is connecting. #1151
- Explore: Added previous-period and previous-year comparison to time charts.

### Fixed

- Connections: Fixed connections getting stuck connecting, needing a reload to recover. #1151
- Kafka: Apply SASL and SSL settings when connecting. #1152

## 1.35.7 - 2026-07-02

### Changed

- Authentication Profiles: Restyled the editor to match the connection form.
- Explore: Clicking a field now charts it instantly (over time when a date column exists); measures, grouping and split-by live in one composer.
- Tunnels: Restyled the editor; it now opens inline over the connection form.

### Fixed

- Drivers: PostgreSQL tools, MongoDB tools, and SqlPackage no longer re-download after every extension or VS Code update. #1150

## 1.35.6 - 2026-07-01

### Changed

- Connections: Redesigned the connection form and driver picker.
- MongoDB: Kerberos (GSSAPI) authentication now works.
- MSSQL: Integrated (Kerberos) authentication now works on macOS and Linux, not just Windows.

### Fixed

- Packaging: Addressed antivirus false-positive detections that could flag or block the extension download.
- SQL Server: Fixed Azure SQL connections failing with error 40613 on servers using the Redirect connection policy.
- Export: Fixed SQL INSERT export producing invalid array literals for Postgres array columns. #1149

## 1.35.4 - 2026-06-29

### Changed

- SQL Server: Added "Microsoft Entra ID (Default credentials)" authentication for Azure SQL, Azure Synapse, Fabric, and Dataverse - authenticates automatically via Azure CLI, environment, or managed identity (and works in VS Code forks, which can't use the built-in Microsoft sign-in).
- DuckLake: Added support for quack-served (remote DuckDB) catalogs.

### Fixed

- SQL Server: Microsoft Entra ID (via VS Code) sign-in now finds the right tenant automatically for accounts that belong to multiple tenants, instead of failing when it guessed wrong. No tenant ID to look up or enter.
- SQL Server: Loading databases on an Azure SQL connection no longer fails with "Invalid object name 'sys.master_files'".
- Query Builder & ER Diagram: A composite (multi-column) foreign key now draws as a single directed line with the correct crow's-foot cardinality, instead of one line per column.
- SQL Server: Microsoft Entra ID auth profiles now work with Azure SQL, Azure Synapse, Fabric, and Dataverse connections, previously they failed with "Cannot determine token resource URL".
- MySQL: Pools no longer pre-open 10 connections per database, and connection pool size and idle timeout are now configurable, fixing connection-limit exhaustion (error 1226) on capped accounts.

## 1.35.3 - 2026-06-25

### Changed

- DB Explorer: Set a default connection and database for a folder; SQL files you open inside it use it automatically, with subfolder inheritance.
- Query Builder: Foreign-key join edges now show crow's-foot cardinality markers, indicating relationship direction like the ER diagram.

### Fixed

- MySQL: Functional indexes no longer break schema loading, which left the explorer with no tables. #1146
- Sharing: Uploads now on Cloudflare R2, storage regions are Americas, European Union, and Asia-Pacific.

## 1.35.2 - 2026-06-23

### Changed

- Results Grid: Filter date and timestamp columns by year or month, plus an expandable Year > Month > Day tree in the column filter. #1144
- DocumentDB: Added Amazon DocumentDB support (MongoDB-compatible) with DocumentDB-ready connection defaults.
- DuckLake: Added Azure (ADLS Gen2 and Blob) as a data storage backend.
- Explore: Now works on Join and Union results, including across connections.
- Import: Batched inserts with duplicate handling and skip-bad-rows options.
- MCP: New `dbcode-copy-data` tool copies query results between connections with duplicate skip/replace handling and live progress. #1136

### Fixed

- MongoDB: The Certificate Verification setting now applies to the live connection, not just the copied connection string.
- Results: Query timer now shows the elapsed time after the query finishes instead of 0. #1145
- Packaging: Eliminated false-positive secret-scanner detections that could block the extension download.

## 1.35.1 - 2026-06-19

### Fixed

- DuckLake: Fixed read-only connections failing to open existing catalogs. #1141
- Trino: Fixed table scrolling pagination generating invalid OFFSET syntax. #1142
- Results Grid: Fixed text-search filters on UUID, enum, and other non-text columns. #1140

## 1.35.0 - 2026-06-18

### Changed

- Autocomplete: Show function and stored-procedure parameters in the completion list.
- Teradata: Preview support added. #641
- Weaviate: Multi-tenancy support - browse, search, edit, and manage tenants in the tree. #1128

### Fixed

- ClickHouse: Fixed SSL connections failing with "self signed certificate in certificate chain" when a CA certificate is provided. #735
- Connections: Partition items now have a right-click menu (open, script, search, export, explore, diagram).
- Editor: Fixed running a schema-switch command (SET search_path, USE SCHEMA, etc.) throwing a runtime error.
- Results: Case-insensitive filtering on UUID and other non-text columns no longer errors with "function upper(uuid) does not exist". #1140
- Weaviate: Data grid now shows object vectors.

## 1.34.3 - 2026-06-15

### Changed

- Cube: Added a read-only driver for the Cube semantic layer (query over the SQL API, schema discovery, optional /meta enrichment).
- Backup: Back up selected schemas or tables instead of only the whole database (PostgreSQL, MySQL/MariaDB, MongoDB, SQLite).

### Fixed

- Webviews: Fixed blank panels (connection form, query builder, results, etc.) in code-server / VS Code for the Web on Safari and iPadOS. #1113
- MCP: Fixed the auto-registered MCP server failing to connect in recent Cursor versions. #1139
- SQL Server: Windows Integrated Auth now re-downloads a missing SSPI native binding automatically instead of failing with "Failed to load SSPI module".

## 1.34.2 - 2026-06-11

### Changed

- Dameng: Preview support added. #666

### Fixed

- DB2: Fixed binary download failures after VS Code updates (upgraded to ibm_db 4 with version-independent bindings). #1137

## 1.34.1 - 2026-06-10

### Changed

- Grid: Text filters now ignore case by default, with a Match Case toggle in each filter box. #577

### Fixed

- SQL Server: Index columns in the explorer now list key columns first (in key order), then INCLUDE columns.
- Connection Pinning: A query running longer than the keepalive interval no longer drops the editor connection, preserving temp tables and session state.
- QuestDB: Fixed query results showing no data grid and schema introspection failing to list tables. #1135
- Editor: SQL Server statements now split at blank lines instead of merging after a temp table or DECLARE.

## 1.34.0 - 2026-06-09

### Changed

- MCP: Added `dbcode-set-inferred-relationships` and `dbcode-get-inferred-relationships` tools to manage a connection's inferred relationship patterns.
- Memcached: Added Memcached support - browse keys, view/edit items, run raw commands, and see server stats. #256
- Notebook Export: Added a Markdown format that exports cells and their query results as tables. #1046
- TypeDB: Preview support added. #929
- Weaviate: Preview vector-database driver. Browse collections, run vector search, and edit object properties. #1128

### Fixed

- SQL Server: Scripting CREATE (DDL) for an index no longer errors.

## 1.33.0 - 2026-06-05

### Changed

- Couchbase: New driver (Preview) - browse buckets/scopes/collections, run SQL++, edit documents. #255
- Apache CouchDB: New driver (Preview) - browse databases and documents, run Mango queries, edit documents, manage indexes, EXPLAIN, and monitoring.
- Apache Druid: Preview support added. Connect via the SQL HTTP API, browse the druid/sys/lookup schemas and datasource columns, and run SQL queries.
- DuckDB: Updated to version 1.5.3, fixing extension installation when behind a proxy. #1117
- Exasol: Preview support added. Connect over WebSocket to browse schemas, tables, views, functions and scripts, run and edit queries with streaming results, and use transactions and server monitoring.
- Results: Foreign-key related records now show a header with their source table and match condition; click the table to open it.
- SQLite: Updated to 3.53.1.
- DB Explorer: Show table modification (and creation) timestamps in the tooltip and hover for ClickHouse, SQL Server, Oracle, Snowflake, MySQL/MariaDB and BigQuery.
- Milvus, Qdrant, Pinecone: Added server monitoring panels (Milvus nodes + collections, Qdrant collection status/counts, Pinecone index + namespace stats).
- Vertica: New database driver (OpenText Analytics Database) with introspection, data editing, DDL scripting, EXPLAIN, and server monitoring. #338

### Fixed

- Results: JSON/XML cells on columns with a default value now open the full-value editor instead of a dropdown that showed (and could save) a truncated value. #1102
- Elasticsearch, OpenSearch, InfluxDB, D1: Cancelling a running query now aborts the in-flight request instead of being ignored.
- Azure Synapse: Fixed introspection failing with "Catalog view 'sequences' is not supported in this version". #1115

## 1.32.4 - 2026-06-03

### Changed

- Editor: Added a DDL link to the table/view hover that opens the full CREATE statement in a new editor. #1079
- LanceDB: Preview support released. Open a local Lance database directory to browse tables, run vector search with SQL filters, and edit scalar columns.
- Pinecone: Preview support released. Browse indexes and namespaces, run vector search with metadata filters, and edit record metadata.
- Query Builder: Filter conditions and groups can now be dragged to reorder and moved between AND/OR groups.
- Query Builder: WHERE filters now auto-quote values by column type (strings quoted, numbers bare), split IN lists into quoted elements, and add a per-condition raw toggle to emit a value verbatim.
- Editor: New "Remember Connection Per File" setting (default on); turn it off to be prompted for a connection each time a SQL file is reopened.
- Results Grid: Added a Source Timezone column formatter and the option to apply any formatter to all columns of a base type on a connection. #1089

### Fixed

- ClickHouse: Restricted users without system-table access can now open the Query Builder again.
- Editor: Fixed losing focus after executing a query when results show in the panel, so you can re-run without clicking back in. #879
- Query Builder: Tables added after a table with many columns no longer render off-canvas.
- Query Builder: Select-all columns now works with a single table on the canvas.
- Editor: Status bar now shows a SQL file's bound connection even when it's not connected.
- Qdrant, ChromaDB, Milvus: Editor queries now honour the row-limit and show the "load more" indicator when results are capped.

## 1.32.3 - 2026-06-02

### Changed

- Results: Removed the remote-only "Export locally" right-click option; Export now saves to a local folder via the dialog's Show Local Files. #1112
- Query Builder: use tables from other databases on the same connection (where supported).
- Query Builder: SELECT columns are now a flat list with free cross-table reordering, multi-select move/delete, a searchable add-column menu, and per-table aliases.
- Query Builder: More filter operators (NOT LIKE, NOT BETWEEN, CONTAINS, NOT CONTAINS), a case-insensitive filter toggle, per-table column select-all, and automatic GROUP BY for aggregates.
- KingbaseES: Added support for KingbaseES.
- Query Builder: AI assist understands the new filter operators, nested AND/OR groups, cross-database tables, and table output.
- Query Builder: WHERE clauses can be grouped with parentheses and combined with AND/OR.
- Query Builder: optionally write the result to a new table (CREATE TABLE AS SELECT).

### Fixed

- Grid: Filtering and sorting number columns now works for integers beyond JavaScript's safe range (e.g. MySQL bigint). #1108
- ER Diagram: Fixed broken rendering (missing relationship lines, wrong text colors) after changing the diagram theme and reopening. #1111
- Export: Fixed exporting results to a local folder failing silently when connected to a remote host. #1112
- Webviews: Fixed dropdowns (diagram theme, export format, connection and tunnel pickers) not applying the selected value.
- ER Diagram: Fixed Export/Share doing nothing - PDF, PNG and Web Page exports now save correctly.
- Grid: Cell tooltips now appear faster and only when a cell is actually truncated.
- Neo4j/SurrealDB: Filtering or editing integers beyond JavaScript's safe range no longer rounds them in the generated query.
- Notebooks: Scrolling the column menu or the Columns side panel no longer jerks the whole notebook.

## 1.32.1 - 2026-05-26

### Changed

- ChromaDB: Preview released. 
- Milvus: Preview released. #1122
- Results: Multi-statement scripts now show a Run tab with live progress, per-statement detail, and an error summary, instead of one tab per statement. DML/DDL statements flow into the Run tab and output log; SELECTs still get their own tabs, with extra results stacked into an overflow, configurable via the setting `dbcode.stackThreshold`. #967


### Fixed

- Notebooks/DuckDB: Stopping a running cell now actually interrupts the query. #1105
- DuckDB/Firebird/Pinot: autocomplete now works for these connections.
- PostgreSQL: Editor autocomplete no longer silently stops working on SQL containing operators (`<<`, `>>`, `<>`, `>=`, `<=`), dollar-quoted strings, or block comments. 
- PostgreSQL: Typing `EXPLAIN ...` directly in the editor now works. #1107
- SQL Server: Script CREATE (DDL) for tables now generates a best-effort CREATE TABLE script (columns, PK/UQ/FK/CHECK constraints, indexes with INCLUDE/filter, extended properties, temporal/partition/graph table clauses, Synapse DISTRIBUTION). Output includes a header listing what is and isn't covered. Previously errored with "MS SQL does not have table in getObject". #866 #1016 #1084


## 1.32.0 - 2026-05-20

### Changed

- Firebird: Preview support released. #492
- Qdrant: Preview vector-database driver. #475
- ClickHouse: `jdbc:ch://` connection URLs are now recognized when pasting a JDBC URL into the connection dialog.
- DB Explorer: New "Copy Qualified Name" copying the fully-qualified, escapeed if needed name (e.g. `schema.table`, `database.table`).


### Fixed

- MySQL/MariaDB: Introspection no longer fails with a syntax error near `where false`. Regression from 1.31.2. #1103
- ClickHouse: Restricted users without `system.parts` access no longer fail with "Not enough privileges".
- ERD: Removing an inferred-relationship mapping now also clears the relationship line from the diagram. #1100
- MongoDB: Fixed "is not a function" error when reading collections that store UUIDs as legacy `Binary` or mix UUID and non-UUID values in the same field. #1101

## 1.31.2 - 2026-05-18

### Changed

- SQL Server: Lowered minimum supported version from 2012 to 2008/R2.
- MongoDB: Bumped driver from 6.14.0 to 6.21.0, picking up SRV/TXT DNS retry on timeout and several TLS improvements.

### Fixed

- Apache Doris: Introspection no longer fails with `Unknown table 'dual'` on Doris 2.1.x. #1098
- IBM i, Firebird, Derby, Sybase, Aerospike, PGlite, Pinot, Spanner, Qdrant: Existing connections created before these drivers moved to progressive introspection no longer fail tree expand with "Use v3 progressive introspection". #1099
- ERD: Relationship cardinality (1:1, 1:N, N:1) is detected again instead of every edge rendering as N:N.
- ERD: Multiple inferred relationships from the same source column to different targets are now all rendered. #1100
- Oracle: Introspection no longer fails with `ORA-00904: "AI"."VISIBILITY"` on Oracle 10g. #1096
- SQL Server: `CREATE OR ALTER` rewrite no longer fails on 2012, 2014, and pre-SP1 2016 — falls back to `IF OBJECT_ID … DROP` + `CREATE` for any pre-2016 server.
- MongoDB: Fixed mongodb+srv:// connection issue. #1091
- MongoDB: Multi-host connection strings (`mongodb://h1:port,h2:port,h3:port/...`) can now be pasted via Import Connection String. #1091
- Webviews: A malformed VS Code color theme no longer fails every DBCode panel with "An error occurred while loading view" — syntax highlighting falls back to a bundled default theme. #1093
- Oracle: Applying an edited package from the explorer now recreates both the spec and the body.

## 1.31.1 - 2026-05-05

### Fixed

- Redshift: Fixed SELECT queries always reporting "Success, 0 rows affected" since 1.30.7. #1090
- IBM i: Fixed SSH tunnel connections failing with `ExtendedIllegalStateException: socketProperties: Property was not changed`. #976

## 1.31.0 - 2026-05-04

### Changed

- PGlite: Supports in-memory and directory storage. #939
- Apache Derby: Preview support added supporting in-memory, directory, and network server modes. #398
- MCP: stdio transport is now supported and enabled by default. The HTTP MCP server remains available behind the existing `dbcode.ai.mcp.autoStart` #1074
- MCP: Auto-registers with VS Code / Cursor's MCP 
- Settings: Unified row-limit handling across editor, notebook, explore, compare, join, and union. Renamed `dbcode.editorRowLimit` to `dbcode.queryRowLimit` 

### Fixed

- Editor: PostgreSQL CREATE TRIGGER no longer consumes the next statement. #1086
- PostgreSQL: Better message when introspection hits a `$libdir/...` extension load error. #1087
- Editor: Fixed "command 'dbcode.editor.exportQuery' not found" when right-clicking Export Query Results.
- Notebook: Added Export Query Results action to SQL cells.

## 1.30.8 - 2026-04-30

### Fixed

- MSSQL: Fixed arithmetic overflow when listing databases on servers with multi-TB databases. #1083
- Connections: Stopped the false "Connection has changed, do you want to close and reopen it?" prompt firing on certain settings saves.

## 1.30.7 - 2026-04-30

### Changed

- Editor: Default 100,000 row limit on editor and notebook queries, with a "Row limit reached" status item offering re-run at a higher limit. Configurable via `dbcode.editorRowLimit`. #476 #724 #1078
- DB2: Preview support for DB2 for z/OS. #1015
- DB2: Added progressive introspection.
- H2: Added progressive introspection.
- Access: Added progressive introspection.
- Netezza: Added progressive introspection.
- SQLite: Updated to 3.53.0

### Fixed

- Results: Fixed editing not working in some cases where SQL contained commented out lines.
- ClickHouse: Fixed query execution failing with "Multi-statements are not allowed" when the statement has a trailing comment after the semicolon. #1082
- MSSQL: Windows Integrated Authentication failed with "Failed to load SSPI module" because the native binding download was silently skipped for connections configured via the new auth method UI.
- PostgreSQL: Script CREATE (DDL) for tables now includes COMMENT ON TABLE and COMMENT ON COLUMN statements. #1077
- Query Builder: added tables now auto-load their columns when the connection uses progressive introspection.
- Connections: Reload prompt on connection changes now fires once per connection instead of once per open database.

## 1.30.6 - 2026-04-26

### Changed

- Monitoring: Stats now group by category (Cache, Memory, CPU, etc.), summary at the top, hover any bar to see its value, across every card simultaneously; click to pin. Added per-metric descriptions, copy-snapshot to clipboard.
- DynamoDB: Added progressive introspection and system monitoring.
- Neo4j/Memgraph: Added progressive introspection, transaction monitoring.
- Language Server: Defer startup until first SQL document opens or a SQL-dependent feature is used. #1066
- Tabs: Tab preview behavior now respects `workbench.editor.enablePreview`. Added `dbcode.tabPreview` setting to override it for data viewer tabs specifically. #1070
- Tabs: A data viewer tab now auto-locks (won't be reused as preview) when you type or apply a WHERE filter, sort, paginate, resize or reorder a column, or scroll away from the top.

### Fixed

- Monitoring: Queries now run serially over a single pinned connection per panel, session hints are applied on SQL Server / PostgreSQL / MySQL so monitoring de prioritizes, and default refresh intervals on heavy categories raised from 5s to 10s. #1069
- SQLite: Fixed `ANALYZE` throwing "raw() method is only for statements that return data". #1072
- Introspection: Expanded "Update Statistics" setting to Trino (+ Athena) and CockroachDB.
- Introspection: Added row counts and size to single-table refresh for DuckDB, Snowflake, BigQuery, and ClickHouse. 
- Editor: Fixed END keyword outside of procedures causing statement highlighting to extend past active statement.

## 1.30.5 - 2026-04-24

### Changed

- Editor: Added "Export Query Results" action to export a query's results directly to a file from the SQL editor. #1062
- Introspection: Added optional "Update Statistics" setting in connection introspection settings. When enabled, updates database stats before refreshing a single table so the row count in the explorer stays accurate. Supported on Oracle, PostgreSQL, Redshift, MySQL, MariaDB, SQL Server, SQLite, Sybase, Databricks, and Hive. #1054
- Explore: Added Unique and Zero metrics to measure summary, and a new Summary section for dimensions with Distinct, Unique, Nulls, Empty, and Min/Max for date dimensions. #1064
- MCP: Added `dbcode.ai.mcp.allowExternalConnections` setting to expose the MCP server beyond localhost, for Dev Containers or LAN access. Requires OAuth. #741
- SurrealDB: Added progressive introspection and system monitoring.
- RavenDB: Added progressive introspection, system monitoring, and connection string parsing.
- Redis/Valkey: Added progressive introspection, server monitoring, client monitoring, and connection string parsing.

### Fixed

- SQL: Expanded reserved-word list used for identifier quoting with names like `character`, `binary`, `read`, etc. are correctly quoted. #1067

## 1.30.4 - 2026-04-17

### Changed

- ClickHouse: Progressive introspection is now the default for new connections.

### Fixed

- Results: Fixed chart state being reset when refreshing query results in the same tab. #921
- Grid: Fixed duplicate "With Headers" item in the Copy As submenu, second one now correctly shows "Without Headers".
- ClickHouse: Fixed introspection failure when the server reports "No synonims extensions" error from system.functions query. #1063
- MCP: Auto-start now starts the MCP server when VS Code opens, rather than waiting for the user to interact with DBCode. #1060

## 1.30.3 - 2026-04-09

### Changed

- Connections: Changed progressive introspection default for "Prefetch Details" to off for progressive introspection.

### Fixed

- Hive: Parallelized introspection queries. #1053
- Accounts: Enable generate activation token commands. #1055
- SAP ASE (Sybase): Fixed stored procedures only returning the first result set when multiple result sets are returned.

## 1.30.2 - 2026-04-08

### Changed

- InfluxDB: Added progressive introspection, server monitoring, EXPLAIN support, and connection string parsing.
- Hive/Impala: Added progressive introspection, server monitoring, EXPLAIN support, and connection string parsing.
- Databricks: Added progressive introspection, server monitoring, EXPLAIN support, and connection string parsing.
- Elasticsearch/OpenSearch: Added progressive introspection, cluster monitoring, EXPLAIN support, and connection string parsing.
- Cassandra/ScyllaDB: Added progressive introspection, node monitoring, and connection string parsing.
- MongoDB: Added progressive introspection.
- Grid: Added top-level Copy action to context menu for quick one-click copy. 
- Grid: Added Ctrl+Insert keyboard shortcut for copy to support Dvorak keyboard layouts.
- Accounts: Team admins can generate tokens for seat members to enable automatic license activation via `DBCODE_ACTIVATION_TOKEN` environment variable. #1055
- Accounts: `DBCODE_REQUIRE_LICENSE` environment variable to block all DBCode functionality without a valid license.

### Fixed

- RisingWave: Fixed introspection error caused by missing `cache_size` column in `pg_sequences`. #1058
- MongoDB: Fixed `db.collection()` method not working in SQL file. #1047
- Athena: Fixed "mismatched input OFFSET" error when scrolling through table data. #1057
- SQL Server DW, Access, Sybase: Fixed pagination when scrolling through table data.
- Editor: Improved syntax highlighting in Monaco editors (inspector, WHERE filter, SQL panel) to match VS Code's theme colors. #1042


## 1.30.1 - 2026-04-06

### Changed

- Teams: Added role-based feature restrictions. Team owners and admins can assign roles to members to control access to AI, data export, clipboard copy, data sharing, and history sync. Includes built-in roles (admin, member, no-export, restricted) and support for custom roles. #1049

### Fixed

- Grid: Fixed Cmd/Ctrl+C not copying text when editing a cell inline.
- Language Server: Fixed expression aliases being marked as unknown columns in ORDER BY. #1050
- MongoDB: Fixed SQL file execution failing after the first successful query. #1047
- Script DDL: Fixed blank editor opening when DDL generation fails. #1039

## 1.30.0 - 2026-04-02

### Changed

- Monitoring: Added System Info tab showing server information.
- Monitoring: Locks tab uses tree view to show blocked processes under the blocking process.
- Monitoring: Added long-running query notifications, warning when a session exceeds 60 seconds, with Kill Session action.
- SurrealDB: Added support for SurrealDB v3 by upgrading the SDK to 2.x. Minimum server version is now 2.1.0. #1043
- Aerospike: New database driver with SQL support via JDBC. #631
- Apache Pinot: New driver for real-time OLAP analytics. #631

### Fixed

- Grid: Fixed reload button becoming unclickable after a table or query error, requiring close and reopen to recover. 
- Oracle: Fixed SQL execution failing when statements contain trailing comments (-- or /* */). #1044
- Results: Fixed "Set value" context menu targeting wrong row after sorting. #1041
- Grid: Fixed Monaco editor background not matching VS Code theme in WHERE filter and inspector panel. #1042
- Grid: Fixed paste inserting clipboard contents twice in WHERE filter on Linux and WSL. #1024

## 1.29.5 - 2026-03-27

### Changed

- Grid: Boolean column filters now show True, False, Null, Not Null options instead of generic text filter. #1028
- Transactions: DDL statements (ALTER, CREATE, DROP) are now tracked as uncommitted changes when auto-commit is OFF on databases with transactional DDL (PostgreSQL, SQL Server, Snowflake). 
- Transactions: Non-transactional DDL drivers (MySQL, Oracle, DB2) now warn before executing DDL with auto-commit OFF, even with no prior uncommitted changes.
- Roles: Added `autoCommit` setting to connection roles, allowing per-role auto-commit defaults that override the global `defaultAutoCommit` setting.
- Tab Titles: Added `${role}` variable to `dbcode.tabTitle.format` for showing the connection role in tab titles.
- Results: Binary cell "Save as File..." context menu to download cell contents to disk with auto-detected file extension.
- Results: Binary cell "Open in Editor" to view and edit binary data in VS Code editors (hex editor, text, etc.) with round-trip saving back to the grid.
- Bunny Database: Added support for Bunny Database (bunny.net) as a cloud libSQL service. #1040
- MongoDB: Added support for multiple hosts in replica set connections without SRV. #1005
- MySQL/MariaDB: Added "Allow Local Infile" option to enable LOAD DATA LOCAL INFILE statements.

### Fixed

- Grid: Fixed image preview in binary cells blocking the edit input when clicking to edit.
- Tree: Clicking a table in the tree now keeps focus in the tree, matching VS Code's native behavior. Enter opens and focuses the table. #1039
- MCP: Fixed `dbcode-disconnect` tool not working in Copilot Chat (missing tool registration). #1034

## 1.29.4 - 2026-03-25

### Changed

- Monitoring: Preview of server monitoring, with support for Postgres, SQL Server, Oracle, and others.
- AI Assist: Custom model errors now show the provider's error message instead of a generic status code. Token usage (prompt, completion, total) is displayed after each custom model response.
- MCP: Added `dbcode-disconnect` tool to allow AI agents to programmatically disconnect database connections and release file locks. #1034
- Results: Added result tab rename via double-click or right-click context menu. Custom names persist across re-executions when the SQL matches. #1033
- Tables: Single-clicking a table reuses the previous tab, double-clicking pins it. Tabs are protected from reuse when editing data, filtered, sorted, streaming, or loading more rows. #1036
- Tree: Ctrl+C / Cmd+C copies selected item names (supports multi-select). F4 opens Script DDL for the selected item. #1039
- Tree: Column tooltips now show type, nullable, primary key, default, FK reference, and comments. #1039

## 1.29.3 - 2026-03-19

### Fixed

- Editor: Fixed output log and tab badges not showing affected row counts for DML statements. #967
- SQL Server: Added FOR SYSTEM_TIME temporal table syntax support in language server. #1027
- Grid: Fixed paste inserting clipboard contents twice on Linux. #1024
- Grid: Fixed two context menus appearing when right-clicking in relation detail grids. #1025
- Export: Fixed Excel export shifting dates back by one day for users in timezones west of UTC.
- DuckLake: Fixed Google Cloud Storage connections getting 403 errors. #1031

## 1.29.2 - 2026-03-16

### Changed

- PostgreSQL: Added Microsoft Entra ID authentication support (SSO, CLI, and Service Principal).
- MySQL: Added Microsoft Entra ID authentication support (SSO, CLI, and Service Principal).

### Fixed

- Editor: Fixed autocomplete not providing suggestions when SQL comments precede a statement in Postgres.
- CSV: Fixed file/folder mode not persisting when reopening a CSV folder connection.
- MySQL: Fixed information_schema and other system schema views not appearing in the object browser.

## 1.29.0 - 2026-03-13

### Changed

- SAP ASE (Sybase): Added in preview, requires Java.
- Google Cloud Spanner: Added in preview with support for ADC, Service Account, and Emulator authentication.
- Notebook Export: Python cell outputs (DataFrames, plots, print output) are now included in exports.
- Notebook Export: Python code blocks now have syntax highlighting.

### Fixed

- Notebook Export: Fixed PDF and HTML exports not downloading.
- Snowflake: Unified SSO and password auth paths so MFA/SSO only prompts once per connection. #1019
- Grid: Fixed relation icon resolving the wrong foreign key when a different cell was focused. #1022
- Snowflake: Fixed Go to Definition failing for tables and views in non-default schemas by using schema-qualified names in GET_DDL calls. #1021

## 1.28.16 - 2026-03-11

### Changed

- Explore: Out of preview, supports tables, views and queries with interactive charts, value filtering, date bucketing, calculated fields, and FK drill-down navigation.
- Query Builder: Added NOT IN operator to WHERE and HAVING filter dropdowns.
- Connections: SSL "Trust Server Certificate" replaced with "Certificate Verification" dropdown. New "Verify CA Only" option verifies the certificate chain but skips hostname checking. #1017
- Editor: Green checkmark gutter indicator on successful query execution.
- SQLite, libSQL, D1: Added progressive schema loading for faster connections and isolated error handling per table. #1014
- Snowflake: Added progressive schema loading for faster connections and isolated error handling per table.
- DB Explorer: Added filtering at the schema and database level to show/hide object categories (Tables, Views, Procedures, etc.).

### Fixed

- Snowflake: Enabled MFA token caching for password auth to avoid repeated prompts. #1019
- Execution: Fixed Execute button not appearing for SQL statements after BEGIN/COMMIT transaction blocks.
- ClickHouse: Fixed introspection failure for read-only users without access to system.data_skipping_indices. #1018
- SSL: Fixed HTTPS-based drivers (ClickHouse, Trino, Elasticsearch, OpenSearch, RavenDB) failing SSL connections with self-signed or CA-only certificates when VS Code proxy support is enabled. #1010

## 1.28.15 - 2026-03-08

### Changed

- Library: New Library panel replaces Favorites, supporting saved scripts, Query Builder queries, Explore views, and file references organised under Project and Personal scopes with drag-and-drop, folders.
- Favorites: Now shown only within a connection, and stored as part of the connection configuration for portability.
- Formatters: Added "Binary as JSON" predefined formatter to decode hex-encoded BLOB data as JSON. #1011
- ClickHouse: Added progressive schema loading for faster connections to databases with large schemas.

### Fixed

- Formatters: Fixed custom formatter showing false validation errors when the formatter targets specific data formats (e.g. hex-encoded JSON). #1011
- Elasticsearch: Fixed connection failure (`ProductNotSupportedError`) on Elasticsearch versions prior to 7.14. #1012
- Proxy: Fixed HTTP-based drivers (ClickHouse, BigQuery) not respecting `http.noProxy` VS Code settings. #1010

## 1.28.13 - 2026-03-06

### Changed

- Explore (Preview): New data exploration panel for tables, views, and queries. Analyze dimensions and measures with interactive charts (bar, line, area, pie/donut, scatter), value filtering, date bucketing, calculated fields, and FK drill-down navigation. Available from the tree context menu or the grid toolbar.
- DuckDB: Added progressive schema loading for faster connections to databases with large schemas.
- Results: Added "Unstack" option to split stacked result tabs back into individual tabs. #1007

### Fixed

- Parameters: Fixed parameters being incorrectly detected inside SQL comments (single-line `--` and block `/* */`). #1008
- Supabase: Fixed connections failing on newer Supabase projects by using the Management API for temporary credentials instead of SQL-based user creation.
- Results: Fixed tab wrapping and scroll navigation not working. #1006

## 1.28.11 - 2026-03-05

### Changed

- SQL Server: Added progressive schema loading for faster connections to databases with large schemas (SQL Server, Azure SQL, Azure Synapse, Fabric, Dataverse).
- Watched Folders: Watch folders of SQLite, DuckDB, and Access database files. Right-click any folder in the VS Code explorer to add it. Discovered connections appear nested by subfolder structure with live file watching for changes.
- Access: Added zero-config discovery support for .mdb and .accdb files.

### Fixed

- Editor: Fixed clipboard shortcuts (copy, cut, paste, select all) not working in Monaco editor popups. #1003
- Oracle: Fixed date format setting being ignored for DATE and TIMESTAMP columns. #1004
- Oracle: Fixed TIMESTAMP columns exporting with incorrect format in SQL INSERT statements.
- Connection Picker: Fixed picker showing "No items found" when selecting a connection that hasn't been cached yet, now waits for the connection to resolve. #990
- Explorer: Fixed connection retry loops and state management when connections fail or introspection errors occur.
- Favorites: Fixed dragging filtered tree items to favorites not working.

## 1.28.10 - 2026-03-04

### Changed

- Export: Added "Save locally" option to exporting results when connected via VS Code Remote (SSH/WSL/DevContainer) to save exports to local machine instead of remote filesystem. #1001
- Oracle: Added progressive schema loading for faster connections to databases with large schemas. #907

### Fixed

- Results: Fixed grid jumping to top-left when clicking scrollbars. #988
- Notebooks: Fixed export from notebook results not triggering the save dialog. #1001
- IBM i: Fixed LIMIT syntax error when opening tables on older IBM i versions by using FETCH FIRST/OFFSET ROWS syntax. #976
- IBM i: Fixed SSH tunnel connections by setting portNumber to bypass the AS/400 port mapper. #976

## 1.28.9 - 2026-03-03

### Changed

- Export: Added progress overlay with status messages and cancel button during file exports. #980
- PostgreSQL: Added progressive schema loading for faster connections to databases with large schemas. #894 #878
- Explorer: Databases within a connection are now sorted alphabetically, with the configured database pinned to the top. #923

### Fixed

- Redshift: Fixed database dropdown only showing the connected database instead of all databases.
- BigQuery: Script CREATE (DDL) for stored procedures now includes `IN` prefix for input parameters, matching BigQuery Console output. #1000
- SQLite/LibSQL: Fixed computed (generated) columns not appearing in the explorer.
- IBM i: Fixed missing tables, views and tunnel routing issues. #976

## 1.28.8 - 2026-03-01

### Fixed

- Snowflake: Fixed "terminated connection" errors during introspection by validating pooled connections before use. #998
- MySQL: Fixed full compatibility with ShardingSphere-proxy. #987
- Trino/Athena: Progressive schema loading is now enabled by default, preventing a single table with corrupted metadata from blocking introspection. #997
- Favorites: Fixed favorites panel hanging indefinitely on startup. #995
- DB2: Fixed DML statements (INSERT, UPDATE, DELETE) always reporting "0 rows affected". #996
- Elasticsearch: Fixed connection failure on Elasticsearch versions prior to 7.16 due to unsupported SHOW CATALOGS command. #994

## 1.28.7 - 2026-02-26

### Changed

- IBM I: Added preview support for IBM I (AS/400) databases. #976
- SQLite: Added sqlite-regex extension (PCRE2 regular expressions). #992
- SQLite: Enabled `load_extension()` for loading custom extensions via post-connection SQL. #992
- Excel Export: Replaced SheetJS with custom XLSX writer using Shared String Table deduplication, producing ~60% smaller files. #980
- Export: All grid exports now use the native VS Code save dialog with Open File/Open Folder/Copy Path actions. #796

### Fixed

- MySQL: Fixed compatibility with ShardingSphere-proxy and other MySQL proxies that don't support IFNULL. #987

## 1.28.5 - 2026-02-25

### Changed

- Query Builder: Visual query builder for constructing SELECT queries with a drag-and-drop. Add tables, configure joins, select columns, set filters, GROUP BY, HAVING, ORDER BY, DISTINCT, and LIMIT. Includes AI assistance for natural language query building, Save/Save As to Favorites.
- AI: AI Assist panel for results. Manipulate query results using natural language. Filter, sort, group, pivot, chart, and more without touching the grid UI.
- Favorites: Favorites folder now appears at the top of database nodes in the connection tree, showing favorites tied to that database. #982

### Fixed

- Results: Fixed grid jumping to the first column when clicking a column header while scrolled right. #988
- Export: Excel export performance improved ~2.5x and file size reduced ~60% using compression.

## 1.28.4 - 2026-02-23

### Fixed

- Results: Fixed clicking in the grid sidebar (Inspector, Columns, etc.) stealing focus from the panel.
- Results: Fixed Saved Filters popup not appearing when clicked.

## 1.28.3 - 2026-02-23

### Changed

- Editor: Changed execute keyboard shortcut from Cmd/Win+Enter to Ctrl+Enter for cross-platform consistency.
- Streaming: Added Firebase Firestore snapshot subscriptions for real-time collection changes. Right-click a collection → Subscribe.
- Streaming: Added RavenDB Changes API subscriptions for real-time document changes. Right-click a collection → Subscribe.

### Fixed

- Editor: SQL Statements are executed individually when multiple statements are selected, allowing faster result returns, error handling, and correct tab identification. #967
- PostgreSQL: Error messages now include additional context from the database (where, detail, hint) when available.
- SQLite: Fixed attached databases showing as "Default" after refreshing when a non-main database was last browsed. #984
- RavenDB: Fixed error before connection is established. #986
- Results: Clicking empty space around rows now focuses the grid for keyboard navigation. #985
- AI: Copilot model selection no longer auto-selects the first available model which could silently consume credits on expensive models. Now uses Copilot's 'gpt-4o-mini' family by default as recommended by CoPilot for completion. Removed the `dbcode.ai.modelId` setting.
- Connections: Fixed saving connections erroring in some cases.

## 1.28.2 - 2026-02-20

### Changed

- Streaming: Real-time message streaming for Kafka topics and RabbitMQ queues with LIVE indicator, event counter, throughput stats, and pause/stop controls in the grid status bar.
- Streaming: Added PostgreSQL LISTEN/NOTIFY channel subscriptions via `LISTEN channel_name;` or right-click database → Subscribe.
- Streaming: Added MongoDB Change Streams for collection subscriptions via `db.collection.watch()` or right-click collection → Subscribe. Requires a replica set or sharded cluster.
- Streaming: Added Redis Pub/Sub channel subscriptions via `SUBSCRIBE channel_name` or right-click database → Subscribe.
- Streaming: Added SurrealDB LIVE SELECT table subscriptions via `LIVE SELECT * FROM table;` or right-click table → Subscribe.
- Active Streams: New view, showing all running streams grouped by connection.
- Editing: JOIN query results are now editable. Columns unique to one table in the query are editable, while columns present in multiple tables are read-only. Primary keys are resolved automatically, or you can select key columns manually when saving.
- Transpose: Field column is now sortable, click the header to sort field names alphabetically. #983
- Results: Added "Clear This Column Sort" and "Clear All Column Sorts" options to the column header menu.

### Fixed

- Connections: Fixed stale connection error after dropping a database and refreshing. Refresh now cleans up connections for databases that no longer exist and avoids redundant database list queries. #966
- MCP: Fixed autoStart not reliably starting the server on VS Code reload. #960
- Export: Replaced Results Excel export, fixing non-numeric columns (VARCHAR, UUID, etc.) being formatted as numbers, improving file size and performance for large exports, and adding the SQL query as a second "Query" sheet. #980
- Import: Fixed driver name mapping during JSON import causing names like "sqlserver" to not map to "mssql". #979
- Results: Fixed Cmd/Ctrl+C not copying grid selection when a WHERE filter is active.
- Results: Fixed horizontal overflow causing page-level scrolling.
- ERD: Fixed saved node positions not being restored when reopening a diagram. #829
- Redis: Fixed connection failing on managed Redis services (Google Cloud Memorystore, some AWS ElastiCache configurations) that block the CLIENT SETNAME command.
- Language Server: Fixed ClickHouse parser not recognizing CTEs in INSERT...SELECT statements. #981
- Transpose: Improved performance when entering transpose mode with large result sets. #983

## 1.28.0 - 2026-02-16

### Changed

- Apache Kafka: In preview with topic browsing, JSON auto-expansion, message producing, consumer group visibility.
- RabbitMQ: In preview with queue browsing, message peeking, exchange topology with bound queues, message publishing.
- Valkey: Added Valkey as a Redis derivative with its own icon and connection type. #970
- AI: Inline completion now scopes context to the active statement instead of the entire document, reducing noise and improving suggestion quality.
- Results: Changed duplicate row shortcut from Ctrl/Cmd+D to Ctrl/Cmd+Shift+D to free Ctrl/Cmd+D for fill-down (matching Excel/Sheets convention). #972
- Editor: Active statement highlighting now includes leading and trailing comments.

### Fixed

- Azure SQL: Fixed stale Entra ID tokens requiring manual sign-out by automatically re-authenticating when token is rejected.
- Azure: Fixed cloud provider connections failing with ENAMETOOLONG when Azure resource IDs are deeply nested. #963
- MySQL/MariaDB: Fixed long-running queries failing with ER_SOCKET_UNEXPECTED_CLOSE when connecting through proxies or firewalls. #971
- Results: Fixed "below" result location rearranging entire editor layout when using split editors. #973
- Elasticsearch/OpenSearch: Fixed introspection failing with "HTTP line is larger than 4096 bytes" on clusters with many indices. #975

## 1.27.8 - 2026-02-12

### Changed

- AI: Added execution plan analysis.
- AI: Added BOYK/local LLM support. Configure any OpenAI-compatible endpoint in settings under `dbcode.ai.customModel`. #816
- Results: Added setting to control zebra striping in the grid.
- MCP: Added configurable OAuth token expiry (`dbcode.ai.mcp.tokenExpiry`), default 1 day, max 90 days. #960

### Fixed

- MySQL: Fixed MariaDB derivative detection failing when `@@GLOBAL.version_comment` doesn't contain "mariadb" (e.g., Debian packages). #968
- SQLite: Fixed truncate using unsupported `TRUNCATE TABLE` syntax, now uses `DELETE FROM`. #965
- ClickHouse: Fixed query cancellation not killing the running query on the server. #962
- PostgreSQL: Fixed backup/restore to use local tools first if on the path. #961

## 1.27.7 - 2026-02-10

### Changed

- Missing WHERE Detection: Warns before executing DELETE or UPDATE statements missing a WHERE clause. Configurable per role (allow/ask/deny). Available once per session for Core users, continuously for Pro.

### Fixed

- Results: Fixed right-click Filter By/Exclude not working for dates, booleans, and null values in the results grid. Also fixed context menu filters not triggering server-side queries in paging mode. #957
- Results: Fixed Exclude filter to include filtering for null values. #957
- Snowflake: Fixed introspection failing due to unquoted `INCREMENT` reserved keyword in sequences query. #956
- Snowflake: Fixed regular tables not appearing in the tree when hybrid, transient, or dynamic tables exist.
- Execution: Fixed standalone BEGIN/END blocks in SQL Server and Oracle grouping subsequent statements into one block. #958

## 1.27.6 - 2026-02-09

### Changed

- Join: Join tables from the DB Explorer or results with configurable join type and column mapping. #849
- Union: Union tables from the DB Explorer or results across tabs and connections.

### Fixed

- Completions: 'Select a connection' prompt now only appears once per session instead of on every keystroke.
- BigQuery: Fixed Script CREATE (DDL) for functions. #955
- Notebook: Fixed cell editor losing focus after executing a cell with Ctrl+Enter.
- MongoDB: Fixed delete and update failing on documents with Binary/UUID _id fields (e.g. CosmosDB). #954

## 1.27.3 - 2026-02-08

### Fixed

- Results: Fixed column header Ctrl/Cmd+click and Shift+click selection not working correctly for charting and copy. #921
- Alter Table: Fixed empty columns generating invalid SQL (`ALTER TABLE ... ADD ;`). #916
- BigQuery: Fixed RANGE data type displaying as `[object Object]` instead of `[start, end)`. #953
- Oracle: Fixed introspection failing when user tables shadow dictionary views (e.g. ALL_TABLES). #947
- MCP/Copilot: Fixed extension crash when AI tools return very large responses (e.g. Redis with large values). Redis bulk key listings now return metadata only, with full data available for single key lookups.

## 1.27.2 - 2026-02-07

### Changed

- Sequences: Added introspection and DDL generation (PostgreSQL, Oracle, MSSQL, DuckDB, DB2, Snowflake, MariaDB).
- Fabric: Added as stand alone connection type.
- Results: Added display density toggle (compact/normal/comfortable) in top right corner.
- DuckLake: Made data path optional for existing catalogs. Added Override Data Path option.
- Releases: Added tagged releases to public repo. #950

### Fixed

- Execution: Fixed error line numbers in results panel not matching actual file position when executing from code lens or selection. #950
- DuckLake: Improved Windows path normalization (lowercase drive letter, trailing slash).

## 1.27.1 - 2026-02-06

### Changed

- Access: Removed from preview, added support for views (Access Queries), indexes, foreign keys, and read-only mode. #546
- H2: Removed preview badge - H2 Database driver is now stable. #371
- Results: Added chart toolbar button with dropdown for quick chart creation from selection, with persistent chart type preference (Ctrl/Cmd+G). #921

### Fixed

- Autocomplete: Fixed keyword sort priority so SQL keywords (SELECT, etc.) appear before procedures/functions in completion results. #948
- Redis: Fixed raw commands (KEYS, SCAN) still blocking the extension, changed abort signal handling. #946
- DuckLake: Fixed Windows connection failure by normalizing backslashes to forward slashes in local catalog and data paths.

## 1.27.0 - 2026-02-04

### Changed

- DuckLake: In preview for connecting to DuckLake catalogs with local or database-backed metadata and local/S3/GCS data storage.
- Iceberg: In preview for connecting to Apache Iceberg catalogs via AWS Glue or S3 Tables.
- Formatting: Added `preserveShortStatements` setting to skip formatting for short SQL statements, leaving them exactly as written.
- Connections: Added "Editor Connection Idle Timeout" setting to auto-release editor connections after a period of inactivity. Useful for serverless databases to prevent unexpected billing from keepalive queries. If there are uncommitted changes, a warning notification is shown with a grace period before auto-rolling back.

### Fixed

- Alter Table: Fixed alter table and hover actions not working. #928
- Redis: Fixed MCP queries hanging and blocking the extension on large scans by yielding and configurable max scan limit. #946

## 1.26.17 - 2026-02-04

### Changed

- SQLite: Updated better-sqlite3-multiple-ciphers to 12.6.2. #936
- DuckDB: Updated to version 1.4.4. #943
- SQL Server: Added Read Only support for AlwaysOn Availability Group routing via ApplicationIntent=ReadOnly. #940

### Fixed

- BigQuery: Fixed stale credentials not being refreshed when re-authenticating via `gcloud auth application-default login`. 
- BigQuery: Added clear error message for GCP RAPT session expiry instead of showing raw JSON error.
- DB2: Fixed SSL certificate paths not being passed correctly. #945
- DuckDB: Fixed "File Search Path" setting not applying to output operations (COPY TO, EXPORT). #944
- Grid: Fixed boolean column filtering generating invalid SQL.
- Editor: Execute shortcuts (Cmd/Win+Enter, Shift+Cmd/Win+Enter, Alt+Cmd/Win+Enter) now run the selected SQL when editing database objects (stored procedures, functions, triggers, etc), instead of applying the whole object.

## 1.26.16 - 2026-01-28

### Fixed

- Procedures/functions: Fixed comments above stored procedures being lost when saving in SQL Server.

## 1.26.15 - 2026-01-26

### Changed

- Data Compare: Right click a tab in the panel, or table in the tree, to compare data. "Compare data with..." menu option, direction toggle, and ability to generate sync scripts or apply changes directly.
- BigQuery: Real-time progress reporting for stored procedures - step completion status now displays in the output log while script jobs execute. #924
- Results: Tab reuse now reuses the currently active tab instead of the last tab. #921
- Results: Hold Alt while executing (Alt+Cmd+Enter / Alt+Windows+Enter) to combine multiple result sets into a single tab. Tabs can also be combined by dragging one onto another or Ctrl/Cmd+clicking to multi-select and using "Stack Selected" from context menu.
- Results: Added "Stack with..." right-click menu option for tab combining with visual selection mode.

### Fixed

- Results: Tab reuse now reuses the currently active tab instead of the last tab.
- Results: Fixed output log not showing all recordset rows on first execution.
- Favorites: Fixed favorites disappearing when adding items while a filter was active in the connections tree.
- ERD: Fixed export to PNG/PDF failing with "Failed to fetch" error. #931
- ERD: Fixed export to web page not rendering tables for schema-less databases.

## 1.26.12 - 2026-01-23

### Changed

- BigQuery: Output log now displays individual SQL statements for each step when executing stored procedures. #924
- Results: Output log now has clickable row counts to navigate directly to result tabs. #924

### Fixed

- Redshift: Fixed Explain button failing with FORMAT parameter error.
- Results: Fixed Shift+Execute triggering license prompt instead of refreshing the last result tab. #921
- Connection Import: Added support for JDBC connection strings (e.g., `jdbc:db2://host/db`). #927

## 1.26.11 - 2026-01-22

### Changed

- Salesforce: Preview support added for Salesforce.
- DB Explorer: Tree filter now searches cached schemas, not just active connections.
- BigQuery: Progressive introspection enabled. #925

### Fixed

- BigQuery: Fixed "Premature close" error when queries return more than 40K rows by enabling driver pagination. #925
- SSH Tunnels: Fixed SSH Agent authentication with Pageant on Windows failing with "Failed to retrieve identities from agent".
- Elasticsearch: Fixed connection errors with Elasticsearch 7.x and 8.x servers caused by incompatible version headers in client v9.
- Elasticsearch: Made Catalog field optional. Leave empty to use the local cluster.

## 1.26.10 - 2026-01-20

### Changed

- Inferred Relationships: Ability to define relationships for databases without native foreign key support (MongoDB, DynamoDB, etc.). Configure patterns in connection settings or visually in the entity relationship diagram to detect relationships based on column naming conventions (e.g., `user_id` → `users.id`). 
- Results: Hold Shift while executing (Shift+Cmd+Enter / Shift+Window+Enter) to refresh the last result tab instead of opening a new one, preserving chart configuration. In single-tab mode (maxTabs=1), this behavior is inverted. #921
- Results: Added column selection via Shift/Cmd/Ctrl+click on column headers, or "Select Column" in context menu. Shift selects a range, Cmd/Ctrl adds to selection. #921
- Athena: Added multi-catalog support. Database list now shows all data catalogs (data sources) including federated connectors. #920
- Settings: Added `dbcode.discovery.enabled` setting to disable automatic zero-config connection discovery from workspace files (.env, config files, etc.).

### Fixed

- Formatting: SQL formatter now properly respects `.editorconfig` `insert_final_newline` setting at file level.

## 1.26.8 - 2026-01-15

### Fixed

- AWS: Fixed SSO credentials not refreshing after user re-authenticates via CLI, previously requiring VS Code restart.
- DB2: Fixed connection failure on Windows due to CLI driver path not being resolved. #918
- Results: Fixed date filter on datetime/timestamp columns not matching rows when using equals with date-only values. Now expands to match any time on that date.

## 1.26.7 - 2026-01-14

### Changed

- H2: Added experimental support. #371 #788
- Table View: Added loading status text ("Connecting...", "Loading data...") to provide feedback during slow initial database connections.

### Fixed

- Hive: Fixed column comments not appearing on Hive 2.x (legacy) servers. #669
- MySQL: Fixed progressive schema loading still timing out on very large table counts. #862
- PostgreSQL: Fixed introspection error on openGauss and PostgreSQL < 9.5 due to missing array_position function. #917

## 1.26.6 - 2026-01-12

### Changed

- MySQL/Trino/Athena: Added experimental progressive schema loading for faster initial connections. Enable via editing connection, going to Advanced > Introspection settings. Includes on-demand detail fetching, background prefetch, and configurable cache TTL. #908 #875 #862

## 1.26.4 - 2026-01-10

### Changed

- Opensearch: Added preview support. #874
- Elasticsearch: Added Aliases, Scripts and Ingest Pipelines to explorer.

## 1.26.2 - 2026-01-09

### Changed

- Tunnels: Added command tunnels for local proxy tools (cloud-sql-auth-proxy, kubectl port-forward, AWS SSM, etc.) with presets, variable substitution, and ready detection. #625
- Tunnels: Added per-tunnel output channels for viewing tunnel logs via "View Logs" command.
- SurrealDB: Added relationships and events for tables, and functions as well as auto complete support. #254
- Results: Added setting to show column comments below column names in grid headers. #669

### Fixed

- Formatting: SQL formatter now respects `files.insertFinalNewline` setting from VS Code/EditorConfig.
- BigQuery: Fixed CLONE and SNAPSHOT tables not appearing in the db explorer. CLONE tables now show in Tables, SNAPSHOT tables in a separate Snapshots section. #914

## 1.26.1 - 2026-01-08

### Fixed

- Results: Fixed pivot mode calculating incorrect aggregates for decimal values with trailing zeros (e.g., 175.20). #913

## 1.26.0 - 2026-01-08

### Changed

- SurrealDB: Added preview support for SurrealDB with namespace/database browsing, SurrealQL queries, and document editing. #254
- InfluxDB: Added preview support for InfluxDB 3 with SQL query execution, line protocol writes, and soft/hard delete options. #168
- Results: Column header tooltips now show datatype info and column comments (where available). #669
- Inspector: NoSQL databases now allow the inspector JSON mode to be editable, as well as the form mode to add remove columns.
- Inspector: If selecting multiple rows, you can now edit the value for all selected rows at once.
- Inspector: Now shows the data type of each column in the form view and comments where available.

### Fixed

- MongoDB: You can now insert a document into a blank collection.
- Editor: Fixed format-on-paste mangling pasted values like UUIDs by adding spaces around hyphens. #896

## 1.24.1 - 2026-01-05

### Changed

- MSSQL: Added Named Pipe and LocalDB connection support for Windows, allowing connections via named pipes or LocalDB instance. #497
- Neo4j/Memgraph: Added relationship visualization to entity diagrams, showing connections between Labels.

### Fixed

- Hive: Fixed introspection failure due to integer overflow in HiveServer2. #904

## 1.24.0 - 2026-01-04

### Changed

- Neo4j/Memgraph: Added preview support. #572 #622 #617
- PostgreSQL: Added "Truncate Cascade" option for tables to handle foreign key constraints.
- Netezza: Added query cancellation support, removed from preview. #748
- MSSQL: Added Windows Integrated Authentication (SSPI) (Testing).

### Fixed

- Connections: Fixed SSL/TLS settings not being preserved in "Copy Connection String" and "Import Connection String". #905
- Hive: Not fetching all data during introspection. #904

## 1.23.4 - 2025-12-30

### Changed

- Editor: Added signature help for user-defined functions and procedures, showing parameter names, types, and active parameter position.

### Fixed

- SingleStore: Fixed introspection error due to missing generation_expression column. #903
- Hive: Fixed introspection limited to 100 tables due to default fetch size. #904
- ClickHouse: Fixed connection failure on legacy versions (< 21.11) due to missing comment column in system tables. #902

## 1.23.3 - 2025-12-28

### Fixed

- PostgreSQL: Fixed introspection failing when user lacks access to system tables (pg_inherits, pg_trigger, pg_matviews, pg_policies, pg_foreign_server).
- Zero Config: Fixed discovered connections not updating when adding folders. #900
- MSSQL: Fixed DROP PROCEDURE and DROP FUNCTION commands to use correct syntax.
- Oracle: Fixed DROP PROCEDURE and DROP FUNCTION commands to use correct syntax.
- MySQL/MariaDB: Fixed DROP PROCEDURE and DROP FUNCTION commands to use correct syntax. #898
- MySQL: Fixed procedures/functions not using DROP statement for alter workflow. #898


## 1.23.2 - 2025-12-27

### Changed

- Hive: Added protocol version selection (V7 for Hive 1.2+, V10 for Hive 3+) to connection settings. #661

### Fixed

- Hive: Fixed transactional table detection for Hive 2.x to enable grid editing on ACID tables. #661
- Access: Fixed download by hosting package in DBCode repository with manual file fallback for air-gapped environments. #546
- BigQuery: Fixed functions incorrectly showing as procedures and added proper return type display.
- BigQuery: Fixed DROP PROCEDURE and DROP FUNCTION commands to use correct syntax.

## 1.23.1 - 2025-12-26

### Changed

- MongoDB: Added authentication mechanism selection (SCRAM-SHA-1, SCRAM-SHA-256, X509, AWS, LDAP, Kerberos) to connection settings. #892

### Fixed

- Results: Fixed first cell not receiving focus when opening tables via Quick Open. #840
- Results: Fixed ESC key not closing relationship sub-tables when focus was inside the nested grid.
- Hive: Fixed materialized view DDL generation to output `CREATE MATERIALIZED VIEW` instead of `CREATE TABLE`.
- MongoDB: Fixed connection string import not parsing query parameters (authSource, authMechanism, tls). #892

## 1.23.0 - 2025-12-24

### Changed

- DynamoDB: Added DynamoDB (Preview). Supports AWS credential chain, access keys, auth profiles, and DynamoDB Local. #495, #887
- Hive: Added Apache Hive (Preview). Supports HiveServer2 via Thrift protocol with TCP and HTTP transports. #661
- Impala: Added Apache Impala (Preview). #190
- RavenDB: Added RavenDB (Preview). #252

### Fixed

- Results: Fixed copy/paste not preserving null and boolean values between grid cells.

## 1.22.4 - 2025-12-22

### Changed

- Language Server: Now enabled by default. Disable with `dbcode.useLanguageServer` setting if needed.
- QuestDB: Now generally available (out of preview). #527

### Fixed

- BigQuery: Fixed stored procedure DDL script missing parameters.
- BigQuery: Improved introspection to gracefully handle permission-denied errors. Dataset browsing now shows accessible objects (like procedures) even when table access is restricted.
- Elasticsearch: Fixed connection errors with Elasticsearch 7.x and 8.x servers. #890
- MongoDB: Fixed introspection error on system.profile when user lacks listIndexes permission. #863
- PostgreSQL: Fixed connection failure when user lacks SELECT permission on pg_database view.

## 1.22.3 - 2025-12-21

### Changed

- Date/Time Display: Added "Raw" option to date style setting that preserves original database values without formatting or timezone conversion. Maintains full precision (microseconds) as stored in the database.

## 1.22.2 - 2025-12-20

### Changed

- Parameters: Added support for positional parameters ($1, $2, etc.) outside of function bodies. #889
- Authentication Profiles: Extended .pgpass and command auth profiles to CockroachDB, Greenplum, QuestDB, RisingWave, Timescale, and YugabyteDB.
- Oracle: Added support for Oracle 11g when using Instant Client (Thick mode).

### Fixed

- Language Server: Fixed false "Unknown column" warnings for stored procedure/function parameters and DECLARE variables.
- Language Server: Fixed JOIN hints not using table aliases in ON clause conditions (e.g., `ON a.id = b.user_id` now uses both aliases correctly).
- Redis: Fixed authentication failing on Redis versions before 6.0 which don't support username in AUTH command. #888

## 1.22.1 - 2025-12-19

### Changed

- Authentication Profiles: Added .pgpass file authentication profile for PostgreSQL.
- BigQuery: Added support for cross-project browsing with separate billing project. Users can now browse datasets from external projects (e.g., `bigquery-public-data`) while using a different project for query billing.
- Athena: Added workgroup support for organizations with IAM policies that restrict query execution to specific workgroups. #880

### Fixed

- Connections: Fixed SSL checkbox being locked for known hosts (AWS RDS, etc.) when using SSH tunnels. #883
- Oracle: Fixed connection error on Oracle Free Docker containers where PRODUCT_COMPONENT_VERSION view returns empty results. #885
- DuckDB: Fixed database file remaining locked after disconnecting. #884
- Cloud Providers: Fixed schema caching failing on Windows due to invalid path characters in connection IDs.

## 1.22.0 - 2025-12-13

### Changed

- Microsoft Access: Added support for Microsoft Access databases (.mdb, .accdb). (Preview, Windows only). #546
- Transactions: Added `dbcode.transactions.defaultAutoCommit` setting to control the default auto-commit mode for new pinned connections.
- Schema Switching: Added automatic schema context detection for Oracle, PostgreSQL, DB2, Databricks, and Snowflake when executing schema switch commands.

### Fixed

- SQLite: On large databases (1GB+) using approximate ANALYZE with `analysis_limit` and skipping table size calculations.

## 1.21.2 - 2025-12-10

### Changed

- DuckDB: Added extensions support for loading core and community extensions on connect.
- Formatting: Improved SQL formatter dialect mappings for ClickHouse, Databricks, Access, CQL, and Elasticsearch.
- Results: Quick search now highlights matching cells in the grid.

### Fixed

- SQLite: Fixed slow connection times on large databases (1GB+) by skipping expensive ANALYZE and table size calculations.
- SQL Server: Fixed backup failing on Docker/local instances with SSL certificate errors by explicitly setting encryption mode.
- Commands: Fixed Quick Open and other commands failing on first attempt when extension hadn't activated yet. #876

## 1.21.1 - 2025-12-09

### Changed

- TiDB: Added support for TiDB. #872
- Trino: Username and password are now optional.

### Fixed

- Zero Config: Fixed symlinked `.env` files not being detected during connection discovery. #855
- MySQL/MariaDB: Added support for MaxScale proxy with dbfwfilter by auto-detecting and disabling multi-statement queries (or manual connection configuration). #870

## 1.20.1 - 2025-12-09

### Changed

- Language Server: Added `dbcode.enableLinting` setting to disable SQL linting (syntax and semantic validation). #795

### Fixed

- Language Server: Fixed false "Unknown column" errors appearing during initial connection when schema is still loading. #869
- PostgreSQL: Updated bundled pg_dump from 17.6 to 18.1 to support PostgreSQL 18 servers. #871
- Open Table: Now uses workspace default connection when invoked from command palette. #855

## 1.20.0 - 2025-12-08

### Changed

- Elasticsearch: Added support for Elasticsearch (Preview). #323
- QuestDB: Added support for QuestDB (Preview). #527
- ScyllaDB: Added support for ScyllaDB (Preview). #680
- SQLite: Added mod_spatialite extension for spatial SQL capabilities. #867 #576

### Fixed

- Cassandra/ScyllaDB: Fixed USE command not updating codelens to reflect the current keyspace.
- Requests: Fixed fetch failing with "Invalid URL protocol" error when proxy is misconfigured or undefined. #868

## 1.19.10 - 2025-12-05

### Changed

- DB Explorer: Default connection (from setting or zero config) now indicated with a star (☆), connected icon change to (●).
- Connections: Connection configured colors now display on the connection item in the tree.
- Zero Config: Discovered connections will be used as default if a workspace does not have an explicit default connection configured, multiple discovered connections will show a prompt to select one on first request. #855
- DuckDB: Added "File Search Path" setting to control where relative file paths resolve from (Database Directory, Document Directory, or Workspace Root). #865

### Fixed

- MongoDB: Fixed introspection error when user lacks aggregate permission on system collections. #863
- Notebooks: Fixed Python injection failing with "Invalid \escape" error when data contains backslashes. #864
- AWS SSO: Improved login flow to display authorization code in a persistent notification with clickable link to open browser.

## 1.19.9 - 2025-12-04

### Changed

- SQL Server/Azure: Added backup/restore support. #195
- MongoDB: Added backup/restore support using mongodump/mongorestore. #195
- MongoDB: Added create and drop database support.
- Trino: Now generally available (out of preview).
- Athena: Now generally available (out of preview).

### Fixed

- MongoDB: Fixed introspection error when user does not have collStats permission. #863
- Results: Fixed focus not being set on first cell when opening a table. #840
- Zero Config: Fixed connection IDs to be deterministic, allowing workspace default connections to be shared across developers. #855

## 1.19.8 - 2025-11-29

### Changed

- MongoDB: Added Command authentication provider for retrieving credentials from external secret managers (1Password CLI, Vault, AWS Secrets Manager, etc.) or custom scripts. #496
- Performance: Added experimental background schema worker to build schemas off the main thread. Enable with `dbcode.useSchemaWorker` setting.

### Fixed

- MySQL: Fixed connection timeout on large databases (1000+ tables) by loading database sizes asynchronously. #862
- Authentication Profiles: AWS, auto runs SSO login if needed.

## 1.19.6 - 2025-11-26

### Changed

- DuckDB: Updated to version 1.4.2. #736
- Results: Added keyboard shortcut to focus WHERE filter (Ctrl+Shift+F / Cmd+Shift+F) and vim-style grid navigation (Ctrl+H/J/K/L). #858

### Fixed

- Panel: Fixed results panel failing to load when visible during VS Code startup.
- Parameters: Ignore parameters in PREPARE statements. #857
- Language Server: Added ClickHouse support for `SELECT * EXCEPT` column exclusion syntax and `SYSTEM REFRESH VIEW` statement. #795

## 1.19.5 - 2025-11-25

### Changed

- Authentication Profiles: Added a view to the explorer to manage authentication profiles. #279

### Fixed

- Connection Colors: Fixed empty workbench.colorCustomizations object appearing in workspace configuration file. #836
- File connections: Fixed CSV/Excel/Parquet/Avro file picker defaulting to folder mode on Windows/Linux. #845
- MongoDB: Fixed editing disabled for queries run from the editor. #851
- Results: Fixed parquet export failing when decimal columns are present. #852

## 1.19.3 - 2025-11-22

### Changed

- Auth Profiles: First look at centralized authentication profiles (added to Trino for OAuth). #279
- Results: Auto-focus first cell when switching to results panel for immediate keyboard navigation. #840
- Trino: Added support for OAuth authentication via new authentication profiles. 

### Fixed

- Databricks: Fixed SSO authentication failing in dev containers and remote environments.
- MongoDB: Fixed multi-line queries failing with "Unexpected end of input" error. #848

## 1.19.1 - 2025-11-21

### Changed
- Databricks: Added preview support. #158
- Editor: Added "Expand SELECT *" command to replace `*` with explicit column list. Available via keyboard shortcut (Cmd+Shift+E / Ctrl+Shift+E) or lightbulb code action.

## 1.18.2 - 2025-11-20

### Changed

- Tunnels: Added test connection button to tunnel creation/edit.
- Zero Config: Added support for framework-specific .env patterns including Laravel, Django, Spring Boot, and Node.js. #841
- Snowflake: Added support for SF_AUTH_SOCKET_PORT environment variable to use fixed port for SSO authentication callback.
- Alter/Open Table Commands: Where possible they now use the currently open table, and fallback to the quick picker.

### Fixed

- Results: Fixed "Get started" screen appearing instead of query results when panel was reopened. #842
- Improved translations for several languages.


## 1.18.0 - 2025-11-17

### Changed

- Netezza: Added preview support. #748
- Explorer: Added drop, rename, create to more objects.
- Notebooks: Python injection toggle now appears in SQL cells even when notebook has no Python cells, enabling injection to external Jupyter notebooks. #621

### Fixed

- Language Server: Fixed Windows compatibility issue where ESM dynamic imports. #204
- Connection Colors: Fixed user-level workbench.colorCustomizations being copied to workspace configuration file. #836
- SQL Server: Fixed DECLARE variables not in scope when blank lines exist between declarations and usage statements. #839
- PostgreSQL: Fixed introspection failure when user lacks permissions on pg_user_mapping table. #834
- File connections (CSV/Excel/Parquet/Avro): Fixed connection breaking when files are deleted, mapped tables will now be removed. 

## 1.17.37 - 2025-11-14

### Changed

- Transaction Control: Rolled out to MySQL/MariaDB, SQL Server, Oracle, DB2, ClickHouse, and Snowflake. #368
- PostgreSQL: Added Foreign Data Wrapper (FDW) support to explorer. Foreign servers now appear at database level with their tables and user mappings. Also supported in Yugabyte, Timescale, Greenplum, and RisingWave derivatives.
- PostgreSQL: Filtered out pg_temp and pg_toast schemas from explorer.
- Explorer: Database-level containers (Schemas, Foreign Servers, etc.) are now always shown. Will require re applying any schema filters.
- Explorer: Updated connections to show refreshing icon when introspection is in progress.

### Fixed

- Commands: "Alter Table" and "Entity Relationship Diagram" commands failing when invoked from command palette without tree selection.
- PostgreSQL: Fixed foreign tables appearing under Types in explorer.
- Snowflake: Fixed SSO authentication failing in dev containers and remote environments. #814
- ClickHouse: Fallback to SHOW commands when system tables are inaccessible. #817

## 1.17.35 - 2025-11-13

### Changed

- Core Plan: Testing usage-based access for select Pro features. Core users can now use certain features up to a limited number of times per month.
- Oracle: Ability to alter packages.
- SQL Server: Statements with DECLARE, temp tables, or variable assignments now stay together as one batch unless separated by GO or blank lines. #822
- Language Server: Added Snowflake support.
- History: Added setting to enable logging of failed queries. #827

### Fixed

- ERD: Fixed position saving not persisting correctly. #829
- Results: Fixed WHERE filter input not expanding to fill available space when toolbar is constrained. #828
- MySQL: Fixed ER diagrams incorrectly showing One-to-Many relationships for foreign keys with UNIQUE constraints.

## 1.17.34 - 2025-11-11

### Changed

- Export: You can now export a table, view, or filter directly from the explorer in the right click context menu. #559 #796
- Language Server: Added multi-schema search path support for completions and semantic validation (PostgreSQL search_path, Oracle multi-schema access, SQL Server schema resolution). #773

### Fixed

- CockroachDB: Fixed introspection error when connecting via zero-config with postgres:// protocol by auto-detecting CockroachDB and switching to the correct driver. #823
- Language Server: Fixed ClickHouse parser to support trailing commas in CREATE TABLE column lists. #818
- Language Server: Fixed Trino and ClickHouse UPDATE/DELETE WHERE completions not suggesting table columns.
- Language Server: Fixed ClickHouse UNION queries requiring ALL keyword when optional syntax is valid.
- Language Server: Fixed ClickHouse ORDER BY WITH FILL syntax not being recognized. #795

## 1.17.33 - 2025-11-11

### Changed

- Oracle: Added preliminary support for packages in database explorer.

### Fixed

- Explorer: Fixed sequence/identity column default values being truncated in database tree (missing closing bracket after type cast). #807
- SQLite: Fixed introspection error when database contains orphaned views (views referencing dropped tables). #819
- MySQL/MariaDB: Fixed backup and restore failing over SSH tunnels by forcing TCP protocol to prevent socket connection attempts. #808
- PostgreSQL: Fixed SSL connection failures with servers using ECDSA P-521 certificates (secp521r1) by appending missing signature algorithm to BoringSSL defaults. #777
- Snowflake: Added debug logging to help diagnose connection issues. #814

## 1.17.32 - 2025-11-07

### Changed

- Notebooks: Added Python cell support with Jupyter kernel integration and SQL-to-Python result injection using @var annotations. #621
- Team Seats: Added role management with Owner, Admin, and Member roles for team subscriptions. Admins can manage seats while only owners can change roles.

### Fixed

- Activation: Fixed web and email activation causing account section to not display license details. #810
- ClickHouse: Fixed connection failure when connecting to servers with readonly mode enforced at credential/server level. #817

## 1.17.31 - 2025-11-06

### Changed

- Transaction Control: Manual transaction management with auto-commit toggle, commit/rollback actions, and uncommitted change tracking for supported databases. #368
- CSV/Excel/Parquet/Avro: Now supports opening a folder of files and loading all files as tables in a single connection.
- ERD: Added multi-table selection support #812

### Fixed

- PostgreSQL: Fixed backup failing on macOS due to pgAdmin 4.app extraction errors in the PostgreSQL tools package.
- SQLite: Fixed sqlean extension not loading due to incorrect required check and filename handling.
- Connection Tree: Fixed tables starting with underscore not appearing in tree view.
- PostgreSQL: Fixed DDL scripting for external tables (FDW). #806
- Language Server: Fixed incorrect suggestions for CTEs in autocomplete. #204
- Zero Config: Fixed postgres:// protocol not being recognized in .env files for PostgreSQL connection discovery. #813

## 1.17.30 - 2025-11-05

### Changed

- Table Tabs: Added customizable tab title setting `dbcode.tabTitle.format` format with template variables for tables and views. #579
- SQL Formatting: Added support for `.sql-formatter.json` configuration files in workspace folders
- SQL Formatting: Added `tabulateAlias` option to align AS keywords in column lists for improved readability. #103
- Settings: Added Formatting section to specify default formatting configuration.

### Fixed

- SQL Parser: Fixed comments after semicolons being treated as separate statements causing execution errors.
- SQL Server: Fixed semicolons now treated as statement boundaries alongside GO delimiters. #802

## 1.17.29 - 2025-11-03

### Changed

- Scratch Files: Added "none" rotation option for persistent scratch files without timestamp.
- Language Server: Added Clickhouse support. #795
- PostgreSQL: Added support for external tables (FDW). #800
- Filters: Can now be edited/deleted from the explorer, and maintain sync with the results grid.

### Fixed

- Export: Fixed grid data not visible in webpage/notebook exports. #799
- Filters: Fixed filters duplicating when saved and not updating across panels and notebooks. #790
- Hover: Fixed table column preview formatting with improved layout, smart column hiding, and better alignment. #797
- PostgreSQL: PostGIS geometry columns now display as readable EWKT format instead of raw hex in result grids.
- Language Server: Fixed case-insensitive column name matching in both editor and grid WHERE filters. #792 #773
- Language Server: Fixed partial keyword matching in autocomplete suggestions. #792

## 1.17.27 - 2025-11-01

### Fixed

- ClickHouse: Fixed infinity and NaN values displaying as null in query results. #794
- Language Server: Fixed diagnostics incorrectly showing for unsupported dialects like ClickHouse. #795
- Editor: Fixed "No SQL to execute" error when executing queries in files without assigned connections. #798
- Results: Fixed initial loading performance. #789
- PostgreSQL: Fixed table row counts showing stale data by using pg_stat_all_tables when available. #791

## 1.17.26 - 2025-10-27

### Fixed

- Results: Fixed tooltip sizing and formatting for JSON content.
- Results: Fixed json cell editor saving JSON with whitespace instead of condensed format.
- SQLite: Fixed attached databases showing main database's tables instead of their own tables. #784
- Filters: Fixed WHERE clause filters not including schema qualification, causing "table not found" errors. #787
- Connection: Fixed USE statement not triggering database context switch after parser update.

## 1.17.25 - 2025-10-26

### Changed

- Language Server: Included SQLite support.
- Connections: Added file-based post-connection SQL support. #784

### Fixed

- ERD: Fixed incorrect cardinality display for junction tables with composite primary keys. #785
- SQLite: Fixed ATTACH DATABASE and DETACH DATABASE statements not being recognized to refresh the explorer. #784
- SQLite: Fixed introspection error when database has read-only file permissions. #783

## 1.17.24 - 2025-10-24

### Changed

- Language Server: Included MySQL and Trino support. 
- Filters: Table filters that are saved can now be loaded directly from the explorer. 

### Fixed

- ClickHouse: Fixed CREATE FUNCTION statement boundary parsing. #781
- Results: Fixed JSON columns being double-stringified when opening grid selections in editor with JSON format.
- Results: Fixed cell editor treating formatting-only changes as data modifications for JSON and XML content.
- Notebooks: Fixed result grid disappearing when clicking refresh or save dropdown menus. #780

## 1.17.23 - 2025-10-23

### Changed

- Results: Added ability to save filters and re use on tables. 
- Language Server: Added PL/SQL and T-SQL dialect support to the experimental language server for autocomplete and syntax validation.

### Fixed

- Monaco Editor: Fixed theme initialization crash when VS Code themes contain non-string color values.
- Language Server: Disable diagnostics for unsupported dialects to prevent false positives. #772
- Themes: Adjusted some colors from the VSCode theme css provided. #776

## 1.17.18 - 2025-10-21

### Changed

- Results: Added SQL based where filter to results. #745
- Files: Added custom editor support for data and database files (CSV, XLSX, Parquet, Avro, SQLite, DuckDB) - users can now use "Open With..." to open files in DBCode. #764

### Fixed

- Autocomplete: No longer suggests items immediately after typing a comma - now requires at least one character to be typed for context-aware suggestions. #765
- Editor: Fixed DECLARE block parsing. #772

## 1.17.17 - 2025-10-20

### Changed

- Editor: Opening SQL now reuses existing untitled files for the same connection instead of creating multiple tabs.
- Editor: Added [scratch files](https://dbcode.io/docs/query/scratch-files) for persistent SQL files organized by connection with configurable rotation (hourly/daily/weekly/monthly) and automatic cleanup.
- Editor: Reworked statement boundary parsing to better handle functions, procedures, and other complex SQL constructs. #768 #767
- Connection Roles: Added new statement types for transactions, maintenance, grant/revoke, set/use.
- Explorer: Added table search to right click context menu in explorer, supports multiple table selection.
- Oracle: Added "Include Oracle Maintained Schemas" option to show system schemas (SYS, SYSTEM, etc.). #769
- Redis: Added support for executing statements in the editor.
- Results: Added "Open" to context menu to open data directly in editor. #630

### Fixed

- Parameters: Fixed parameter detection incorrectly interpreting string concatenation operator (`||`) as parameter definitions. #770
- Redis: Follows pagination correctly when loading keyspaces.
- Results: CSV and Excel exports now respect the grid's column order, including user-reordered columns.
- Table Editing: Not correctly handling tables with columns already set to null.

## 1.17.16 - 2025-10-15

### Changed

- Snowflake: Added support for dynamic tables, hybrid tables, transient tables, external tables and materialized views. #113

### Fixed

- All databases: Added more sql keywords to the escape list. #763
- MySQL: Fixed timestamp values in SQL INSERT exports including timezone suffix that MySQL doesn't accept. #761
- Oracle: Fixed schema detection failing when connecting with system accounts (SYSTEM, SYS, etc.). #760
- SQLite/D1: Fixed introspection error when database metadata references non-existent tables. #667
- Snowflake: Warehouse and Security Role now fetch from the server. #762

## 1.17.15 - 2025-10-13

### Changed

- MongoDB: Added authentication database (authSource) option to connection settings. #752

### Fixed

- RisingWave: Fixed connection errors with RisingWave versions below 2.0 due to missing information_schema support. #753
- Results: Expansion now handles more complex nested data, along with correctly displaying row numbers and background stripes. #710
- Bigquery: Fixed JSON data types being quoted. #710

## 1.17.13 - 2025-10-11

### Changed

- ERD: Can now choose to display multiple schemas in the diagram. #744
- Import: You can now create a new table when importing. #529
- Import: Now supports importing from parquet and avro files. 

### Fixed

- ERD: Filtering to start a specific table was not showing tables that did not contain that table's name.

## 1.17.12 - 2025-10-08

### Changed

- File Formats: CSV, Parquet, and Excel files now save changes back to disk after editing. #751
- Explorer: Added create capability for database objects (triggers, views, procedures, functions, indexes) with dialect-specific SQL across all supported databases. #67
- Results: Added Parquet export format. #730
- Results: Added option to expand a JSON column into unique keys or rows if an array. #710
- Notebooks: Added python language support. #621

### Fixed

- Results: Fixed "Export - All" to automatically fetch all rows when row limit is reached. #750

## 1.17.11 - 2025-10-06

### Changed

- MCP/Copilot: Added separate `dbcode-execute-dml` and `dbcode-execute-ddl` tools for granular permission control. #739
- MCP: **Breaking Change** - Legacy auth modes (Bearer, Querystring) and depreciated SSE transport removed. OAuth provides automatic discovert and secure authentication with approval dialogs for MCP clients, and no need to set query strings, tokens etc. URL has also been changed to http://localhost:PORT/mcp.
- MongoDB: Added create, drop, and rename capabilities to MongoDB collections, matching functionality available for SQL database tables. #66

### Fixed

- Connections: Fixed refresh not updating schema metadata when database structure changes (table field types, new databases, etc.). #747
- Azure/SQL Server: Stored procedures and functions were not scriptable. #743

## 1.17.10 - 2025-10-03

### Changed

- Sign in: Added web based sign in option including support for Google. #742

### Fixed

- Results: Fixed type collision issue when using data formatters that caused some values to not display.

## 1.17.9 - 2025-10-02

### Changed

- Backup/Restore: Added backup and restore functionality for PostgreSQL MySQL, SQLite, and DuckDB to start to the right click context menu of their databases (uses native tools). #195

## 1.17.8 - 2025-10-01

### Changed

- Definition Provider: Added setting `dbcode.definitionProvider.defaultAction` to control Cmd/Ctrl+Click behavior on tables/views - choose between opening definition (default) or data viewer. #739
- Results: Data lookup formatters now support cross-database and cross-schema lookups.

## 1.17.7 - 2025-09-30

### Changed

- Scripting: now supports tables, triggers, indexes for most databases (Postgres, Oracle, Snowflake, SQL Server still work in progress). #389
- Copilot: Drag tables to copilot to provide it the table create statement and other context. #723

## 1.17.6 - 2025-09-30

### Changed

- Results: Added data lookup formatters (lookup a value from another table based on the current column value).
- Clickhouse: Removed from preview. #111

### Fixed

- MySQL/MariaDB: Fixed DATETIME columns being incorrectly timezone-shifted when displayed in Locale format. #85
- MySQL/MariaDB: Added charset and collation connection settings to configure character encoding. #227
- Results: Fixed Locale date format displaying incorrect datetime values when timezone conversion was applied.
- Inspector: Map view now renders PostGIS geometry columns delivered as EWKB hex. #738

## 1.17.4 - 2025-09-28

### Changed

- Editor: Added Copy Query command and default shortcut to copy the active SQL statement without executing it. #732
- SQL Export: Multi-row INSERT statements now emit as a single batch when the target dialect supports it, while Oracle and other single-row engines still receive individual statements.
- Clickhouse: Added connection option to set driver settings.
- SQLite: Updated better-sqlite3-multiple-ciphers to 12.4.1 (SQLite - 3.50.4). #727

### Fixed

- Results Grid: Filter dropdown menus stay open when activated after keyboard shortcut updates.

## 1.17.3 - 2025-09-24

### Changed

- Connections: Post-connection SQL execution option added to connection config (requires Pro/Team). #729

### Fixed

- Redshift: Could not open additional connections while introspection was running. 

## 1.17.2 - 2025-09-22

### Changed

- Connections: Added Copy Connection String to context menu of connections. #550
- Connections: Support variable substitution in SSL/TLS certificate paths. #728
- Redshift: Introspection now surfaces distribution/sort keys.

### Fixed

- Results Grid: Ensure keyboard shortcuts work even when focus is on the toolbar or empty grid space.

## 1.17.0 - 2025-09-19

### Changed

- Athena: Added initial support for Athena. #279
- Trino: Added view support, as well as execution metadata. #279
- Execution Plans: Modified plan format to be more driver based, added support for all existing databases that can produce plans. #376

### Fixed

- Results Grid: Inline edits now close when you click empty grid space, including Monaco-backed editors.

## 1.16.15 - 2025-09-18

### Changed

- Editor: Go to definition (cmd/ctrl+click) on tables, views, procedures, functions, etc now opens the alter intent.
- Editor: Right click on tables, views, etc to select open and open with limit options.
- Firebase: Fixed date handling, removed from preview. 

### Fixed

- Scripting: restored explicit column expansion for the `SELECT` script option. #726
- Roles: classify CALL/EXEC statements as EXECUTE rather than unknown. #725

## 1.16.14 - 2025-09-15

### Changed

- View Editing: View editing is now supported for databases that support it.
- Inspector: the inspector panel now has a map icon, which will render geo data on a map. #566

### Fixed

- Results: Date filters were not loading with fully loaded data. #721
- History: Fixed issue where truncated SQL was being used when loading or copying queries from the tree view instead of full SQL. #720
- LibSQL: Not correctly detecting libc on linux systems causing failure to download the native bindings. #718
- Chat: Fixed issue where where VSCode was trying to infer the default connection, and it was not set. #656

## 1.16.13 - 2025-09-12

### Changed

- Execution Plans: Added DuckDB and BigQuery support.
- Execution Plans: Added config option to aggregate grouped column values.

### Fixed

- History: Fixed crash with large history files (300MB+) by removing dedicated search index. #715


## 1.16.12 - 2025-09-10

### Changed

- Script Generation: Added advanced DML script options - MERGE, INSERT ON CONFLICT (UPSERT), UPDATE FROM, and DELETE USING. #349
- Script Generation: Improved SQL formatting with clauses on separate lines for better readability
- Execution Plans: Improved charts. #376
- Execution Plans: Added Clickhouse, libSQL, Snowflake support
- Execution Plans: Added icons for explain, analyze to the editor title menu section when supported. 
- Keyboard Shortcut: Changed shortcut to shift+ctrl+cmd/windows+o to choose database (or connection) when in a SQL file. #690

### Fixed

- BigQuery: Fixed introspection error for dataset names containing hyphens. #701
- Script Generation: Fixed issue where identity/auto-increment columns were incorrectly included in INSERT statements. #349
- Script Generation: Fixed issue where default value functions like CURRENT_TIMESTAMP were being incorrectly quoted. #349

## 1.16.11 - 2025-09-10

### Changed

- Connection Groups: Added custom sorting via drag & drop. Groups can now be reordered by dragging them to new positions. #707
- History: Added search, added table open. 
- History: Added [multi-device sync](https://dbcode.io/docs/query/history-sync). #709
- History: Converted storage format to binary crdt format.

### Fixed

- Results Grid: Cell editor now closes when clicking outside of it, and can be closed with Ctrl/Cmd+Enter. #107

## 1.16.8 - 2025-09-04

### Changed

- Execution Plans: Initial basic chart support added. #376
- Results Grid: Database selector now automatically syncs with the active editor's connection. #708

### Fixed

- Execution Plans: Added basic support for MySQL plans. #376. 
- Editor: Right click execute with DBCode was throwing an error. #705

## 1.16.7 - 2025-09-03

### Changed

- Code Completion: Experimental LS is now complete for Postgres and MariaDB dialects. 
- Exports/Share: Web page format now supports a title, date and optional SQL inclusion, along with updated rendering style.
- Execution Plans: Export and Share support added. #376
- Execution Plans: Preliminary support for Oracle added, more stats from SQL Server. #376

### Fixed

- Oracle: Fixed environment switching issue where service names were propagating between connections and environments were not properly isolated. #703
- Results Grid: Fixed text jumping issue when hovering over cells with relationship icons. #695
- SQL Server: Fixed inconsistent decimal formatting. #689

## 1.16.6 - 2025-09-01

### Changed

- Execution Plans: Initial preview of execution plan support has been added. #376. 
- Connection Pinning: Added Oracle, DB2, ClickHouse, and Snowflake (with SSO token caching) support for connection pinning to maintain session state across query executions. #663
- BigQuery: Use table list api when opening a table (only possible when no sorting or filtering applied). #693
- BigQuery: Added support for dry run query execution. #693
- BigQuery: Always show bytes billed, even if 0. #693
- BigQuery: Added BI Engine information to the meta data display when present. #693

## 1.16.5 - 2025-08-29

### Changed

- Keyboard Shortcut: shift+cmd/ctrl+d shift+cmd/ctrl+b will open up selector to choose database (or connection) when in a SQL file. #690
- Connection Pinning: Added MariaDB, and MySQL to pin a connection to the editor. #663
- Connection Settings: Added [variable substitution](https://dbcode.io/docs/connections/variables) support for file paths in connection configurations. Supports `${workspaceFolder}`, `${workspaceRoot}`, `${home}`, `${env:VARIABLE_NAME}`, and relative paths. #683
- USE Command: Will update displayed database when database supports USE command and connection pinning.
- Bigquery: Added Bytes billed metadata. #693

## 1.16.4 - 2025-08-25

### Changed

- Results: Added keyboard shortcuts to the tooltips.

### Fixed

- SQLite: Fixed issue where primary keys were not detected when not present in PRAGMA_index_list.
- Cassandra: Fixed SSL certificate validation errors. #640
- Oracle: Fixed crash when using Instant Client after initialization. #674

## 1.16.3 - 2025-08-24

### Changed

- Firebase: Added support for editing sub collections. 
- Firebase: Added support for multiple Firestore databases.
- Code Completion: Experimental LS now provides table/column context and CTE understanding.

### Fixed

- Trino: Fixed map, array, and row types displaying as "[object Object]" in query results. #670

## 1.16.2 - 2025-08-22

### Changed

- Firebase: Handles setting (undefined) for a value to make the key undefined.
- MongoDB: Handles setting (undefined) for a value to make the key undefined.

### Fixed

- Added groups to escaped identifier list.

## 1.16.1 - 2025-08-20

### Changed

- Result: Editor now auto formats and focuses when opened, as well as auto detecting language.
- Firebase: Will destructure data into keys where possible allowing specific key editing.
- Code Completion: Will use new experimental language server if enabled. 

### Fixed

- SQL Server: Fixed BIT columns incorrectly exported as 'true'/'false' instead of 1/0 in SQL Insert statements. #658

## 1.16.0 - 2025-08-19

### Changed

- Firebase: Added initial preview support for Firestore and Realtime (editing not supported yet, might be some bugs.) #295
- Syntax validation: Fixed semantic validation not working, enhanced grammar support, added fallback ANSI grammar.

## 1.15.0 - 2025-08-17

### Changed

- Parquet: Added support for parquet files. #177
- Avro: Added support for Avro files. 
- Redis: Added editing support (update, delete, insert), as well as editor logic for hash/sets. #39
- CSV and Excel: Underlying files will be watched for changes, and re-load the data if the underlying file changes.

### Fixed

- Tunnels: Will now better handle reconnecting, and if it fails, will close connections that were using them to avoid connections attempting to use closed tunnels.
- Notebooks: Fixed issue with canceling and connection pinning. #663

## 1.14.30 - 2025-08-14

### Changed

- Syntax validation: Experimental support for SQL syntax validation added (Postgres and Maria/MySQL initially).

### Fixed

- Postgres: Would not format data types correctly on initial table load in some cases. #107
- Excel: Was not filtering reserved words in sheet names. #659

## 1.14.29 - 2025-08-08

### Changed

- Results: VSCode editor now used in JSON/XML datatypes, and can be opened on any field using the open in editor icon (replaces old open in editor). #107
- Connection Pinning: Will now destroy a connection if keep alive statement fails. #578 #648

### Fixed

- Trino: Uses line numbers in errors to reduce highlighting when present.
- Export: Fixed issue with SQL Insert statement export. #655
- Inspector: Show correct data types in the JSON view.
- Inspector: Added proper editor to JSON and XML data types. #107

## 1.14.28 - 2025-08-07

### Changed

- Results: Support for data [formatting](https://dbcode.io/docs/data/formatters) completed.
- Inspector: Updated to use VSCode editor.

### Fixed

- DB2: Fixed issue with SSL connections. #652

## 1.14.26 - 2025-08-06

### Changed

- Results: Added support for data [formatting](https://dbcode.io/docs/data/formatters) (work in progress).
- Results: Selecting a full row and pressing delete/backspace will now delete the row, rather than clear the contents (cmd/ctrl+delete/backspace will delete partially selected row). 

### Fixed

- Dragging a table to a new window did not load the data. 
- Greenplum: Fixed introspection issue. #651
- Doris: Fixed introspection issue. #645
- Results: Fixed issue with sorting other columns, when primary key sorting setting was enabled.

## 1.14.25 - 2025-08-02

### Fixed

- Autocomplete: Fixed issue where it was not working for some databases. #643
- Redshift: Removed JSON method from introspection. #644

## 1.14.24 - 2025-08-01

### Changed

- Connection Pinning: Added support in notebooks, and for Postgres. #578
- Redshift: Added support for external tables (Spectrum). #613

### Fixed

- Postgres: Introspection does not get columns for partitioned tables (redundant).
- Postgres: Don't change schemas for non user based SQL execution. #507
- Oracle: Fixed syntax error being displayed rather than driver error in certain cases.

## 1.14.23 - 2025-07-30

### Changed

- Export/Share: Added support for tab delimiters in CSV export.

### Fixed

- Improved introspection performance for large schemas (1000+ schemas)

## 1.14.22 - 2025-07-28

### Fixed

- Explorer mapping columns to incorrect tables in some cases. #628
- IBM DB2: Added latest bindings. #636
- MySQL/MariaDB: Filtering for year was using date rather than number. #633
- Postgres: Updated to support AWS Aurora DSQL. #637
- Parameters: The data type dropdown was not always visible.

## 1.14.21 - 2025-07-24

### Changed

- Data: Transpose mode finalized. #554

### Fixed

- Oracle: executing of begin.. end; blocks fixed. #619

## 1.14.20 - 2025-07-21

### Fixed

- Notebooks: Restore cell height and chart width saved with output. #623
- SQL Parsing: Better handling of begin.. end; blocks. #619
- Supabase: Fixed issue when projects did not use branches. #624

## 1.14.19 - 2025-07-18

### Changed

- Data: Transpose mode improved, cmd/ctrl+t to toggle transpose mode, undo still needs work when switching modes. #554

## 1.14.18 - 2025-07-17

### Changed

- Data: Transpose mode improved, some issues with switching modes with pending edits still to be resolved. #554
- Inspector: Added form view with editing support, search and copy feature, and support for transposed results.
- Results: Simplified selection UX, allowing for duplicating partial rows.
- SQLite: Added support for an idle timeout. #615

### Fixed

- Added index as an escaped identifier. #620
- Results: Reduced row heights when a smaller font size is used.

## 1.14.17 - 2025-07-14

### Changed

- Data: Transpose icon added to allow transposing the data in the results grid (in preview, still working on it). #554
- SQL Server/Azure: System tables are now grouped into their own System Tables section in the explorer if present. 

### Fixed

- Autocomplete: Aliased tables across databases which did not support schemas were not being handled correctly.
- Connection Pinning: Added keep alive for SQL Server. #611

## 1.14.16 - 2025-07-10

### Changed

- ERD: Now part of the core features.
- Notebook Export: Now part of the core features.
- Export/Share: Last used theme is now remembered.

### Fixed

- MCP: Autostart was prompting to sign in/activate, even when already signed in. #610
- Results: Refreshing table data with schema changes was not reflecting updated schema (eg new columns not being shown).
- Notebook Export: Fixed issue with formatting of tables.

## 1.14.15 - 2025-07-03

### Changed

- ERD: Added option to change the connecting line style, and remember the choice.
- API: Updated connections will run change detection and re connect if details like port, password, etc change. #568

### Fixed

- Postgres: Fixed issue with introspection not getting default values.
- Postgres: Fixed issue with introspection not getting foreign key columns.
- Yugabyte: Fixed introspection issue. #591
- Editor: Fixed parsing create package statements.

## 1.14.14 - 2025-06-29

### Changed

- Export: Remember CSV settings for the next export. #599
- ERD: Will remember the position of tables if they are re arranged.

### Fixed

- MCP: Autostart was not always working.
- ERD: Improved cardinality display.

## 1.14.13 - 2025-06-24

### Changed

- Editor: Connections are now pinned to the editor for re use. Supporting temp tables, and other temporary objects/commands. (SQL Server only to start with). #578 
- SQLite: Added memory option for creating a memory only database. #595

### Fixed

- Offline license display in the account section now, including ability to remove the license.
- Using an offline license is only possible now when not being signed into an account.

## 1.14.12 - 2025-06-23

### Changed

- Setting: Added a setting (useExecuteCodeLens) to control if the execute code lens is shown in the editor. #358 #586
- DuckDB: Updated driver to 1.3.1. #592
- ERD: Any open diagrams will automatically update on changes to related schema/database. #383
- ERD: Hovering over a table will show its relationships.
- ERD: Added option to filter the columns displayed in the diagram to only show key columns or just table names.

### Fixed

- DBCode icon was not showing if the panel display was set to show icons only. 
- StarRocks: Fixed issue with introspection. #585
- SQLite: Fixed sqlean extension not being loaded correctly on windows. #593
- Results: Improved web page export, added maximize button.

## 1.14.11 - 2025-06-18

### Changed

- ERD: Supports keyword search, clicking a table to highlight relations, cardinality shown on connections, (sharing a work in progress). #329
- Connection Import: You can now import connections from Azure Data Studio, pgAdmin or CSV files. #494
- Autocomplete: Will now offer join syntax when adding joins. #204
- API: Added an API for other extensions to use. #568
- Export: Added option to suppress quotes in csv export. #589

### Fixed

- Bigquery: Not filtering columns in the explorer for external tables. #580
- Notebook: Fix export not rendering charts. #206
- Parser/Autocomplete: Improved more syntax understanding.
- MCP: Added required to parameter descriptions where appropriate. #581
- Postgres: Fixed datatype issue.. #514 #491

## 1.14.10 - 2025-06-13

### Changed

- Notebook: Export now supports file uploads for images, videos etc, as well as compressing document content.

## 1.14.9 - 2025-06-13

### Changed

- Notebook: Export completed. #206
- Sharing: Support for custom S3 compatible bucket/custom domain name. #207
- Export / Sharing: Web Page option added allowing to export functional results grid. 

## 1.14.7 - 2025-06-11

### Changed

- Notebook: Export UI improved, preview of HTML export in palce, results and charts not hydrated yet. #206
- Results: Re worked the share panel to include export, and allow custom delimiter for CSV. #547
- DuckDB: Updated driver to 1.30. #573
- Oracle: Capturing dbms_output.put_line statements to output tab. #574

### Fixed

- Parameters: Incorrectly picking up parameters in some quoted strings. #575

## 1.14.6 - 2025-06-09

### Changed

- Setting: Wrap Cell Text: Control if cell text should be wrapped by default. #565
- Results: Right click a column heading to select to wrap/unwrap text. #565

### Fixed

- Trino: Used jdbc schema where possible. #571
- MCP Server: Made query string auth more reliable in Cursor. #567
- SQLite: Fixed explain plan execution. #570
- Oracle: Introspection error. #543
- Notebook Export: Fixed PDF formatting for tables and code blocks, enabled PDF encryption. #206

## 1.14.5 - 2025-06-06

### Changed

- Results: Added option to count all rows when red row count is shown. #509
- SQLite: Added sqlite-js and sqlean extensions.
- Editor: If you use the keyboard shortcut, or execute icon without the cursor in an active statement, you will be prompted to confirm executing the whole document. 

## 1.14.1 - 2025-06-05

### Changed

- Import: Auto match columns based on name. #555

### Fixed

- SQL Server: Windows Authentication was broken after version 1.13.17. #563

## 1.14.0 - 2025-06-04

### Changed

- Azure Synapse: Added support for Synapse. #544
- Explorer: Added right click options to create, drop and rename schemas where applicable.
- Colors: Added dbcode.activeStatementBackground and dbcode.activeStatementBackground. #542

### Fixed

- Postgres: Re worked detection of support for using internal PG functions in introspection. #548
- Clickhouse: Decode map data types #562 

## 1.13.18 - 2025-06-03

### Changed

- Query Parameters: Support reuse of parameters.. eg &actorId||1||number can be re used in the same query as just &actorId

### Fixed

- Postgres: Introspection was failing on 9.3 #551
- SQL Server: Support Microsoft Fabric SQL Servers. #382
- Query Parameters: Fixed dates with time in them. 
- Results: Removed contains and other non support filter types on UUID columns.

## 1.13.17 - 2025-05-27

### Fixed

- Clickhouse: Re working this to pick up the standard ones as a fallback. #538
- SQL Server: Introspection performance improvements. #425
- SQL: Various engines need backslash \ escaped in string literals. #540

## 1.13.16 - 2025-05-27

### Fixed

- Supabase: Was not correctly switching projects for db account creation. #536
- Clickhouse: Catch a few more non standard SQL statements that need to run through the command path. #538
- Redis: Show empty keyspace is none are found. #535

## 1.13.14 - 2025-05-24

### Fixed

- Postgres: Was not handling search path's with escape characters "\$user". #537
- Notebooks: Export was incorrectly ordering code blocks. #206
- Notebooks: Not always restoring output in some cases when output was saved with the notebook. 

## 1.13.13 - 2025-05-22

### Changed

- Accounts: Added support for offline/air gapped licenses [More](https://dbcode.io/docs/accounts/offline-license). #486

### Fixed

- BigQuery: Was not handling structs (the driver internally calls them record's as it turns out). #533

## 1.13.12 - 2025-05-21

### Fixed

- Oracle: Introspection was hanging on some versions. #160
- Snowflake: Fixed issue with manual authentication. 
- Redshift: Fixed issue moving across schemas. #493
- Notebook: Export code blocks now style correctly. #206

## 1.13.11 - 2025-05-20

### Changed

- Notebook: Export now supports PDF. #206

### Fixed

- SQL: Added from as a reserved word. #531
- Postgres: Fixed compatibility with 9.2 #530

## 1.13.10 - 2025-05-19

### Changed

- Snowflake: Added support for security role in the connection. #271

### Fixed

- Stored Procedures: Were not editable. #525
- Clickhouse: Support for passing format null to ignore results, fixing more statements with non standard result returns. #526
- Definition Provider: Handle database.schema notation, also handle quoted identifiers. #528
- Redis: Fixed opening All Keys. #522

## 1.13.9 - 2025-05-19

### Fixed

- Excel: Will now ignore type conversion errors, and make cell null #521
- Postgres: Don't use information_schema to get tables/views, it was filtering out tables the user did not have permissions for. #512

## 1.13.8 - 2025-05-18

### Changed

- Notebook: Export feature has been added in preview, cannot save pdf/publish yet, chart rendering is still a work in progress. #206
- Favorites: Add items from the DB Explorer, files and text to save items as favorites in the current workspace.

### Fixed

- Clickhouse: Delete and insert queries were failing. #518
- Cloud providers: Fixed issue with expanding some providers. #517

## 1.13.5 - 2025-05-15

### Changed

- SQL Server: Included support for SQL Server 2012 and above. #487

### Fixed

- Oracle: 12.1 support fixed, also fixed an error with primary key mapping. #160, #505 #499
- Output tab: Was too big in notebook output. #513

## 1.13.3 - 2025-05-15

### Changed

- DB Explorer: Is now decoupled from connections, should be faster, and be more explicit about when connections are connecting/refreshing.

### Fixed

- SQLite: Better detection of when to use raw method. #511
- Results: Inserts cross schema were not reflecting the correct schema. #510

## 1.13.2 - 2025-05-13

### Changed

- New schema storage model.
- Clickhouse: Now has a request timeout setting in the configuration. #508

### Fixed

- Oracle: Changed compatibility to 12.1.0
- Explorer in some cases could miss map columns to a table.

## 1.13.1 - 2025-05-13

### Changed

- Cassandra: Moved to new introspection model.
- Mongo: Moved to new introspection model.
- Files associated to connections will be remembered per workspace. #412
- Removed the @dbcode Chat Participant in favor of copilot tools and providing context.
- Setting: Workspace Connection: You can set a workspaces default connection, it will be stored in settings and used in quick open, and Copilot Tools. #237
- Copilot/MCP: Added a tool that will get the default connection that if configured for a workspace.

### Fixed

- Oracle: Getting support for 12c sorted. #160
- Right click opening files in windows was incorrectly setting file path.

## 1.13.0 - 2025-05-11

### Changed

- Trino: Preview support added. #172
- DuckDB: Supports using a memory only database. #501

### Fixed

- Definition on hover will match schemas regardless of case. #488
- Clickhouse: Datatypes are better supported. #462 #463
- Create Database: Was not working in the context menu.

## 1.12.7 - 2025-05-09

### Changed

- Oracle: Moved to new introspection model.

### Fixed

- Oracle: Fixed byte sequence error. #477 #456 
- Oracle: Use version rather than version_full. #160 
- Fixed: Sample database no longer includes extension version in the path. #498

## 1.12.6 - 2025-05-09

### Changed

- Tab Reuse: Changed to follow VSCode enabled limit and limit value, will recycle only if limit editable and tab limit reached. 
- Output tab: Shows the execution history and output statements for Databases that support them (SQL Server, Postgres).
- Allow air gapped computers to provide required packages manually. #486

### Fixed

- Clickhouse: Support describe statements

## 1.12.5 - 2025-05-07

### Changed

- Accounts: Added a refresh to the account section to refresh information and not require a logout/in.

### Fixed

- Autocomplete: Fixed issue with alias not always being matched. #484
- CockroachDB: Error with cluster id caused by SSL configuration in #445
- Tab Reuse: if workbench.list.openMode is set to doubleClick tabs wont be re used, since no way to track the double click, and without it only one tab can be opened.

## 1.12.4 - 2025-05-05

### Fixed

- Postgres: Was not handling infinity/-infinity dates. #482
- Quick Script: Was not setting connection on the new file. #349
- Open new file: Was not working when executed from the command pallet instead of the tree. #483

## 1.12.3 - 2025-05-02

### Changed

- SSL: Configurations that are discovered now use the OS ssh command. #445
- Drop items from the explorer onto the tree to script them. #348

## 1.12.2 - 2025-04-30

### Changed

- Quick Script: Select, Insert, Update, Delete scripts can be generated from the context menu of items like tables, views. #349
- Item Filter: Now supports SQL like and not like like filter values eg: not like pg_temp%. #461

### Fixed 

- Postgres: Introspection bug. #416

## 1.12.1 - 2025-04-29

### Changed

- External Tables: Now listed in their own section. #472 
- Tunnels: Added host and port connection test.
- DB2: Out of preview #82

### Fixed

- Connection Add/Edit: Disabled connection test if a tunnel was used. 
- Azure: Better support for Synapse databases. #471

## 1.12.0 - 2025-04-26

### Changed

- Microsoft Dataverse (Power platform): Added support. #458
- RisingWave: Added Support. #465

### Fixed

- Snowflake: Handle an empty error. #448
- Azure: Better support for SQL Server variants that don't support system_columns. #460

## 1.11.12 - 2025-04-24

### Changed

- Reuse tabs when opening tables and views. Follows VSCode reuse based on single or double click. #211
- Connection Add/Edit: Added DNS and Port connection test. 

## 1.11.11 - 2025-04-24

### Changed

- Tunnels: Added support for ProxyCommand in ssh.config. #445
- Tunnels: Fixed auth methods. #257

### Fixed

- Snowflake: Handle an empty error. #448

## 1.11.10 - 2025-04-23

### Fixed

- Race condition on first time initialization. #457

## 1.11.9 - 2025-04-22

### Fixed

- Connection Add/Edit: Fixed responsive issues on small screens. #447
- Turso: Removed user_version statement. #446
- Escaped more SQL Keywords. #444
- FileStore: Added logging to filestore operations. #440 #425
- Clickhouse: Enabled request/response compression. #111
- Postgres: Handle switching to schemas that need escaping. #439

## 1.11.8 - 2025-04-14

### Changed

- Setting: Wrap Tabs. Controls if tabs are wrapped or scrolled (default) when there are more than can be displayed.

### Fixed

- Large Schema Performance: Much improved. #425 #378
- Table Editing: Don't quote the default value. #437

## 1.11.6 - 2025-04-12

### Fixed

- Improved filter icon showing toggled state, and key column data type icons when toggling filter.
- SQL statements not being added to the tabs. #418
- Improved simplified Chinese translation. #427
- Better handling of databases with no access for configured authentication. #421
- Snowflake: Fixed introspection issue. #422

## 1.11.5 - 2025-04-11

### Changed

- Passwords: Expose the config key values as environment variables to the password command. #428

### Fixed

- Results: Adding rows would not work with null values. #430

## 1.11.4 - 2025-04-09

### Changed

- SSH Tunnel: Prevent auto close if no active connections.

### Fixed

- Results: Allow tabs to wrap. #418
- Results: Reduced size of quick search to allow more tab space, added visual tab separators.
- Quick Open: Remembers last used connection, shows path, shows all items once inside a connection level and user starts typing. #237
- SQL Server: Updated databases to show when the user account does not have access. #421
- Snowflake: Fixed introspection issue. #422

## 1.11.2 - 2025-04-09

### Changed

- Welcome Panel: Re designed.
- Connection: Re designed the add and edit screens.
- Tunnel: Re designed the add and edit screens.

### Fixed

- Editor: Looses focus when executing statements. #420

## 1.11.1 - 2025-04-07

### Changed

- Quick Open: Open tables, views, stored procs and other entities that can be clicked on in the explorer via the keyboard shortcut ctrl+windows+o (Mac: cltr+cmd+o). #237
- New Connection: Revised layout, added search feature.
- DB Explorer: Added column names to the index description.
- Results: Esc key will now close relationship sub results in reverse order to how they were opened.

### Fixed

- Passwords: When generated by a command, the output is now trimmed to remove whitespace characters. #415
- SQL: Don't treat numbers with leading 0's as strings. #409
- Results: Fixed horizontal scrolling with the wheel when not full rows. 

## 1.11.0 - 2025-04-04

### Changed

- ClickHouse: Preview support released. #111

### Fixed

- Zero Config: Handle drive paths on windows correctly. #408
- SQL Server: Detect unicode characters before N quoting. #409
- DB Explorer: Don't fetch databases if we already have them on another connection. #405
- Timescale: Filtered out internal timescale schema. #378
- Postgres: Improved types discovered on introspection. #378

## 1.10.7 - 2025-04-03

### Fixed

- Postgres: Inherited tables now show in the table list. #406
- Postgres: Databases sizes are now fetched in the background. #405
- Postgres: Improved introspection speed on foreign keys. #378
- Trae: Fixed loading in TRAE VSCode fork. #404
- Results: Fixed theme color mapping in the inspector. #341
- Notebooks: Failed to save outputs when results still executing. #381

## 1.10.6 - 2025-04-02

### Changed

- Results: Added an Inspector to the right hand tools. #341
- Results: Removed Filters from the right hand tools.
- Results: Filter or exclude selected values via context menu. #401
- Setting: Result Location. Control where results are shown (panel, beside editor, below). #77

### Fixed

- Azure: Insufficient permissions to system views/columns. #361

## 1.10.4 - 2025-03-30

### Changed

- Notebook: Cells can be now be locked to specific connections, different to the other cells in the noteboook. #308
- DB Picker: Added path details, back button, made sticky while loading.

### Fixed
 
- Notebook: Failed to render in some cases.

## 1.10.3 - 2025-03-28

### Fixed

- Relationships: Browsing across relationships now work correctly with binary foreign key fields.
- SQL: Added more keywords to the escape list for identifiers. #385
- Results: Insert file on binary field only shows when editing the cell.
- Postgres: Performance regression with large number of schemas. #378

## 1.10.2 - 2025-03-28

### Fixed

- Reduced bundle size, increased loading performance slightly.
- Postgres: Regression on data type handling. #396 #397
- package.json: Updated configuration schema. #395

## 1.10.0 - 2025-03-27

### Changed

- Greenplum: Added support for Greenplum. #392
- Postgres: Moved to new introspection model, improves performance, added support for table partitions and row level security. #278 #165 #378
- Postgres: Support versions 9.2 and above.

### Fixed

- Inline completion: Fixed cross database not suggesting columns in select again. #157
- MongoDB: Was not working with the advanced filter.
- MongoDB: Fixed mixed datatype. #393

## 1.9.5 - 2025-03-26

### Changed

- Added toolbar icon to open current SQL in the editor (including applied filters/sorting).
- Added separators to the toolbar for better visual separation.

### Fixed

- Advanced Filter: Use equals and not equals symbols, rather than words.
- Editor: Insert statement parameters are now highlighted if the cursor is in a value. #352
- Autocomplete: Was not working with escaped identifiers in dot notation. #391
- .vscode folder: Wont be created unless connections are stored in the workspace. #391

## 1.9.4 - 2025-03-25

### Changed

- Advanced Filter: Tables now have an advanced filter icon in the toolbar, which exposes a SQL "like" interface for filtering.
- Column Filters: now support multiple conditions.
- Column Filters: now supports is blank/null. #388
- Column Filters: now has specific apply/reset buttons.

### Fixed

- SQL: Escape all SQL identifiers to cover any keywords, rather than just non alpha strings. #385
- Azure: Store the last successful tenant ID with the connection. #327
- Azure: Fixed token expiry issues. #324
- Supabase: Fixed cloud provider to use session pooler rather than direct connection. #386

## 1.9.3 - 2025-03-24

### Fixed

- SQL Server: Table creation/editing was not picking up length on fields with max value support. #377
- Zero Config: When a sqlite connection was configured in .env and in the root folder it errored. #380
- Postgres: Prepend the schema to the search path, rather than replace it. #384

## 1.9.2 - 2025-03-16

### Changed

- MCP: Added MCP Server. #374
- Copilot: Added Copilot tools. #373

### Fixed

- Cloudflare: Added support for using Account API Tokens.
- Copilot Chat: Removed disambiguation. #373
- Copilot inline chat: Fixed copy prompting to provide schema, disabled it from asking multiple times. #373

## 1.9.0 - 2025-03-13

### Changed

- Connections: Added more color options. #245
- Connections: Added read only option to connections where supported by the driver. #183
- Connections: Added role option to enable permissions for statement execution. #183
- SingleStore: Added support for SingleStore. #369
- Settings: New settings to configure connection role permissions.
- Settings: Removed warn before pre apply on procedure editing (replaced with role support).
- CSV: Now supports specifying the delimiter, quote, escape characters and header row. #367

## 1.8.4 - 2025-03-13

### Changed

- Import: First release, functions, some rough UX/UI edges. #53

## 1.8.3 - 2025-03-11

### Changed

- Setting: Result font size. #356
- Keybindings: cmd+enter and windows+enter for pc are now the command bindings for executing a sql statement in the editor, or applying changes to objects like triggers, procs, etc. #304
- Excel and CSV Support: Warning about DML statements (update, insert, delete) not being applied to the file system for now.

### Fixed

- Editor: Insert statement values were not being highlighted correctly when in parenthesis. #352
- Keybindings: The keybindings for executing a sql statement in the editor, or applying changes to objects like triggers, procs, etc.
- Keybindings: The ctrl+d keybinding was breaking the terminal ctrl+d keybinding.
- Zero Config: Don't discover file formats (Excel, CSV, etc) on the initial load. #359

## 1.8.2 - 2025-03-09

### Changed

- Editor: If the cursor is in a insert statement column, the corresponding value will be highlighted. #352
- SQLite/D1/LibSQL: Moved to new introspection model, added triggers support. #355
- Results: Open in editor icon only shows when editing a cell, option to open editor added to the context menu when right clicking on a cell. #357

### Fixed

- Hover: Bug in JSON to MD library. #350
- DuckDB: Added struct and map types. #351
- MariaDB: If MySQL is selected but database is Maria, will switch to MariaDB silently. #354
- Inline completion: Fixed cross database not suggesting columns in select. #157 

## 1.8.1 - 2025-03-06

### Changed

- Excel and CSV Support: Support for opening .xlsx and .csv files as databases to query (preview). #263

### Fixed

- SQLite: Fixed SQL generation when only an offset was used, without a limit. #335
- Redis: Username defaults to default as the default.
- HTTP: Added support for the vscode proxy setting to network requests, as well as the https_proxy enviroment variable. #326


## 1.8.0 - 2025-03-05

### Changed

- Inline Completion: Will now suggest databases when appropriate, and supports dotted notation for databases, eg database.schema.table. #157 
- When VSCode is restarted only connections for any open files will be re created. #328
- Explorer: Support multiple selections for truncating and dropping tables.. be careful! #344
- Explorer: Added refresh to the database context menu. #343
- Explorer: Added option to copy item name to the clipboard.
- StarRocks: Added support for StarRocks. #340
- Doris: Added support for Apache Doris. #199 #267
- Setting: Added setting for pagination size to control rows per page (auto or 10, 20, 50, 100, 200, 500). #342

### Fixed

- SQL Server: Added system views to introspection. #336
- DuckDB: Fixed array fields reporting unknown type. #346

## 1.7.4 - 2025-03-03

### Changed

- Hover: Layout has changed, now includes a icon to open the item where applicable (eg, table, view, materialized view, procedure, function).

### Fixed

- Hover: Now works with dotted and escaped identifiers. #333
- Hover: Now works with materialized views.
- Go to Definition: Works with dotted and escaped identifiers. #333

## 1.7.3 - 2025-02-28

### Changed

- Added a go to definition link on tables, views and materialized Views (ctrl/cmd + click or f12 when hovering a table, view or materialized view in a query). #333
- Connections: Added common default socket paths, and changed it to a text input since VS Code prevents selecting locked files.

### Fixed

- Editing a value to the default did not correctly save the change. #331 #299
- Postgres: Adding vector datatype. #330
- Chart: Tooltips were not showing on the chart, right clicking caused the chart to disappear. #30

## 1.7.1 - 2025-02-27

### Changed

- Entity Relationship Diagrams will now only show the filtered tables if a filter is applied in the explorer. #322

### Fixed

- SQL Server: Fix introspection issue on servers with case sensitive collation. #318
- Export: SQL Insert statements now include the schema if applicable. #321
- MySQL/MariaDB: Fixed issue with editing triggers. 
- MySQL/MariaDB: Fixed issue with socket connections.
- Postgres: Fixed issue with current_schema returning a schema that does not exist.

## 1.7.0 - 2025-02-24

### Changed

- Redis: Preview support for Redis, browsing works, not much else at the moment. #39
- Added item to the header context menu of results to clear one or all column filters. #315

### Fixed

- UUID icon rendering issue when it was a primary key in the ERD.
- A single column will start no wider than 1/3 rendering space for the results. #314
- Disconnecting a connection was not correctly showing it disconnected in the explorer. #222

## 1.6.22 - 2025-02-20

### Fixed

- MariaDB: Added support for 10.0 #306
- MongoDB: Sorted collections and views in the schema, fixed queries that return single values. #276

## 1.6.21 - 2025-02-20

### Fixed

- AI: Added comment to the context provided to the AI model.
- Query Parameters: No longer trigger for % unless followed by ( or { #309
- SQL Server: Fixed issue with default cschema returning null. #291

## 1.6.20 - 2025-02-18

### Fixed

- MySQL/MariaDB: Added binary data type. #305
- Added debug command to output additional debugging.
- MongoDB: Improved connection performance, filtering, data type detection. #276


## 1.6.19 - 2025-02-17

### Fixed

- Prevent saving a connection in a workspace, when one is not open. #301
- MongoDB: Fixed issue with refreshing the results.

## 1.6.18 - 2025-02-16

### Fixed

- Cassandra: Added tunnel option to the config.
- Changed to a filestore for introspection cache, and mapped formats to a version. #291
- SQL Server: Show if a database is offline. #296

## 1.6.17 - 2025-02-14

### Fixed

- DuckDB: Date filters in results not working correctly. #290
- Notebooks: Copied cells broke the notebook render. #293

## 1.6.16 - 2025-02-12

### Changed

- Added auto refresh option to results.
- Added option to script data changes, rather than applying them.

### Fixed

- MSSQL: Fixed issue with introspection when user only had read only access. #280
- Notebook: Prevent keyboard events from propagating to the notebook. #281


## 1.6.15 - 2025-02-11

### Fixed

- MSSQL: Fixed issue with introspection when user only had read only access. #280
- DuckDB: Added support for enums.
- Notebook: Prevent keyboard events from propagating to the notebook. #281

## 1.6.14 - 2025-02-11

### Changed

- Improved refresh feature and tab naming for SQL statements, including better handling of multiple result sets. #197
- Notebooks: Query parameters values are now shared across cells, and persisted on save. #262
- DuckDB: File search path set to the folder of the database file, to enable relative paths in load commands.
- DuckDB: Changed to new DuckDB supported driver, upgraded to new introspection model.

### Fixed

- Cassandra: Added support for multiple statements in a single string.
- MongoDB: Don't require a port when connecting via mongodb+srv:// #276
- MongoDB: A new script file will contain example commands and link to the quick reference. #276
- Notebooks: Scrolling is now captured when scrolling the results grid, within in a scrollable notebook.

## 1.6.13 - 2025-02-06

### Changed

- Setting: Notebook max tabs now controls the number of tabs per output cell in a notebook. #270
- Changing the max tabs setting to 0 will remove the output tabs from the ui. #270
- Tabs now shrink properly when there are more than can be displayed on the tab bar. #270
- Tab icon changes to pin on hover indicating tabs can be pinned. #270

### Fixed

- Postgres: Fixed issue with query parameters picking up Postgres replacement values. #262

## 1.6.12 - 2025-02-05

### Changed

- Added support for executing a command to get the password for a connection. #269

### Fixed

- MySQL/MariaDB: Changed introspection to not use information_schema for procs. #273 #265
- Added more checks for connections with configuration issues (invalid drivers). #231
- Added a configuration option to debug tunnels. #257
- Notebooks: Fixed a bug with saving outputs when output id's started with a number. #272

## 1.6.11 - 2025-02-05

### Changed

- Notebook tabs have been restored. #270
- File based drivers (SQLite, DuckDB, etc) now store the path as a relative path when the config is saved in a work space. #268
- File based drivers (SQLite, DuckDB, etc) can use ${workspaceFolder} in the path. #268

## 1.6.10 - 2025-02-04

### Changed

- Query Parameters are now supported. #262
- Keybinding on Mac for executing a statement has been changed to ctrl+enter (was cmd+enter), consistent in both notebooks and editor now.

### Fixed

- Error highlighting was not working with the active range.
- Tables starting with an underscore where not editable when opened.
- Cassandra tables would not load as it did not support Order By or Offset.
- When using a row limited table, could not remove a second column filter.
- When adding a row to a row limited table, you could not scroll/page to get more records without saving the pending row change.

## 1.6.9 - 2025-01-31

### Changed

- Notebooks: Saved output can now be restored. #44

### Fixed

- Notebooks: Background color was not being applied. #260
- Cassandra: Was forcing a username. #261

## 1.6.8 - 2025-01-30

### Changed

- Notebooks: Tabs have been removed from output. #247
- Notebooks: The option to save output in a notebook has been added (under active development). #44

### Fixed

- Range highlighting better handling new lines after semicolons
- MySQL/MariaDB: Fixed issue with unicode enum values.
- CockroachDB: Fixed issues with default database and introspection differences with Postgres. #258
- Tunnels: Fixed issue with private keys without passwords prompting for passwords. #257

## 1.6.7 - 2025-01-28

### Changed

- DB Explorer context menu now has filtering for any set of items (tables, views, etc). This replaces the previous filtering of databases and schemas configured per connection. #115

### Fixed

- Exports no longer includes the row number column.
- CockroachDB: Fixed error when trying to connect to local instance, and a typo. #253

## 1.6.6 - 2025-01-28

### Changed

- If a table has more rows than rowsToLoad setting (default 100) filtering, paging and scrolling will fetch rows from the database as needed. #170
- Added warning if refreshing results with unsaved changes.
- Setting: Removed maxRowsToFetch
- Setting: Added rowsToLoad (default 100). Controls number of initial rows loaded when opening a table or view. #170

### Fixed

- Exporting insert statements will use the tables name (if present). #250

## 1.6.5 - 2025-01-26

### Changed

- When results are returned that hit the max row limit, sorting will now re request the data from the server. #170
- SQLite: Added support for loading extensions, currently only sqlite-vec. #249
- Notebooks: Changed file format to YAML for better Git readability.

### Fixed

- SQLite: Added real mapping (changed float to be the alias). #246
- Result column filters were not working for date columns correctly.

## 1.6.4 - 2025-01-25

### Changed

- Moved to perpetual license model.
- Setting: Order By Primary Key: Will order by the primary key if present when opening a table. #220
- Notebook: The connection is now persisted in the notebook file, and the notebook will show an error if the connection cannot be found on re opening the file. #44

## 1.6.3 - 2025-01-22

### Changed

- SQL files now show the statement boundaries in the editor. By default the execute icon/keybinding will execute the statement in the boundary. #143

### Fixed

- DBCode panel now aware of changes to pagination setting.

## 1.6.2 - 2025-01-22

### Changed

- Settings: Added a setting to enable pagination in the results, along with icon to turn it on per result set (bottom right of the result table).
- BigQuery: Metadata from the executions (Cache hit, bytes processed) are now shown in the status bar. #159
- Removed Apply Changes button from the status bar, save icon is still in the toolbar, keyboard shortcut was added.
- Fixed result editing of boolean fields to use the checkbox, and handle null values for boolean fields correctly.
- Added cmd/ctrl+n to add a new row in the results. #228
- Added cmd+delete ctrl+backspace to delete rows in the results. #228
- Added cmd/ctrl+d to duplicate rows in the results. #228
- Added a filter option to tables, preview of the functionality to replace schema/database filter. #115

### Fixed

- Applying a value to a selection of cells was not appling to all the cells in the selection.

## 1.6.1 - 2025-01-17

### Changed

- Added support for materialized views (Postgres and BigQuery). #214
- Added cmd/ctrl+r to refresh the results (if enabled). #250
- BigQuery: Added support for editing functions, ADC authentication. #159

### Fixed

- Fixed a bug when the file system could not be read. #218
- Show correct icons when opening views and materialized views. 

## 1.6.0 - 2025-01-17

### Changed

- Added BigQuery support (in Beta). #159
- Added cmd/ctrl+s to save all changes in the grid. #215
- Added the connection color to tab icons where applicable. #72

### Fixed

- Result saving was being incorrectly enabled if a single change was made, and then another change made which resulted in the original value. #210
- Undo/Redo keyboard shortcuts when multiple result tabs were visible in the DBCode panel where applying to all result tabs.

## 1.5.12 - 2025-01-13

### Changed

- Added support for storing connections in the workspace. #200
- Added right click context menu to folders to recursively discover connections.

### Fixed

- Postgres: Version detection has been improved to handle cases like 12.6dbup. #201

## 1.5.11 - 2025-01-11

### Changed

- Added a row number column to the results, which also now provides row selection interface like a spreadsheet (ctrl/cmd and shift support for ranges). #138

### Fixed

- Context menu on editable results was missing add and duplicate row option.

## 1.5.10 - 2025-01-09

### Changed

- Added right click open in DBCode option for .sqlite and .sqlite3 files. #171
- Added ability to resize the grid in the notebook. #191

### Fixed

- Changed Chinese translation for Save. #192
- Fixed connection form elements from not showing their translations. #192
- Postgres: Fixed array data types. #167

## 1.5.9 - 2025-01-06

### Changed

- Added a new command to the database context menu to execute SQL files on a database. #162
- Reduced logo size in activity bar.

### Fixed

- Fixed error with hovering a procedure name in the editor that does not have parameters. #184
- Postgres: Added the pseudo types to introspection. #163 
- Postgres: Added support for composite types. #164

## 1.5.8 - 2024-12-18

### Changed

- Added Entity Relationship Diagram option to the context menu of individual tables, filters the initial display to that table and it's related tables. #134

### Fixed

- Revised URL handling for file paths on auto discovery. #152 #156
- ERD was not loading when a column type was not matched to a type from the schema. #153

## 1.5.7 - 2024-12-17

### Fixed

- Snowflake now supports Key Pair Auth  #113
- CoPilot will now quote identifiers in case sensitive dialects #154

## 1.5.6 - 2024-12-17

### Changed

- Snowflake supports full introspection, and procedures are now supported.

### Fixed

- Handle urls that cannot be parsed in autodisovery and manual discovery. #152

## 1.5.5 - 2024-12-14

### Changed

- Updated Snowflake connections to support SSO, Warehouse, and Secondary Roles. #113
- Updated Redshift to the new introspection model. #146

## 1.5.4 - 2024-12-12

### Changed

- Updated MySQL/MariaDB to new introspection model. #145 #132 #122

## 1.5.3 - 2024-12-12

### Fixed

- MySQL/Maria null dates (0000-00-00) were causing a results not to render. #137
- Notebook results windows were incorrectly sized. #144

## 1.5.2 - 2024-12-10

- Added preview support for IBM DB2
- Added a completion item to include all fields in a table when typing table.* 

### Fixed

- Result columns are now resized sooner to avoid the flash of resizing on initial loading.
- Result columns can now be dragged as wide as needed. 

## 1.5.1 - 2024-12-07

### Changed

- Added support for MotherDuck. #136

### Fixed

- Fixed Snowflake schema to default to public.

## 1.4.17 - 2024-12-07

### Changed

- Preview of Snowflake support. #113

## 1.4.15 - 2024-12-06

### Changed

- Added a setting to control the date/time format. #85
- Added a setting to control if dates should be shown in your computers local time, or UTC when timezone information is present. #85
- Changed Postgres supported version to 9.5 or higher. #129

### Fixed

- Maria text fields were showing as binary.
- Postgres introspection error on version 9.5 through 10. #129

## 1.4.14 - 2024-12-04

### Changed

- Datetime columns with timezone information now show in the local time. #85
- Datetime columns now display in the locale/region format of the computer. #85
- Editing a datetime column will highlight the cell in red if the value does not parse.
- Datetime columns that are edited are converted to ISO format when sent to the database. 

### Fixed

- Tab did not set the cell value when editing data and the cell contained a drop down.

## 1.4.13 - 2024-12-02

- Keybinding to show DB Explorer does not break find next (cmd/ctrl+d). #121
- Executing tabs can be closed, will prompt to cancel execution. #125
- Potential fix for Postgres queries not returning. #125
- Bit fields handled correctly in the data editor.

## 1.4.12 - 2024-11-22

### Fixed

- SQL Server was not handling UTF strings correctly in data changes.
- Checkbox removed from the table editor.

## 1.4.11 - 2024-11-21

### Changed

- Moved create database context menu item to the Connection in the DB Explorer.
- Added context menu item to add a connection to a group.

### Fixed

- Connection error with MariaDB 10.5 through 10.6.10.
- Added OUTPUT clause to procedure parameters.

## 1.4.10 - 2024-11-19

### Changed

- Added a fallback autocomplete to use when parser cannot parse the SQL.

## 1.4.9 - 2024-11-17

### Changed

- Prevented autocomplete from suggesting a lot of syntax, single character tokens.

### Fixed

- Tables with foreign keys across schemas would not open correctly in the grid detail feature.
- Tables with foreign keys to tables in other schemas which the user did not have access to caused an error. #118
- Change MongoDB to use direct connection when not using SVR protocol. #119

## 1.4.8 - 2024-11-14

### Changed

- Added cmd+d,cmd+b and ctrl+d,ctrl+b hotkeys to show the DB Explorer. #106
- Improved autocomplete suggestions, including support for update, and common table expressions.
- Added autocomplete support for EXEC procedure statements.
- Autocomplete will work if statements are not seperated by a semi-colon. #46

## 1.4.7 - 2024-11-11

### Changed

- Added cmd+f and ctrl+f hotkeys to search the grid. #106
- Added support for JOIN, GROUP BY, HAVING, and ORDER BY to autocomplete. #59

### Fixed

- Azure Entra ID authentication was not refreshing the token.

## 1.4.6 - 2024-11-10

### Changed

- Diagrams now show the primary key icon as highlighted.
- Diagrams can now be saved as PDFs or PNGs. #38

## 1.4.4 - 2024-11-08

### Fixed

- Postgres better detection of users access to databases when connecting. #105
- Postgres errors not being raised when unable to connect to the server.

## 1.4.3 - 2024-11-08

### Changed

- Binary cells can now have files loaded directly into them when editable. #104
- More values are present in the Set Value menu for editable cells. #76

## 1.4.1 - 2024-11-07

### Fixed

- SSH Config that failed parsing would cause the extension to crash.
- Creating tables with single primary key column is now inlined in the DDL.
- LibSQL was not showing the table structure for empty tables.
- Creating tables in Cassandra with dual primary keys was producing invalid DDL.
- Creating tables in Oracle with identity columns and single primary keys was producing invalid DDL.

## 1.4.0 - 2024-11-07

### Changed

- Added Cassandra as a NoSQL database. #83
- Added DuckDB as a SQL database. #106

### Fixed

- Fixed introspection query for MySQL 8 that was breaking the SQL parser in MySQL. #100
- Boolean field editing caused an error. #102

## 1.3.18 - 2024-11-01

### Fixed

- SQL Server tables were not editable. #93
- MariaDB 10.4 and below connections did not work if the driver was set to MySQL. #86


## 1.3.17 - 2024-10-31

### Fixed

- Parser error when loading tables from DB Explorer. #90

## 1.3.16 - 2024-10-30

### Fixed

- Autocomplete now works with more complex Select statements (nested selects, alaised tables, etc).
- Autocomplete now works with Delete statements.
- Autocomplete now works with Insert statements, including nested selects.

## 1.3.15 - 2024-10-27

### Changed

- New Charts added to the chart menu.
- Option to expand/shrink the chart. #37

### Fixed

- Selecting MySQL for a MariaDB could lead to incorrect introspection being used, this is now fixed.
- Tables named after SQL Keywords (eg user) were not editable.
- Grid lines now show when enabled in a chart. #34
- Autocomplete now suggests operators and multiple condition where clauses.

## 1.3.14 - 2024-10-27

### Fixed

- SQL Server 2016 now works with the DB Explorer.

## 1.3.13 - 2024-10-25

### Changed

- Data can now be changed without signing in/purchasing a subscription, however changes are not verified before applying them when not signed in/subscribed.
- Updated the new connection UI.
- Add the count of items in each "folder" in the DB Explorer.

### Fixed

- Introspection is now supported on MariaDB 10.3 and above. 

## 1.3.11 - 2024-10-22

### Changed

- Groups can now be renamed in the DBExplorer. #73

### Fixed

- D1 now shows views.
- Introspection is now supported on MariaDB 10.0 and above. #74 and #71

## 1.3.10 - 2024-10-21

### Changed

- Table DDL editing now uses transactions where appropriate.
- Custom theme extensions are now supported for syntax highlighting in the table editor.

### Fixed

- MongoDB connections can now be created without a username. #70
- MariaDB 10.5 or higher is required.

## 1.3.7 - 2024-10-19

### Changed

- Changes preview in the table editor now matches the VSCode theme for the built in themes.

### Fixed

- Retrying a failed connection in the DB Explorer now works.
- Applying table changes now works.

## 1.3.6 - 2024-10-18

### Changed

- Table creation and editing is now working, with change preview.

## 1.3.3 - 2024-10-15

### Changed

- Added (null) to the drop down menus when editing a field that allows null.
- Added a Set Value menu item to the context menu for editable cells. #47

### Fixed

- Fixed Oracle introspection to use all_x and work with user level privileges. #58
- Added string and number to D1 data types. #64

## 1.3.2 - 2024-10-14

### Changed

- MongoDB now supports user code in the editor. #55

### Fixed

- DB Explorer filtering now expands items correctly, and works with cloud providers. #42
- Autocomplete now works again in Notebooks. #56
- Trimmed long column comments in the Hover help. #50

## 1.3.1 - 2024-10-14

### Fixed

- Autocomplete ignores case when matching tables and views. #51
- History filter now works correctly in flat view.
- History from cloud providers now shows the correct name of the connection and provider in the history.
- History is limited to 5 records per database in core edition.
- SQLite now works on code-server and other non electron based environments.

## 1.3.0 - 2024-10-13

### Changed

- Added a Create Table, Alter Table, Rename Table, Truncate Table and Drop Table commands to the DB Explorer (Create/Alter are just preview for now, changes wont be saved!).
- Notebooks now use the extension .dbcnb rather than .dbcode.
- Identity/Autoincrement columns now show that in the default value in the DB Explorer.
- Data editing now supports enum fields with a dropdown list of the values.
- Execute keyboard shortcut changed to Ctrl/Cmd+Enter.
- DB Explorer now has a filter to search for for strings on connected databases. #42

### Fixed

- SQL Server and Azure now show comments for tables, views and columns
- Fixed Postgres tables with " in the name not being recognized as editable in the table.
- Autocomplete now suggests views where appropriate.
- Autocomplete now suggests schemas where appropriate.

## 1.2.16 - 2024-10-07

### Fixed

- Numeric data types were not being correctly displayed in the grid, preventing charting and other features.
- Refresh and Edit features now work correctly in Notebooks.
- Tables and views in the DB Explorer now show in alphabetical order for MySQL/MariaDB.

## 1.2.14 - 2024-10-04

### Changed

- Added a Show Only Discovered Connections option to the DB Explorer.
- Preliminary support for Oracle, including Instant Client.
- Formatting provider for SQL files and notebook cells now added.
- Added a Copy Name option to the context menu when clicking on a column header.
- Added CURRENT_TIMESTAMP as a valid value for date columns when editing data.
- Added support for organizations in Neon.

### Fixed

- Autocomplete correctly escapes identifiers, and does not suggest columns from other tables.
- Tunnel creation and editing can now select files from the .ssh folder when it's hidden by the OS.

## 1.2.8 - 2024-09-28

### Changed

- Added a Copy Connection option to the DB Explorer.
- Added Create, Rename and Drop database for supported databases to the DB Explorer context menu.

### Fixed

- Added an option to allow self-signed certificates in chain to be accepted.
- Added Docs option to Help + Suggestions.
- Added more options to the context menu in the DB Explorer.

## 1.2.7 - 2024-09-25

### Changed

- Added a Help + Suggestions panel to the sidebar.

### Fixed

- MySQL 5.7 introspection error when user does not have create permissions on the database.
- Redshift was not showing columns in late binding views.
- If introspection fails, the connection will still be allowed to be opened.

## 1.2.5 - 2024-09-19

### Changed

- Added support for DigitalOcean cloud provider.
- Added option to open a GitHub issue when connection and introspection errors occur.

### Fixed

- Added a check to ensure duplicate connection IDs are not present in settings.json if edited manually.

## 1.2.4 - 2024-09-17

### Changed

- Charts now appear beside the results, not on top of them.

### Fixed

- Inline code completions via Copilot now work correctly.
- Download chart button now works correctly.
- Redshift was not showing all columns in a view in the DB Explorer.

## 1.2.3 - 2024-09-15

### Changed

- Relationships now support multi key relationships, and the expanded relationship icon will be highlighted and stay visible when the relationship is selected.
- Added a connection option to disable public key retrieval for MySQL and MariaDB, which is enabled by default.
- If a connection has a color, it will be used for the highlight color (e.g., primary keys, active icons) instead of the default purple.

## 1.2.2 - 2024-09-13

### Changed

- Data relationships are now navigated using an icon in the cell when mousing over, instead of the expand icon in the first column.

### Fixed

- Postgres (and derivatives like Redshift) would show duplicate tables in the DB Explorer if the table name was in multiple schemas.

## 1.2.1 - 2024-09-11

### Changed

- Published to the Open VSIX marketplace.

### Fixed

- Authentication was not working in the Cursor version of VS Code.

## 1.2.0 - 2024-09-10

### Changed

- Redshift support added.
- Selecting a database when creating a connection is now optional for supported types.

### Fixed

- Server versions are now shown in the DB Explorer when connected, an expanded version is shown in the tooltip.

## 1.1.6 - 2024-09-04

### Fixed

- Token counts for AI completions are now correctly calculated.
- Mongo driver does not show the new SQL file/notebook options in the DB Explorer.

## 1.1.5 - 2024-09-02

### Changed

- Added schema aware AI code completions for the SQL language, using GitHub Copilot if available or llama-3.1.

## 1.1.3 - 2024-08-29

### Fixed

- MySQL and MariaDB no longer require root user privileges to connect.
- MariaDB 11.2.5 bug with introspection fixed.

## 1.1.2 - 2024-08-15

### Changed

- Updated README.

## 1.1.1 - 2024-08-13

### Changed

- Added DDEV as a zero config source.

## 1.1.0 - 2024-08-07

### Changed

- Added Cloudflare as a cloud provider.
- Added support for Cloudflare D1.

### Fixed

- Previous result tabs sometimes failed to display data when revisited.
- SQLite/libSQL would not display the primary key correctly if it was not a sequence.

## 1.0.0 - 2024-08-07

### Changed

- Subscription required for some features, 14 day trial created upon signing in. See our [Pricing](https://dbcode.io/pricing) page for details.

## 0.17.1 - 2024-08-01

### Fixed

- Icon added for Notebooks.
- SQLite/libSQL now shows row counts for tables in the explorer.

## 0.17.0 - 2024-07-30

### Changed

- @dbcode has been added as a chat participant if you have the Github Copilot extension installed. 
- You can right-click on a supported database file (.db) and choose to open it in DBCode.
- Autocomplete now works in notebook cells.

### Fixed

- The data grid now uses the editor font for cell values.
- Data grid column widths are now limited to prevent excessive length when the table has many columns.
- Data grid charts now correctly display numeric values for series data.

## 0.16.2 - 2024-07-25

### Changed

- Added support for removing a group of connections from the explorer, as well as removing a single connection from a group in the explorer.
- Switched to a universal build. Binary packages will be downloaded as needed instead of being included in the extension.
- Added cloud providers to the connection picker.

### Fixed

- Postgres databases in some cases were not displaying results.

## 0.16.1 - 2024-07-22

### Changed

- Updated SQLite driver.
- Results can now render hundreds of megabytes of data.

### Fixed

- MySQL/MariaDB connections were not using the connection timeout setting.
- MySQL/MariaDB connections would not show the correct error message when the connection failed.
- MySQL/MariaDB connections show better SQL errors.

## 0.16.0 - 2024-07-17

### Changed

- Added Azure cloud provider, supports Azure SQL, Azure Postgres and Azure MySQL via Microsoft Entra ID authentication.
- Added support for Microsoft Entra authentication to Azure SQL connections.

## 0.15.1 - 2024-07-15

### Changed

- Added support for MySQL 5.7.
- Added a filter option to connections to filter schemas and databases in the explorer.

## 0.15.0 - 2024-07-12

### Changed

- Relationships: Browse foreign key relationships in data to view related data in other tables.
- Edit data and access relationships for your select queries.
- Aiven cloud provider added.

### Fixed

- PostgreSQL showed duplicate columns in the foreign key when a foreign key had multiple columns.
- SQLite did not show columns in the explorer whose names matched the table name.

## 0.14.1 - 2024-07-05

### Fixed

- Codelens now indicates whether you are executing a selection or the entire document.
- libSQL now supports encrypted local files.

## 0.14.0 - 2024-07-03

### Changed

- Cloud providers support added. ([more details](https://dbcode.io/docs/cloud-providers))

## 0.13.0 - 2024-06-29

### Changed

- Added libSQL support (local file and Turso URL).

### Fixed

- Changes to an open connection that affect the connection (e.g., host, port, username, etc) will now prompt you to close and reopen the connection.
- Color changes will be removed when the window loses focus and reapplied when the window regains focus to prevent them from appearing in other VS Code windows.

## 0.12.6 - 2024-06-27

### Changed

- Assign a color to a connection and specify which sections: the editor tab, status bar, and command center should display that color when active.

### Fixed

- Codelens does not get hidden above the visible area.
- A race condition restoring previously open connections caused multiple connections to the same database to open.

## 0.12.5 - 2024-06-15

### Changed

- Open a table cells content in the VS Code editor.
- Connection tree view items are now cached for faster initial loading and refreshed in the background.
- The connection tree view will reopen previously expanded items on VS Code restart.
- Files assigned to a connection are now restored to that connection upon reopening VS Code.

### Fixed

- Consistency with delete confirmations between connections, tunnels, history.

## 0.12.4 - 2024-06-11

### Fixed

- Fixed domain authentication bug in SQL Server, new option to be specific about authentication type added to connection.
- Fixed PostgreSQL not using right port when first adding a connection.

## 0.12.3 - 2024-06-11

### Changed

- Added an option to import from a connection string when adding or editing connections.
- Added zero-config functionality to automatically detect connections in .env and web.config files. ([more details](https://dbcode.io/docs/connections/zero-config))
- Added compass (discovered) icons to the tunnels and connections that are automatically discovered.

### Fixed

- Fixed an issue where SQLite connections would not store the file path when edited in some cases.
- PostgreSQL is the default connection type when adding a new connection.

## 0.12.2 - 2024-06-07

### Fixed

- Updated Microsoft Authentication to use common tenant.

## 0.12.1 - 2024-06-06

### Changed

- Added license information, customer portal and license purchasing to Account view.

## 0.12.0 - 2024-05-31

### Changed

- Added option to securely share reports.
- Added an Account view to enable authentication via VSCode authentication providers, necessary for secure report sharing.
- Added image preview when hovering over image in binary field.

### Fixed

- Mongo protocol was not correctly saved when editing a connection.
- Editing connections in groups would cause them to ungroup.

## 0.11.2 - 2024-05-28

### Changed

- Binary fields containing images now display thumbnails in the results.
- String fields exceeding 500 characters are trimmed, displaying the total size at the end.
- Tooltips added for all result columns with values longer than 200 characters/bytes.
- Options to export all results, a selection, or selected rows.
- Export results in various formats: CSV, Excel, SQL insert statements, JSON, XML, Markdown, or HTML.
- Copy a selection or selected rows as text, CSV, SQL insert statements, SQL In Clause, JSON, XML, Markdown, or HTML.
- Added the ability to duplicate rows when editing results.
- Context menu includes options to add, duplicate, and delete rows if the results are editable.

## 0.11.1 - 2024-05-25

### Fixed

- Marketplace listing colors.
- Number rounding on tab badges.

## 0.11.0 - 2024-05-24

### Changed

- SQLite support added.
- Added option to explore with a sample database.

### Fixed

- The results table now better aligns with the VS Code theme.
- Fixed an issue where editing stored procedures incorrectly indicated an error had occurred.
- MySQL did not correctly handle integers bigger than the javascript limit.

## 0.10.0 - 2024-05-16

### Changed

- MongoDB support added (table loading, data editing completed, work continues on executing arbitrary statements).
- Added data type to column headers.
- Trimmed large data in binary cells to show first 50 characters, and total size.
- Added output channel and logging of connection and tunnel events.

## 0.9.3 - 2024-05-10

### Changed

- Added a key binding (Ctrl/Cmd+d Ctrl/Cmd+c) to select/change connection of the current file.

### Fixed

- Improved the rendering performance for large result sets (1M+ rows).
- MySQL/Maria was showing undefined in the statusbar for schema.
- MySQL/Maria was not showing correct number of rows updated for insert, update and delete statements.
- Geometry and Geography data types in results caused the results not to show.
- Dates with timezones are now displayed with timezone indicators to reflect their true format in the database.

## 0.9.2 - 2024-05-08

### Changed

- Automatically generate entity relationship diagrams to visually map out your database structures. Simply right-click on the tables folder of a database and select the "Entity Relationship Diagram" option.

### Fixed

- Light themes were not showing the correct database icons for MariaDB in the connection picker.

## 0.9.1 - 2024-05-02

### Fixed

- Tables now always open with the maximum row limit configured in settings (100,000). Right-clicking on a table provides an option to open it with a different limit.
- SQL Server connections failed unless the user account had the sysadmin role assigned.

## 0.9.0 - 2024-05-01

### Changed

- Data within a table can now be edited, added, or deleted, with changes saved directly back to the database.

### Fixed

- Opening a table sometimes did not render the data.
- SQL Server displayed incorrect lengths for nvarchar and nchar datatype columns.

## 0.8.2 - 2024-04-25

### Changed

- Clicking on a table or view in the explorer now loads its data in a new tab.
- Added setting _dbcode.maxRowsToFetch_ to control the maximum number of rows fetched when opening a table.

## 0.8.1 - 2024-04-09

### Changed

- Added SSH Tunnels. Tunnels are automatically detected from ssh.config and can also be manually created.
- Introduced a table icon to the results tab; clicking on this icon will pin the tab for easy access.

### Fixed

- Postgres: Ensure columns in indexes are displayed in the correct order, even when they differ from the table order.

## 0.8.0 - 2024-03-29

### Changed

- MariaDB support added.

### Fixed

- MySQL connections required SSL and would not work without SSL.

## 0.7.0 - 2024-03-28

### Changed

- MySQL support added.
- Timescale support added.
- Yugabute support added.
- Renamed Primary Keys to Primary Key in the explorer.
- Hovering over tables and views in the editor reveals column and table/view comments.

### Fixed

- When running multiple statements simultaneously, column names were missing from all results except the first.
- Postgres failed to indicate when a primary column was utilized in a foreign key in the explorer.
- Confirmation dialogs previously didn't respond properly to users not making a choice and exiting via escape.

## 0.6.0 - 2024-03-15

### Changed

- CockroachDB support added.

## 0.5.2 - 2024-03-01

### Changed

- Reduced memory usage and initial startup time.

### Fixed

- Notebook incorrectly opening new editor tab when an SQL error occurred.
