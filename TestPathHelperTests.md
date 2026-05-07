# Test Unit - TestPathHelperTests.cs

## Overview
`TestPathHelperTests.cs` verifies that the test helper can resolve expected test file paths.

These tests focus on confirming that CSV test fixture files can be found and that the test database path is built inside the expected database folder. Since several other tests rely on `TestPathHelper` to locate CSV files and the test database, these tests help confirm that the test support paths are set up correctly.

## Test Setup and Cleanup
This test class does not require database setup or cleanup.

The tests do not initialize SQLite, seed reference data, or create repository objects. They only check whether `TestPathHelper` returns usable paths for test files and the test database location.

## Tests
### `GetCsvPath_ReturnsExistingFixturePath_ForValidIncidentsCsv()`
#### What It Tests
Checks that `GetCsvPath()` returns an existing path for the valid incidents CSV test fixture.

#### What It Asserts
- Calls `TestPathHelper.GetCsvPath("valid-incidents.csv")`.
- Asserts that `File.Exists(path)` is `true`.

#### What Passing Proves
A passing test proves that the `valid-incidents.csv` fixture file can be resolved successfully by the test helper.

### `GetCsvPath_ReturnsExistingPath_ForInvalidHeadersCsv()`
#### What It Tests
Checks that `GetCsvPath()` returns an existing path for the invalid headers CSV test fixture.

#### What It Asserts
- Calls `TestPathHelper.GetCsvPath("invalid-headers.csv")`.
- Asserts that `File.Exists(path)` is `true`.

#### What Passing Proves
A passing test proves that the `invalid-headers.csv` fixture file can be resolved successfully by the test helper.

### `GetCsvPath_ReturnsExistingPath_ForMalformedIncidentsCsv()`
#### What It Tests
Checks that `GetCsvPath()` returns an existing path for the malformed incidents CSV test fixture.

#### What It Asserts
- Calls `TestPathHelper.GetCsvPath("malformed-incidents.csv")`.
- Asserts that `File.Exists(path)` is `true`.

#### What Passing Proves
A passing test proves that the `malformed-incidents.csv` fixture file can be resolved successfully by the test helper.

### `GetCsvPath_ReturnsExistingPath_ForNonCsvTextFile()`
#### What It Tests
Checks that `GetCsvPath()` returns an existing path for the non-CSV text test fixture.

#### What It Asserts
- Calls `TestPathHelper.GetCsvPath("not-csv.txt")`.
- Asserts that `File.Exists(path)` is `true`.

#### What Passing Proves
A passing test proves that the `not-csv.txt` fixture file can be resolved successfully by the test helper. This supports tests that verify import rejection for non-CSV files.

### `GetDatabasePath_ReturnsPathInsideDatabaseFolder()`
#### What It Tests
Checks that `GetDatabasePath()` returns a database path inside the expected database folder.

#### What It Asserts
- Calls `TestPathHelper.GetDatabasePath("training_gap_analysis.db")`.
- Asserts that the returned path contains:
    - `Database`
- Asserts that the file name is:
    - `training_gap_analysis.db`

#### What Passing Proves
A passing test proves that the test database path is built in the expected test database location and uses the expected database file name.