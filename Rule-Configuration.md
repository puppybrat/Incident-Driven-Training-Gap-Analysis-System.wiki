# Rule Configuration

## Overview
The Incident-Driven Training Gap Analysis System aims to increase its usability by offering user-configurable rules that reflect the user's unique context and needs with a company-standard set of rules that serve as defaults. This allows users to have a personalized experience that is relevant to their specific situation while also providing a consistent starting point for all users. The user-configurable rules are used as the default settings for the incident creation and report generation features, but users can adjust these settings as needed when creating incidents or generating reports.

## Rules
Rules act as guidelines for report generation. Some settings are freely adjusted from the report generation interface, while others remain only in the rule configuration interface to distinguish between settings that are more foundational to the user's context and those that are more flexible for different reporting needs.

Only one set of rules can be active at a time, however it can be edited at any time and changes are reflected in the incident creation and report generation features.

Rules include the following settings:
- **Threshold Value**: A numeric value that serves as a threshold for identifying significant trends in the data. For example, if the threshold value is set to 5, any group of incidents with a count of 5 or more will be highlighted in the report as a significant trend. This cannot be edited from the report generation interface.
- **Grouping Type**: A selection of the default grouping type for report generation. This serves as a starting point for users when generating reports, but they can adjust the grouping type as needed for different reporting needs.
 - **Time Window**: A selection of the default time window for report generation. This serves as a starting point for users when generating reports, but they can adjust the time window as needed for different reporting needs.
 - **Flagging**: A toggle for whether to flag significant trends in the report based on the threshold value. This cannot be edited from the report generation interface.

## User Flow
1. The user accesses the incident creation interface by clicking on `Configuration` in the menu navigation bar and selecting the `Configure Rules` option.
2. The UI switches to the Rule Configuration panel and presents several options in the form of dropdowns, checkboxes, and numeric inputs.
3. After the user makes their selections, they can click the `Save` button or the `Reset Defaults` button.
4. The `Save` button saves the rule configuration with their selected parameters in the database.
5. The `Reset Defaults` button restores the rule configuration to its default settings and saves it in the database.
6. `Status` displays whether or not the current rule configuration has been loaded, if it was saved, or if the defaults were restored. This provides feedback to the user on the state of their rule configuration.
## User Interface
### User Selections
- **Threshold Value**: A numeric input that allows the user to specify the threshold value for identifying significant trends in the data.
    - **Default Setting**: `5`
- **Grouping Type**: A dropdown box that allows the user to select the default grouping type for report generation.
    - **Default Setting**: `Shift`
    - **Selections**
        - `Shift`
        - `Line`
        - `Equipment`
        - `SOP`
- **Time Window**: A dropdown box that allows the user to select the default time window for report generation.
    - **Default Setting**: `7 days`
    - **Selections**
        - `7 days`
        - `30 days`
        - `90 days`
        - `120 days`
- **Flagging**: A checkbox that allows the user to toggle whether to flag significant trends in the report based on the threshold value.
    - **Default Setting**: `Enabled`