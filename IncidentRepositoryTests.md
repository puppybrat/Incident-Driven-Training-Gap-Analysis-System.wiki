# Test Unit - IncidentRepositoryTests.cs

## Overview
`IncidentRepositoryTests.cs` verifies incident persistence and filtered retrieval behavior in the data persistence layer.

These tests focus on the SQLite-backed `IncidentRepository`. They confirm that the repository can insert single incidents, insert multiple incidents, roll back failed multi-record inserts, retrieve stored incidents, apply filters, handle missing SOP values, and reject null filter input.

## Test Setup and Cleanup
Each test uses a test database path from `TestPathHelper`. The setup method creates a `DatabaseManager` using that test path, initializes the database, and seeds reference data through `ReferenceDataRepository`.

The cleanup method clears SQLite connection pools and deletes the test database file if it exists.

This keeps the tests isolated so each test starts from a controlled database state with known reference data available.

## Tests
### `InsertIncident_PersistsSingleIncidentRecord()`
#### What It Tests
Checks that `InsertIncident()` can save one valid incident record to the database.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Creates a valid `Incident` with:
    - `OccurredAt = new DateTime(2026, 4, 10, 8, 0, 0)`
    - `EquipmentId = 1`
    - `ShiftId = 1`
    - `SopId = 1`
- Calls `repository.InsertIncident(incident)`.
- Retrieves incidents from the repository.
- Searches for a stored incident matching the inserted values.
- Asserts that the insert result is `true`.
- Asserts that the stored incident is not `null`.
- Asserts that the stored incident has an `IncidentId` greater than `0`.

#### What Passing Proves
A passing test proves that a valid incident can be inserted into the database and retrieved afterward with a generated database ID.

### `InsertIncident_ReturnsFalse_WhenForeignKeyReferenceIsInvalid()`
#### What It Tests
Checks that `InsertIncident()` fails when an incident references invalid foreign key data.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Creates an `Incident` with:
    - `OccurredAt = new DateTime(2026, 4, 10, 8, 0, 0)`
    - `EquipmentId = 9999`
    - `ShiftId = 1`
    - `SopId = null`
- Calls `repository.InsertIncident(incident)`.
- Retrieves incidents from the repository.
- Asserts that the insert result is `false`.
- Asserts that no incidents were stored.

#### What Passing Proves
A passing test proves that the repository does not save incidents with invalid foreign key references, such as an equipment ID that does not exist.

### `InsertIncidents_PersistsAllProvidedIncidentRecords()`
#### What It Tests
Checks that `InsertIncidents()` can save multiple valid incident records.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Creates a list with two valid incidents:
    - one incident for `2026-04-10 11:00:00`, equipment `1`, shift `1`, SOP `1`
    - one incident for `2026-04-10 12:00:00`, equipment `2`, shift `2`, SOP `3`
- Calls `repository.InsertIncidents(incidents)`.
- Retrieves stored incidents from the repository.
- Asserts that the insert result is `true`.
- Asserts that the first incident exists in the stored results.
- Asserts that the second incident exists in the stored results.

#### What Passing Proves
A passing test proves that the repository can insert multiple valid incidents and that all provided records are persisted.

### `InsertIncidents_RollsBackAllRecords_WhenOneIncidentFails()`
#### What It Tests
Checks that `InsertIncidents()` rolls back the full batch when one incident in the batch fails.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Creates a list with:
    - one valid incident
    - one invalid incident with `EquipmentId = 9999`
- Calls `repository.InsertIncidents(incidents)`.
- Retrieves stored incidents from the repository.
- Asserts that the insert result is `false`.
- Asserts that the stored incident list is empty.

#### What Passing Proves
A passing test proves that multi-record insert behavior is transactional. If one incident in the batch fails, the valid incident is not partially saved.

### `GetIncidents_ReturnsInsertedIncidentWithMappedFields()`
#### What It Tests
Checks that `GetIncidents()` retrieves an inserted incident and maps the database fields back into an `Incident` object correctly.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Creates and inserts a valid incident with:
    - `OccurredAt = new DateTime(2026, 4, 10, 9, 0, 0)`
    - `EquipmentId = 1`
    - `ShiftId = 1`
    - `SopId = 1`
- Calls `repository.GetIncidents(new FilterSet())`.
- Searches for the inserted incident.
- Asserts that the insert result is `true`.
- Asserts that the retrieved incident is not `null`.
- Asserts that the retrieved incident has an `IncidentId` greater than `0`.
- Asserts that the retrieved incident has:
    - `EquipmentId = 1`
    - `ShiftId = 1`
    - `SopId = 1`

#### What Passing Proves
A passing test proves that stored database rows are correctly mapped back into `Incident` objects with the expected field values.

### `GetIncidents_ReturnsOnlyMatchingIncident_WhenLineFilterIsApplied()`
#### What It Tests
Checks that `GetIncidents()` applies the line filter correctly.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Inserts two incidents:
    - one tied to equipment `1`
    - one tied to equipment `2`
- Creates a `FilterSet` with:
    - `LineId = 1`
- Calls `repository.GetIncidents(filterSet)`.
- Asserts that the result is not `null`.
- Asserts that the result contains exactly `1` incident.
- Asserts that the returned incident has:
    - `EquipmentId = 1`
    - `OccurredAt = new DateTime(2026, 4, 10, 13, 0, 0)`

#### What Passing Proves
A passing test proves that line-based filtering works and that only incidents connected to equipment on the selected line are returned.

### `GetIncidents_ReturnsOnlyMissingSopIncidents_WhenRequireMissingSopIsTrue()`
#### What It Tests
Checks that `GetIncidents()` can filter for incidents with missing SOP values.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Inserts two incidents:
    - one incident with `SopId = null`
    - one incident with `SopId = 1`
- Creates a `FilterSet` with:
    - `RequireMissingSop = true`
- Calls `repository.GetIncidents(filterSet)`.
- Asserts that the result contains exactly `1` incident.
- Asserts that the returned incident has:
    - `SopId = null`
    - `OccurredAt = new DateTime(2026, 4, 10, 8, 0, 0)`

#### What Passing Proves
A passing test proves that the missing SOP filter correctly returns only incidents where the SOP reference is null.

### `GetIncidents_ReturnsOnlyMatchingSopIncidents_WhenSopFilterIsApplied()`
#### What It Tests
Checks that `GetIncidents()` applies a specific SOP filter correctly.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Inserts two incidents:
    - one incident with `SopId = 1`
    - one incident with `SopId = 3`
- Creates a `FilterSet` with:
    - `SopId = 1`
- Calls `repository.GetIncidents(filterSet)`.
- Asserts that the result contains exactly `1` incident.
- Asserts that the returned incident has:
    - `SopId = 1`
    - `EquipmentId = 1`

#### What Passing Proves
A passing test proves that SOP filtering returns only incidents tied to the selected SOP.

### `GetIncidents_ReturnsOnlyIncidentsWithinDateRange()`
#### What It Tests
Checks that `GetIncidents()` applies the selected date range correctly.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Inserts four incidents:
    - one before the selected range
    - two inside the selected range
    - one after the selected range
- Creates a `FilterSet` with:
    - `StartDate = new DateTime(2026, 4, 10)`
    - `EndDate = new DateTime(2026, 4, 11)`
- Calls `repository.GetIncidents(filterSet)`.
- Asserts that the returned incident dates are equivalent to:
    - `new DateTime(2026, 4, 10, 12, 0, 0)`
    - `new DateTime(2026, 4, 11, 23, 59, 0)`

#### What Passing Proves
A passing test proves that date filtering includes incidents within the selected range and excludes incidents before the start date or after the end date.

### `GetIncidents_ReturnsOnlyMatchingIncidents_WhenShiftFilterIsApplied()`
#### What It Tests
Checks that `GetIncidents()` applies the shift filter correctly.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Inserts two incidents:
    - one with `ShiftId = 1`
    - one with `ShiftId = 2`
- Creates a `FilterSet` with:
    - `ShiftId = 1`
- Calls `repository.GetIncidents(filterSet)`.
- Asserts that the result contains exactly `1` incident.
- Asserts that the returned incident has:
    - `ShiftId = 1`
    - `OccurredAt = new DateTime(2026, 4, 10, 8, 0, 0)`

#### What Passing Proves
A passing test proves that shift filtering returns only incidents from the selected shift.

### `GetIncidents_ReturnsOnlyMatchingIncidents_WhenEquipmentFilterIsApplied()`
#### What It Tests
Checks that `GetIncidents()` applies the equipment filter correctly.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Inserts two incidents:
    - one with `EquipmentId = 1`
    - one with `EquipmentId = 2`
- Creates a `FilterSet` with:
    - `EquipmentId = 1`
- Calls `repository.GetIncidents(filterSet)`.
- Asserts that the result contains exactly `1` incident.
- Asserts that the returned incident has:
    - `EquipmentId = 1`
    - `OccurredAt = new DateTime(2026, 4, 10, 8, 0, 0)`

#### What Passing Proves
A passing test proves that equipment filtering returns only incidents connected to the selected equipment item.

### `GetIncidents_ThrowsArgumentNullException_WhenFilterSetIsNull()`
#### What It Tests
Checks that `GetIncidents()` rejects a null filter set.

#### What It Asserts
- Creates an `IncidentRepository` using the test database manager.
- Calls `repository.GetIncidents(null!)`.
- Asserts that an `ArgumentNullException` is thrown.

#### What Passing Proves
A passing test proves that `GetIncidents()` requires a valid `FilterSet` object and protects itself from null filter input.