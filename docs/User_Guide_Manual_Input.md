# O3_Input User Guide: Manual Input
This is one of the three input methods described in the [O3_Input User Guide](User_Guide.md), which also explains how to save your progress.

## Step 1: Start the program
Open the `O3_Input` folder that you extracted from the zip file and double-click `O3_Input.exe`. If you have not downloaded the package yet, or Windows shows a security warning, see [Getting started](../README.md#getting-started) on the front page.

## Step 2: Add a patient
Once the application window opens, go to the "Basic Info" tab at the top of the screen and add a patient by filling in the top box as shown below. Select "Add/Update" to add the patient. 
<p align="center">
    <img src="images/user-guide/add-patient.png" alt="Add patient" height="400">
</p>

Note: Once you have multiple patients in this tool, whichever patient is selected in the box (as shown below) is the patient whose data will be displayed and edited in the corresponding course and plan tabs.
<p align="center">
    <img src="images/user-guide/select-patient.png" alt="Select patient" height="400">
</p>

## Step 3: Continue adding data for each patient
Navigate through the tabs at the top of the screen to continue adding data for each patient you enter. Once you have added all the patient data you would like in the input tool, go to Step 4.

Note: O3_Input enforces hierarchical data entry. For example, in order to add a radiation therapy course, a patient must be added or selected. If you attempt to enter data without selecting/adding that data group's associated higher-level record, you will receive an error that will tell you where to enter data first.

## Step 4: Export data in O3 JSON format
To export the data you have entered into the application, go to the O3 Input Output tab. Then, select "Write to O3 JSON." To export an anonymized version of your input, select "Write to Anonymized O3 JSON."
<p align="center">
    <img src="images/user-guide/export-from-o3-input.png" alt="Export patient" height="400">
</p>

A file directory window will then appear. Select where you would like the output JSON file to be saved, and then click Save. **The O3 JSON file can contain protected health information (PHI). Save it only in a location that your institution approves for patient data.**

Note: If you would like to view the O3 JSON file prior to export, select the O3 JSON tab at the top of the screen.
<p align="center">
    <img src="images/user-guide/o3-json-view.png" alt="View O3 JSON" height="400">
</p>
