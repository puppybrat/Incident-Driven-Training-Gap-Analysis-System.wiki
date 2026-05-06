# Export

## Overview
The Incident-Driven Training Gap Analysis System allows dataset and report exporting to allow users to extract their data from the system for use in other applications, such as spreadsheet software for further analysis or record-keeping. This is useful for users who want to maintain a local copy of their data, as well as for users who want to share their data with others who may not have access to the system.

## Exporting
Dataset exporting is designed for ease of use and flexibility. The user can utilize other tools on the output data, such as spreadsheet software, to further analyze the data or maintain records outside of the system. The user can export their data in a CSV file format, which is widely supported and can be easily opened in spreadsheet software.

This can have different functions. For example, a user may prefer to maintain their incident data in a spreadsheet and use the export feature to extract the data from the system as it is updated. Alternatively, a user may prefer to organize data into separate spreadsheets and evaluate specific datasets by exporting them separately from the system.

A report must be generated to enable report exporting, as the export will be based on the generated report.

## User Flow
1. The user accesses the export interface by clicking on the `Export` button.
2. A dialogue box appears, allowing the user to select a location on their computer to save the CSV file.
3. The user can select between `Incident data` and `Report data` to choose what they want to export. `Incident data` exports all the incidents in the database, while `Report data` exports the data from the current generated report.
4. The user can click the `Browse` button to open a file explorer and select the location and name for their CSV file.
5. After selecting the location and name, they can click the `Export` button or the `Cancel` button.
6. The `Export` button attempts to export the selected data to the selected CSV file. A message is displayed indicating whether the export was successful or if there were any errors.
7. The `Cancel` button closes the dialogue box without exporting any data.