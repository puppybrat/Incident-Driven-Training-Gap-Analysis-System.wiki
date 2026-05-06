# Data Persistence Layer - ReferenceDataRepository.cs

## Overview
`ReferenceDataRepository.cs` represents reference data-related access logic in the data persistence layer. It interacts with the SQLite database through `DatabaseManager` and handles retrieving and seeding reference data records.

It performs this function by doing the following:
- Provides a method to retrieve all reference data, including lines, shifts, equipment, and SOPs.
- Provides methods to retrieve equipment by selected line and SOPs by selected equipment.
- Provides a method to seed the reference data tables with initial data if they are empty.

## Methods

### `ReferenceDataRepository()`
#### Purpose
This is a parameterless constructor that initializes a new instance of the `ReferenceDataRepository` class. It supports normal application use by allowing other parts of the program to create a `ReferenceDataRepository` and reuse the existing `DatabaseManager` for each operation.

#### Logic
- Creates a new `DatabaseManager`.
- Stores this object in a private field for later use.

#### Resources
- Constructors (C# programming guide)<sup>[1](#note1)</sup>
- Implementing the Repository and Unit of Work Patterns in an ASP.NET MVC Application (9 of 10)<sup>[2](#note2)</sup>
- Object and collection initializers (C# programming guide)<sup>[3](#note3)</sup>

### `ReferenceDataRepository(DatabaseManager databaseManager)`
#### Purpose
This constructor accepts a `DatabaseManager` as a parameter, allowing for dependency injection. This is useful for testing because it allows the test unit to provide a controlled database manager, such as one connected to a test database.

#### Logic
- Accepts an existing `DatabaseManager` as a parameter.
- Assigns the provided `DatabaseManager` to the private field.
- Stores this object in a private field for later use.

#### Resources
- .NET dependency injection <sup>[4](#note4)</sup>

### `ReferenceDataSet GetAllReferenceData()`
#### Purpose
This method retrieves all reference data from the database and returns it as a `ReferenceDataSet` object.

This method is used to populate the reference data in the application, allowing for the display of all lines, equipment, and SOPs in the system.

#### Logic
- Creates a new `ReferenceDataSet` object named `referenceDataSet`.
- Calls `OpenConnection()` to get an active database connection and assigns it to `connection`.
- Creates a `string` named `shiftSql` with the following property:
	- `SELECT shiftId, name FROM Shift ORDER BY name`
- Creates a new `SqliteCommand` named `command` with `shiftSql` and `connection`.
- Calls `ExecuteReader()` on `command` to execute the query and assigns the result to `reader`.
- Begins a `while` loop that reads each record from `reader` and does the following for each record:
	- Creates a new `Shift` object and adds it to `referenceDataSet.Shifts` with the following properties:
		- `ShiftId` is assigned the value of the `shiftId` column from the current record.
		- `Name` is assigned the value of the `name` column from the current record.
- Creates a `string` named `lineSql` with the following property:
	- `SELECT lineId, name FROM Line ORDER BY name`
- Creates a new `SqliteCommand` named `command` with `lineSql` and `connection`.
- Calls `ExecuteReader()` on `command` to execute the query and assigns the result to `reader`.
- Begins a `while` loop that reads each record from `reader` and does the following for each record:
	- Creates a new `Line` object and adds it to `referenceDataSet.Lines` with the following properties:
		- `LineId` is assigned the value of the `lineId` column from the current record.
		- `Name` is assigned the value of the `name` column from the current record.
- Creates a `string` named `equipmentSql` with the following property:
	- `SELECT equipmentId, name, lineId FROM Equipment ORDER BY name`
- Creates a new `SqliteCommand` named `command` with `equipmentSql` and `connection`.
- Calls `ExecuteReader()` on `command` to execute the query and assigns the result to `reader`.
- Begins a `while` loop that reads each record from `reader` and does the following for each record:
	- Creates a new `Equipment` object and adds it to `referenceDataSet.Equipment` with the following properties:
		- `EquipmentId` is assigned the value of the `equipmentId` column from the current record.
		- `Name` is assigned the value of the `name` column from the current record.
		- `LineId` is assigned the value of the `lineId` column from the current record.
- Creates a `string` named `sopSql` with the following property:
	- `SELECT sopId, name, equipmentId FROM SOP ORDER BY name`
- Creates a new `SqliteCommand` named `command` with `sopSql` and `connection`.
- Calls `ExecuteReader()` on `command` to execute the query and assigns the result to `reader`.
- Begins a `while` loop that reads each record from `reader` and does the following for each record:
	- Creates a new `SOP` object and adds it to `referenceDataSet.Sops` with the following properties:
		- `SopId` is assigned the value of the `sopId` column from the current record.
		- `Name` is assigned the value of the `name` column from the current record.
		- `EquipmentId` is assigned the value of the `equipmentId` column from the current record.
- Returns the populated `referenceDataSet`.

#### Resources
- SqliteConnection Class<sup>[5](#note5)</sup>
- SqliteCommand Class<sup>[6](#note6)</sup>
- SqliteCommand.ExecuteReader Method<sup>[7](#note7)</sup>
- SqliteDataReader Class<sup>[8](#note8)</sup>
- SqliteDataReader.GetInt32(Int32) Method<sup>[9](#note9)</sup>
- SqliteDataReader.GetString(Int32) Method<sup>[10](#note10)</sup>
- using statement - ensure the correct use of disposable objects<sup>[11](#note11)</sup>

### `List<Equipment> GetEquipmentByLine(int lineId)`
#### Purpose 
This method accepts a `int lineId` as a parameter and retrieves all equipment associated with that line from the database, returning it as a `List<Equipment>`.

This method is used to populate the equipment dropdown in the UI when a line is selected, allowing users to see and select the equipment associated with the chosen line.

#### Logic
- Creates a new `List<Equipment>` named `equipmentList`.
- Calls `OpenConnection()` to get an active database connection and assigns it to `connection`.
- Creates a `string` named `sql` with the following property:
	- `SELECT equipmentId, name, lineId FROM Equipment WHERE lineId = @lineId ORDER BY name`
- Creates a new `SqliteCommand` named `command` with `sql` and `connection`.
- Uses `command.Parameters.AddWithValue` to add the `lineId` parameter to the command.
- Calls `ExecuteReader()` on `command` to execute the query and assigns the result to `reader`.
- Begins a `while` loop that reads each record from `reader` and does the following for each record:
	- Creates a new `Equipment` object and adds it to `equipmentList` with the following properties:
		- `EquipmentId` is assigned the value of the `equipmentId` column from the current record.
		- `Name` is assigned the value of the `name` column from the current record.
		- `LineId` is assigned the value of the `lineId` column from the current record.
- Returns the populated `equipmentList`.

#### Resources
Uses resources already covered in previous methods.

### `List<SOP> GetSopsByEquipment(int equipmentId)`
#### Purpose
This method accepts a `int equipmentId` as a parameter and retrieves all SOPs associated with that equipment from the database, returning it as a `List<SOP>`.

This method is used to populate the SOP dropdown in the UI when equipment is selected, allowing users to see and select the SOPs associated with the chosen equipment.

#### Logic
- Creates a new `List<SOP>` named `sopList`.
- Calls `OpenConnection()` to get an active database connection and assigns it to `connection`.
- Creates a `string` named `sql` with the following property:
	- `SELECT sopId, name, equipmentId FROM SOP WHERE equipmentId = @equipmentId ORDER BY name`
- Creates a new `SqliteCommand` named `command` with `sql` and `connection`.
- Uses `command.Parameters.AddWithValue` to add the `equipmentId` parameter to the command.
- Calls `ExecuteReader()` on `command` to execute the query and assigns the result to `reader`.
- Begins a `while` loop that reads each record from `reader` and does the following for each record:
	- Creates a new `SOP` object and adds it to `sopList` with the following properties:
		- `SopId` is assigned the value of the `sopId` column from the current record.
		- `Name` is assigned the value of the `name` column from the current record.
		- `EquipmentId` is assigned the value of the `equipmentId` column from the current record.
- Returns the populated `sopList`.

#### Resources
Uses resources already covered in previous methods.

### `bool SeedReferenceDataIfNeeded()`
#### Purpose
This method checks whether the `Line` table contains records. If the `Line` table is empty, it seeds the reference data tables (Line, Shift, Equipment, SOP) with initial data. It returns a `bool` indicating whether or not the seeding was successful.

This method is used to ensure that the application has all required reference data available for use, especially on the first run when the database is created. It helps to provide a baseline set of data for users to interact with and prevents issues that may arise from missing reference data.

#### Logic
- Begins a `try` block that does the following:
	- Calls `OpenConnection()` to get an active database connection and assigns it to `connection`.
	- Creates a `string` named `checkSql` with the following property:
		- `SELECT COUNT(*) FROM Line`
	- Creates a new `SqliteCommand` named `command` with `checkSql` and `connection` that does the following:
		- Uses `ExecuteScalar()` to execute the query and assigns the result to `result` with a nullable `object` type.
		- Checks if `result` is a `long` and assigns it to `count`. If it is, the value is stored in the variable `value`, otherwise `value` is treated a zero.
		- If `count` is greater than zero, it means there is already reference data in the database, so the method returns `true` without seeding.
	- Creates a `string` for each reference data type (Shift, Line, Equipment, SOP) with the appropriate `INSERT INTO` statements to seed the tables with initial data.
	- Calls `ExecuteTransaction()` with a delegate that executes each of the above SQL commands using a `SqliteCommand` object and the active `connection` by running `ExecuteNonQuery()` for each command.
- The `catch` block catches any exceptions and returns `false` if an exception occurs.

#### Resources
- SqliteCommand.ExecuteScalar Method<sup>[12](#note12)</sup>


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
<a name="note7"><sup>`7`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitecommand.executereader
<br>
<a name="note8"><sup>`8`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitedatareader
<br>
<a name="note9"><sup>`9`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitedatareader.getint32
<br>
<a name="note10"><sup>`10`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitedatareader.getstring
<br>
<a name="note11"><sup>`11`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using
<br>
<a name="note12"><sup>`12`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitecommand.executescalar