# Import

## Overview
The Incident-Driven Training Gap Analysis System allows dataset importing to populate the database with existing incident data. This is useful for users who have historical incident data that they want to analyze with the system, as well as for users who want to input a large number of incidents at once without having to create them individually through the incident creation interface.

## Importing
Dataset importing is designed for ease of use and flexibility. The user can upload a CSV file with their incident data, and the system will parse the file and create incidents based on the data.

This can have different functions. For example, a user may prefer to maintain their incident data in a spreadsheet and use the import feature to update the system with new incidents as they are added to the spreadsheet. Alternatively, a user may prefer to organize data into separate spreadsheets and evaluate specific datasets by importing them separately into the system.

The CSV file must have specific columns that correspond to the incident fields in the system:
 - **OccurredAt**: The date and time when the incident occurred.
 - **EquipmentId**: The ID of the equipment involved in the incident.
 - **ShiftId**: The ID of the shift during which the incident occurred.
 - **SopId**: The ID of the Standard Operating Procedure (SOP) related to the incident, or blank if no SOP is referenced.

## User Flow
1. The user accesses the import interface by clicking on the `Import` button.
2. A dialogue box appears, allowing the user to select a CSV file from their computer to upload.
3. The user can click the `Browse` button to open a file explorer and select their CSV file.
4. After selecting the file, they can click the `Import` button or the `Cancel` button.
5. The `Import` button attempts to import the dataset from the selected CSV file. A message is displayed indicating whether the import was successful or if there were any errors with the file format or data.
6. The `Cancel` button closes the dialogue box without importing any data.