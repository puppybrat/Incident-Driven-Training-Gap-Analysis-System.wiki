# Test Unit - ReferenceDataRepositoryTests.cs

## Overview
`ReferenceDataRepositoryTests.cs` verifies reference data behavior in the data persistence layer.

These tests focus on seeding, retrieving, and filtering reference data used by the application. They confirm that default reference data becomes available, that repeated seeding does not duplicate data, that relationships between lines, equipment, and SOPs remain valid, and that filtered lookup methods return only matching records.

## Test Setup and Cleanup
Each test uses a test database path from `TestPathHelper`. The setup method creates a `DatabaseManager` using that test path, initializes the database, creates a `ReferenceDataRepository`, and seeds reference data if needed.

The cleanup method clears SQLite connection pools and deletes the test database file if it exists.

This keeps the tests isolated so each test starts from a controlled database state with known reference data available.

## Tests
### `SeedReferenceDataIfNeeded_MakesReferenceDataAvailable()`
#### What It Tests
Checks that `SeedReferenceDataIfNeeded()` makes the default reference data available.

#### What It Asserts
- Creates a `ReferenceDataRepository` using the test database manager.
- Calls `repository.SeedReferenceDataIfNeeded()`.
- Calls `repository.GetAllReferenceData()`.
- Asserts that `result.Lines` contains exactly `3` records.
- Asserts that `result.Shifts` contains exactly `3` records.
- Asserts that `result.Equipment` is not empty.
- Asserts that `result.Sops` is not empty.

#### What Passing Proves
A passing test proves that reference data seeding creates the default lines, shifts, equipment, and SOPs needed by the application.

### `SeedReferenceDataIfNeeded_DoesNotDuplicateReferenceData_WhenCalledMultipleTimes()`
#### What It Tests
Checks that calling `SeedReferenceDataIfNeeded()` more than once does not duplicate reference data.

#### What It Asserts
- Creates a `ReferenceDataRepository` using the test database manager.
- Calls `repository.SeedReferenceDataIfNeeded()`.
- Retrieves the first reference data result.
- Calls `repository.SeedReferenceDataIfNeeded()` again.
- Retrieves the second reference data result.
- Asserts that the second line count equals the first line count.
- Asserts that the second shift count equals the first shift count.
- Asserts that the second equipment count equals the first equipment count.
- Asserts that the second SOP count equals the first SOP count.

#### What Passing Proves
A passing test proves that the seeding method recognizes when reference data already exists and does not insert duplicate default records.

### `GetAllReferenceData_ReturnsReferenceDataSet()`
#### What It Tests
Checks that `GetAllReferenceData()` returns a populated reference data set.

#### What It Asserts
- Creates a `ReferenceDataRepository` using the test database manager.
- Calls `repository.GetAllReferenceData()`.
- Asserts that the result is not `null`.
- Asserts that the following reference data lists are not empty:
    - `Lines`
    - `Shifts`
    - `Equipment`
    - `Sops`

#### What Passing Proves
A passing test proves that the repository can retrieve the seeded reference data needed by the rest of the application.

### `GetAllReferenceData_MaintainsValidRelationships()`
#### What It Tests
Checks that retrieved reference data maintains valid relationships between lines, equipment, and SOPs.

#### What It Asserts
- Creates a `ReferenceDataRepository` using the test database manager.
- Calls `repository.GetAllReferenceData()`.
- Asserts that the result is not `null`.
- Builds a set of valid line IDs from `data.Lines`.
- Builds a set of valid equipment IDs from `data.Equipment`.
- Asserts that every equipment item has a `LineId` that exists in the line ID set.
- Asserts that every SOP has an `EquipmentId` that exists in the equipment ID set.

#### What Passing Proves
A passing test proves that seeded reference data relationships are valid. Equipment records point to existing lines, and SOP records point to existing equipment.

### `GetEquipmentByLine_ReturnsOnlyEquipmentForSelectedLine()`
#### What It Tests
Checks that `GetEquipmentByLine()` returns only equipment assigned to the selected production line.

#### What It Asserts
- Creates a `ReferenceDataRepository` using the test database manager.
- Calls `repository.GetEquipmentByLine(1)`.
- Asserts that the result is not `null`.
- Asserts that the result is not empty.
- Asserts that every returned equipment item has `LineId = 1`.
- Asserts that the returned equipment IDs are distinct.

#### What Passing Proves
A passing test proves that line-based equipment filtering works correctly and does not return duplicate equipment records.

### `GetEquipmentByLine_ReturnsEmpty_WhenLineDoesNotExist()`
#### What It Tests
Checks that `GetEquipmentByLine()` returns an empty list when the selected line does not exist.

#### What It Asserts
- Creates a `ReferenceDataRepository` using the test database manager.
- Calls `repository.GetEquipmentByLine(999)`.
- Asserts that the result is empty.

#### What Passing Proves
A passing test proves that the repository safely handles a line ID with no matching equipment and returns an empty result instead of unrelated records.

### `GetSopsByEquipment_ReturnsOnlySopsForSelectedEquipment()`
#### What It Tests
Checks that `GetSopsByEquipment()` returns only SOPs assigned to the selected equipment item.

#### What It Asserts
- Creates a `ReferenceDataRepository` using the test database manager.
- Calls `repository.GetSopsByEquipment(1)`.
- Asserts that the result is not `null`.
- Asserts that the result is not empty.
- Asserts that every returned SOP has `EquipmentId = 1`.
- Asserts that the returned SOP IDs are distinct.

#### What Passing Proves
A passing test proves that equipment-based SOP filtering works correctly and does not return duplicate SOP records.

### `GetSopsByEquipment_ReturnsEmpty_WhenEquipmentDoesNotExist()`
#### What It Tests
Checks that `GetSopsByEquipment()` returns an empty list when the selected equipment item does not exist.

#### What It Asserts
- Creates a `ReferenceDataRepository` using the test database manager.
- Calls `repository.GetSopsByEquipment(999)`.
- Asserts that the result is empty.

#### What Passing Proves
A passing test proves that the repository safely handles an equipment ID with no matching SOPs and returns an empty result instead of unrelated records.