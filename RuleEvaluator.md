# Application Layer - RuleEvaluator.cs

## Overview
`RuleEvaluator.cs` represents rule-related logic in the application layer. It applies rule settings to report data and manages rule configuration operations such as loading, validating, saving, and resetting rules.

It performs this function by doing the following:
- Evaluates report rows against configured threshold rules by flagging rows when flagging is enabled and the incident count meets or exceeds the threshold.
- Loads the current rule configuration so it can be used by the reporting process or rule configuration interface.
- Validates configured rules before they are saved.
- Saves configured rules by validating them first, normalizing them, and then passing them to the data persistence layer.
- Resets the persisted rule configuration to default values when needed.

## Methods

### `RuleEvaluator()`
#### Purpose
This is a parameterless constructor that initializes a new instance of the `RuleEvaluator` class. It creates and stores a `RuleConfigRepository`, which is used by the class to load, save, and reset rule configuration data.

#### Logic
- Creates a new `RuleConfigRepository`.
- Stores it in a private field for later use.

This dependency is necessary for the `RuleEvaluator` to perform its functions, as it needs to access rule configuration data to evaluate thresholds when generating reports.

#### Resources
- Constructors (C# programming guide)<sup>[1](#note1)</sup>
- Implementing the Repository and Unit of Work Patterns in an ASP.NET MVC Application (9 of 10)<sup>[2](#note2)</sup>
- Object and collection initializers (C# programming guide)<sup>[3](#note3)</sup>

### `RuleEvaluator(DatabaseManager databaseManager)`
#### Purpose
This constructor accepts a `DatabaseManager` as a parameter, allowing for dependency injection. This is useful for testing, as it allows for the injection of a test database manager that can simulate database interactions without needing a real database connection.

#### Logic
- Accepts an existing `DatabaseManager` as a parameter.
- Assigns the provided `DatabaseManager` to the private field.
- Creates a `RuleConfigRepository` using the provided `DatabaseManager`.
- Stores it in a private field for later use.

This allows for the test unit to have control over the database interactions, allowing for more effective testing of the `RuleEvaluator` logic without relying on a real database.

#### Resources
- .NET dependency injection <sup>[4](#note4)</sup>

### `List<ReportRow> EvaluateThresholds(List<ReportRow>? reportData, RuleConfig? ruleConfig)`
#### Purpose
This method evaluates the provided report data against the thresholds defined in the provided rule configuration. It accepts a nullable `List<ReportRow>` and a nullable `RuleConfig`, handling null values gracefully. It reports back a list of `ReportRow` with the `IsFlagged` property set to true for rows that meet or exceed the threshold defined in the rule configuration, and false for rows that do not.

This method changes each report row. If flagging is enabled in the rule configuration and the incident count for a row meets or exceeds the threshold, it flags that row by setting `IsFlagged` to true. This allows the application to easily identify which rows in the report should be flagged based on the user's configured thresholds.

#### Logic
- Checks if `reportData` is null. If it is, it returns an empty list of `ReportRow`.
- Creates a local `RuleConfig` variable named `normalizedConfig` and calls `Normalize()` on the provided `ruleConfig` to ensure that all fields have valid values, even if the input `ruleConfig` is missing some fields or has invalid values.
- Starts a `foreach` loop to iterate through each `ReportRow` in the `reportData`.
	- Each item is defined as a local variable named `row`.
	- Checks if the following conditions are both true:
		- `normalizedConfig.FlagEnabled` is true, indicating that flagging is enabled in the rule configuration.
		- `row.IncidentCount` is greater than or equal to `normalizedConfig.ThresholdValue`, indicating that the incident count for the current row meets or exceeds the threshold defined in the rule configuration.
	- If both conditions are true, it sets `row.IsFlagged` to true, indicating that this row should be flagged in the report.
- Returns the `reportData` list, which now contains `ReportRow` items with the `IsFlagged` property set according to the evaluation against the rule configuration.

#### Resources
- Nullable reference types (C# reference) <sup>[5](#note5)</sup>

### `RuleConfig LoadCurrentRuleConfig()`
#### Purpose
This method loads the current rule configuration from the `RuleConfigRepository` and returns it as a `RuleConfig` object. This allows the application to retrieve the user's saved rule configuration settings, which can then be used to evaluate thresholds when generating reports.

This method allows the application to access the user's saved rule configuration settings at any point in the program, ensuring that the most up-to-date configuration is used when evaluating thresholds for report generation.

#### Logic
- Calls `LoadRuleConfig()` to load the saved rule configuration from the `RuleConfigRepository`.
- Calls `Normalize()` on the loaded `RuleConfig` to ensure that all fields have valid values, even if the stored configuration is missing some fields or has invalid values.
- Returns the result.

#### Resources
Uses resources already covered in previous methods.

### `ValidationResult ValidateRuleConfig(RuleConfig ruleConfig)`
#### Purpose
This method validates the provided `RuleConfig` object to ensure that it contains valid values for its properties. It accepts a `RuleConfig` object as a parameter and returns a `ValidationResult` indicating whether the configuration is valid and, if not, what validation errors were found.

This method works to protect rule configuration by ensuring values are valid before they are saved or used to evaluate thresholds. As long as `ruleConfig` is not null, the method will perform validation checks on its properties and return a comprehensive list of any validation errors found, allowing the application to provide feedback to the user about what needs to be corrected in the rule configuration settings.

#### Logic
- Creates a new `ValidationResult` object named `validationResult` to store the results of the validation and sets its `IsValid` property to `true` by default.
- Checks if `ruleConfig` is null. If it is, it sets `IsValid` to `false`, adds an error message indicating that the rule configuration is required, and returns `validationResult`.
- Checks if `ruleConfig.ThresholdValue` is less than 0. If it is, it sets `IsValid` to `false`, adds an error message indicating that the threshold value must be zero or greater, and continues with the validation.
- Checks if `ruleConfig.GroupingType` is valid by calling `IsValidGroupingType()`. If it is not valid, it sets `IsValid` to `false`, adds an error message indicating that the grouping type is invalid, and continues with the validation.
- Checks if `ruleConfig.TimeWindow` is valid by calling `IsValidTimeWindow()`. If it is not valid, it sets `IsValid` to `false`, adds an error message indicating that the time window is invalid, and continues with the validation.
- The result with all validation errors is returned.

#### Resources
- Boolean logical operators - AND, OR, NOT, XOR <sup>[6](#note6)</sup>

### `ValidationResult SaveRuleConfig(RuleConfig ruleConfig)`
#### Purpose
This method takes a `RuleConfig` object as a parameter, validates it using the `ValidateRuleConfig` method, and if it is valid, saves it to the `RuleConfigRepository`. It returns a `ValidationResult` indicating whether the save operation was successful and, if not, what validation errors were found.

This method makes sure rule settings are not saved until they pass validation.

#### Logic
- Creates a new `ValidationResult` object named `validationResult` and calls `ValidateRuleConfig(ruleConfig)` to validate the provided `RuleConfig`.
- Checks if the validation result is valid. If it is not valid, it returns the `validationResult` containing the validation errors.
- Calls `Normalize(ruleConfig)` to ensure that all fields in the `RuleConfig` have valid values, even if the input `ruleConfig` is missing some fields or has invalid values.
- Calls `SaveRuleConfig()` to save the normalized `RuleConfig` to the `RuleConfigRepository`.
- Saves the result to a Boolean variable named `saveSucceded`.
- Checks if `saveSucceded` is false. If it is, it sets `IsValid` to `false`, adds an error message indicating that saving the rule configuration failed, and returns the `validationResult`.
- If the save operation succeeded, it returns the `validationResult` indicating that the operation was successful.

#### Resources
Uses resources already covered in previous methods.

### `RuleConfig ResetRuleConfigToDefaults()`
#### Purpose
This method resets the rule configuration to its default values by calling the `ResetToDefaults()` method on the `RuleConfigRepository`. It returns the default `RuleConfig` object after resetting.

This method allows users to easily revert their rule configuration settings back to the default state and follow company established standards, without needing to manually change each setting back to its default value.

#### Logic
- Calls `ResetRuleConfigToDefaults()` on the `RuleConfigRepository` to reset the stored rule configuration to its default values and stores it in `defaultConfig`.
- Returns the default `RuleConfig` object after resetting.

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
<a name="note5"><sup>`5`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-reference-types
<a name="note6"><sup>`6`</sup></a>: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/boolean-logical-operators