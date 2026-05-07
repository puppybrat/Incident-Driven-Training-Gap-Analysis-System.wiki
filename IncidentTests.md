# Test Unit - IncidentTests.cs

## Overview
`IncidentTests.cs` verifies domain-level validation behavior for the `Incident` class.

These tests focus on the `IsCompleteForCreation()` method. They confirm that an incident is only considered complete when it has a valid occurrence date, a valid equipment ID, and a valid shift ID. They also confirm that `SopId` is optional and does not prevent an incident from being considered complete.

## Test Setup and Cleanup
This test class does not require database setup or cleanup.

Each test creates an `Incident` object directly in memory and calls `IsCompleteForCreation()`. This keeps the tests focused only on the domain behavior of the `Incident` class, without involving the application layer, data persistence layer, or SQLite database.

## Tests
### `IsCompleteForCreation_ReturnsFalse_WhenRequiredFieldsAreMissing()`
#### What It Tests
Checks that `IsCompleteForCreation()` returns `false` when required incident fields are missing.

#### What It Asserts
- Creates an `Incident` with:
    - `OccurredAt = default`
    - `EquipmentId = 0`
    - `ShiftId = 0`
    - `SopId = null`
- Calls `incident.IsCompleteForCreation()`.
- Asserts that the result is `false`.

#### What Passing Proves
A passing test proves that an incident is not considered complete when required creation fields are missing.

### `IsCompleteForCreation_ReturnsTrue_WhenAllRequiredFieldsArePresent()`
#### What It Tests
Checks that `IsCompleteForCreation()` returns `true` when all required incident fields are present.

#### What It Asserts
- Creates an `Incident` with:
    - `OccurredAt = DateTime.Now.AddDays(-1)`
    - `EquipmentId = 1`
    - `ShiftId = 1`
    - `SopId = null`
- Calls `incident.IsCompleteForCreation()`.
- Asserts that the result is `true`.

#### What Passing Proves
A passing test proves that an incident with a past occurrence date, valid equipment ID, and valid shift ID is considered complete for creation.

### `IsCompleteForCreation_ReturnsFalse_WhenOccurredAtIsInFuture()`
#### What It Tests
Checks that `IsCompleteForCreation()` returns `false` when the incident occurrence date is in the future.

#### What It Asserts
- Creates an `Incident` with:
    - `OccurredAt = DateTime.Now.AddDays(1)`
    - `EquipmentId = 1`
    - `ShiftId = 1`
    - `SopId = null`
- Calls `incident.IsCompleteForCreation()`.
- Asserts that the result is `false`.

#### What Passing Proves
A passing test proves that future-dated incidents are not considered complete for creation.

### `IsCompleteForCreation_ReturnsFalse_WhenEquipmentIdIsMissing()`
#### What It Tests
Checks that `IsCompleteForCreation()` returns `false` when the equipment ID is missing.

#### What It Asserts
- Creates an `Incident` with:
    - `OccurredAt = DateTime.Now.AddDays(-1)`
    - `EquipmentId = 0`
    - `ShiftId = 1`
    - `SopId = null`
- Calls `incident.IsCompleteForCreation()`.
- Asserts that the result is `false`.

#### What Passing Proves
A passing test proves that an incident must have a valid equipment ID before it can be considered complete for creation.

### `IsCompleteForCreation_ReturnsFalse_WhenShiftIdIsMissing()`
#### What It Tests
Checks that `IsCompleteForCreation()` returns `false` when the shift ID is missing.

#### What It Asserts
- Creates an `Incident` with:
    - `OccurredAt = DateTime.Now.AddDays(-1)`
    - `EquipmentId = 1`
    - `ShiftId = 0`
    - `SopId = null`
- Calls `incident.IsCompleteForCreation()`.
- Asserts that the result is `false`.

#### What Passing Proves
A passing test proves that an incident must have a valid shift ID before it can be considered complete for creation.

### `IsCompleteForCreation_ReturnsTrue_WhenSopIdIsMissing()`
#### What It Tests
Checks that `IsCompleteForCreation()` returns `true` when `SopId` is missing but all required fields are present.

#### What It Asserts
- Creates an `Incident` with:
    - `OccurredAt = DateTime.Now.AddDays(-1)`
    - `EquipmentId = 1`
    - `ShiftId = 1`
    - `SopId = null`
- Calls `incident.IsCompleteForCreation()`.
- Asserts that the result is `true`.

#### What Passing Proves
A passing test proves that SOP is optional for incident creation. An incident can still be complete when `SopId` is `null`, as long as the occurrence date, equipment ID, and shift ID are valid.