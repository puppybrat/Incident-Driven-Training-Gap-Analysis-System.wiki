# Test Unit - RuleEvaluatorTests.cs

## Overview
`RuleEvaluatorTests.cs` verifies rule evaluation and rule configuration behavior in the application layer.

These tests focus on validating rule configuration values, loading saved rule configuration, evaluating report rows against configured thresholds, handling null inputs, clearing existing flags when rows no longer meet the threshold, and saving valid rule configuration values through the application layer.

## Test Setup and Cleanup
Each test uses a test database path from `TestPathHelper`. The setup method creates a `DatabaseManager` using that test path and initializes the database.

The cleanup method clears SQLite connection pools and deletes the test database file if it exists.

This keeps the tests isolated so each test starts from a controlled database state.

## Tests
### `ValidateRuleConfig_ReturnsFailure_WhenThresholdIsNegative()`
#### What It Tests
Checks that `ValidateRuleConfig()` rejects a rule configuration with a negative threshold value.

#### What It Asserts
- Creates a `RuleConfig` with:
    - `ThresholdValue = -1`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
- Calls `RuleEvaluator.ValidateRuleConfig(ruleConfig)`.
- Asserts that the result is not `null`.
- Asserts that `result.IsValid` is `false`.

#### What Passing Proves
A passing test proves that rule validation rejects threshold values below zero.

### `ValidateRuleConfig_ReturnsFailure_WhenGroupingTypeIsInvalid()`
#### What It Tests
Checks that `ValidateRuleConfig()` rejects an invalid grouping type.

#### What It Asserts
- Creates a `RuleConfig` with:
    - `ThresholdValue = 3`
    - `GroupingType = "InvalidGrouping"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
- Calls `RuleEvaluator.ValidateRuleConfig(ruleConfig)`.
- Asserts that the result is not `null`.
- Asserts that `result.IsValid` is `false`.

#### What Passing Proves
A passing test proves that rule validation rejects grouping types that are not part of the accepted grouping options.

### `ValidateRuleConfig_ReturnsFailure_WhenTimeWindowIsInvalid()`
#### What It Tests
Checks that `ValidateRuleConfig()` rejects an invalid time window.

#### What It Asserts
- Creates a `RuleConfig` with:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "InvalidWindow"`
    - `FlagEnabled = true`
- Calls `RuleEvaluator.ValidateRuleConfig(ruleConfig)`.
- Asserts that the result is not `null`.
- Asserts that `result.IsValid` is `false`.

#### What Passing Proves
A passing test proves that rule validation rejects time windows that are not part of the accepted time window options.

### `ValidateRuleConfig_ReturnsFailure_WhenConfigIsNull()`
#### What It Tests
Checks that `ValidateRuleConfig()` rejects a null rule configuration object.

#### What It Asserts
- Calls `RuleEvaluator.ValidateRuleConfig(null!)`.
- Asserts that the result is not `null`.
- Asserts that `result.IsValid` is `false`.
- Asserts that the error list contains:
    - `Rule configuration is required.`

#### What Passing Proves
A passing test proves that rule validation handles missing rule configuration safely and returns a clear validation error.

### `ValidateRuleConfig_ReturnsSuccess_WhenConfigIsValid()`
#### What It Tests
Checks that `ValidateRuleConfig()` accepts a valid rule configuration.

#### What It Asserts
- Creates a `RuleConfig` with:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
- Calls `RuleEvaluator.ValidateRuleConfig(ruleConfig)`.
- Asserts that `result.IsValid` is `true`.
- Asserts that `result.Errors` is empty.

#### What Passing Proves
A passing test proves that valid rule configuration values pass validation without errors.

### `LoadCurrentRuleConfig_ReturnsSavedConfigurationValues()`
#### What It Tests
Checks that `LoadCurrentRuleConfig()` loads previously saved rule configuration values.

#### What It Asserts
- Creates a `RuleConfigRepository` using the test database manager.
- Saves a `RuleConfig` with:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
- Creates a `RuleEvaluator` using the same test database manager.
- Calls `evaluator.LoadCurrentRuleConfig()`.
- Asserts that the result is not `null`.
- Asserts that the loaded configuration has:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`

#### What Passing Proves
A passing test proves that `RuleEvaluator` can load the current persisted rule configuration through the repository layer.

### `EvaluateThresholds_FlagsRows_WhenCountsMeetOrExceedThreshold()`
#### What It Tests
Checks that `EvaluateThresholds()` flags a report row when the incident count meets the configured threshold.

#### What It Asserts
- Creates report data with one `ReportRow`:
    - `GroupValue = "Line 1"`
    - `IncidentCount = 3`
    - `IsFlagged = false`
- Creates a `RuleConfig` with:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
- Calls `RuleEvaluator.EvaluateThresholds(reportData, ruleConfig)`.
- Asserts that the result contains exactly `1` row.
- Asserts that the row’s `IsFlagged` value is `true`.

#### What Passing Proves
A passing test proves that a report row is flagged when flagging is enabled and the incident count meets the threshold.

### `EvaluateThresholds_DoesNotFlagRows_WhenBelowThreshold()`
#### What It Tests
Checks that `EvaluateThresholds()` does not flag a report row when the incident count is below the configured threshold.

#### What It Asserts
- Creates report data with one `ReportRow`:
    - `GroupValue = "Line 1"`
    - `IncidentCount = 2`
    - `IsFlagged = false`
- Creates a `RuleConfig` with:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
- Calls `RuleEvaluator.EvaluateThresholds(reportData, ruleConfig)`.
- Asserts that the result contains exactly `1` row.
- Asserts that the row’s `IsFlagged` value is `false`.

#### What Passing Proves
A passing test proves that report rows below the threshold are not flagged.

### `EvaluateThresholds_DoesNotFlag_WhenFlaggingIsDisabled()`
#### What It Tests
Checks that `EvaluateThresholds()` does not flag rows when flagging is disabled, even if the incident count is high.

#### What It Asserts
- Creates report data with one `ReportRow`:
    - `GroupValue = "Line 1"`
    - `IncidentCount = 10`
    - `IsFlagged = false`
- Creates a `RuleConfig` with:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = false`
- Calls `RuleEvaluator.EvaluateThresholds(reportData, ruleConfig)`.
- Asserts that the row’s `IsFlagged` value is `false`.

#### What Passing Proves
A passing test proves that `FlagEnabled` controls whether rows can be flagged. Even if the incident count exceeds the threshold, the row remains unflagged when flagging is disabled.

### `EvaluateThresholds_ReturnsEmptyList_WhenInputIsNull()`
#### What It Tests
Checks that `EvaluateThresholds()` handles null report data safely.

#### What It Asserts
- Calls `RuleEvaluator.EvaluateThresholds(null, null)`.
- Asserts that the result is not `null`.
- Asserts that the result is empty.

#### What Passing Proves
A passing test proves that threshold evaluation returns an empty list instead of failing when report data is null.

### `EvaluateThresholds_ClearsExistingFlag_WhenRowIsBelowThreshold()`
#### What It Tests
Checks that `EvaluateThresholds()` clears an existing flag when the row no longer meets the threshold.

#### What It Asserts
- Creates report data with one `ReportRow`:
    - `GroupValue = "Line 1"`
    - `IncidentCount = 2`
    - `IsFlagged = true`
- Creates a `RuleConfig` with:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
- Calls `RuleEvaluator.EvaluateThresholds(reportData, ruleConfig)`.
- Asserts that the result contains exactly `1` row.
- Asserts that the row’s `IsFlagged` value is `false`.

#### What Passing Proves
A passing test proves that threshold evaluation recalculates flagged status each time instead of leaving old flagged values in place.

### `EvaluateThresholds_UsesDefaultConfig_WhenRuleConfigIsNull()`
#### What It Tests
Checks that `EvaluateThresholds()` uses default rule configuration when the provided rule configuration is null.

#### What It Asserts
- Creates report data with one `ReportRow`:
    - `GroupValue = "Line 1"`
    - `IncidentCount = 5`
    - `IsFlagged = false`
- Calls `RuleEvaluator.EvaluateThresholds(reportData, null)`.
- Asserts that the result contains exactly `1` row.
- Asserts that the row’s `IsFlagged` value is `true`.

#### What Passing Proves
A passing test proves that threshold evaluation can still run when no rule configuration is provided by falling back to the default rule configuration.

### `SaveRuleConfig_ReturnsFailure_WhenConfigIsInvalid()`
#### What It Tests
Checks that `SaveRuleConfig()` rejects an invalid rule configuration before saving.

#### What It Asserts
- Creates a `RuleEvaluator` using the test database manager.
- Creates an invalid `RuleConfig` with:
    - `ThresholdValue = -1`
    - `GroupingType = "Invalid"`
    - `TimeWindow = "Invalid"`
    - `FlagEnabled = true`
- Calls `evaluator.SaveRuleConfig(invalidConfig)`.
- Asserts that `result.IsValid` is `false`.

#### What Passing Proves
A passing test proves that `SaveRuleConfig()` runs validation before persistence and does not treat invalid rule settings as a successful save.

### `SaveRuleConfig_ReturnsSuccess_AndPersistsConfig_WhenConfigIsValid()`
#### What It Tests
Checks that `SaveRuleConfig()` accepts a valid rule configuration and persists it.

#### What It Asserts
- Creates a `RuleEvaluator` using the test database manager.
- Creates a valid `RuleConfig` with:
    - `ThresholdValue = 4`
    - `GroupingType = "Equipment"`
    - `TimeWindow = "30 days"`
    - `FlagEnabled = false`
    - `SelectedPresetBehavior = "RuntimeOnly"`
- Calls `evaluator.SaveRuleConfig(ruleConfig)`.
- Calls `evaluator.LoadCurrentRuleConfig()`.
- Asserts that the save result has:
    - `IsValid = true`
    - an empty error list
- Asserts that the loaded saved configuration has:
    - `ThresholdValue = 4`
    - `GroupingType = "Equipment"`
    - `TimeWindow = "30 days"`
    - `FlagEnabled = false`
    - `SelectedPresetBehavior = string.Empty`

#### What Passing Proves
A passing test proves that valid rule configuration values can be saved and loaded back through `RuleEvaluator`. It also proves that `SelectedPresetBehavior` is not persisted and is loaded back as an empty string.