# O3_Input User Guide: Spreadsheet Input
This is one of the three input methods described in the [O3_Input User Guide](User_Guide.md), which also explains how to save your progress.

## Step 1: Create your input spreadsheet file
Create your input spreadsheet files. The program is expecting three tab-separated spreadsheets, `GetDiagStagingInfo.txt`, `GetDICOMImagesInfo.txt`, and `GetSessionInfo.txt` in one directory. Each file and information about the expected data is found below. Each row of data should be in its own line, with each column separated by a tab.

- `GetDiagStagingInfo.txt`: [GetDiagStagingInfo Query Specifications](Query_Specifications.md#getdiagstaginginfo). Information about diagnosis and staging.
- `GetDICOMImagesInfo.txt`: [GetDICOMImagesInfo Query Specifications](Query_Specifications.md#getdicomimagesinfo). Information about DICOM files associated with the course.
- `GetSessionInfo.txt`: [GetSessionInfo Query Specifications](Query_Specifications.md#getsessioninfo). Information about the course and session.

Examples of these files are in the `SampleData\TSVInputFiles_NoPHI` folder of the package.

Note: Each file contains two headers, the first indicating the data type of each column, and the second indicating what the columns are. These must be included in your spreadsheets in order for the process to succeed.

## Step 2: Create a "PatCoursesToGet.txt" file
Your `PatCoursesToGet.txt` file is a tab separated file of Patient MRN, RTCourse Name, and Patient Anonymous ID, with two headers, the first indicating the data type, and the second indicating what the columns are. The patient MRN and course name should correspond to the values found in your input spreadsheet. Create this file and save it to **the same directory as the input spreadsheets**. An example file, `PatCoursesToGet.txt`, is in the `SampleData\TSVInputFiles_NoPHI` folder of the package and is shown in the picture below.
<p align="center">
    <img src="images/user-guide/pat-courses-to-get.png" alt="PatCoursesToGet.txt file" height="400">
</p>

Ensure that all files, `GetDiagStagingInfo.txt`, `GetDICOMImagesInfo.txt`, `GetSessionInfo.txt`, and `PatCoursesToGet.txt` are in the same directory prior to running the tool.
<p align="center">
    <img src="images/user-guide/spreadsheet-directory.png" alt="Directory with spreadsheets" height="400">
</p>

## Step 3: Run the program
Open the `O3_Input` folder that you extracted from the zip file and double-click `O3_Input.exe`. If you have not downloaded the package yet, or Windows shows a security warning, see [Getting started](../README.md#getting-started) on the front page.

## Step 4: Import Spreadsheet Data
Once the program is running, select "Get Data from Spreadsheet." 
<p align="center">
  <img src="images/user-guide/get-data-from-sheet.png" alt="Get spreadsheet data" height="400">
</p>

A file directory will then appear. Navigate to the directory that contains your spreadsheets and `PatCoursesToGet.txt` file. Open the file. 
<p align="center">
  <img src="images/user-guide/open-pat-courses-to-get.png" alt="Open file directory" height="400">
</p>

As the code runs, the window will update you with its progress. Once you receive the "Done with Treatment Data" message at the bottom, you can click through the tabs of the input tool to view the imported data.
<p align="center">
  <img src="images/user-guide/progress-updates.png" alt="Import progress" height="400">
</p>

## Step 5: Export the data in JSON format
To export the data in the application, go to the O3 Input Output tab. Then, select "Write to O3 JSON." To export an anonymized version of your input, select "Write to Anonymized O3 JSON."
<p align="center">
    <img src="images/user-guide/export-from-o3-input.png" alt="Export patient" height="400">
</p>

A file directory window will then appear. Select where you would like the output JSON file to be saved, and then click Save. **The O3 JSON file can contain protected health information (PHI). Save it only in a location that your institution approves for patient data.**

Note: If you would like to view the O3 JSON file prior to export, select the O3 JSON tab at the top of the screen.
<p align="center">
    <img src="images/user-guide/o3-json-view.png" alt="View O3 JSON" height="400">
</p>
