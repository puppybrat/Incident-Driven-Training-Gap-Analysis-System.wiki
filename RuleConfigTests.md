# Test Unit - RuleConfigTests.cs

## Overview
`RuleConfigTests.cs` verifies domain-level behavior for the `RuleConfig` class.

These tests focus on default rule configuration creation, normalization, grouping type validation, and time window validation. They confirm that the rule configuration object can provide safe default values, replace invalid values with defaults, preserve valid values, and reject invalid grouping or time window options.

## Test Setup and Cleanup
This test class does not require database setup or cleanup.

Each test creates or validates `RuleConfig` values directly in memory. This keeps the tests focused only on the domain behavior of the `RuleConfig` class, without involving the application layer, data persistence layer, or SQLite database.

## Tests
### `CreateDefault_ReturnsExpectedDefaultValues()`
#### What It Tests
Checks that `CreateDefault()` returns the expected default rule configuration values.

#### What It Asserts
- Calls `RuleConfig.CreateDefault()`.
- Asserts that the result is not null.
- Asserts that the result has:
    - `ThresholdValue = 5`
    - `GroupingType = "Shift"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
    - `SelectedPresetBehavior = string.Empty`

#### What Passing Proves
A passing test proves that the default rule configuration is created with the expected starting values used by the application.

### `Normalize_ReturnsDefaultConfig_WhenInputIsNull()`
#### What It Tests
Checks that `Normalize()` returns a default configuration when the input is null.

#### What It Asserts
- Calls `RuleConfig.Normalize(null)`.
- Asserts that the result is not `null`.
- Asserts that the result has:
    - `ThresholdValue = 5`
    - `GroupingType = "Shift"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`

#### What Passing Proves
A passing test proves that `Normalize()` can safely handle a missing rule configuration by returning default values.

### `Normalize_ReturnsDefault_WhenConfigIsNull()`
#### What It Tests
Checks that `Normalize()` returns values matching `CreateDefault()` when the input configuration is null.

#### What It Asserts
- Calls `RuleConfig.Normalize(null)`.
- Creates an expected default configuration using `RuleConfig.CreateDefault()`.
- Asserts that the result is not null.
- Asserts that the normalized result matches the expected default configuration for:
    - `ThresholdValue`
    - `GroupingType`
    - `TimeWindow`
    - `FlagEnabled`
    - `SelectedPresetBehavior`

#### What Passing Proves
A passing test proves that null normalization uses the same default values produced by `CreateDefault()`.

### `Normalize_ReplacesInvalidValues_WithDefaults()`
#### What It Tests
Checks that `Normalize()` replaces invalid rule configuration values with default values.

#### What It Asserts
- Creates a `RuleConfig` with:
    - `ThresholdValue = -10`
    - `GroupingType = "Invalid"`
    - `TimeWindow = "Invalid"`
    - `FlagEnabled = true`
    - `SelectedPresetBehavior = null`
- Calls `RuleConfig.Normalize(input)`.
- Asserts that the normalized result has:
    - `ThresholdValue = 5`
    - `GroupingType = "Shift"`
    - `TimeWindow = "7 days"`
    - `SelectedPresetBehavior = string.Empty`

#### What Passing Proves
A passing test proves that `Normalize()` protects the application from invalid rule configuration values by replacing them with safe defaults.

### `Normalize_KeepsValidValues_WhenInputIsValid()`
#### What It Tests
Checks that `Normalize()` preserves valid rule configuration values.

#### What It Asserts
- Creates a valid `RuleConfig` with:
    - `ThresholdValue = 10`
    - `GroupingType = "Line"`
    - `TimeWindow = "30 days"`
    - `FlagEnabled = false`
    - `SelectedPresetBehavior = "Custom"`
- Calls `RuleConfig.Normalize(input)`.
- Asserts that the normalized result keeps:
    - `ThresholdValue = 10`
    - `GroupingType = "Line"`
    - `TimeWindow = "30 days"`
    - `FlagEnabled = false`
    - `SelectedPresetBehavior = "Custom"`

#### What Passing Proves
A passing test proves that `Normalize()` does not overwrite valid rule configuration values.

### `IsValidGroupingType_ReturnsTrue_ForValidOption()`
#### What It Tests
Checks that `IsValidGroupingType()` returns `true` for an accepted grouping type.

#### What It Asserts
- Calls `RuleConfig.IsValidGroupingType("Equipment")`.
- Asserts that the result is `true`.

#### What Passing Proves
A passing test proves that valid grouping options are accepted by the rule configuration validation logic.

### `IsValidGroupingType_ReturnsFalse_ForInvalidOption()`
#### What It Tests
Checks that `IsValidGroupingType()` returns `false` for an invalid grouping type.

#### What It Asserts
- Calls `RuleConfig.IsValidGroupingType("Invalid")`.
- Asserts that the result is `false`.

#### What Passing Proves
A passing test proves that grouping type validation rejects values that are not part of the allowed grouping options.

### `IsValidGroupingType_ReturnsFalse_WhenNullOrEmpty()`
#### What It Tests
Checks that `IsValidGroupingType()` rejects missing or blank grouping type values.

#### What It Asserts
- Calls `RuleConfig.IsValidGroupingType(null)`.
- Calls `RuleConfig.IsValidGroupingType(string.Empty)`.
- Calls `RuleConfig.IsValidGroupingType(" ")`.
- Asserts that all three results are `false`.

#### What Passing Proves
A passing test proves that grouping type validation rejects null, empty, and whitespace-only values.

### `IsValidTimeWindow_ReturnsTrue_ForValidOption()`
#### What It Tests
Checks that `IsValidTimeWindow()` returns `true `for an accepted time window.

#### What It Asserts
- Calls `RuleConfig.IsValidTimeWindow("30 days")`.
- Asserts that the result is `true`.

#### What Passing Proves
A passing test proves that valid time window options are accepted by the rule configuration validation logic.

### `IsValidTimeWindow_ReturnsFalse_ForInvalidOption()`
#### What It Tests
Checks that `IsValidTimeWindow()` returns `false` for an invalid time window.

#### What It Asserts
- Calls `RuleConfig.IsValidTimeWindow("Invalid")`.
- Asserts that the result is `false`.

#### What Passing Proves
A passing test proves that time window validation rejects values that are not part of the allowed time window options.

### `IsValidTimeWindow_ReturnsFalse_WhenNullOrEmpty()`
#### What It Tests
Checks that `IsValidTimeWindow()` rejects missing or blank time window values.

#### What It Asserts
- Calls `RuleConfig.IsValidTimeWindow(null)`.
- Calls `RuleConfig.IsValidTimeWindow(string.Empty)`.
- Calls `RuleConfig.IsValidTimeWindow(" ")`.
- Asserts that all three results are `false`.

#### What Passing Proves
A passing test proves that time window validation rejects null, empty, and whitespace-only values.