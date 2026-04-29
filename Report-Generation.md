# Report Generation

## Overview
The Incident-Driven Training Gap Analysis System provides insight by generating reports based on user-provided data. The user can configure settings, select filters, and select grouping to customize the report output.

## Reporting

Individual incidents are not displayed. Instead, the report presents aggregated groups of incidents. This highlights concentration areas and trends, which are more actionable for training gap analysis than individual incident details.

Reports use the following logic when ordering grouped incident data:
1. Groups incidents by the selected "Grouping Type"
2. Sorts groups in ascending alphanumeric order
3. Sorts groups by incident count in descending order

## User Flow
1. The user accesses the report generation interface by clicking on the `Generate Report` button.
2. The UI switches to the Generate Report panel and presents several options in the form of dropdowns, checkboxes, and date time selectors.
3. After the user makes their selections, they can click the `Generate` button or the `Clear` button.
4. The `Generate` button generates a report with their selected parameters in their chosen output mode and is displayed beneath the options.
5. The `Clear` button resets all the selections back to their default state.
## User Interface
### User Selections
- **Preset**: A dropdown that allows the user to select from pre-configured report settings.
    - **Default Setting**: None
    - **Selections**
        - **None**: No preset is selected. All options are set to user configured rules with all fields visible and no filters applied.
        - **Incidents per Shift by Line**
           - **Grouping Type**
                `Line`
           - **Included Fields**
                - `Include Line`
                - `Include Shift`
        - **Incidents per missing SOP by Line**
           - **Grouping Type**
                - `Line`
           - **Included Fields**
                - `Include Line`
                - `Include SOP`
           - **Filters**
                - `Missing SOP`
        - **Incidents per Equipment**
           - **Grouping Type**
                - `Equipment`
           - **Included Fields**
                - `Include Equipment`
        - **Incidents per SOP Reference**
           - **Grouping Type**
                - `SOP`
           - **Included Fields**
                - `Include SOP`
        - **Custom**: Not visible by default. If a preset has been selected and the user changes any of the options, the preset selection will switch to "Custom" to indicate that the current selections do not match any of the presets. This aims to provide feedback to the user that their selections are not overridden by a preset.
- **Grouping Type**: A dropdown that allows the user to select how the data should be grouped in the report. It defaults to the user's configured rules.
    - **Default Setting**: User configured rules
    - **Selections**
        - `Shift`
        - `Line`
        - `Equipment`
        - `SOP`
- **Included Fields**: A series of checkboxes that allow the user to select which fields are included in the report. Excluding a field broadens grouping, aggregating incidents into fewer categories and increasing their counts. This allows the user to adjust how incidents are represented and can be useful when incidents are too granular to identify trends.
    - **Default Setting**: All selected
    - **Selections**
        - `Include Line`
        - `Include Shift`
        - `Include Equipment`
        - `Include SOP`
- **Line**: A dropdown that allows the user to filter incidents by line.<sup><span title="If the user selects incompatible filters, such as equipment that does not belong to a selected line, no incidents will match the criteria.">[^1]</span></sup>
    - **Default Setting**: All
    - **Selections**
        - `All`
        - `Bottle Line`
        - `NS Bottle Line`
        - `Tube Line`
- **Shift**: A dropdown that allows the user to filter incidents by shift.
    - **Default Setting**: All
    - **Selections**
        - `All`
        - `1st Shift`
        - `2nd Shift`
        - `3rd Shift`
- **Equipment**: A dropdown that allows the user to filter incidents by equipment.<sup><span title="If the user selects incompatible filters, such as equipment that does not belong to a selected line, no incidents will match the criteria.">[^1]</span></sup>
    - **Default Setting**: All
    - **Selections**
        - <details>
            <summary>Click to expand</summary>
              <ul>
              <li> <code>All</code>
              <li> <code>Bottle Bundler</code>
              <li> <code>Bottle Carton Printer</code>
              <li> <code>Bottle Cartoner</code>
              <li> <code>Bottle Case Packer</code>
              <li> <code>Bottle Labeler</code>
              <li> <code>NS Bottle Bundler</code>
              <li> <code>NS Bottle Cartoner</code>
              <li> <code>NS Bottle Case Packer</code>
              <li> <code>NS Bottle Labeler</code>
              <li> <code>Tube Bundler</code>
              <li> <code>Tube Carton Printer</code>
              <li> <code>Tube Cartoner</code>
              <li> <code>Tube Pack Off</code>
              <li> <code>Tube Pick and Place Robot</code>
              </ul>

            </details>
- **SOP**: A dropdown that allows the user to filter incidents by SOP.
    - **Default Setting**: All
    - **Selections**
        - <details>
            <summary>Click to expand</summary>
            <ul>
            <li><code>All</code></li>
            <li><code>Missing SOP</code></li>
            <li><code>Bottle Bundler Changeover</code></li>
            <li><code>Bottle Bundler Operation</code></li>
            <li><code>Bottle Carton Printer Operation</code></li>
            <li><code>Bottle Cartoner Changeover</code></li>
            <li><code>Bottle Cartoner Operation</code></li>
            <li><code>Bottle Case Packer Changeover</code></li>
            <li><code>Bottle Case Packer Operation</code></li>
            <li><code>Bottle Labeler Changeover</code></li>
            <li><code>Bottle Labeler Operation</code></li>
            <li><code>NS Bottle Bundler Changeover</code></li>
            <li><code>NS Bottle Bundler Operation</code></li>
            <li><code>NS Bottle Cartoner Changeover</code></li>
            <li><code>NS Bottle Cartoner Operation</code></li>
            <li><code>NS Bottle Case Packer Changeover</code></li>
            <li><code>NS Bottle Case Packer Operation</code></li>
            <li><code>NS Bottle Labeler Changeover</code></li>
            <li><code>NS Bottle Labeler Operation</code></li>
            <li><code>Tube Bundler Changeover</code></li>
            <li><code>Tube Bundler Operation</code></li>
            <li><code>Tube Carton Printer Operation</code></li>
            <li><code>Tube Cartoner Changeover</code></li>
            <li><code>Tube Cartoner Operation</code></li>
            <li><code>Tube Pack Off Operation</code></li>
            <li><code>Tube Pick and Place Robot Changeover</code></li>
            <li><code>Tube Pick and Place Robot Operation</code></li>
            </ul>
            </details>
- **Date Range**: Two date time selectors that allow the user to filter incidents by a date range. It also includes a toggle to enable or disable the date range filter. If the date range filter is disabled, all incidents will be included regardless of their date.
    - **Default Setting**
        - Date range filter enabled
        - User configured rules determining range from current date
    - **Selections**
        - **Start**: A date time selector that allows the user to select a start date. Incidents that occurred before this date will be excluded from the report.
        - **End**: A date time selector that allows the user to select an end date. Incidents that occurred after this date will be excluded from the report.
- **Output Mode**: A dropdown that allows the user to select how the report is displayed.
    - **Default Setting**: Table
    - **Selections**
        - `Table`: Displays the report in a table format with columns for each included field and a column for incident count.
        - `Graph`: Displays the report as a bar graph with bars representing the incident count for each group. The x-axis represents the groups based on the selected grouping type, and the y-axis represents the incident count.

[^1]: If the user selects incompatible filters, such as equipment that does not belong to a selected line, no incidents will match the criteria. In current implementation, there are no safeguards to prevent incompatible selections, but this is an area for potential improvement in future versions. It was decided to leave this as-is for now so user selections can be made freely in any order without restricting other selections.