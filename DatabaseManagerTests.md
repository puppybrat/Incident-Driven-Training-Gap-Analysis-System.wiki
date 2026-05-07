# Test Unit - DatabaseManagerTests.cs

## Overview
`DatabaseManagerTests.cs` verifies that the database manager can prepare the SQLite database for use, create the required schema, open connections correctly, enforce foreign key rules, handle transactions, and configure database connection strings.

These tests focus on the database setup foundation of the application. Since the rest of the data persistence layer depends on `DatabaseManager`, these tests help confirm that the database can be initialized safely and used consistently during the rest of the program.

## Test Setup and Cleanup
Each test uses a test database path from `TestPathHelper`. The setup method creates a `DatabaseManager` using that test path and initializes the database.

The cleanup method clears SQLite connection pools and deletes the test database file if it exists.

This keeps the tests isolated so each test starts from a controlled database state.

## Tests
### `InitializeDatabase_CreatesOrPreparesDatabaseForUse()`
#### What It Tests
Checks that `InitializeDatabase()` can prepare the database for use.

#### What It Asserts
- Asserts that the result of `_databaseManager.InitializeDatabase()` is `true`.

#### What Passing Proves
A passing test proves that database initialization completes successfully and reports success.

### `EnsureSchema_CreatesRequiredTables()`
#### What It Tests
Checks that `EnsureSchema()` creates the required application tables.

#### What It Asserts
- Asserts that `_databaseManager.EnsureSchema()` returns `true`.
- Opens a database connection.
- Queries `sqlite_master` for existing table names.
- Asserts that the database contains:
    - `Line`
    - `Shift`
    - `Equipment`
    - `SOP`
    - `Incident`
    - `RuleConfig`

#### What Passing Proves
A passing test proves that the database schema setup creates the core tables needed by the application.

### `EnsureSchema_CreatesIncidentTable_WithExpectedColumns()`
#### What It Tests
Checks that `Incident` table is created with the expected columns.

#### What It Asserts
- Asserts that `_databaseManager.EnsureSchema()` returns `true`.
- Opens a database connection.
- Runs `PRAGMA table_info(Incident);`.
- Collects the column names from the `Incident` table.
- Asserts that the table contains:
    - `incidentId`
    - `occurredAt`
    - `equipmentId`
    - `shiftId`
    - `sopId`

#### What Passing Proves
A passing test proves that the `Incident` table contains the fields required to store incident records, including the optional SOP reference.

### `OpenConnection_EnablesForeignKeys()`
#### What It Tests
Checks that `OpenConnection()` enables SQLite foreign key enforcement.

#### What It Asserts
- Opens a database connection.
- Runs `PRAGMA foreign_keys;`.
- Asserts that the result equals `1`.

#### What Passing Proves
A passing test proves that foreign key enforcement is turned on for opened SQLite connections.

### `OpenConnection_EnforcesForeignKeys_WhenInvalidReferenceIsInserted()`
#### What It Tests
Checks that foreign key rules are actually enforced when invalid reference data is inserted.

#### What It Asserts
- Opens a database connection.
- Attempts to insert an `Equipment` record with `lineId = 9999`.
- Asserts that `command.ExecuteNonQuery()` throws a `SqliteException`.

#### What Passing Proves
A passing test proves that invalid foreign key references are rejected by the database. In this case, equipment cannot be inserted with a line ID that does not exist.

### `ExecuteTransaction_CommitsChanges_WhenSuccessful()`
#### What It Tests
Checks that `ExecuteTransaction()` commits database changes when the transaction operation succeeds.

#### What It Asserts
- Calls `_databaseManager.ExecuteTransaction(...)`.
- Inserts a `Line` record named `Test Line` inside the transaction.
- Asserts that the transaction result is `true`.
- Queries the `Line` table for `Test Line`.
- Asserts that the count equals `1`.

#### What Passing Proves
A passing test proves that successful transaction operations are committed to the database.

### `ExecuteTransaction_RollsBack_WhenExceptionOccurs()`
#### What It Tests
Checks that `ExecuteTransaction()` rolls back changes when an exception occurs during the transaction.

#### What It Asserts
- Calls `_databaseManager.ExecuteTransaction(...)`.
- Inserts a `Line` record named `Rollback Test`.
- Throws an exception to force rollback.
- Asserts that the transaction result is `false`.
- Queries the `Line` table for `Rollback Test`.
- Asserts that the count is `0`.

#### What Passing Proves
A passing test proves that failed transaction operations do not leave partial database changes behind.

### `ExecuteTransaction_ThrowsArgumentNullException_WhenOperationIsNull()`
#### What It Tests
Checks that `ExecuteTransaction()` rejects a null transaction operation.

#### What It Asserts
- Calls `_databaseManager.ExecuteTransaction(null!)`.
- Asserts that an `ArgumentNullException` is thrown.

#### What Passing Proves
A passing test proves that `ExecuteTransaction()` protects itself from being called without a valid transaction operation.

### `Constructor_SetsConnectionString_FromPath()`
#### What It Tests
Checks that the path-based `DatabaseManager` constructor uses the provided database path.

#### What It Asserts
- Creates a `DatabaseManager` using `"test.db"`.
- Asserts that `manager.ConnectionString` contains `"test.db"`.

#### What Passing Proves
A passing test proves that the constructor accepting a database path correctly includes that path in the connection string.

### `Constructor_SetsDefaultConnectionString()`
#### What It Tests
Checks that the parameterless `DatabaseManager` constructor uses the default application database file.

#### What It Asserts
- Creates a `DatabaseManager` with no arguments.
- Asserts that `manager.ConnectionString` equals:
    - `Data Source=training_gap_analysis.db`

#### What Passing Proves
A passing test proves that the default constructor points to the expected default SQLite database file.