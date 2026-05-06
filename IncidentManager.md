# Application Layer - IncidentManager.cs

## Overview
`IncidentManager.cs` represents incident management-related logic in the application layer.

It performs this function by doing the following:
- Fetches reference data for incident entry and UI selections.
- Fetches equipment based on line selection and SOPs based on equipment selection to support selection dependent behavior in the UI.
- Processes incident creation by validating the provided incident data before saving.
- Passes the incident object to the data persistence layer for saving to the database.

## Methods

### `IncidentManager()`
#### Purpose
This is a parameterless constructor that initializes a new instance of the `IncidentManager` class. It creates and stores references to the data persistence layer, which are used to access the database, retrieve incident data, and retrieve reference data.

#### Logic
- Creates an `IncidentRepository`.
- Creates a `ReferenceDataRepository`.
- Stores those objects in private fields for later use.

These dependencies are necessary for managing incidents. The `IncidentManager` relies on these components to handle data access and retrieval, allowing it to focus on the logic of incident management without needing to manage database connections or queries directly.

#### Resources
- Constructors (C# programming guide)<sup>[1](#note1)</sup>
- Implementing the Repository and Unit of Work Patterns in an ASP.NET MVC Application (9 of 10)<sup>[2](#note2)</sup>
- Object and collection initializers (C# programming guide)<sup>[3](#note3)</sup>

### `IncidentManager(DatabaseManager databaseManager)`
#### Purpose
This constructor accepts a `DatabaseManager` as a parameter, allowing for dependency injection. This is useful for testing, as it allows for the injection of a test database manager that can simulate database interactions without needing a real database connection.

#### Logic
- Accepts an existing `DatabaseManager` as a parameter.
- Creates an `IncidentRepository` using the provided `DatabaseManager`.
- Creates a `ReferenceDataRepository` using the provided `DatabaseManager`.
- Stores those objects in private fields for later use.

This allows for the test unit to have control over the database interactions, allowing for more effective testing of the `IncidentManager` logic without relying on a real database.

#### Resources
- .NET dependency injection <sup>[4](#note4)</sup>

### `ReferenceDataSet GetAllReferenceData()`
#### Purpose
This method retrieves the required reference data to be used for incident entry and UI selections and returns a `ReferenceDataSet` containing all the necessary reference data.

This method maintains the separation of concerns by centralizing the retrieval of reference data in one place. This allows the program to simply call this method to get all necessary reference data without needing to know how to retrieve it or manage database connections.

#### Logic
- Calls `GetAllReferenceData()` on the `_referenceDataRepository` to retrieve all necessary reference data.
- Returns the retrieved reference data as a `ReferenceDataSet` object.

#### Resources
Uses resources already covered in previous methods.

### `List<Equipment> GetEquipmentByLine(int lineId)`
#### Purpose
This method retrieves the equipment associated with a line with a given `lineId` parameter and returns a `List<Equipment>` object representing that equipment.

This method supports selection dependent behavior in the UI, allowing the program to retrieve and display the appropriate equipment based on the selected line. This helps maintain a clean separation of concerns by centralizing the logic for retrieving equipment by line in one place.

#### Logic
- Calls `GetEquipmentByLine(lineId)` on the `_referenceDataRepository` to retrieve the equipment for the specified line by passing the `lineId` parameter.
- Returns the retrieved equipment as a `List<Equipment>` object.

#### Resources
Uses resources already covered in previous methods.

### `List<SOP> GetSopsByEquipment(int equipmentId)`
#### Purpose
This method retrieves the SOPs associated with a piece of equipment with a given `equipmentId` parameter and returns a `List<SOP>` object representing those SOPs.

This method supports selection dependent behavior in the UI, allowing the program to retrieve and display the appropriate SOPs based on the selected equipment. This helps maintain a clean separation of concerns by centralizing the logic for retrieving SOPs by equipment in one place.

#### Logic
- Calls `GetSopsByEquipment(equipmentId)` on the `_referenceDataRepository` to retrieve the SOPs for the specified equipment by passing the `equipmentId` parameter.
- Returns the retrieved SOPs as a `List<SOP>` object.

#### Resources
Uses resources already covered in previous methods.

### `ValidationResult CreateIncident(Incident incidentData)`
#### Purpose
This method creates a new incident based on the provided `incidentData` and returns a `ValidationResult` indicating whether the creation was successful and any validation errors that may have occurred.

The process stays high-level and orchestrates the various steps involved in creating an incident, such as validating the input data and saving the incident to the database. This keeps the method organized and focused on the overall flow of incident creation.

#### Logic
- Creates a new `ValidationResult` object named `validationResult` and calls `ValidateIncident(incidentData)` to validate the provided `Incident`.
- Checks if the validation result is valid. If it is not valid, it returns the `validationResult` containing the validation errors.
- Calls `SaveIncident()` to save the `incidentData` to the `IncidentRepository`.
- Saves the result to a Boolean variable named `saved`.
- Checks if `saved` is false. If it is, it sets `IsValid` to `false`, adds an error message indicating that saving the incident failed, and returns the `validationResult`.
- If the save operation succeeded, it returns the `validationResult` indicating that the operation was successful.

#### Resources
- Boolean logical operators - AND, OR, NOT, XOR <sup>[5](#note5)</sup>

### `ValidationResult ValidateIncident(Incident incidentData)`
#### Purpose
This method validates the provided `Incident` object to ensure that it contains valid values for its properties. It accepts an `Incident` object as a parameter and returns a `ValidationResult` indicating whether the incident is valid and, if not, what validation errors were found.

#### Logic
- Creates a new `ValidationResult` object named `validationResult` to store the results of the validation and sets its `IsValid` property to `true` by default.
- Checks if `incidentData` is null. If it is, it sets `IsValid` to `false`, adds an error message indicating that the incident data is required, and returns `validationResult`.
- Checks if `incidentData` is complete by calling `IsCompleteForCreation()`. If it is not valid, it sets `IsValid` to false and checks individual properties of the `Incident` object to determine which required fields are missing and adds error messages for each missing field.
	- Checks if `OccurredAt` is greater than `DateTime.Now`. If it is, it adds an error message indicating that the occurrence date cannot be in the future.
	- Checks if `ShiftId` is less than or equal to 0. If it is, it adds an error message indicating that a shift selection is required.
	- Checks if `EquipmentId` is less than or equal to 0. If it is, it adds an error message indicating that an equipment selection is required.
- The result with all validation errors is returned.

#### Resources
- DateTime.Now Property <sup>[6](#note6)</sup>

### `bool saveIncident(Incident incident)`
#### Purpose
This method takes an `Incident` object as a parameter and returns the save attempt result as a Boolean value indicating whether the save operation was successful.

This method maintains the separation of concerns by centralizing the logic for saving an incident in one place. This allows the program to simply call this method to save an incident without needing to know how to manage database connections or queries directly.

#### Logic
- Calls `InsertIncident()` on the `_incidentRepository` to save the provided `Incident` object to the database.
- Returns the result as a Boolean value indicating whether the save operation was successful.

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
<a name="note5"><sup>`5`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/boolean-logical-operators
<br>
<a name="note6"><sup>`6`</sup></a>: https://learn.microsoft.com/en-us/dotnet/api/system.datetime.now