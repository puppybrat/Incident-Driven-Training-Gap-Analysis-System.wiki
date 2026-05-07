# Test Unit - IncidentManagerTests.cs

## Overview
`IncidentManagerTests.cs` verifies incident management behavior in the application layer.

These tests focus on incident validation, incident creation, database-backed persistence, and reference data lookup behavior. Since `IncidentManager` sits between the UI layer and the data persistence layer, these tests help confirm that incident data is validated before saving and that dependent reference-data lookups return the expected records.

## Test Setup and Cleanup
Each test uses a test database path from `TestPathHelper`. The setup method creates a `DatabaseManager` using that test path, initializes the database, and seeds reference data through `ReferenceDataRepository`.

The cleanup method clears SQLite connection pools and deletes the test database file if it exists.

This keeps the tests isolated so each test starts from a controlled database state with known reference data available.

## Tests
### `ValidateIncident_ReturnsFailure_WhenRequiredFieldsAreMissing()`
#### What It Tests
Checks that `ValidateIncident()` rejects an incident when required fields are missing.

#### What It Asserts
- Creates an `Incident` with:
    - `OccurredAt = default`
    - `EquipmentId = 0`
    - `ShiftId = 0`
    - `SopId = null`
- Calls `IncidentManager.ValidateIncident(incident)`.
- Asserts that the result is not `null`.
- Asserts that `result.IsValid` is `false`.
- Asserts that the error list contains:
    - `Shift is required.`
    - `Equipment is required.`

#### What Passing Proves
A passing test proves that incident validation catches missing required equipment and shift values before an incident can be created.

### `ValidateIncident_ReturnsFailure_WhenIncidentIsNull()`
#### What It Tests
Checks that `ValidateIncident()` rejects a null incident object.

#### What It Asserts
- Calls `IncidentManager.ValidateIncident(null!)`.
- Asserts that `result.IsValid` is `false`.
- Asserts that the error list contains:
    - `Incident data is required.`

#### What Passing Proves
A passing test proves that incident validation handles missing incident objects safely and returns a clear validation error instead of allowing null data to continue.

### `ValidateIncident_ReturnsFailure_WhenOccurredAtIsInFuture()`
#### What It Tests
Checks that `ValidateIncident()` rejects an incident with a future occurrence date.

#### What It Asserts
- Creates an `Incident` with:
    - `OccurredAt = DateTime.Now.AddDays(1)`
    - `EquipmentId = 1`
    - `ShiftId = 1`
    - `SopId = null`
- Calls `IncidentManager.ValidateIncident(incident)`.
- Asserts that `result.IsValid` is `false`.
- Asserts that at least one error message contains:
    - `cannot be set past`

#### What Passing Proves
A passing test proves that incident validation prevents future-dated incidents from being accepted.

### `ValidateIncident_ReturnsSuccess_WhenRequiredFieldsAreValid()`
#### What It Tests
Checks that `ValidateIncident()` accepts an incident when all required fields are valid.

#### What It Asserts
- Creates an `Incident` with:
    - `OccurredAt = new DateTime(2026, 4, 1, 8, 0, 0)`
    - `EquipmentId = 1`
    - `ShiftId = 1`
    - `SopId = null`
- Calls `IncidentManager.ValidateIncident(incident)`.
- Asserts that `result.IsValid` is `true`.
- Asserts that `result.Errors` is empty.

#### What Passing Proves
A passing test proves that valid incident data passes validation and that SOP is allowed to be null.

### `CreateIncident_ReturnsFailure_WhenIncidentIsInvalid()`
#### What It Tests
Checks that `CreateIncident()` does not save an invalid incident.

#### What It Asserts
- Creates an `IncidentManager` using the test database manager.
- Creates an invalid `Incident` with:
    - `OccurredAt = default`
    - `EquipmentId = 0`
    - `ShiftId = 0`
    - `SopId = null`
- Calls `manager.CreateIncident(incident)`.
- Asserts that the result is not `null`.
- Asserts that `result.IsValid` is `false`.
- Asserts that `result.Errors` is not empty.

#### What Passing Proves
A passing test proves that `CreateIncident()` runs validation before saving and returns validation failure when the incident data is invalid.

### `CreateIncident_SavesIncident_WhenIncidentDataIsValid()`
#### What It Tests
Checks that `CreateIncident()` saves a valid incident to the database.

#### What It Asserts
- Creates an `IncidentManager` using the test database manager.
- Creates an `IncidentRepository` using the same test database manager.
- Creates a valid `Incident` with:
    - `OccurredAt = new DateTime(2026, 4, 1, 8, 0, 0)`
    - `EquipmentId = 1`
    - `ShiftId = 1`
    - `SopId = 1`
- Calls `manager.CreateIncident(incident)`.
- Retrieves stored incidents from the repository.
- Searches for a stored incident matching:
    - the same occurrence date/time,
    - `EquipmentId = 1`,
    - `ShiftId = 1`,
    - `SopId = 1`.
- Asserts that `result.IsValid` is `true`.
- Asserts that the matching stored incident is not null.

#### What Passing Proves
A passing test proves that valid incident data can pass through `IncidentManager`, be saved by the data persistence layer, and be retrieved from the database afterward.

### `CreateIncident_ReturnsFailure_WhenIncidentIsNull()`
#### What It Tests
Checks that `CreateIncident()` rejects a null incident object.

#### What It Asserts
- Creates an `IncidentManager` using the test database manager.
- Calls `manager.CreateIncident(null!)`.
- Asserts that the result is not `null`.
- Asserts that `result.IsValid` is `false`.
- Asserts that the error list contains:
    - `Incident data is required.`

#### What Passing Proves
A passing test proves that the incident creation workflow handles null incident input safely and does not attempt to save missing incident data.

### `GetAllReferenceData_ReturnsSeededReferenceData()`
#### What It Tests
Checks that `GetAllReferenceData()` returns seeded reference data.

#### What It Asserts
- Creates an `IncidentManager` using the test database manager.
- Calls `manager.GetAllReferenceData()`.
- Asserts that the result is not `null`.
- Asserts that the following reference data lists are not empty:
    - `Lines`
    - `Shifts`
    - `Equipment`
    - `Sops`

#### What Passing Proves
A passing test proves that `IncidentManager` can retrieve the seeded reference data needed for incident entry selections.

### `GetEquipmentByLine_ReturnsOnlyEquipmentForSelectedLine()`
#### What It Tests
Checks that `GetEquipmentByLine()` returns only equipment assigned to the selected line.

#### What It Asserts
- Creates an `IncidentManager` using the test database manager.
- Retrieves all reference data.
- Selects the first available line ID.
- Calls `manager.GetEquipmentByLine(lineId)`.
- Asserts that the result is not `null`.
- Asserts that the result is not empty.
- Asserts that every returned equipment item has the selected `LineId`.

#### What Passing Proves
A passing test proves that line-based equipment lookup works correctly and only returns equipment connected to the selected production line.

### `GetSopsByEquipment_ReturnsOnlySopsForSelectedEquipment()`
#### What It Tests
Checks that `GetSopsByEquipment()` returns only SOPs assigned to the selected equipment item.

#### What It Asserts
- Creates an `IncidentManager` using the test database manager.
- Retrieves all reference data.
- Selects the first available equipment ID.
- Calls `manager.GetSopsByEquipment(equipmentId)`.
- Asserts that the result is not `null`.
- Asserts that the result is not empty.
- Asserts that every returned SOP has the selected `EquipmentId`.

#### What Passing Proves
A passing test proves that equipment-based SOP lookup works correctly and only returns SOPs connected to the selected equipment item.