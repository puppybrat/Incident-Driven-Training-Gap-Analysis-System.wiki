# Data Persistence Layer - DatabaseManager.cs

## Overview
`DatabaseManager.cs` represents core database management-related logic in the data persistence layer. It manages the SQLite database connection setup, initializes the database schema, and provides transaction support for database operations.

It performs this function by doing the following:
- Manages the database connection string and provides methods to open connections to the database.
- Enables SQLite foreign key enforcement when opening database connections.
- Initializes the database schema by creating required tables and relationships if they do not already exist.
- Provides a method to execute a series of database operations within a transaction, supporting data integrity and consistency.

## Methods

### `DatabaseManager()`
#### Purpose
This is a parameterless constructor that initializes a new instance of the `DatabaseManager` class. It supports normal application use by allowing other parts of the program to create a `DatabaseManager` and use the default connection string for each operation.

#### Logic
- Sets the existing `_databaseConnectionString` to `Data Source=training_gap_analysis.db`.

#### Resources
- Constructors (C# programming guide)<sup>[1](#note1)</sup>
- Connection strings<sup>[2](#note2)</sup>
- SqliteConnection Class<sup>[3](#note3)</sup>

### `DatabaseManager(string databasePath)`
#### Purpose
This constructor initializes a new instance of the `DatabaseManager` class and accepts a `string databasePath` parameter for when the program needs to point to a database file other than the default.

#### Logic
- Sets the existing `_databaseConnectionString` to `Data Source={databasePath}`.

This allows for the test unit to have control over the database interactions, allowing for more effective testing of the program's logic without relying on a real database.

#### Resources
- String interpolation using `$`<sup>[4](#note4)</sup>

### `string ConnectionString`
#### Purpose
Returns the database connection string being used by the `DatabaseManager`. This is useful for testing and debugging purposes to verify that the correct connection string is being used.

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

This method also sets up relationships between tables and enforces referential integrity through the use of foreign keys. This is important for maintaining data consistency and ensuring that related data is properly linked together.

#### Logic
- Begins a `try` block that does the following:
	- Calls `OpenConnection()` to get an active database connection and assigns it to `connection`.
	- Creates a `string` named `createLineTable` to contain the SQL command for the `Line` table with the following properties:
		- `CREATE TABLE IF NOT EXISTS Line`
		- `lineId` (primary key, auto-incrementing integer)
		- `name` (text, not null)
	- Creates a `string` named `createShiftTable` to contain the SQL command for the `Shift` table with the following properties:
		- `CREATE TABLE IF NOT EXISTS Shift`
		- `shiftId` (primary key, auto-incrementing integer)
		- `name` (text, not null)
	- Creates a `string` named `createEquipmentTable` to contain the SQL command for the `Equipment` table with the following properties:
		- `CREATE TABLE IF NOT EXISTS Equipment`
		- `equipmentId` (primary key, auto-incrementing integer)
		- `name` (text, not null)
		- `lineId` (integer, foreign key referencing `Line(lineId)`)
	- Creates a `string` named `createSopTable` to contain the SQL command for the `SOP` table with the following properties:
		- `CREATE TABLE IF NOT EXISTS SOP`
		- `sopId` (primary key, auto-incrementing integer)
		- `name` (text, not null)
		- `equipmentId` (integer, foreign key referencing `Equipment(equipmentId)`)
	- Creates a `string` named `createIncidentTable` to contain the SQL command for the `Incident` table with the following properties:
		- `CREATE TABLE IF NOT EXISTS Incident`
		- `incidentId` (primary key, auto-incrementing integer)
		- `occurredAt` (text, not null)
		- `equipmentId` (integer, foreign key referencing `Equipment(equipmentId)`)
		- `shiftId` (integer, foreign key referencing `Shift(shiftId)`)
		- `sopId` (integer, foreign key referencing `SOP(sopId)`)
	- Creates a `string` named `createRuleConfigTable` to contain the SQL command for the `RuleConfig` table with the following properties:
		- `CREATE TABLE IF NOT EXISTS RuleConfig`
		- `ruleConfigId` (primary key, restricted to one record only)
		- `thresholdValue` (real, not null)
		- `groupingType` (text, not null)
		- `timeWindow` (text, not null)
		- `flagEnabled` (integer, not null)
	- Uses `using` to execute each of the above SQL commands using a `SqliteCommand` object and the active `connection` by running `ExecuteNonQuery()` for each command.
	- Returns `true`.
- The `catch` block catches any exceptions and returns `false` if an exception occurs.

#### Resources
- using statement - ensure the correct use of disposable objects<sup>[8](#note8)</sup>
- Verbatim text - @ in variables, attributes, and string literals<sup>[9](#note9)</sup>
- CREATE TABLE<sup>[10](#note10)</sup>

### `bool ExecuteTransaction(Action<SqliteConnection, SqliteTransaction> transactionOperations)`
#### Purpose
This method accepts an `Action<SqliteConnection, SqliteTransaction>` delegate representing a set of operations to be executed within a database transaction. It takes an open `SqliteConnection` and an active `SqliteTransaction` as parameters for the operations to be performed. It returns a `bool` indicating whether or not the transaction was successful.

This method executes a series of database operations within a transaction, ensuring that either all operations succeed or none are applied. This is crucial for maintaining data integrity, especially when multiple related changes need to be made to the database.

#### Logic
- Checks if `transactionOperations` is null with `ArgumentNullException.ThrowIfNull()`.
- Begins a `try` block that does the following:
	- Calls `OpenConnection()` to get an active database connection and assigns it to `connection`.
	- Calls `BeginTransaction()` on the `connection` and assigns it to `transaction`.
	- Executes the provided `transactionOperations` delegate, passing in the active `connection` and `transaction`.
	- Commits the transaction.
	- Returns `true`.
- The `catch` block catches any exceptions and returns `false` if an exception occurs. If the transaction does not reach `Commit()`, it will automatically roll back when disposed.

#### Resources
- Action<T1,T2> Delegate<sup>[11](#note11)</sup>
- ArgumentNullException.ThrowIfNull Method<sup>[12](#note12)</sup>
- SqliteTransaction Class<sup>[13](#note13)</sup>
- DbConnection.BeginTransaction Method<sup>[14](#note14)</sup>
- DbTransaction.Commit Method<sup>[15](#note15)</sup>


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
<br>
<a name="note8"><sup>`8`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using
<br>
<a name="note9"><sup>`9`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/verbatim
<br>
<a name="note10"><sup>`10`</sup></a>: https://www.sqlite.org/lang_createtable.html
<br>
<a name="note11"><sup>`11`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.action-2
<br>
<a name="note12"><sup>`12`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception.throwifnull
<br>
<a name="note13"><sup>`13`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitetransaction
<br>
<a name="note14"><sup>`14`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.data.common.dbconnection.begintransaction
<br>
<a name="note15"><sup>`15`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.data.common.dbtransaction.commit