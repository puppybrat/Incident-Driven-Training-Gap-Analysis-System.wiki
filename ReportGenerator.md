# Application Layer - ReportGenerator.cs

## Overview
`ReportGenerator.cs` represents report generation-related logic in the application layer. It receives a `ReportRequest` object containing the user's report selections, retrieves incident and reference data through the data persistence layer, and builds the final report result for display or export.

It performs this function by doing the following:

- Generates reports by applying filters to incidents, building grouped report rows, and evaluating incident counts against rule thresholds.
- Applies filters based on the report request.
- Builds rows based on the selected preset when a preset is available, or standard grouped report logic when no preset-specific behavior is needed.
- Retrieves reference data so IDs from incidents can be translated into readable line, shift, equipment, and SOP names.
- Builds groups based on the selected included fields.
- Builds the group display value based on the selected grouping type.
- Sorts rows based on the primary group value, incident count, flagged status, and remaining report fields.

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
#### Purpose
This method handles the overall report generation process. It takes a `ReportRequest` object as input, which contains the user's selections for report parameters, and returns a `ReportResult` object that contains the generated report data.

The process stays high-level and orchestrates the various steps involved in generating the report, delegating specific tasks to helper methods. This keeps the method organized and focused on the overall flow of report generation.

#### Logic
- Checks if `reportRequest` is null. If yes, stops the method and throws an exception.
- Calls `ApplyFilters()` to retrieve a list of incidents that match the filters specified in the `reportRequest`.
- Calls `BuildRows()` to convert the list of incidents into a list of `ReportRow` objects based on the grouping and included fields specified in the `reportRequest`.
- Creates a `RuleEvaluator` object and passes `_databaseManager` into it so the evaluator can access database-backed rule configuration.
- Calls `LoadCurrentRuleConfig()` to load the current rule configuration from the database into the `RuleEvaluator`. This ensures that the latest rules are applied when generating the report.
- Passes the report rows and rule configuration into `EvaluateThresholds()` and marks rows that meet threshold conditions. This allows the report to indicate which groups of incidents exceed certain thresholds defined in the rules.
- Creates and returns a new `ReportResult` object, containing the list of evaluated report rows and selected report settings copied from the original request for use by the user interface layer.

#### Resources
- ArgumentNullException.ThrowIfNull Method <sup>[5](#note5)</sup>

### `List<Incident> ApplyFilters(ReportRequest reportRequest)`
#### Purpose
This method takes a `ReportRequest` object as input and applies the specified filters to retrieve a list of `Incident` objects that match the criteria defined in the `reportRequest`. This is the first step in the report generation process, where the raw incident data is filtered down to only the relevant incidents based on user selections.

This method separates report filtering from report row building, allowing for better organization and maintainability of the code. It focuses solely on retrieving the correct set of incidents based on the filters.

#### Logic
- Checks if `reportRequest` is null. If yes, stops the method and throws an exception.
- Creates a local variable `filters` of type `FilterSet`. If the report request contains filters, it uses those; otherwise, it initializes `filters` with a new `FilterSet` object with default values.
- Calls `GetIncidents()` on the `_incidentRepository`, passing in the `filters` to retrieve a list of incidents that match the filter criteria, then returns the result.

#### Resources
- ?? and ??= operators - the null-coalescing operators <sup>[6](#note6)</sup>

### `List<ReportRow> BuildRows(List<Incident> incidents, ReportRequest reportRequest)`
#### Purpose
This method is a helper method that takes a list of `Incident` objects and a `ReportRequest` as input and builds a list of `ReportRow` objects based on the grouping type and included fields specified in the `reportRequest`.

It determines which row-building method to call based on the selected `PresetName`.

#### Logic
- Starts a `switch` expression using the `reportRequest.PresetName` value to determine which preset is selected.
- If `IncidentsPerMissingSopByLine` preset is selected, it calls `BuildLinesByMissingSop()`, passing in the `incidents` and `reportRequest`. This preset has specific logic that requires its own method, so it is separated from the other grouping types.
- If `IncidentsPerShiftByLine` preset is selected, it calls `BuildGroupedReport()`, passing in the `incidents` and `reportRequest`. This preset uses the standard grouping logic.
- If `IncidentsPerEquipment` preset is selected, it calls `BuildGroupedReport()`, passing in the `incidents` and `reportRequest`. This preset uses the standard grouping logic.
- If `IncidentsPerSopReference` preset is selected, it calls `BuildGroupedReport()`, passing in the `incidents` and `reportRequest`. This preset uses the standard grouping logic.
- If no preset is selected, it calls `BuildGroupedReport()`, passing in the `incidents` and `reportRequest`. This establishes the default behavior of using the standard grouping logic when no preset is selected.
- If the preset name does not match any of the defined cases, it still calls `BuildGroupedReport()`, passing in the `incidents` and `reportRequest`. This ensures that even if an unrecognized preset name is somehow passed in, the method will still attempt to build a report using the standard grouping logic rather than failing.

#### Resources
- switch expression - pattern matching expressions using the switch keyword <sup>[7](#note7)</sup>
- Pattern matching - the is and switch expressions, and operators and, or, and not in patterns <sup>[8](#note8)</sup>

### `List<ReportRow> BuildLinesByMissingSop(List<Incident> incidents, ReportRequest reportRequest)`
#### Purpose
This method is a helper method that takes a list of `Incident` objects and a `ReportRequest` as input and builds a list of `ReportRow` objects based on the grouping type and included fields specified in the `reportRequest`.

It is called from `BuildRows()` and is a special case for the missing SOP preset. It filters the incident list to only incidents where `SopId` has no value, then passes that filtered list to `BuildGroupedReport()` so the normal grouping logic can be reused.

#### Logic
- Creates a `List<Incident>` variable called `incidentsWithoutSop`.
- Uses LINQ to filter the input `incidents` list to only include incidents where the `SopId` is null, indicating that there is no SOP associated with those incidents. The filtered list is stored in `incidentsWithoutSop`.
- Calls `BuildGroupedReport()`, passing in the `incidentsWithoutSop` and `reportRequest`, to build the report rows based on the incidents that are missing an SOP.

#### Resources
- Enumerable.Where Method <sup>[9](#note9)</sup>
- Language Integrated Query (LINQ) <sup>[10](#note10)</sup>
- Lambda expressions and anonymous functions <sup>[11](#note11)</sup>
- Collection expressions - C# language reference <sup>[12](#note12)</sup>

### `List<ReportRow> BuildGroupedReport(List<Incident> incidents, ReportRequest reportRequest)`
#### Purpose
This method is a helper method that takes a list of `Incident` objects and a `ReportRequest` as input and builds a list of `ReportRow` objects based on the grouping type and included fields specified in the `reportRequest`.

It is called from `BuildRows()` and is the standard logic for building report rows for all presets except the missing SOP preset.

#### Logic
- Calls `GetAllReferenceData()` on the `_referenceDataRepository` to retrieve all reference data needed for building the report rows, such as line names, shift names, equipment names, and SOP names.
- Creates a dictionary for shifts. The key is the shift ID and the value is the shift name.
- Creates a dictionary for equipment. The key is the equipment ID and the value is the `Equipment` object as the method requires both the equipment name and the equipment `LineId` to supply line information for grouping and sorting.
- Creates a dictionary for production lines. The key is the line ID and the value is the line name.
- Creates a dictionary for SOP references. The key is the SOP ID and the value is the SOP name.
- Creates a `List<ReportRow>` variable called `rows`.
- Uses LINQ `Select()` operation to populate the list of incidents.
	- Each incident is represented by the variable `i`.
	- Looks up the shift name with `TryGetValue()` where the key is `i.ShiftId`. If the shift ID does not exist in the dictionary, it falls back to a generated label of `Shift {ShiftId}`.
	- Looks up the equipment associated with the incident using `TryGetValue()` where the key is `i.EquipmentId`. If the equipment ID does not exist in the dictionary, it throws an `InvalidOperationException` because equipment information is required.
	- Looks up the line name for the equipment's line id using `TryGetValue()` where the key is `equipment.LineId`. If the line ID does not exist in the dictionary, it throws an `InvalidOperationException` because line information is required.
	- Stores the `equipment.Name` in a local variable named `equipmentName`.
	- Sets the default `sopName` to "Missing SOP". If the incident has an associated SOP ID, it looks up the SOP name using `TryGetValue()` where the key is `i.SopId`. If the SOP ID does not exist in the dictionary, it falls back to the default "Missing SOP".
	- Creates a `string` variable called `groupedLine` and checks if `reportRequest.IncludeLine` is true. If yes, it includes the line name in the report row; otherwise, it sets the value to an empty string.
	- Creates a `string` variable called `groupedShift` and checks if `reportRequest.IncludeShift` is true. If yes, it includes the shift name in the report row; otherwise, it sets the value to an empty string.
	- Creates a `string` variable called `groupedEquipment` and checks if `reportRequest.IncludeEquipment` is true. If yes, it includes the equipment name in the report row; otherwise, it sets the value to an empty string.
	- Creates a `string` variable called `groupedSop` and checks if `reportRequest.IncludeSop` is true. If yes, it includes the SOP name in the report row; otherwise, it sets the value to an empty string.
	- Returns a temporary object where `groupedLine` is assigned to `Line`, `groupedShift` is assigned to `Shift`, `groupedEquipment` is assigned to `Equipment`, and `groupedSop` is assigned to `SOP`.
- After the `Select()` operation, each incident has been converted into a simple object that contains only the values needed for grouping:
	- `x.Line`
	- `x.Shift`
	- `x.Equipment`
	- `x.SOP`
- Incidents with the same values for all four fields are grouped together.
- Uses LINQ `Select()` operation to populate the list of grouped incident sets for a new `ReportRow` object.
- Calls `BuildGroupValue()` to build and order the display label by passing the following parameters:
	- `g.Key.Line`
	- `g.Key.Shift`
	- `g.Key.Equipment`
	- `g.Key.SOP`
	- `reportRequest.GroupingType`
- Assigns each key to a corresponding variable:
	- `Line`
	- `Shift`
	- `Equipment`
	- `SOP`
- Uses `Count()` to assign the amount of incidents of a group to `IncidentCount`.
- `rows` is now completed, containing one `ReportRow` for each grouping.
- Returns `rows` after sorting.
	- Calls `GetPrimaryGroupSortValue()` to get the value to sort by based on the grouping type.
	- Calls `OrderBy()` to sort the rows by the primary group value in ascending order.
	- Calls `ThenByDescending()` to sort the rows by incident count in descending order as a secondary sort condition.
	- Calls `ThenByDescending(r => r.IsFlagged)` as an additional sort condition. However, because threshold evaluation occurs later in `GenerateReport()`, this sort will only affect ordering if `IsFlagged` already has a meaningful value before threshold evaluation.
	- Calls `ThenBy()` to sort by the remaining values in this order:
		- GroupValue
		- Line
		- Shift
		- Equipment
		- SOP

#### Resources
- Dictionary<TKey,TValue> Class <sup>[13](#note13)</sup>
- Anonymous types (C# Programming Guide) <sup>[14](#note14)</sup>
- InvalidOperation Exception Class <sup>[15](#note15)</sup>

### `string BuildGroupValue(string line, string shift, string equipment, string sop, string groupingType)`
#### Purpose
This method is a helper method that receives the individual group values and the grouping type as `string`s for input and returns the display label as a `string`.

It is called from `BuildGroupedReport()` and is responsible for building the display label for each report row based on the grouping type and included fields.

#### Logic
- Creates a `List<string>` variable called `parts` to hold the different parts of the display label.
- Creates an `AddIfPresent()` local function that checks whether a `string` is not null, empty, or whitespace-only. If the value is present, it adds it to the `parts` list.
- Starts a `switch` statement using the `groupingType` value to determine which grouping type is selected.
- If `Shift` is selected, it calls `AddIfPresent(shift)` to add the shift name to the display label first, then it calls `AddIfPresent(line)`, `AddIfPresent(equipment)`, and `AddIfPresent(sop)` to add the remaining values.
- If `Equipment` is selected, it calls `AddIfPresent(equipment)` to add the equipment name to the display label first, then it calls `AddIfPresent(line)`, `AddIfPresent(shift)`, and `AddIfPresent(sop)` to add the remaining values.
- If `SOP` is selected, it calls `AddIfPresent(sop)` to add the SOP name to the display label first, then it calls `AddIfPresent(line)`, `AddIfPresent(shift)`, and `AddIfPresent(equipment)` to add the remaining values.
- If `Line` is selected, it calls `AddIfPresent(line)` to add the line name to the display label first, then it calls `AddIfPresent(shift)`, `AddIfPresent(equipment)`, and `AddIfPresent(sop)` to add the remaining values. This is also the default behavior in the event of unknown grouping type, to ensure that the display label is still built in a consistent way even if the grouping type is not recognized.
- Checks if `parts` contains at least one value, then builds the display label by joining the `parts` list with " | " as a separator.
- If `parts` is empty, it returns "All Incidents" as the display label, indicating that there are no specific group values to display and that the row represents all incidents.

#### Resources
- String.IsNullOrWhiteSpace(String) Method <sup>[16](#note16)</sup>

### `string GetPrimaryGroupSortValue(ReportRow row, string groupingType)`
#### Purpose
This method is a helper method that receives a `ReportRow` and the grouping type as a `string` for input and returns the value to sort by as a `string` based on the grouping type.

It is called from `BuildGroupedReport()` and is responsible for determining the primary sort value for each report row based on the grouping type.

#### Logic
- Starts a `switch` expression using the `groupingType` value to determine which grouping type is selected.
- If `Shift` is selected, it returns `row.Shift` as the primary sort value.
- If `Equipment` is selected, it returns `row.Equipment` as the primary sort value.
- If `SOP` is selected, it returns `row.SOP` as the primary sort value.
- If `Line` is selected, it returns `row.Line` as the primary sort value.
- The fallback default case is to return `row.GroupValue`, which will be the full display label. This ensures that even if the grouping type is not recognized, the method will still return a valid sort value.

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
<a name="note5"><sup>`5`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception.throwifnull
<br>
<a name="note6"><sup>`6`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-coalescing-operator
<br>
<a name="note7"><sup>`7`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression
<br>
<a name="note8"><sup>`8`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns
<br>
<a name="note9"><sup>`9`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.where
<br>
<a name="note10"><sup>`10`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/linq/
<br>
<a name="note11"><sup>`11`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions
<br>
<a name="note12"><sup>`12`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/collection-expressions
<br>
<a name="note13"><sup>`13`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2
<br>
<a name="note14"><sup>`14`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/anonymous-types
<br>
<a name="note15"><sup>`15`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception
<br>
<a name="note16"><sup>`16`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.string.isnullorwhitespace