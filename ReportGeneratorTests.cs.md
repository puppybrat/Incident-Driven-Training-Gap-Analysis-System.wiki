# Test Unit - ReportGeneratorTests.cs

## Overview
`ReportGeneratorTests.cs` verifies report generation behavior in the application layer.

These tests focus on filtering, grouping, report result construction, missing SOP behavior, group value formatting, request metadata copying, and threshold evaluation integration. Since `ReportGenerator` builds report output from incident data, these tests help confirm that report rows are generated correctly from selected filters, grouping options, included fields, presets, and saved rule configuration.

## Test Setup and Cleanup
Each test uses a test database path from `TestPathHelper`. The setup method creates a `DatabaseManager` using that test path, initializes the database, and seeds reference data through `ReferenceDataRepository`.

The cleanup method clears SQLite connection pools and deletes the test database file if it exists.

This keeps the tests isolated so each test starts from a controlled database state with known reference data available.

## Tests
### `GenerateReport_GroupsMatchingIncidents_WhenGroupingFieldsMatch()`
#### What It Tests
Checks that `GenerateReport()` groups matching incidents together when the selected grouping fields match.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Inserts three incidents:
    - two incidents with the same equipment, shift, and SOP
    - one incident with different equipment and SOP
- Asserts that all three inserts succeed.
- Creates a `ReportRequest` with:
    - `PresetName = ReportPresetNames.IncidentsPerEquipment`
    - `EquipmentId = 1`
    - `StartDate = new DateTime(2026, 4, 10)`
    - `EndDate = new DateTime(2026, 4, 10)`
    - `GroupingType = "Equipment"`
    - `OutputType = "Table"`
    - `IncludeEquipment = true`
- Calls `generator.GenerateReport(request)`.
- Asserts that the result is not `null`.
- Asserts that `result.OutputType` is `Table`.
- Asserts that the report contains exactly `1` row.
- Asserts that the row has:
    - `Equipment = "Bottle Labeler"`
    - `GroupValue` containing `"Bottle Labeler"`
    - `IncidentCount = 2`

#### What Passing Proves
A passing test proves that report generation correctly filters incidents, groups matching incidents together, and counts only the incidents that belong to the requested equipment.

### `GenerateReport_ThrowsArgumentNullException_WhenRequestIsNull()`
#### What It Tests
Checks that `GenerateReport()` rejects a null report request.

#### What It Asserts
- Creates a `ReportGenerator` using the test database manager.
- Calls `generator.GenerateReport(null!)`.
- Asserts that an `ArgumentNullException` is thrown.

#### What Passing Proves
A passing test proves that `GenerateReport()` requires a valid `ReportRequest` object and protects itself from null request input.

### `GenerateReport_CopiesRequestMetadata_ToReportResult()`
#### What It Tests
Checks that `GenerateReport()` copies report request settings into the returned report result.

#### What It Asserts
- Creates a `ReportRequest` with:
    - `PresetName = ReportPresetNames.IncidentsPerShiftByLine`
    - `Filters = new FilterSet()`
    - `GroupingType = "Shift"`
    - `OutputType = "Chart"`
    - `IncludeLine = true`
    - `IncludeShift = true`
    - `IncludeEquipment = false`
    - `IncludeSop = true`
- Calls `generator.GenerateReport(request)`.
- Asserts that the returned `ReportResult` contains:
    - the same preset name
    - `OutputType = "Chart"`
    - `IncludeLine = true`
    - `IncludeShift = true`
    - `IncludeEquipment = false`
    - `IncludeSop = true`

#### What Passing Proves
A passing test proves that report generation preserves the report settings needed by the UI or export process after the report is generated.

### `GenerateReport_UsesMissingSopLabel_WhenIncidentHasNullSopId()`
#### What It Tests
Checks that `GenerateReport()` displays a missing SOP label when an incident has a null `SopId`.

#### What It Asserts
- Inserts an incident with:
    - `OccurredAt = new DateTime(2026, 4, 11, 8, 0, 0)`
    - `EquipmentId = 1`
    - `ShiftId = 1`
    - `SopId = null`
- Creates a `ReportRequest` with:
    - `PresetName = ReportPresetNames.None`
    - `Filters = new FilterSet()`
    - `GroupingType = "SOP"`
    - `OutputType = "Table"`
    - `IncludeSop = true`
- Calls `generator.GenerateReport(request)`.
- Asserts that the report contains exactly `1` row.
- Asserts that the row has:
    - `SOP = "Missing SOP"`
    - `GroupValue` containing `"Missing SOP"`
    - `IncidentCount = 1`

#### What Passing Proves
A passing test proves that report generation correctly converts a null SOP reference into the readable `"Missing SOP"` label.

### `GenerateReport_ReturnsOnlyMissingSopIncidents_WhenMissingSopPresetIsUsed()`
#### What It Tests
Checks that the missing SOP preset returns only incidents without a SOP reference.

#### What It Asserts
- Inserts two incidents:
    - one incident with `SopId = null`
    - one incident with `SopId = 1`
- Creates a `ReportRequest` with:
    - `PresetName = ReportPresetNames.IncidentsPerMissingSopByLine`
    - `Filters = new FilterSet()`
    - `GroupingType = "Line"`
    - `OutputType = "Table"`
    - `IncludeLine = true`
    - `IncludeSop = true`
- Calls `generator.GenerateReport(request)`.
- Asserts that the report contains exactly `1` row.
- Asserts that the row has:
    - `SOP = "Missing SOP"`
    - `IncidentCount = 1`

#### What Passing Proves
A passing test proves that the missing SOP preset excludes incidents with normal SOP references and reports only incidents where `SopId` is null.

### `GenerateReport_ReturnsAllIncidentsGroup_WhenNoFieldsAreIncluded()`
#### What It Tests
Checks that `GenerateReport()` creates a single `"All Incidents"` group when no included fields are selected.

#### What It Asserts
- Inserts two incidents with different equipment, shifts, and SOPs.
- Creates a `ReportRequest` with:
    - `PresetName = ReportPresetNames.None`
    - `Filters = new FilterSet()`
    - `GroupingType = "Line"`
    - `OutputType = "Table"`
    - `IncludeLine = false`
    - `IncludeShift = false`
    - `IncludeEquipment = false`
    - `IncludeSop = false`
- Calls `generator.GenerateReport(request)`.
- Asserts that the report contains exactly `1` row.
- Asserts that the row has:
    - `GroupValue = "All Incidents"`
    - `IncidentCount = 2`

#### What Passing Proves
A passing test proves that report generation can roll all incidents into one general group when no grouping display fields are included.

### `GenerateReport_BuildsGroupValueStartingWithShift_WhenGroupingTypeIsShift()`
#### What It Tests
Checks that `GenerateReport()` builds the group display value in the correct order when grouping by shift.

#### What It Asserts
- Inserts one valid incident.
- Creates a `ReportRequest` with:
    - `PresetName = ReportPresetNames.IncidentsPerShiftByLine`
    - `Filters = new FilterSet()`
    - `GroupingType = "Shift"`
    - `OutputType = "Table"`
    - `IncludeLine = true`
    - `IncludeShift = true`
    - `IncludeEquipment = true`
    - `IncludeSop = true`
- Calls `generator.GenerateReport(request)`.
- Asserts that the report contains exactly `1` row.
- Asserts that the row’s `GroupValue` equals:
    - `1st Shift | Bottle Line | Bottle Labeler | Bottle Labeler Operation`

#### What Passing Proves
A passing test proves that when the grouping type is `Shift`, the group display value begins with the shift and then includes the remaining selected fields in the expected order.

### `GenerateReport_FlagsRow_WhenIncidentCountExceedsThreshold()`
#### What It Tests
Checks that `GenerateReport()` integrates with rule configuration and flags a report row when the incident count exceeds the saved threshold.

#### What It Asserts
- Opens a database connection.
- Inserts or replaces the active `RuleConfig` row with:
    - `thresholdValue = 3`
    - `groupingType = "Equipment"`
    - `timeWindow = "7 days"`
    - `flagEnabled = 1`
- Inserts four incidents with the same equipment, shift, and SOP.
- Creates a `ReportRequest` with:
    - `PresetName = ReportPresetNames.IncidentsPerEquipment`
    - `Filters = new FilterSet()`
    - `GroupingType = "Equipment"`
    - `OutputType = "Table"`
    - `IncludeEquipment = true`
- Calls `generator.GenerateReport(request)`.
- Asserts that the report contains exactly `1` row.
- Asserts that the row has:
    - `Equipment = "Bottle Labeler"`
    - `IncidentCount = 4`
    - `IsFlagged = true`

#### What Passing Proves
A passing test proves that report generation applies the saved threshold rule and flags report rows when the incident count meets or exceeds the configured threshold.

### `ApplyFilters_ReturnsOnlyIncidentsForRequestedLine()`
#### What It Tests
Checks that `ApplyFilters()` returns only incidents matching the requested line filter.

#### What It Asserts
- Inserts two incidents:
    - one connected to equipment on line `1`
    - one connected to equipment on a different line
- Asserts that both inserts succeed.
- Creates a `ReportRequest` with:
    - `Filters = new FilterSet { LineId = 1 }`
    - `GroupingType = "Equipment"`
    - `OutputType = "Table"`
- Calls `generator.ApplyFilters(request)`.
- Asserts that the result is not `null`.
- Asserts that the result contains exactly `1` incident.
- Asserts that the returned incident has:
    - `EquipmentId = 1`
    - `OccurredAt = new DateTime(2026, 4, 10, 8, 0, 0)`

#### What Passing Proves
A passing test proves that `ApplyFilters()` passes the requested line filter through to incident retrieval and returns only matching incident records.

### `ApplyFilters_ThrowsArgumentNullException_WhenRequestIsNull()`
#### What It Tests
Checks that `ApplyFilters()` rejects a null report request.

#### What It Asserts
- Creates a `ReportGenerator` using the test database manager.
- Calls `generator.ApplyFilters(null!)`.
- Asserts that an `ArgumentNullException` is thrown.

#### What Passing Proves
A passing test proves that `ApplyFilters()` requires a valid `ReportRequest` object and protects itself from null request input.

### `ApplyFilters_UsesEmptyFilterSet_WhenFiltersAreNull()`
#### What It Tests
Checks that `ApplyFilters()` uses an empty filter set when the request’s `Filters` property is null.

#### What It Asserts
- Inserts one valid incident.
- Creates a `ReportRequest` with:
    - `Filters = null!`
    - `GroupingType = "Line"`
    - `OutputType = "Table"`
- Calls `generator.ApplyFilters(request)`.
- Asserts that the result contains exactly `1` incident.

#### What Passing Proves
A passing test proves that `ApplyFilters()` can safely handle a report request with null filters by using a default empty `FilterSet`.