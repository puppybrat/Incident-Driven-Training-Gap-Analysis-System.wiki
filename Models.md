# Models

## Overview
The Models folder contains support classes used to move structured data through the application. These classes do not represent database tables in the same direct way as the domain classes. Instead, they represent requests, results, summaries, filter selections, validation results, and report output.

## Model Classes
| Model | Purpose |
|---|---|
| `FilterSet.cs` | Stores filter selections for incident retrieval. |
| `ReportRequest.cs` | Stores the user's report generation selections. |
| `ReportResult.cs` | Stores the completed report output and selected report settings. |
| `ReportRow.cs` | Represents one grouped row in a generated report. |
| `ReportPresetNames.cs` | Stores constant names for report presets. |
| `ReferenceDataSet.cs` | Groups reference data lists together. |
| `ValidationResult.cs` | Stores validation success status and error messages. |
| `ImportSummary.cs` | Stores CSV import results, including inserted/rejected counts and messages. |
| `ExportSummary.cs` | Stores CSV export success status and message. |

## `FilterSet.cs`
### Purpose
`FilterSet.cs` stores the optional filters used when retrieving incident records.

### Properties
| Property | Purpose |
|---|---|
| `LineId` | Optional line filter. |
| `ShiftId` | Optional shift filter. |
| `EquipmentId` | Optional equipment filter. |
| `SopId` | Optional SOP filter. |
| `RequireMissingSop` | Indicates whether only incidents with missing SOP should be retrieved. |
| `StartDate` | Optional start date filter. |
| `EndDate` | Optional end date filter. |

### How It Is Used
`FilterSet` is passed into incident retrieval so the repository can return only incidents matching the selected filters.

## `ReportRequest.cs`
### Purpose
`ReportRequest.cs` stores the user's report generation selections.

### Properties
| Property | Purpose |
|---|---|
| `PresetName` | Optional preset name. |
| `GroupingType` | Grouping type selection. |
| `Filters` | FilterSet object containing filter selections. |
| `OutputType` | Output type selection. |
| `IncludeLine` | Indicates whether to include line in the report. |
| `IncludeShift` | Indicates whether to include shift in the report. |
| `IncludeEquipment` | Indicates whether to include equipment in the report. |
| `IncludeSop` | Indicates whether to include SOP in the report. |

### How It Is Used
`ReportRequest` is created based on the user's selections in the report generation form. It is passed into the report generation method so all necessary information for generating the report is organized together.

## `ReportResult.cs`
### Purpose
`ReportResult.cs` stores the completed report output and selected report settings.

### Properties
| Property | Purpose |
|---|---|
| `PresetName` | Optional preset name. |
| `OutputType` | Output type selection. |
| `IncludeLine` | Indicates whether to include line in the report. |
| `IncludeShift` | Indicates whether to include shift in the report. |
| `IncludeEquipment` | Indicates whether to include equipment in the report. |
| `IncludeSop` | Indicates whether to include SOP in the report. |
| `Rows` | List of `ReportRow` objects representing the generated report data. |

### How It Is Used
`ReportResult` is created based on the user's selections in the report generation form and the generated report data. It is returned from the report generation method so all necessary information for displaying the report is organized together.

## `ReportRow.cs`
### Purpose
`ReportRow.cs` represents one grouped row in a generated report.

### Properties
| Property | Purpose |
|---|---|
| `GroupValue` | The value of the grouping field for this row. |
| `Line` | The line name for this row (if included). |
| `Shift` | The shift name for this row (if included). |
| `Equipment` | The equipment name for this row (if included). |
| `SOP` | The SOP name for this row (if included). |
| `IncidentCount` | The count of incidents in this group. |
| `IsFlagged` | Indicates whether this row is flagged based on the rule configuration. |
| `Status` | Returns `"Flagged"` when `IsFlagged` is true, otherwise returns `"Normal"`. |

### How It Is Used
`ReportRow` objects are created during report generation to represent each grouped row of the report. They store the relevant information for that group, including the grouping value, included fields, incident count, and flagging status.

## `ReportPresetNames.cs`
### Purpose
`ReportPresetNames.cs` stores constant names for report presets.

### Properties
| Preset | Purpose |
|---|---|
| `None` | Represents no preset selected. |
| `Custom` | Represents a custom preset based on user selections. |
| `IncidentsPerShiftByLine` | Represents a preset for incidents per shift grouped by line. |
| `IncidentsPerMissingSopByLine` | Represents a preset for incidents with missing SOP grouped by line. |
| `IncidentsPerEquipment` | Represents a preset for incidents per equipment. |
| `IncidentsPerSopReference` | Represents a preset for incidents per SOP reference. |
| `AvailablePresets` | A list of all available preset names. |

### How It Is Used
`ReportPresetNames` is used to provide constant values for report preset names throughout the application, keeping it consistent instead of repeating string literals. The `AvailablePresets` list can be used to populate preset selection options in the UI.

## `ReferenceDataSet.cs`
### Purpose
`ReferenceDataSet.cs` represents a collection of reference data used by the application.

### Properties
| Property | Purpose |
|---|---|
| `Lines` | List of line reference data. |
| `Shifts` | List of shift reference data. |
| `Equipment` | List of equipment reference data. |
| `Sops` | List of SOP reference data. |

### How It Is Used
`ReferenceDataSet` is created to group together all the reference data needed by the program. This allows the program to pass around one object containing all the reference data instead of separate lists for lines, shifts, equipment, and SOPs.

## `ValidationResult.cs`
### Purpose
`ValidationResult.cs` represents the result of a validation operation and any validation errors that were found.

### Properties
| Property | Purpose |
|---|---|
| `IsValid` | Indicates whether the validation operation was successful. |
| `Errors` | List of error messages if the validation operation was not successful. |

### How It Is Used
`ValidationResult` is created during validation operations. Instead of returning only `true` or `false`, validation methods return a `ValidationResult` so the caller has access to both the success status and any error messages that explain why validation failed.

## `ImportSummary.cs`
### Purpose
`ImportSummary.cs` represents the summary of an import operation, including inserted and rejected row counts.

### Properties
| Property | Purpose |
|---|---|
| `InsertedCount` | The number of records successfully inserted during the import. |
| `RejectedCount` | The number of records rejected during the import. |
| `Messages` | List of messages describing the results of the import operation, including any errors that occurred. |
| `HasInsertedRecords` | Indicates whether any records were successfully inserted. |
| `IsCompleteSuccess`| Indicates whether the import operation was completely successful. |
| `IsPartialSuccess` | Indicates whether the import operation was partially successful. |
| `Failed` | Indicates whether the import operation failed completely. |

### How It Is Used
`ImportSummary` is created during import operations. Instead of returning only `true` or `false`, import methods return an `ImportSummary` so the caller has access to both the success status and any error messages that explain why the import failed.

## `ExportSummary.cs`
### Purpose
`ExportSummary.cs` represents the summary of an export operation, including whether it succeeded and the result message.

### Properties
| Property | Purpose |
|---|---|
| `Success` | Indicates whether the export operation was successful. |
| `Message` | A message describing the result of the export operation, including any errors that occurred. |

### How It Is Used
`ExportSummary` is created during export operations. Instead of returning only `true` or `false`, export methods return an `ExportSummary` so the caller has access to both the success status and any error messages that explain why the export failed.