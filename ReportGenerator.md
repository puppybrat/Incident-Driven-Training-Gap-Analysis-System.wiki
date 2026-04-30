# Application Layer - ReportGenerator.cs

## Overview

## Methods

### `ReportGenerator()`
#### Purpose
This is a parameterless constructor that initializes a new instance of the `ReportGenerator` class. It creates and stores references to the data persistence layer, which are used to access the database, retrieve incident data, and retrieve reference data.

#### Logic
- Creates a new `DatabaseManager`.
- Creates an `IncidentRepository`.
- Creates a `ReferenceDataRepository`.
- Stores those objects in private fields for later use.

These dependencies are necessary for generating reports. The `ReportGenerator` relies on these components to handle data access and retrieval, allowing it to focus on the logic of report generation without needing to manage database connections or queries directly.

#### Resources
- Constructors (C# programming guide)<sup>[1](#note1)</sup>
- Implementing the Repository and Unit of Work Patterns in an ASP.NET MVC Application (9 of 10)<sup>[2](#note2)</sup>
- Object and collection initializers (C# programming guide)<sup>[3](#note3)</sup>

### `ReportGenerator(DatabaseManager databaseManager)`
#### Purpose
This constructor accepts a `DatabaseManager` as a parameter, allowing for dependency injection. This is useful for testing, as it allows for the injection of a test database manager that can simulate database interactions without needing a real database connection.

#### Logic
- Accepts an existing `DatabaseManager` as a parameter.
- Assigns the provided `DatabaseManager` to the private field.
- Creates an `IncidentRepository` using the provided `DatabaseManager`.
- Creates a `ReferenceDataRepository` using the provided `DatabaseManager`.
- Stores those objects in private fields for later use.

This allows for the test unit to have control over the database interactions, allowing for more effective testing of the `ReportGenerator` logic without relying on a real database.

#### Resources
- .NET dependency injection <sup>[4](#note4)</sup>

### `ReportResult GenerateReport(ReportRequest reportRequest)`
### `List<Incident> ApplyFilters(ReportRequest reportRequest)`
### `List<ReportRow> BuildRows(List<Incident> incidents, ReportRequest reportRequest)`
### `List<ReportRow> BuildLinesByMissingSop(List<Incident> incidents, ReportRequest reportRequest)`
### `List<ReportRow> BuildGroupedReport(List<Incident> incidents, ReportRequest reportRequest)`
### `string BuildGroupValue(string line, string shift, string equipment, string sop, string groupingType)`
### `string GetPrimaryGroupSortValue(ReportRow row, string groupingType)`

<a name="note1"><sup>`1`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors
<a name="note2"><sup>`2`</sup></a>: https://learn.microsoft.com/en-us/aspnet/mvc/overview/older-versions/getting-started-with-ef-5-using-mvc-4/implementing-the-repository-and-unit-of-work-patterns-in-an-asp-net-mvc-application
<a name="note3"><sup>`3`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/object-and-collection-initializers
<a name="note4"><sup>`4`</sup></a>: https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/overview