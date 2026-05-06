# Domain Classes

## Overview
Domain classes represent the core business entities and logic of the application.

They represent incidents and their components, as well as the rule configuration settings that govern how the analysis is performed. They are used to encapsulate the data and behavior related to these entities, allowing for a clear separation of concerns between the domain logic and other layers of the application such as data persistence and user interface.

Domain classes are shared across the application and are used by all three layers (UI, Application, Data Persistence) to ensure consistency in how the core entities are represented and manipulated throughout the application. They include properties that represent the data associated with each entity, as well as methods that encapsulate any relevant business logic or validation related to those entities.

## Domain Classes
| Class | Purpose | Methods |
|---|---|---|
| `Incident.cs` | Represents an incident record. | `IsCompleteForCreation()` |
| `Shift.cs` | Represents a work shift. | None |
| `Line.cs` | Represents a production line. | None |
| `Equipment.cs` | Represents a piece of equipment. | None |
| `SOP.cs` | Represents a standard operating procedure tied to equipment. | None |
| `RuleConfig.cs` | Represents saved rule settings for report evaluation. | `CreateDefault()`, `Normalize()`, validation/helper methods |

## `Incident.cs`
### Purpose
Represents an incident record, which is the core entity of the application. It encapsulates all relevant data about an incident, including when it occurred, what equipment was involved, which shift it happened during, and any associated SOP.

This class also includes logic to determine if an incident record is complete enough to be created in the system.

### Properties
| Property | Purpose |
|---|---|
| `IncidentId` | Unique identifier for the incident. |
| `OccurredAt` | Date and time the incident occurred. |
| `EquipmentId` | Equipment connected to the incident. |
| `ShiftId` | Shift connected to the incident. |
| `SopId` | Optional SOP connected to the incident. Null represents a missing SOP. |

### Methods
#### `bool IsCompleteForCreation()`
##### Purpose
This method checks if the incident record has all required information to be created in the system. It returns `true` if the record is complete and `false` if any required information is missing.

This method is used to validate that an incident record has all necessary data before it is saved to the database, ensuring data integrity and preventing incomplete records from being created.

##### Logic
- Checks if `OccurredAt` occurred at or before `DateTime.Now` to prevent future-dated incidents.
- Checks if `EquipmentId` is greater than 0, indicating that a valid equipment record is associated with the incident.
- Checks if `ShiftId` is greater than 0, indicating that a valid shift record is associated with the incident.
- Returns the result of the above checks as a boolean value, where all conditions must be met for the method to return `true`. If any condition is not met, it returns `false`.

## `Shift.cs`
### Purpose
Represents a work shift in the system. It encapsulates data about a shift, including its unique identifier and display name.

### Properties
| Property | Purpose |
|---|---|
| `ShiftId` | Unique identifier for the shift. |
| `Name` | Display name of the shift. |

### How It Is Used
Shifts connect incidents to specific work periods. Since incidents store a `ShiftId`, the application can use shift reference data to determine which shift an incident belongs to.

## `Line.cs`
### Purpose
Represents a production line in the system. It encapsulates data about a production line, including its unique identifier and display name.

### Properties
| Property | Purpose |
|---|---|
| `LineId` | Unique identifier for the line. |
| `Name` | Display name of the line. |

### How It Is Used
Lines connect equipment to specific production areas. When selecting a piece of equipment for an incident, the user must first select a line, which filters the available equipment options to those that belong to the selected line. This helps ensure that incidents are accurately associated with the correct production line and equipment.

## `Equipment.cs`
### Purpose
Represents an equipment record in the system. It encapsulates data about a piece of equipment, including its unique identifier, display name, and the production line it belongs to.

### Properties
| Property | Purpose |
|---|---|
| `EquipmentId` | Unique identifier for the equipment. |
| `Name` | Display name of the equipment. |
| `LineId` | Production line that the equipment belongs to. |

### How It Is Used
Equipment connects incidents to production lines. Since incidents store an `EquipmentId`, the application can use equipment reference data to determine which line an incident belongs to.

When selecting a SOP for an incident, the user must first select an equipment, which filters the available SOP options to those that belong to the selected equipment. This helps ensure that incidents are accurately associated with the correct equipment and SOP.

## `SOP.cs`
### Purpose
Represents a SOP in the system. It encapsulates data about a SOP, including its unique identifier, display name, and the equipment it belongs to.

### Properties
| Property | Purpose |
|---|---|
| `SopId` | Unique identifier for the SOP. |
| `Name` | Display name of the SOP. |
| `EquipmentId` | Equipment that the SOP belongs to. |

### How It Is Used
SOPs are optional components of incidents that provide additional context about the procedures involved in an incident. Since incidents store a nullable `SopId`, the application accepts a missing SOP as a valid scenario when creating an incident.

When a SOP is selected for an incident, the application uses the `EquipmentId` property of the SOP to ensure that it belongs to the same equipment as the incident, maintaining data consistency.

## `RuleConfig.cs`
### Purpose
Represents a rule configuration record, which encapsulates the settings that govern how the analysis is performed. It includes properties for threshold values, grouping types, time windows, and whether or not flagging is enabled. It also includes an empty property for storing the name of the selected preset behavior for display purposes, which does not affect any logic and is not stored in the database.

This class also includes logic to create a default rule configuration and to normalize the values of the properties to ensure they are within acceptable ranges. It also includes validation methods to check if the configuration is valid for use in report evaluation.

### Properties
| Property | Purpose |
|---|---|
| `ThresholdValue` | Incident count threshold used for flagging. |
| `GroupingType` | Determines the default grouping behavior. |
| `TimeWindow` | Determines the default reporting date range behavior. |
| `FlagEnabled` | Determines whether or not flagging is enabled. |
| `SelectedPresetBehavior` | Empty property used to store the name of the selected preset behavior for display purposes. It does not affect any logic and is not stored in the database. |

### Methods
#### `RuleConfig CreateDefault()`
##### Purpose
This method creates a default rule configuration with predefined values for each property. It ensures that the configuration is initialized with valid settings that can be used for analysis.

This method is used to provide a starting point for rule configurations, allowing users to modify the default settings as needed without having to manually set each property.

##### Logic
- Creates and returns a new `RuleConfig` object with the following default values:
	- `ThresholdValue` set to `5`.
	- `GroupingType` set to `Shift`.
	- `TimeWindow` set to `7 days`.
	- `FlagEnabled` set to `true`.
	- `SelectedPresetBehavior` set to `string.Empty`.

#### `RuleConfig Normalize(RuleConfig? ruleConfig)`
##### Purpose
This method takes a nullable `RuleConfig ruleConfig` as a parameter and normalizes its properties to ensure they are within acceptable ranges and formats. It returns a new `RuleConfig` object with normalized values.

This method is used to ensure that any rule configuration used in the application has valid and consistent values, preventing issues that may arise from invalid configurations.

#### Logic
- Checks if `ruleConfig` is null. If it is, it creates a new `RuleConfig` using `CreateDefault()` and assigns it to a `RuleConfig` object named `normalized`.
- Checks if `normalized.ThresholdValue` is less than `0`. If it is, it sets `normalized.ThresholdValue` to `5`.
- Checks if `normalized.GroupingType` is not equal to `Shift`, `Equipment`, or `SOP`. If it is not, it sets `normalized.GroupingType` to `Shift`.
- Checks if `normalized.TimeWindow` is not equal to `7 days`, `30 days`, `90 days`, or `120 days`. If it is not, it sets `normalized.TimeWindow` to `7 days`.
- Checks if `normalized.SelectedPresetBehavior` is `null`. If it is, it sets `normalized.SelectedPresetBehavior` to `string.Empty`.
- Returns the `normalized` `RuleConfig` object with the normalized values.

#### `bool IsValidGroupingType(string? groupingType)`
##### Purpose
This method takes a nullable `string groupingType` as a parameter and checks if it is a valid grouping type. It returns `true` if the grouping type is valid and `false` if it is not.

This method is used to validate that the grouping type specified in a rule configuration is one of the accepted values, ensuring that the application can properly interpret and apply the grouping type in its analysis.

#### Logic
- Calls `IsNullOrWhiteSpace()` on `groupingType` to check if it is not null, empty, or consists only of whitespace and if `groupingType` is not equal to `Shift`, `Equipment`, or `SOP`. If any of these conditions are true, it returns `false`.
- Otherwise, it returns `true`, indicating that the grouping type is valid.

#### `bool IsValidTimeWindow(string? timeWindow)`
##### Purpose
This method takes a nullable `string timeWindow` as a parameter and checks if it is a valid time window. It returns `true` if the time window is valid and `false` if it is not.

This method is used to validate that the time window specified in a rule configuration is one of the accepted values, ensuring that the application can properly interpret and apply the time window in its analysis.

#### Logic
- Calls `IsNullOrWhiteSpace()` on `timeWindow` to check if it is not null, empty, or consists only of whitespace and if `timeWindow` is not equal to `7 days`, `30 days`, `90 days`, or `120 days`. If any of these conditions are true, it returns `false`.
- Otherwise, it returns `true`, indicating that the time window is valid.