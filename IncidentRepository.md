# Data Persistence Layer - IncidentRepository.cs

## Overview
`IncidentRepository.cs` represents incident-related data access logic in the data persistence layer. It interacts with the SQLite database through `DatabaseManager` and handles inserting and retrieving incident records.

It performs this function by doing the following:

- Provides methods to insert a single incident or multiple incidents into the database.
- Provides a method to retrieve incidents from the database based on selected filters.
- Uses parameterized SQL commands to safely pass values into database queries.
- Maps database query results to `Incident` objects for use by the application layer.
- Handles optional SOP values by storing missing SOP references as database null values and mapping them back to nullable `SopId` values in the application.

## Methods

### `IncidentRepository()`
#### Purpose
This is a parameterless constructor that initializes a new instance of the `IncidentRepository` class. It supports normal application use by creating a new `DatabaseManager` that the repository instance can reuse for database operations.

#### Logic
- Creates a new `DatabaseManager`.
- Stores this object in a private field for later use.

#### Resources
- Constructors (C# programming guide)<sup>[1](#note1)</sup>
- Implementing the Repository and Unit of Work Patterns in an ASP.NET MVC Application (9 of 10)<sup>[2](#note2)</sup>
- Object and collection initializers (C# programming guide)<sup>[3](#note3)</sup>

### `IncidentRepository(DatabaseManager databaseManager)`
#### Purpose
This constructor accepts a `DatabaseManager` as a parameter, allowing for dependency injection. This is useful for testing because it allows the test unit to provide a controlled database manager, such as one connected to a test database.

#### Logic
- Accepts an existing `DatabaseManager` as a parameter.
- Assigns the provided `DatabaseManager` to the private field.
- Stores this object in a private field for later use.

#### Resources
- .NET dependency injection <sup>[4](#note4)</sup>

### `bool InsertIncident(Incident incident)`
#### Purpose
This method accepts an `Incident incident` as a parameter and inserts it into the database. It returns a `bool` indicating whether or not the operation succeeded.

This method is used when the program needs to add a single incident to the database, such as when a user submits a new incident through the UI.

#### Logic
- Checks if `incident` is `null` with `ArgumentNullException.ThrowIfNull(incident)`.
- Begins a `try` block that:
	- Calls `OpenConnection()` to get an active database connection and assigns it to `connection`.
	- Creates a `string` named `sql` with the following properties:
		- `INSERT INTO Incident (occurredAt, equipmentId, shiftId, sopId)`
		- `VALUES (@occurredAt, @equipmentId, @shiftId, @sopId)`
	- Creates a new `SqliteCommand` named `command` with `sql` and `connection`.
	- Calls `AddIncidentParameters(command, incident)` to add the parameters for the command.
	- Calls `ExecuteNonQuery()` on `command` to execute the insert operation and assigns it to `rowsAffected`.
	- Returns `true` if `rowsAffected` is equal to 1, indicating a successful insert.
- The `catch` block catches any exceptions and returns `false` if an exception occurs.

#### Resources
- ArgumentNullException.ThrowIfNull Method<sup>[5](#note5)</sup>
- SqliteConnection Class<sup>[6](#note6)</sup>
- SqliteCommand Class<sup>[7](#note7)</sup>
- SqliteCommand.ExecuteNonQuery Method<sup>[8](#note8)</sup>
- using statement - ensure the correct use of disposable objects<sup>[9](#note9)</sup>
- Parameters<sup>[10](#note10)</sup>
- Verbatim text - `@` in variables, attributes, and string literals<sup>[11](#note11)</sup>

### `bool InsertIncidents(List<Incident> incidentCollection)`
#### Purpose
This method accepts a `List<Incident> incidentCollection` as a parameter and inserts all incidents in the collection into the database. It returns a `bool` indicating whether or not the operation succeeded.

This method is used when the program needs to add multiple incidents to the database at once, such as when importing a batch of incidents from an external source.

#### Logic
- Checks if `incidentCollection` is `null` with `ArgumentNullException.ThrowIfNull(incidentCollection)`.
- Creates a `string` named `sql` with the following properties:
	- `INSERT INTO Incident (occurredAt, equipmentId, shiftId, sopId)`
	- `VALUES (@occurredAt, @equipmentId, @shiftId, @sopId)`
- Begins a `return` statement that calls `ExecuteTransaction()` on the `databaseManager` with a lambda expression that performs the following operations:
	- Starts a `foreach` loop that iterates through each `Incident incident` in `incidentCollection` and performs the following operations for each incident:
		- Checks if `incident` is `null` with `ArgumentNullException.ThrowIfNull(incident)`.
		- Creates a new `SqliteCommand` named `command` with `sql`, the open `connection`, and the active transaction.
		- Calls `AddIncidentParameters(command, incident)` to add the parameters for the command.
		- Calls `ExecuteNonQuery()` on `command` to execute the insert operation and assigns it to `rowsAffected`.
		- If `rowsAffected` is not equal to 1, it throws an `InvalidOperationException` to trigger a transaction rollback.
- If all inserts succeed, the transaction completes and returns `true`. If any insert fails, an exception is thrown inside the transaction operation and `false` is returned.

#### Resources
- Lambda expressions and anonymous functions<sup>[12](#note12)</sup>
- InvalidOperationException Class<sup>[13](#note13)</sup>

### `List<Incident> GetIncidents(FilterSet filterSet)`
#### Purpose
This method accepts a `FilterSet filterSet` as a parameter and retrieves a list of incidents from the database that match the specified filters. It returns a `List<Incident>` containing the matching incidents.

This method is used when the program needs to display a list of incidents that meet certain criteria, such as incidents that occurred within a specific date range or incidents related to a particular piece of equipment.

#### Logic
- Checks if `filterSet` is `null` with `ArgumentNullException.ThrowIfNull(filterSet)`.
- Creates a `List<Incident>` named `incidents` to store the retrieved incidents.
- Begins a `try` block that does the following:
	- Calls `OpenConnection()` to get an active database connection and assigns it to `connection`.
	- Creates a `string` named `sql` with the following properties:
		- `SELECT i.incidentId, i.occurredAt, i.equipmentId, i.shiftId, i.sopId`
		- `FROM Incident i`
		- `INNER JOIN Equipment e ON i.equipmentId = e.equipmentId`
		- `WHERE (@lineId IS NULL OR e.lineId = @lineId)`
		- `AND (@shiftId IS NULL OR i.shiftId = @shiftId)`
		- `AND (@equipmentId IS NULL OR i.equipmentId = @equipmentId)`
		- `AND ((@requireMissingSop = 1 AND i.sopId IS NULL) OR (@requireMissingSop = 0 AND (@sopId IS NULL OR i.sopId = @sopId)))`
		- `AND (@startDate IS NULL OR i.occurredAt >= @startDate)`
		- `AND (@endDate IS NULL OR i.occurredAt < @endDate)`
		- `ORDER BY i.occurredAt`
	- Creates a new `SqliteCommand` named `command` with `sql` and `connection`.
	- Calls `AddFilterParameters(command, filterSet)` to add the parameters for the command.
	- Calls `ExecuteReader()` on `command` to execute the query and assigns the result to `reader`.
	- Begins a `while` loop that reads each row from `reader` and performs the following operations:
		- Calls `MapIncident(reader)` to map the current row to an `Incident` object.
		- Adds the mapped `Incident` object to the `incidents` list.
- The `catch` block catches any exceptions and returns an empty list if an exception occurs.
- Returns the `incidents` list containing the retrieved incidents.

#### Resources
- SqliteDataReader Class<sup>[14](#note14)</sup>
- SqliteCommand.ExecuteReader Method<sup>[15](#note15)</sup>
- SELECT<sup>[16](#note16)</sup>

### `void AddIncidentParameters(SqliteCommand command, Incident incident)`
#### Purpose
This helper method accepts a `SqliteCommand command` and an `Incident incident` as parameters and adds the necessary parameters to the command for inserting an incident. It does not return a value.

This method is used internally by the `InsertIncident` and `InsertIncidents` methods to ensure that the correct parameters are added to the SQL command when inserting incidents into the database.

#### Logic
- Uses `command.Parameters.AddWithValue` to add each parameter with the corresponding value from the `Incident` object:
	- `@occurredAt` with `incident.OccurredAt` and `ToString("yyyy-MM-dd HH:mm:ss")` to format the date and time for SQLite.
	- `@equipmentId` with `incident.EquipmentId`
	- `@shiftId` with `incident.ShiftId`
	- `@sopId` with `incident.SopId`, checking for `null` and using `DBNull.Value` if it is `null`.

#### Resources
- SqliteParameterCollection.AddWithValue(String, Object) Method<sup>[17](#note17)</sup>
- DBNull.Value Field<sup>[18](#note18)</sup>

### `void AddFilterParameters(SqliteCommand command, FilterSet filterSet)`
#### Purpose
This helper method accepts a `SqliteCommand command` and a `FilterSet filterSet` as parameters and adds the necessary parameters to the command for filtering incidents in the database. It does not return a value.

This method is used internally by the `GetIncidents` method to ensure that the correct parameters are added to the SQL command when retrieving incidents from the database based on the specified filters.

#### Logic
- Uses `command.Parameters.AddWithValue` to add each parameter with the corresponding value from the `FilterSet` object:
	- `@lineId` with `filterSet.LineId`, checking for `null` and using `DBNull.Value` if it is `null`.
	- `@shiftId` with `filterSet.ShiftId`, checking for `null` and using `DBNull.Value` if it is `null`.
	- `@equipmentId` with `filterSet.EquipmentId`, checking for `null` and using `DBNull.Value` if it is `null`.
	- `@sopId` with `filterSet.SopId`, checking for `null` and using `DBNull.Value` if it is `null`.
	- `@requireMissingSop` with `filterSet.RequireMissingSop`, checking if it is `true` and using `1` if it is `true` or `0` if it is `false`.
	- `@startDate` with `filterSet.StartDate` and `ToString("yyyy-MM-dd HH:mm:ss")` to format the date and time for SQLite, checking for `null` and using `DBNull.Value` if it is `null`.
	- `@endDate` with `filterSet.EndDate.Value.Date.AddDays(1)` so the selected end date is included in results and `ToString("yyyy-MM-dd HH:mm:ss")` to format the date and time for SQLite, checking for `null` and using `DBNull.Value` if it is `null`.

#### Resources
Uses resources already covered in previous methods.

### `Incident MapIncident(SqliteDataReader reader)`
#### Purpose
This helper method accepts a `SqliteDataReader reader` as a parameter and maps the current row from the reader to an `Incident` object. It returns the mapped `Incident` object.

This method is used internally by the `GetIncidents` method to convert the data retrieved from the database into `Incident` objects that can be used in the application.

#### Logic
- Creates a new `Incident` object named `incident` and immediately returns it.
- Calls `reader.GetInt32()`,`reader.GetString()`, and `reader.IsDBNull()` to retrieve the values for each property of the `Incident` object from the current row of the reader and assigns them to the corresponding properties of the `Incident` object:
	- `IncidentId` with `reader.GetInt32(0)`
	- `OccurredAt` with `DateTime.Parse(reader.GetString(1))`
	- `EquipmentId` with `reader.GetInt32(2)`
	- `ShiftId` with `reader.GetInt32(3)`
	- `SopId` with `reader.IsDBNull(4) ? (int?)null : reader.GetInt32(4)`

#### Resources
- SqliteDataReader.GetInt32 Method<sup>[19](#note19)</sup>
- SqliteDataReader.GetString(Int32) Method<sup>[20](#note20)</sup>
- DateTime.Parse Method<sup>[21](#note21)</sup>


<a name="note1"><sup>`1`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors
<br>
<a name="note2"><sup>`2`</sup></a>: https://learn.microsoft.com/en-us/aspnet/mvc/overview/older-versions/getting-started-with-ef-5-using-mvc-4/implementing-the-repository-and-unit-of-work-patterns-in-an-asp-net-mvc-application
<br>
<a name="note3"><sup>`3`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/object-and-collection-initializers
<br>
<a name="note4"><sup>`4`</sup></a>: https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/overview
<br>
<a name="note5"><sup>`5`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception.throwifnull
<br>
<a name="note6"><sup>`6`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteconnection
<br>
<a name="note7"><sup>`7`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitecommand
<br>
<a name="note8"><sup>`8`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitecommand.executenonquery
<br>
<a name="note9"><sup>`9`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using
<br>
<a name="note10"><sup>`10`</sup></a>: https://learn.microsoft.com/en-us/dotnet/standard/data/sqlite/parameters
<br>
<a name="note11"><sup>`11`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/verbatim
<br>
<a name="note12"><sup>`12`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions
<br>
<a name="note13"><sup>`13`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception
<br>
<a name="note14"><sup>`14`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitedatareader
<br>
<a name="note15"><sup>`15`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitecommand.executereader
<br>
<a name="note16"><sup>`16`</sup></a>: https://www.sqlite.org/lang_select.html
<br>
<a name="note17"><sup>`17`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteparametercollection.addwithvalue
<br>
<a name="note18"><sup>`18`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.dbnull.value
<br>
<a name="note19"><sup>`19`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitedatareader.getint32
<br>
<a name="note20"><sup>`20`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqlitedatareader.getstring
<br>
<a name="note21"><sup>`21`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.datetime.parse