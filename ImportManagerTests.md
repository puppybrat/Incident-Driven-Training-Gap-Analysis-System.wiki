# Test Unit - ImportManagerTests.cs

## Overview
`ImportManagerTests.cs` verifies CSV import behavior for incident data.

These tests focus on file format validation, header validation, empty file handling, valid row importing, invalid row rejection, reference data validation, blank SOP handling, SOP/equipment relationship validation, and import summary results.

## Test Setup and Cleanup
Each test uses a test database path from `TestPathHelper`. The setup method creates a `DatabaseManager` using that test path, initializes the database, and seeds reference data through `ReferenceDataRepository`.

The cleanup method clears SQLite connection pools and deletes the test database file if it exists.

This keeps each import test isolated and gives the import process a controlled set of reference data to validate against.

## Tests
### `ImportCsv_ReturnsError_WhenFileIsNotCsv()`
#### What It Tests
Checks that `ImportCsv()` rejects a selected file that is not a CSV file.

#### What It Asserts
- Calls `ImportCsv()` using `not-csv.txt`.
- Asserts that `result.InsertedCount` is `0`.
- Asserts that at least one result message contains `"CSV"`.

#### What Passing Proves
A passing test proves that the import process validates the selected file type before attempting to import incident records.

### `ImportCsv_ReturnsError_WhenHeaderIsInvalid()`
#### What It Tests
Checks that `ImportCsv()` rejects a CSV file with an invalid header row.

#### What It Asserts
- Calls `ImportCsv()` using `invalid-headers.csv`.
- Asserts that `result.InsertedCount` is `0`.
- Asserts that at least one result message contains `"header"`.

#### What Passing Proves
A passing test proves that the import process checks the CSV header before processing data rows. This helps prevent the system from importing rows with unexpected or misordered columns.

### `ImportCsv_ReturnsError_WhenFileIsEmpty()`
#### What It Tests
Checks that `ImportCsv()` rejects an empty CSV file.

#### What It Asserts
- Calls `ImportCsv()` using `empty.csv`.
- Asserts that `result.InsertedCount` is `0`.
- Asserts that `result.RejectedCount` is `0`.
- Asserts that at least one result message contains `"empty"`.

#### What Passing Proves
A passing test proves that the import process detects an empty file and reports it without inserting or rejecting row data.

### `ImportCsv_ImportsAllRows_WhenFileIsValid()`
#### What It Tests
Checks that `ImportCsv()` imports all rows from a valid CSV file.

#### What It Asserts
- Calls `ImportCsv()` using `valid-incidents.csv`.
- Retrieves incidents from the repository after import.
- Asserts that the result is not `null`.
- Asserts that `result.InsertedCount` is `3`.
- Asserts that `result.RejectedCount` is `0`.
- Asserts that at least one message contains `"successfully"`.
- Asserts that the database contains `3` imported incidents.

#### What Passing Proves
A passing test proves that a correctly formatted CSV file with valid incident rows is imported successfully and persisted to the database.

### `ImportCsv_ImportsValidRows_AndRejectsInvalidRows()`
#### What It Tests
Checks that `ImportCsv()` can partially import a file by accepting valid rows and rejecting invalid rows.

#### What It Asserts
- Calls `ImportCsv()` using `malformed-incidents.csv`.
- Retrieves incidents from the repository after import.
- Asserts that the result is not `null`.
- Asserts that `result.InsertedCount` is `2`.
- Asserts that `result.RejectedCount` is `1`.
- Asserts that at least one message contains `"rejected"`.
- Asserts that the database contains `2` imported incidents.

#### What Passing Proves
A passing test proves that the import process does not fail the entire file when only some rows are invalid. It imports valid rows, rejects invalid rows, and reports the partial result.

### `ImportCsv_RejectsRows_WithFutureOccurredAt()`
#### What It Tests
Checks that `ImportCsv()` rejects rows with an incident occurrence date in the future.

#### What It Asserts
- Calls `ImportCsv()` using `future-date.csv`.
- Asserts that `result.InsertedCount` is `0`.
- Asserts that `result.RejectedCount` is `1`.
- Asserts that at least one result message contains `"future"`.

#### What Passing Proves
A passing test proves that imported incident rows cannot use a future `OccurredAt` value.

### `ImportCsv_RejectsRows_WithInvalidReferenceData()`
#### What It Tests
Checks that `ImportCsv()` rejects rows containing invalid reference IDs.

#### What It Asserts
- Calls `ImportCsv()` using `invalid-reference.csv`.
- Asserts that `result.InsertedCount` is `0`.
- Asserts that `result.RejectedCount` is greater than `0`.

#### What Passing Proves
A passing test proves that import validation checks imported IDs against seeded reference data before saving rows. This helps prevent incident records from referencing equipment, shifts, or SOPs that do not exist.

### `ImportCsv_AllowsBlankSopId()`
#### What It Tests
Checks that `ImportCsv()` allows a blank `SopId` value.

#### What It Asserts
- Creates a temporary CSV file with the correct header and one incident row where the `SopId` column is blank.
- Calls `ImportCsv()` using that file.
- Retrieves incidents from the repository after import.
- Asserts that the result is not null.
- Asserts that `result.InsertedCount` is `1`.
- Asserts that `result.RejectedCount` is `0`.
- Asserts that the database contains `1` incident.
- Asserts that the imported incident’s `SopId` is `null`.

#### What Passing Proves
A passing test proves that SOP is optional during CSV import. It also proves that a blank `SopId` is stored as a missing/null SOP rather than being treated as an import error.

### `ImportCsv_RejectsRows_WhenSopDoesNotBelongToEquipment()`
#### What It Tests
Checks that `ImportCsv()` rejects a row when the provided SOP exists but does not belong to the provided equipment.

#### What It Asserts
- Loads reference data.
- Selects a SOP and then selects different equipment that does not match that SOP.
- Creates a temporary CSV file using the mismatched equipment/SOP combination.
- Calls `ImportCsv()` using that file.
- Retrieves incidents from the repository after import.
- Asserts that the result is not `null`.
- Asserts that `result.InsertedCount` is `0`.
- Asserts that `result.RejectedCount` is `1`.
- Asserts that at least one message contains `"not associated"`.
- Asserts that the database contains `0` imported incidents.

#### What Passing Proves
A passing test proves that the import process validates the relationship between SOP and equipment, not just whether each ID exists individually.

### `ImportCsv_RejectsRows_WithWrongColumnCount()`
#### What It Tests
Checks that `ImportCsv()` rejects a row with the wrong number of columns.

#### What It Asserts
- Creates a temporary CSV file with the correct header.
- Adds one row with an extra column.
- Calls `ImportCsv(`) using that file.
- Retrieves incidents from the repository after import.
- Asserts that the result is not `null`.
- Asserts that `result.InsertedCount` is `0`.
- Asserts that `result.RejectedCount` is `1`.
- Asserts that at least one message contains `"expected number of columns"`.
- Asserts that the database contains `0` imported incidents.

#### What Passing Proves
A passing test proves that the import process enforces the expected four-column CSV row structure before creating incident records.