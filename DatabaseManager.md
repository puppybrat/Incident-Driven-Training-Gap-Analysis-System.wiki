# Data Persistence Layer - DatabaseManager.cs

## Overview

## Methods

### `DatabaseManager()`
#### Purpose
This is a parameterless constructor that initializes a new instance of the `DatabaseManager` class. It supports normal application use by allowing other parts of the program to create a `DatabaseManager` and reuse the existing connection string for each operation.

#### Logic
- Sets the existing `_databaseConnectionString` to `Data Source=training_gap_analysis.db`.

#### Resources
- Constructors (C# programming guide)<sup>[1](#note1)</sup>
- Connection strings<sup>[2](#note2)</sup>
- SqliteConnection Class<sup>[3](#note3)</sup>

### `DatabaseManager(string databasePath)`
#### Purpose
This constructor initializes a new instance of the `DatabaseManager` class and accepts a `string databasePath)` parameter for when the program needs to point to a database file other than the default.

#### Logic
- Sets the existing `_databaseConnectionString` to `Data Source={databasePath}`.

This allows for the test unit to have control over the database interactions, allowing for more effective testing of the program's logic without relying on a real database.

#### Resources
- String interpolation using `$`<sup>[4](#note4)</sup>

### `SqliteConnection OpenConnection()`
#### Purpose
This method creates and opens a SQLite database connection and enables foreign key enforcement. It returns a `SqliteConnection` object.

#### Logic
- Creates a new `SqliteConnection` object named `databaseConnection` and receives `_databaseConnectionString`.
- Opens the connection.
- Creates a new `SqliteCommand` named `pragmaCommand` to tell the database `foreign_keys = ON` using the active `databaseConnection`.
- Executes the command.
- Returns the `databaseConnection`.

#### Resources
- SqliteCommand.ExecuteNonQuery Method<sup>[5](#note5)</sup>
- SqliteCommand Class Method<sup>[6](#note6)</sup>
- SqliteConnection.Open Method<sup>[7](#note7)</sup>

### `bool InitializeDatabase()`
#### Purpose
Verifies that the database is ready by initializing other methods. It returns a `bool` indicating whether or not the operation succeeded.

#### Logic
- Begins a `try` block that calls `EnsureSchema()` and returns the result.
- The `catch` block catches any exceptions and returns `false` if an exception occurs.

#### Resources
Uses resources already covered in previous methods.

### `bool EnsureSchema()`
#### Purpose
This method creates the required database tables if they do not already exist. It returns a `bool` indicating whether or not the operation succeeded.

#### Logic
#### Resources

### `bool ExecuteTransaction(Action<SqliteConnection, SqliteTransaction> transactionOperations)`
#### Purpose
#### Logic
#### Resources

<a name="note1"><sup>`1`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors
<br>
<a name="note2"><sup>`2`</sup></a>: https://learn.microsoft.com/en-us/dotnet/standard/data/sqlite/connection-strings
<br>
<a name="note3"><sup>`3`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteconnection
<br>
<a name="note4"><sup>`4`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/interpolated
<br>
<a name="note5"><sup>`5`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitecommand.executenonquery
<br>
<a name="note6"><sup>`6`</sup></a>:https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitecommand
<br>
<a name="note7"><sup>`7`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteconnection.open