# Test Unit - RuleConfigRepositoryTests.cs

## Overview
`RuleConfigRepositoryTests.cs` verifies rule configuration persistence behavior in the data persistence layer.

These tests focus on saving, loading, resetting, and updating persisted rule configuration values. They confirm that saved rule settings can be retrieved from the database, default settings are returned when no saved configuration exists, custom values can be reset to defaults, and saving a new configuration updates the existing active configuration instead of creating a separate duplicate configuration.

## Test Setup and Cleanup
Each test uses a test database path from `TestPathHelper`. The setup method creates a `DatabaseManager` using that test path and initializes the database.

The cleanup method clears SQLite connection pools and deletes the test database file if it exists.

This keeps the tests isolated so each test starts from a controlled database state.

## Tests
### `LoadRuleConfig_ReturnsPreviouslySavedConfigurationValues()`
#### What It Tests
Checks that `LoadRuleConfig()` returns the same configuration values that were previously saved.

#### What It Asserts
- Creates a `RuleConfigRepository` using the test database manager.
- Creates a `RuleConfig` with:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
    - `SelectedPresetBehavior = string.Empty`
- Calls `repository.SaveRuleConfig(config)`.
- Calls `repository.LoadRuleConfig()`.
- Asserts that the save result is `true`.
- Asserts that the loaded result is not `null`.
- Asserts that the loaded result has:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
    - `SelectedPresetBehavior = string.Empty`

#### What Passing Proves
A passing test proves that saved rule configuration values are persisted to the database and can be loaded back correctly.

### `ResetRuleConfigToDefaults_ReplacesSavedCustomValues()`
#### What It Tests
Checks that `ResetRuleConfigToDefaults()` replaces previously saved custom rule configuration values with default values.

#### What It Asserts
- Creates a `RuleConfigRepository` using the test database manager.
- Saves a custom `RuleConfig` with:
    - `ThresholdValue = 7`
    - `GroupingType = "Equipment"`
    - `TimeWindow = "90 days"`
    - `FlagEnabled = false`
    - `SelectedPresetBehavior = "Custom"`
- Calls `repository.ResetRuleConfigToDefaults()`.
- Asserts that the result is not null.
- Asserts that the returned result matches `RuleConfig.CreateDefault()` for:
    - `ThresholdValue`
    - `GroupingType`
    - `TimeWindow`
    - `FlagEnabled`

#### What Passing Proves
A passing test proves that resetting rule configuration replaces custom saved values with the default rule configuration values.

### `LoadRuleConfig_ReturnsDefaultConfiguration_WhenNoSavedConfigurationExists()`
#### What It Tests
Checks that `LoadRuleConfig()` returns default rule settings when no saved configuration exists in the database.

#### What It Asserts
- Creates a `RuleConfigRepository` using the test database manager.
- Calls `repository.LoadRuleConfig()` without saving a configuration first.
- Creates an expected default configuration using `RuleConfig.CreateDefault()`.
- Asserts that the loaded result is not `null`.
- Asserts that the loaded result matches the default configuration for:
    - `ThresholdValue`
    - `GroupingType`
    - `TimeWindow`
    - `FlagEnabled`

#### What Passing Proves
A passing test proves that the repository can safely provide default rule settings when the database does not yet contain a saved rule configuration.

### `SaveRuleConfig_UpdatesExistingConfiguration_WhenConfigurationAlreadyExists()`
#### What It Tests
Checks that `SaveRuleConfig()` updates the existing saved configuration when one already exists.

#### What It Asserts
- Creates a `RuleConfigRepository` using the test database manager.
- Saves an initial `RuleConfig` with:
    - `ThresholdValue = 3`
    - `GroupingType = "Line"`
    - `TimeWindow = "7 days"`
    - `FlagEnabled = true`
    - `SelectedPresetBehavior = string.Empty`
- Saves a second `RuleConfig` with:
    - `ThresholdValue = 9`
    - `GroupingType = "Equipment"`
    - `TimeWindow = "90 days"`
    - `FlagEnabled = false`
    - `SelectedPresetBehavior = "RuntimeOnly"`
- Calls `repository.LoadRuleConfig()`.
- Asserts that the second save result is `true`.
- Asserts that the loaded result has:
    - `ThresholdValue = 9`
    - `GroupingType = "Equipment"`
    - `TimeWindow = "90 days"`
    - `FlagEnabled = false`
    - `SelectedPresetBehavior = string.Empty`

#### What Passing Proves
A passing test proves that saving a rule configuration updates the single active persisted configuration instead of leaving the original values unchanged. It also proves that `SelectedPresetBehavior` is not persisted as a saved database value and is returned as an empty string when the configuration is loaded.