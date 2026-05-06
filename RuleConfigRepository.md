# Data Persistence Layer - RuleConfigRepository.cs

## Overview
`RuleConfigRepository.cs` represents rule configuration-related access logic in the data persistence layer. It interacts with the SQLite database through `DatabaseManager` and handles saving, loading, and resetting persisted rule configuration.

It performs this function by doing the following:
- Provides a method to save a `RuleConfig` object to the database.
- Provides a method to load the current `RuleConfig` from the database, falling back to default values if no saved configuration is available.
- Provides a method to reset the saved `RuleConfig` to default values.
- Uses a private helper method to create a default `RuleConfig` object when needed.
- Implements error handling so the application can gracefully handle database interaction issues, such as connection errors or SQL command failures.

## Methods

### `RuleConfigRepository()`
#### Purpose
This is a parameterless constructor that initializes a new instance of the `RuleConfigRepository` class. It supports normal application use by allowing other parts of the program to create a `RuleConfigRepository` and reuse the existing `DatabaseManager` for each operation.

#### Logic
- Creates a new `DatabaseManager`.
- Stores this object in a private field for later use.

#### Resources
- Constructors (C# programming guide)<sup>[1](#note1)</sup>
- Implementing the Repository and Unit of Work Patterns in an ASP.NET MVC Application (9 of 10)<sup>[2](#note2)</sup>
- Object and collection initializers (C# programming guide)<sup>[3](#note3)</sup>

### `RuleConfigRepository(DatabaseManager databaseManager)`
#### Purpose
This constructor accepts a `DatabaseManager` as a parameter, allowing for dependency injection. This is useful for testing, as it allows for the injection of a test database manager that can simulate database interactions without needing a real database connection.

#### Logic
- Accepts an existing `DatabaseManager` as a parameter.
- Assigns the provided `DatabaseManager` to the private field.
- Stores this object in a private field for later use.

#### Resources
- .NET dependency injection <sup>[4](#note4)</sup>

### `bool SaveRuleConfig(RuleConfig ruleConfig)`
#### Purpose
This method accepts a `RuleConfig ruleConfig` as a parameter and saves it to the database. It returns a `bool` indicating whether or not the operation succeeded.

This method is used to save the current rule configuration to the database, allowing for persistence of user settings across sessions.

#### Logic
- Begins a `try` block that does the following:
	- Calls `OpenConnection()` to get an active database connection and assigns it to `connection`.
	- Creates a `string` named `sql` with the following properties:
		- `INSERT INTO RuleConfig
                    (ruleConfigId, thresholdValue, groupingType, timeWindow, flagEnabled)`
		- `VALUES
                    (1, @thresholdValue, @groupingType, @timeWindow, @flagEnabled)`
		- `ON CONFLICT(ruleConfigId) DO UPDATE SET
                    thresholdValue = excluded.thresholdValue,
                    groupingType = excluded.groupingType,
                    timeWindow = excluded.timeWindow,
                    flagEnabled = excluded.flagEnabled`
    - Creates a new `SqliteCommand` named `command` with `sql` and `connection`.
    - Uses `command.Parameters.AddWithValue` to add each parameter with the corresponding value from the `Incident` object:
		- `@thresholdValue` with `ruleConfig.ThresholdValue`
		- `@groupingType` with `ruleConfig.GroupingType`
		- `@timeWindow` with `ruleConfig.TimeWindow`
		- `@flagEnabled` with `ruleConfig.FlagEnabled`, stored as an integer of `1` for `true` and `0` for `false`
	- Executes the command using `command.ExecuteNonQuery()` and assigns it to `rowsAffected`.
	- Checks if `rowsAffected` is greater than `0` and returns `true` if so, otherwise returns `false`.
- The `catch` block catches any exceptions and returns `false` if an exception occurs.

#### Resources
- SqliteConnection Class<sup>[5](#note5)</sup>
- SqliteCommand Class<sup>[6](#note6)</sup>
- SqliteParameterCollection.AddWithValue(String, Object) Method<sup>[7](#note7)</sup>
- SqliteCommand.ExecuteNonQuery Method<sup>[8](#note8)</sup>
- UPSERT<sup>[9](#note9)</sup>

### `RuleConfig LoadRuleConfig()`
#### Purpose
This method loads the current rule configuration from the database. It returns a `RuleConfig` object representing the current configuration.

This method is used to retrieve the current rule configuration from the database, allowing the application to apply the user's settings when performing analysis.

#### Logic
- Begins a `try` block that does the following:
	- Calls `OpenConnection()` to get an active database connection and assigns it to `connection`.
	- Creates a `string` named `sql` with the following properties:
		- `SELECT thresholdValue, groupingType, timeWindow, flagEnabled
					FROM RuleConfig
					WHERE ruleConfigId = 1`
	- Creates a new `SqliteCommand` named `command` with `sql` and `connection`.
	- Executes the command using `command.ExecuteReader()` and assigns it to `reader`.
	- Checks if `reader.Read()` returns `false`, indicating that no record was found. If so, it calls `GetDefaultRuleConfig()` and returns a new default `RuleConfig` object.
	- Returns a new `RuleConfig` object with the following properties:
		- `ThresholdValue` set to the value of the `thresholdValue` column from the reader, cast to `decimal`
		- `GroupingType` set to the value of the `groupingType` column from the reader, cast to `string`
		- `TimeWindow` set to the value of the `timeWindow` column from the reader, cast to `string`
		- `FlagEnabled` set to the value of the `flagEnabled` column from the reader, cast to `int` and then converted to a `bool` where `1` is `true` and `0` is `false`
		- `SelectedPresetBehavior` set to `string.Empty`
- The `catch` block catches any exceptions and returns a new default `RuleConfig` object using `GetDefaultRuleConfig()` if an exception occurs.

#### Resources
- SqliteCommand.ExecuteReader Method<sup>[10](#note10)</sup>
- SqliteDataReader Class<sup>[11](#note11)</sup>
- SqliteDataReader.Read Method<sup>[12](#note12)</sup>

### `RuleConfig ResetRuleConfigToDefaults()`
#### Purpose
This method resets the rule configuration to default values. It returns a `RuleConfig` object representing the default configuration.

This method is used to reset the rule configuration to default values, allowing the user to easily revert any changes they have made to the settings.

#### Logic
- Calls `GetDefaultRuleConfig()` to get a default `RuleConfig` object and assigns it to `defaultConfig`.
- Calls `SaveRuleConfig(defaultConfig)` to save the default configuration to the database.
- Returns `defaultConfig`.

#### Resources
Uses resources already covered in previous methods.

### `RuleConfig GetDefaultRuleConfig()`
#### Purpose
This method is used to create a new `RuleConfig` object with default values. It returns a `RuleConfig` object representing the default configuration.

This method is used internally to provide a default configuration when no existing configuration is found in the database or when an error occurs while trying to load the configuration.

#### Logic
- Calls `CreateDefault()` on the `RuleConfig` class to get a new `RuleConfig` object with default values and returns it.

#### Resources
Uses resources already covered in previous methods.


<a name="note1"><sup>`1`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors
<br>
<a name="note2"><sup>`2`</sup></a>: https://learn.microsoft.com/en-us/aspnet/mvc/overview/older-versions/getting-started-with-ef-5-using-mvc-4/implementing-the-repository-and-unit-of-work-patterns-in-an-asp-net-mvc-application
<br>
<a name="note3"><sup>`3`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/object-and-collection-initializers
<br>
<a name="note4"><sup>`4`</sup></a>: https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/overview
<br>
<a name="note5"><sup>`5`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteconnection
<br>
<a name="note6"><sup>`6`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitecommand
<br>
<a name="note7"><sup>`7`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteparametercollection.addwithvalue
<br>
<a name="note8"><sup>`8`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitecommand.executenonquery
<br>
<a name="note9"><sup>`9`</sup></a>: https://www.sqlite.org/lang_upsert.html
<br>
<a name="note10"><sup>`10`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitecommand.executereader
<br>
<a name="note11"><sup>`11`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitedatareader
<br>
<a name="note12"><sup>`12`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitedatareader.read