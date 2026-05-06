# Application Layer - ExportManager.cs

## Overview
`ExportManager.cs` represents export-related logic in the application layer.

It performs this function by doing the following:
- Exports incident datasets to CSV files.
- Exports generated reports to CSV files.
- Validates export file paths before writing files.
- Handles CSV file writing operations.
- Builds report export headers and row values based on the report fields included in the generated report.
- Contains utility methods for formatting CSV content, such as escaping special characters.

## Methods

### `ExportManager()`
#### Purpose
This is a parameterless constructor that initializes a new instance of the `ExportManager` class. It creates and stores references to the data persistence layer, which are used to access the database, retrieve incident data, and retrieve reference data.

#### Logic
- Creates an `IncidentRepository`.
- Stores the object in a private field for later use.

This dependency is necessary for generating reports. The `ExportManager` relies on this component to handle data access and retrieval, allowing it to focus on the logic of export management without needing to manage database connections or queries directly.

#### Resources
- Constructors (C# programming guide)<sup>[1](#note1)</sup>
- Implementing the Repository and Unit of Work Patterns in an ASP.NET MVC Application (9 of 10)<sup>[2](#note2)</sup>
- Object and collection initializers (C# programming guide)<sup>[3](#note3)</sup>

### `ExportManager(DatabaseManager databaseManager)`
#### Purpose
This constructor accepts a `DatabaseManager` as a parameter, allowing for dependency injection. This is useful for testing, as it allows for the injection of a test database manager that can simulate database interactions without needing a real database connection.

#### Logic
- Creates an `IncidentRepository` using the provided `DatabaseManager`.
- Stores the object in a private field for later use.

This allows for the test unit to have control over the database interactions, allowing for more effective testing of the `ExportManager` logic without relying on a real database.

#### Resources
- .NET dependency injection <sup>[4](#note4)</sup>

### `ExportSummary ExportDataset(string filePath, FilterSet filterSet)`
#### Purpose
This method accepts a `string filePath`, representing the destination CSV path for the export, and a `FilterSet filterset` containing the filters for incident export. It returns an `ExportSummary` indicating whether or not the export succeeded.

This method exports incident dataset records to a CSV file by formatting them as CSV content.

#### Logic
- Creates a new `ExportSummary` object named `summary`.
- Begins a `try` block containing the following:
	- Checks whether `filterset` is null. If true, assigns a default filter set.
	- Calls `ValidateExportLocation(filePath)` to check if the export destination is invalid. If true, it write a message to `summary` indicating that the export location is invalid and returns the summary.
	- Calls `_incidentRepository.GetIncidents(filterSet)` and stores the result in a list named `incidents`.
	- Checks if `incidents.Count` equals 0. If true, it writes a message to `summary` indicating that there is no incident data available to export and returns the summary.
	- Creates a new `StringBuilder` named `csvBuilder`.
	- Adds the header row with `AppendLine` with the following values:
		- `OccurredAt`
		- `EquipmentId`
		- `ShiftId`
		- `SopId`
	- Starts a `foreach` loop for each `incident` in `incidents` that does the following:
		- Creates a list of `string` named `values` for one CSV row with the following values:
			- `incident.OccurredAt` with `ToString()` to format the incident, with `EscapeCsv` for additional formatting
			- `incident.EquipmentId` with `ToString()` to convert the equipment ID to text
			- `incident.ShiftId` with `ToString()` to convert the shift ID to text
			- `incident.SopId` with a null-conditional `?.` to call `ToString()` to convert the SOP ID to text if it has a value, or with `??` to use `string.Empty` for a `null` instead.
		- Calls `AppendLine()` to join each value in `values` with a `,` to add the row to the CSV builder.
	- Calls `WriteCsvFile(filePath, csvBuilder.ToString())` to write the CSV content to the selected file path after converting the CSV content into a string. If the operation fails, it writes a message to `summary` indicating that the file could not be written and returns the summary.
	- Indicates a successful export with `summary.Success` as `true`.
	- Writes a message to `summary` indicating that the export was successful.
	- Returns `summary`.
- The `catch` block catches any exceptions and writes a message to `summary` indicating that an error was encountered and returns the summary.

#### Resources
- StringBuilder Class <sup>[5](#note5)</sup>
- String.Join Method <sup>[6](#note6)</sup>

### `ExportSummary ExportReport(string filePath, ReportResult reportResult)`
#### Purpose
This method accepts a `string filePath`, representing the destination CSV path for the export, and a `ReportResult reportResult` containing the report data for export. It returns an `ExportSummary` indicating whether or not the export succeeded.

This method exports a generated report to a CSV file by formatting it as CSV content.

#### Logic
- Creates a new `ExportSummary` named `summary`.
- Begins a `try` block containing the following:
	- Checks if `reportResult` is `null`. If true, it writes a message to `summary` indicating that there is no report available to export and returns the summary.
	- Calls `ValidateExportLocation(filePath)` to check if the export destination is invalid. If true, it write a message to `summary` indicating that the export location is invalid and returns the summary.
	- Checks if `reportResult.Rows` is `null` or if `reportResult.Rows.Count` equals 0. If true, it writes a message to `summary` indicating that there is no report data available to export and returns the summary.
	- Calls `BuildReportHeaders(reportresult)` to build the CSV report column header row based on the enabled columns and assigns it to a list of `strings` named `headers`.
	- Checks if `headers.Count` equals 0. If true, it writes a message to `summary` that the report has no columns to export and returns the summary.
	- Creates a new `StringBuilder` named `csvBuilder`.
	- Calls `AppendLine()` to join the header names together with `,` separating them.
	- Begins a `foreach` loop for each `row` in `reportResult.Rows` that does the following:
		- Calls `BuildReportRowValues(reportResult, row)` to create a list of `strings` named `values`.
		- Calls `AppendLine()` to join each value in `values` with a `,` to add the row to the CSV builder.
	- Calls `WriteCsvFile(filePath, csvBuilder.ToString())` to write the CSV content to the selected file path after converting the CSV content into a string. If the operation fails, it writes a message to `summary` indicating that the file could not be written and returns the summary.
	- Indicates a successful export with `summary.Success` as `true`.
	- Writes a message to `summary` indicating that the export was successful.
	- Returns `summary`.
- The `catch` block catches any exceptions and writes a message to `summary` indicating that an error was encountered and returns the summary.

#### Resources
Uses resources already covered in previous methods.

### `bool ValidateExportLocation(string filePath)`
#### Purpose
This method accepts a `string filePath`, representing the destination CSV path for the export. It returns a `bool` to indicate whether or not the operation succeeded.

This method validates whether the selected export location is valid and whether or not it's a CSV file. This makes sure no additional operations are ran on a blank path or non-CSV file path.

#### Logic
- Begins a `try` block containing the following:
	- Calls `IsNullOrWhiteSpace(filePath)` to check if the file path is missing, empty, or only whitespace. If true, it returns `false`.
	- Calls `Path.GetDirectoryName(filePath)` to retrieve the directory of the file path and stores it in a nullable string named `directory`.
	- Calls `IsNullOrWhiteSpace(directory)` to check if the directory value is missing, empty, or only whitespace. If true, it returns `false`.
	- Calls `Directory.Exists(directory)` to check if the directory does not exist. If true, it returns `false`.
	- Calls `Path.GetExtension(filePath)` to retrieve the file extension and assign it to `extension`.
	- Compares the file extension with `Equals()` and `StringComparison.OrdinalIgnoreCase` to determine whether `extension` is equal to `.csv` and returns the result.
- The `catch` block catches any exceptions and returns `false` if an exception occurs.

#### Resources
- Path.GetDirectoryName Method <sup>[7](#note7)</sup>
- Directory.Exists(String) Method <sup>[8](#note8)</sup>
- Path.GetExtension Method <sup>[9](#note9)</sup>

### `bool WriteCsvFile(string filePath, string csvData)`
#### Purpose
This method accepts a `string filePath`, representing the destination CSV path for the export, and a `string csvData` containing the full CSV text to be written. It returns a `bool` to indicate whether or not the operation succeeded.

This method handles writing text data to a CSV file.

#### Logic
- Begins a `try` block that calls `File.WriteAllText()` to write the `csvData` to `filePath` using `Encoding.UTF8` and returns `true`.
- The `catch` block catches any exceptions and returns `false` if an exception occurs.

#### Resources
- Encoding.UTF8 Property <sup>[10](#note10)</sup>
- File.WriteAllText Method <sup>[11](#note11)</sup>

### `List<string> BuildReportHeaders(ReportResult reportResult)`
#### Purpose
This method accepts a `ReportResult reportResult`, representing the report data that indicates which fields were included in the generated report. It returns a `List<string>` containing a list of text values, representing the CSV column headers.

This method builds the CSV header rows for an exported report by deciding which report columns should appear based on the fields stored in `ReportResult`. 

#### Logic
- Creates an empty `List<string>` named `headers`.
- Checks which values are included in `reportResult` and adds them to `headers` if present. These values are:
	- `Line`
	- `Shift`
	- `Equipment`
	- `SOP`
- Adds `IncidentCount` to `headers`.
- Adds `Status` to `headers`.
- Returns `headers`.

#### Resources
Uses resources already covered in previous methods.

### `List<string> BuildReportRowValues(ReportResult reportResult, ReportRow row)`
#### Purpose
This method accepts a `ReportResult reportresult`, representing the report data that indicates which fields were included in the generated report, and a `ReportRow row`, representing the specific report row being exported. It returns a `List<string>` containing a list of text values, representing the CSV column values.

#### Logic
- Creates an empty `List<string>` named `values`.
- Checks which values are included in `reportResult` and adds them to `values` if present. These values are:
	- `Line`
	- `Shift`
	- `Equipment`
	- `SOP`
- Adds `IncidentCount` to `values`.
- Adds `Status` to `values`.
- Returns `values`.

#### Resources
Uses resources already covered in previous methods.

### `string EscapeCsv(string? value)`
#### Purpose
This method is a utility helper that accepts any `string? value` and makes it safe for CSV output, returning the final `string`.

This method is necessary for CSV files because common characters such as line breaks and commas have meaning, so any imported values containing it can disrupt the CSV.

#### Logic
- Checks if `value` is `null`. If true, `value` becomes `string.Empty`.
- Checks if `value` contains `"`. If true, it uses `Replace()` to escape each `"` with `""`.
- Checks if `value` contains `,` or `"` or `\n` or `\r`. If true, it returns the value wrapped in `""` with string interpolation.
- Returns `value`.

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
<a name="note5"><sup>`5`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.text.stringbuilder
<br>
<a name="note6"><sup>`6`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.string.join
<br>
<a name="note7"><sup>`7`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.io.path.getdirectoryname
<br>
<a name="note8"><sup>`8`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.io.directory.exists
<br>
<a name="note9"><sup>`9`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.io.path.getextension
<br>
<a name="note10"><sup>`10`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.text.encoding.utf8
<br>
<a name="note11"><sup>`11`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.io.file.writealltext