# Test Unit - ExportManagerTests.cs

## Overview
`ExportManagerTests.cs` verifies CSV export behavior for both incident dataset export and report export.

These tests focus on confirming that the export manager can reject invalid export paths, avoid exporting when no incident data is available, export filtered incident datasets, and export generated report rows to CSV format.

## Test Setup and Cleanup
Each test uses a test database path from `TestPathHelper`. The setup method creates a `DatabaseManager` using that test path, initializes the database, and seeds reference data through `ReferenceDataRepository`.

The cleanup method clears SQLite connection pools and deletes the test database file if it exists.

This keeps the tests isolated so each test starts from a controlled database state with known reference data available.

## Tests
### `ExportDataset_ReturnsFailure_WhenPathIsInvalid()`
#### What It Tests
Checks that dataset export fails when the export path is invalid.

#### What It Asserts
- Calls `ExportDataset()` with an empty file path.
- Asserts that `result.Success` is `false`.
- Asserts that `result.Message` contains `"invalid"`.

#### What Passing Proves
A passing test proves that dataset export does not proceed when the selected export path is invalid, and that the user receives an invalid-location message.

### `ExportDataset_ReturnsFailure_WhenNoIncidentsMatchFilter()`
#### What It Tests
Checks that dataset export fails when there are no incident records available to export.

#### What It Asserts
- Creates a temporary CSV file path.
- Deletes the file first if it already exists.
- Calls `ExportDataset()` using an empty `FilterSet`.
- Asserts that `result.Success` is `false`.
- Asserts that `result.Message` contains `"no incident data"`.
- Asserts that the CSV file was not created.

#### What Passing Proves
A passing test proves that the export process does not create an empty export file when no incident data matches the filter.

### `ExportDataset_WritesOnlyFilteredRows_ToCsvFile()`
#### What It Tests
Checks that dataset export writes only incidents matching the selected filter.

#### What It Asserts
- Inserts two incident records into the test database.
- Asserts that both incident inserts succeed.
- Creates a `FilterSet` with `LineId = 1`.
- Calls `ExportDataset()` with that filter.
- Asserts that `result.Success` is `true`.
- Asserts that the export file exists.
- Reads the exported CSV file.
- Asserts that the file contains exactly two lines:
    - one header line,
    - one matching incident row.
- Asserts that the header is:
    - `OccurredAt,EquipmentId,ShiftId,SopId`
- Asserts that the exported data row is:
    - `2026-04-10 08:00:00,1,1,1`

#### What Passing Proves
A passing test proves that dataset export applies filters correctly and writes only the matching incident records to the CSV file.

### `ExportReport_ReturnsFailure_WhenPathIsInvalid()`
#### What It Tests
Checks that report export fails when the export path is invalid.

#### What It Asserts
- Creates a simple `ReportResult` containing one report row.
- Calls `ExportReport()` with an empty file path.
- Asserts that `result.Success` is `false`.
- Asserts that `result.Message` contains `"invalid"`.

#### What Passing Proves
A passing test proves that report export validates the destination path before writing a file.

### `ExportReport_WritesReportRows_ToCsvFile()`
#### What It Tests
Checks that report export writes report rows to a CSV file using the included report fields.

#### What It Asserts
- Creates a temporary CSV file path.
- Creates a ReportResult with:
    - `OutputType = "Table"`
    - `IncludeLine = true`
    - `IncludeShift = true`
    - `IncludeEquipment = false`
    - `IncludeSop = false`
    - two report rows
- Deletes the export file first if it already exists.
- Calls ExportReport().
- Asserts that `result.Success` is `true`.
- Asserts that the export file exists.
- Reads the exported CSV file.
- Asserts that the file contains exactly three lines:
    - one header line,
    - two report data rows.
- Asserts that the header is:
Line,Shift,IncidentCount,Status
- Asserts that the first data row is:
    - `Line 1,Shift 1,3,Flagged`
- Asserts that the second data row is:
    - `Line 2,Shift 2,1,Normal`

#### What Passing Proves
A passing test proves that report export respects the included report fields, writes the correct header, exports each report row, and converts flagged status into readable CSV output.