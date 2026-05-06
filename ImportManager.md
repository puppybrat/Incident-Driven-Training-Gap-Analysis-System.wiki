# Application Layer - ImportManager.cs

## Overview
`ImportManager.cs` represents import-related logic in the application layer.

It performs this function by doing the following:


## Methods

### `ImportManager()`
#### Purpose
This is a parameterless constructor that initializes a new instance of the `ImportManager` class. It creates and stores references to the data persistence layer, which are used to access the database, retrieve incident data, and retrieve reference data.

#### Logic
- Creates an `IncidentRepository`.
- Creates a `ReferenceDataRepository`.
- Stores those objects in private fields for later use.

These dependencies are necessary for importing data. The `ImportManager` relies on these components to handle data access and retrieval, allowing it to focus on the logic of data import without needing to manage database connections or queries directly.

#### Resources
- Constructors (C# programming guide)<sup>[1](#note1)</sup>
- Implementing the Repository and Unit of Work Patterns in an ASP.NET MVC Application (9 of 10)<sup>[2](#note2)</sup>
- Object and collection initializers (C# programming guide)<sup>[3](#note3)</sup>

### `ImportManager(DatabaseManager databaseManager)`
#### Purpose
This constructor accepts a `DatabaseManager` as a parameter, allowing for dependency injection. This is useful for testing, as it allows for the injection of a test database manager that can simulate database interactions without needing a real database connection.

#### Logic
- Accepts an existing `DatabaseManager` as a parameter.
- Creates an `IncidentRepository` using the provided `DatabaseManager`.
- Creates a `ReferenceDataRepository` using the provided `DatabaseManager`.
- Stores those objects in private fields for later use.

This allows for the test unit to have control over the database interactions, allowing for more effective testing of the `ImportManager` logic without relying on a real database.

#### Resources
- .NET dependency injection <sup>[4](#note4)</sup>

### `ImportSummary ImportCsv(string filePath)`
#### Purpose
This method accepts a `string filePath` as a parameter, representing the path to the CSV file to be imported. It returns `ImportSummary`, containing the import operation results.

This process stays high-level and orchestrates the various steps involved in importing data from a CSV file, delegating specific tasks to helper methods.

#### Logic
- Creates an `ImportSummary` named `summary`.
- Calls `ValidateFileFormat(filePath)` to check whether the file path points to a valid CSV file. If it is not valid, it adds an error message to the import summary indicating that the file must be a CSV file and returns the summary.
- Creates a local variable named `rows` for a `List<string[]>` to store individual rows of the CSV.
- Calls `ParseRows(filePath)` to read the CSV file and store the result in `rows`.
- Opens an `IOException` catch block if the file cannot be read. If the exception occurs, it adds an error message to the import summary indicating that the file could not be read and returns the summary.
- Opens a general catch block for other exception types. If the exception occurs, it adds an error message to the import summary indicating that the file could not be parsed and returns the summary.
- Checks whether `rows.Count` is equal to 0. If true, it adds an error message to the import summary indicating that the file is empty and returns the summary.
- Stores the first parsed row in a variable named `headerRow`, corresponding to the header row of the CSV.
- Calls `IsSupportedHeader(headerRow)` to check if the CSV's header matches the expected format. If false, it adds an error message to the import summary indicating that the CSV header is invalid and returns the summary.
- Loads the reference data with `_referenceDataRepository.GetAllReferenceData()` to compare and verify if the imported data is valid.
- Creates a local variable named `validIncidents` for a `List<Incident>` to store incident objects that pass row validation.
- Starts a `for` loop with the following conditions:
	- `int rowIndex = 1` to start after the header row.
	- `rowIndex < rows.Count` to visit each remaining row.
	- `rowIndex++` to increment the index with each loop.
- The loop performs the following:
	- Fetches the current CSV row with `rows[rowIndex]` and stores it in `string[] rowData`.
	- Calls `IsBlankRow(rowData)` to check if the row is blank. If true, it skips the current row with `continue`.
	- Calls `ProcessRow(rowData)` to validate the row and return an `Incident` if valid, accepting a potential `null` value.
	- If `incident == null`, adds `1` to the `RejectedCount` and adds a message to the import summary indicating which row has the error, and what the error is with string interpolation and skips the rest of the loop with `continue`.
	- Adds the processed `incident` to `validIncidents`.
- Checks if `validIncidents` is equal to 0. If true, it checks if `summary.Messages` is equal to 0. If true, it adds a message to the import summary indicating that no valid incident rows were found and returns the summary.
- Calls `InsertValidatedRecords(validIncidents)` to insert valid incidents. If insertion fails, `validIncidents.Count` is added to `summary.RejectedCount` and it adds a message to the import summary indicating that the import failed and returns the summary.
- Saves the count of inserted valid incidents to `summary.InsertedCount`.
- Checks if `summary.RejectedCount` is equal to zero. If true, it adds a message to the import summary indicating all records were imported successfully.
- If `summary.RejectedCount` is not equal to zero, it adds a message to the import summary indicating import completed with rejected rows and returns the summary.
- If any exception occurs, it triggers the `catch` block and adds a message to the import summary indicating that an error occurred during import and returns the summary.

#### Resources
- Exception-handling statements - throw, try-catch, try-finally, and try-catch-finally<sup>[5](#note5)</sup>
- IOException Class<sup>[6](#note6)</sup>
- String interpolation using $<sup>[7](#note7)</sup>

### `bool ValidateFileFormat(string filePath)`
#### Purpose
This helper method accepts a `string filePath` as a parameter, representing the path to the CSV file to be imported. It returns a `bool` indicating success or failure.

This method  validates that the provided file path points to a file with a `.csv` extension, ensuring that the import process only attempts to parse files in the expected format.

#### Logic
- Calls `IsNullOrWhiteSpace(filePath)` to check if the file path is null, empty, or contains only whitespace. If true, it returns `false`.
- Checks if `filePath` exists with `File.Exists(filePath)`. If false, it returns `false`.
- Uses `GetExtension(filePath)` to fetch the extension and save it to `extension`.
- Compares the `extension` to `.csv` using `Equals` with `StringComparison.OrdinalIgnoreCase` to ignore case sensitivity. If true, it returns `true`. Otherwise, it returns `false`.
- Returns `false` with a `catch` block if any exceptions occur during the validation process.

#### Resources
- String.IsNullOrWhiteSpace(String) Method<sup>[8](#note8)</sup>
- File.Exists(String) Method<sup>[9](#note9)</sup>
- Path.GetExtension Method<sup>[10](#note10)</sup>
- String.Equals Method<sup>[11](#note11)</sup>

### `List<string[]> ParseRows(string filePath)`
#### Purpose
This method accepts a `string filePath` as a parameter, representing the path to the CSV file to be imported. It returns a `List<string[]>`, where each `string[]` represents a row of data from the CSV file.

This method reads the CSV file line by line, parses each line into an array of strings (representing individual cell values), and collects these arrays into a list for further processing.

#### Logic
- Creates a `List<string[]>` named `rows` to store the parsed rows.
- Starts a `foreach` loop to read each line of the file at `filePath` using `File.ReadLines(filePath)`:
	- Calls `IsNullOrWhiteSpace(line)` to check if the line is blank. If true, it skips the current line with `continue`.
	- Calls `ParseCsvLine(line)` to parse the line into a `string[]` and stores it in `string[] rows`.
- Returns `rows`.

#### Resources
- File.ReadLines Method<sup>[12](#note12)</sup>

### `Incident? ProcessRow(string[] rowData)`
#### Purpose
This method accepts a `string[] rowData` as a parameter, representing the individual cell values of a CSV row. It returns an `Incident` object if the row data is valid, or `null` if the row data is invalid.

This method performs validation on the individual row data, checking for required fields, correct data formats, and valid reference data values.

#### Logic
- Clears the previous row error message with `_lastRowErrorMessage = string.Empty`.
- Checks if `rowData` is null, or if `rowData.Length` is not equal to the expected number of columns. If true, it sets `_lastRowError` to indicate that the row does not have the expected number of columns and returns `null`.
- Creates an array named `formats` for accepted date/time formats to validate against.
- Calls `DateTime.TryParseExact` to validate the date field in `rowData` against the accepted formats. It uses the following:
	- `rowData[0]` is the location of `OccurredAt`. `Trim()` is used to remove extra spaces.
	- `formats` is the array of accepted date/time formats.
	- `CultureInfo.InvariantCulture` is used to ensure consistent parsing regardless of the system's regional settings.
	- `DateTimeStyles.None` is used to specify that no special styles are applied during parsing.
	- `out DateTime occurredAt` is the output variable that will hold the parsed date if successful.
- If false, it sets `_lastRowError` to indicate that the date format is invalid and returns `null`.
- Checks if `occurredAt` is in the future compared to `DateTime.Now`. If true, it sets `_lastRowError` to indicate that the date cannot be in the future and returns `null`.
- Calls `TryParse` to validate the equipment ID field in `rowData`. It uses the following:
	- `rowData[1]` is the location of `EquipmentId`. `Trim()` is used to remove extra spaces.
	- `out int equipmentId` is the output variable that will hold the parsed integer if successful.
	- Checks if `equipmentId` is less than or equal to 0.
- If false, it sets `_lastRowError` to indicate that the equipment ID must be a valid positive integer and returns `null`.
- Calls `TryParse` to validate the shift ID field in `rowData`. It uses the following:
	- `rowData[2]` is the location of `ShiftId`. `Trim()` is used to remove extra spaces.
	- `out int shiftId` is the output variable that will hold the parsed integer if successful.
	- Checks if `shiftId` is less than or equal to 0.
- If false, it sets `_lastRowError` to indicate that the shift ID must be a valid positive integer and returns `null`.
- Creates a nullable integer named `sopId`.
- Ges the fourth column value with `rowData[3].Trim()` and stores it in `string sopValue`.
- Checks if `sopValue` is not null or whitespace with `IsNullOrWhiteSpace(sopValue)`. If false, it leaves `sopId` as null. If true, it attempts to parse `sopValue` as an integer:
	- Calls `TryParse` to validate the SOP ID field in `sopValue`. It uses the following:
		- `sopValue` is the value to parse.
		- `out int parsedSopId` is the output variable that will hold the parsed integer if successful.
		- Checks if `parsedSopId` is less than or equal to 0.
	- If false, it sets `_lastRowError` to indicate that the SOP ID must be blank or a valid positive integer if provided and returns `null`.
- Assigns `parsedSopId` to `sopId`.
- Checks if the `equipmentId` exists in the reference data with `_referenceDataRepository.Equipment.Any(e => e.Id == equipmentId)`. If false, it sets `_lastRowError` to indicate that the equipment ID does not exist in reference data and returns `null`.
- Checks if the `shiftId` exists in the reference data with `_referenceDataRepository.Shifts.Any(s => s.Id == shiftId)`. If false, it sets `_lastRowError` to indicate that the shift ID does not exist in reference data and returns `null`.
- If `sopId` has a value, it creates a value named `matchingSop` of type `Domain.SOP?` to accept an SOP object or `null`.
- If `matchingSop` equals `null`, it sets `_lastRowError` to indicate that the SOP ID does not exist in reference data and returns `null`.
- Checks if `matchingSop` has a `EquipmentId` that does not match the provided `equipmentId`. If true, it sets `_lastRowError` to indicate that the SOP ID is not valid for the provided equipment and returns `null`.
- Creates a new `Incident` object named `incident` using the validated values from the CSV row:
	- `OccurredAt`
	- `EquipmentId`
	- `ShiftId`
	- `SopId`
- Calls `IsCompleteForCreation()` on the `incident` object to check if the `incident` has the required values for creation. If false, it sets `_lastRowError` to indicate that the incident data is incomplete or invalid and returns `null`.
- Returns the `incident`.

#### Resources
- Nullable reference types<sup>[13](#note13)</sup>
- DateTime.TryParseExact Method<sup>[14](#note14)</sup>
- CultureInfo.InvariantCulture Property<sup>[15](#note15)</sup>
- Int32.TryParse Method<sup>[16](#note16)</sup>
- Enumerable.Any Method<sup>[17](#note17)</sup>
- Enumerable.FirstOrDefault Method<sup>[18](#note18)</sup>

### `InsertValidatedRecords()`
#### Purpose
#### Logic
#### Resources

### `IsSupportedHeader()`
#### Purpose
#### Logic
#### Resources

### `IsBlankRow()`
#### Purpose
#### Logic
#### Resources

### `ParseCsvLine()`
#### Purpose
#### Logic
#### Resources


<a name="note1"><sup>`1`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors
<br>
<a name="note2"><sup>`2`</sup></a>: https://learn.microsoft.com/en-us/aspnet/mvc/overview/older-versions/getting-started-with-ef-5-using-mvc-4/implementing-the-repository-and-unit-of-work-patterns-in-an-asp-net-mvc-application
<br>
<a name="note3"><sup>`3`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/object-and-collection-initializers
<br>
<a name="note4"><sup>`4`</sup></a>: https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/overview
<br>
<a name="note5"><sup>`5`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements
<br>
<a name="note6"><sup>`6`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.io.ioexception
<br>
<a name="note7"><sup>`7`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/interpolated
<br>
<a name="note8"><sup>`8`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.string.isnullorwhitespace
<br>
<a name="note9"><sup>`9`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.io.file.exists
<br>
<a name="note10"><sup>`10`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.io.path.getextension
<br>
<a name="note11"><sup>`11`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.string.equals
<br>
<a name="note12"><sup>`12`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.io.file.readlines
<br>
<a name="note13"><sup>`13`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references
<br>
<a name="note14"><sup>`14`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.datetime.tryparseexact
<br>
<a name="note15"><sup>`15`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo.invariantculture
<br>
<a name="note16"><sup>`16`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.int32.tryparse
<br>
<a name="note17"><sup>`17`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.any
<br>
<a name="note18"><sup>`18`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.firstordefault