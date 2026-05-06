# Incident Creation

## Overview
The Incident-Driven Training Gap Analysis System works with incident data. The database is built off of user-created incidents, so the quality and usefulness of the reports are directly tied to the quality and relevance of the incident data. Users input this data through a form in the user interface.

## Incidents
Incidents are the key to identifying training gaps. They represent events that have occurred and can be analyzed to find trends and areas for improvement. In other systems, incidents contain an immense amount of detail and are analyzed individually. In the Incident-Driven Training Gap Analysis System, incidents are more generalized and are meant to be aggregated together in reports to identify trends. For that reason, the incident creation form focuses on capturing key details that are relevant for training gap analysis, rather than every possible detail of an incident.

Incidents require the following fields:
- **Occurred At**: The date and time when the incident occurred. This is necessary so users can filter incidents by date range in their reports and so they can identify trends over time.
- **Shift**: The shift during which the incident occurred. This is necessary for identifying trends related to specific shifts, such as if a particular shift has a higher incident rate than others.
- **Line**: The production line where the incident occurred. This is necessary for identifying trends related to specific lines, such as if a particular line has a higher incident rate than others.
- **Equipment**: The equipment involved in the incident. This is necessary for identifying trends related to specific equipment, such as if a particular piece of equipment has a higher incident rate than others.
- **SOP**: The Standard Operating Procedure (SOP) related to the incident. This is necessary for identifying trends related to specific SOPs, such as if incidents are more common when a particular SOP is involved. There may be no SOP related to an incident, which could indicate a procedure that needs to be documented and trained on.

## User Flow
1. The user accesses the incident creation interface by clicking on the `Create Incident` button.
2. The UI switches to the Create Incident panel and presents the incident fields using radio buttons, a date/time selector, and an SOP dropdown.
3. After the user makes their selections, they can click the `Create` button or the `Clear` button.
4. The `Create` button saves the incident with their selected parameters in the database.
5. The `Clear` button resets all the selections back to their default state.
## User Interface
### User Selections
- **Occurred At**: A date time selector that allows the user to specify when the incident occurred. It is not possible to select a future date, but there are no restrictions on how far in the past the date can be.
    - **Default Setting**: Current date and time
- **Shift**: A radio button that allows the user to select the shift during which the incident occurred.
    - **Default Setting**: None, to prevent accidental creation with a default value that may not be accurate. This forces the user to make an active selection, which can help ensure data quality.
    - **Selections**
        - `1st Shift`
        - `2nd Shift`
        - `3rd Shift`
- **Line**: A radio button that allows the user to select the production line where the incident occurred.
    - **Default Setting**: None, to prevent accidental creation with a default value that may not be accurate. This forces the user to make an active selection, which can help ensure data quality.
    - **Selections**
        - `Bottle Line`
        - `NS Bottle Line`
        - `Tube Line`
- **Equipment**: A radio button that allows the user to select the equipment involved in the incident. Options are not visible until a line is selected to ensure that the user only sees relevant equipment options based on their line selection. This also prevents incompatible selections, such as selecting equipment that does not belong to the selected line.
    - **Default Setting**: None, to prevent accidental creation with a default value that may not be accurate. This forces the user to make an active selection, which can help ensure data quality.
    - **Selections**
        - <details>
            <summary>Click to expand</summary>
              <ul>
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
- **SOP**: A dropdown that allows the user to select the Standard Operating Procedure (SOP) related to the incident. This dropdown accepts no selection to capture incidents where there is no SOP in place, which can be a critical insight for training gap analysis. The SOP options are not visible until equipment is selected to ensure that the user only sees relevant SOP options based on their equipment selection. This also prevents incompatible selections, such as selecting an SOP that does not belong to the selected equipment.
    - **Default Setting**: None, to allow for incidents that do not have an SOP related to them. This also forces the user to make an active selection if there is an SOP related to the incident, which can help ensure data quality.
    - **Selections**
        - <details>
            <summary>Click to expand</summary>
            <ul>
            <li><code>null / Blank</code></li>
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