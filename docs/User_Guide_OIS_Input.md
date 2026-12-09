# O3_Input User Guide: OIS Input
This is one of the three input methods described in the [O3_Input User Guide](User_Guide.md), which also explains how to save your progress.

Having issues with the OIS queries? View the [Troubleshooting Guide](#troubleshooting-notes).

## Step 1: Get a connection string to your OIS
You will need a connection string in order to connect your OIS to O3_Input. It should be in the following format, with the italicized values replaced with your OIS' connection values.

Server = *servername*; Database = *databasename*; User Id = *username*; Password = *password*;

## Step 2: Create a PatCoursesToGet.txt file
Your `PatCoursesToGet.txt` file is a tab separated file of Patient MRN, RTCourse Name, and Patient Anonymous ID. The patient MRN and course name should correspond to the values found in your OIS. Create this file and save it. It contains patient identifiers, so save it only in a location that your institution approves for patient data. An example file, `PatCoursesToGet.txt`, is in the `SampleData\TSVInputFiles_NoPHI` folder of the package and is shown in the picture below. Note: You must delete the headers (rows 1 and 2, data types and column names) in order for O3_Input to read them properly. 
<p align="center">
    <img src="images/user-guide/pat-courses-to-get.png" alt="PatCoursesToGet.txt file" height="400">
</p>

## Step 3: Download the Encryption files
Download EncryptDecryptWPF, found [here](https://github.com/o3-core/EncryptDecrypt). Select the green "Code" button in the right corner of the main screen. From the menu that appears, select Download ZIP.
<p align="center">
    <img src="images/user-guide/download-zip.png" alt="Download ZIP file" height="400">
</p>

## Step 4: Encrypt your connection string
Unzip the files into your selected directory. Double click EncryptDecriptWPF.exe to run the program. To encrypt your connection string, paste your connection string **in the format from Step 1** into the Input box (1) and select Encrypt (2). The output box contains your encrypted connection string (3). 
<p align="center">
    <img src="images/user-guide/using-encrypt-tool.png" alt="Using encryption tool" height="400">
</p>

Note: You can also add an encryption key to your connection string. To do this, add your 8-character long encryption key before encrypting your connection string. When you run the O3_Input program, add your encryption key to the application before pulling data from your OIS.
<p align="center">
    <img src="images/user-guide/using-encrypt-tool-key.png" alt="Using encryption key" height="400">
    <img src="images/user-guide/add-key-to-application.png" alt="Add encryption key to O3_Input" height="400">
</p>

## Step 5: Paste the encryption string into `O3_Input_QuerySet.json`
The queries are stored in the `O3_Input` folder, next to `O3_Input.exe`. O3_Input has some written and already encrypted queries for Mosaiq and ARIA users. `O3_Input_QuerySet.json` contains encrypted queries to ARIA. `O3_Input_QuerySet_Mosaiq.json` contains encrypted queries to Mosaiq. 

O3_Input always reads the file named `O3_Input_QuerySet.json`. To use the already encrypted queries:
- **as an ARIA user:** No change is needed. `O3_Input_QuerySet.json` already contains the ARIA queries.
- **as a Mosaiq user:** Rename `O3_Input_QuerySet.json` to another name, such as `O3_Input_QuerySet_ARIA.json`, to keep it as a backup. Then make a copy of `O3_Input_QuerySet_Mosaiq.json` and name the copy `O3_Input_QuerySet.json`.

If you would prefer to write your own queries, edit `O3_Input_QuerySet.json`. Keep a copy of the original file first.

In your `O3_Input_QuerySet.json` file, paste your encryption string from Step 4 into the ConnectionString fields of PatCourseInfo and SiteInfo, as shown here. Once it has been pasted, you may close EncryptDecryptWPF.

**Once `O3_Input_QuerySet.json` contains your encryption string, treat it as confidential.** Do not share your `O3_Input` folder or send this file to anyone outside your institution.
<p align="center">
    <img src="images/user-guide/paste-encrypt.png" alt="Paste encryption key" height="400">
</p>

## Step 6: Run the program with the encrypted files
O3_Input with OIS Input can now be run in two ways, using the application or the command line.

<details>
  <summary><strong>Using the Application</strong></summary>
This method allows you to edit the query results within the application before outputting to an O3 JSON file.

Open the `O3_Input` folder that you extracted from the zip file and double-click `O3_Input.exe`. If you have not downloaded the package yet, or Windows shows a security warning, see [Getting started](../README.md#getting-started) on the front page.

Once running, select "Get Patient Information from OIS."
<p align="center">
  <img src="images/user-guide/get-from-ois.png" alt="Get OIS data" height="400">
</p>

A file directory will then appear. Navigate to the directory that contains your `PatCoursesToGet.txt` file. Open the file. 
<p align="center">
  <img src="images/user-guide/open-pat-courses-to-get.png" alt="Open file directory" height="400">
</p>

As the code runs, the window will update you with its progress. Once you receive the "Done with Treatment Data" message at the bottom, you can click through the tabs of the input tool to view the imported data.
<p align="center">
  <img src="images/user-guide/progress-updates.png" alt="Import progress" height="400">
</p>

Note: You can also pull overall institution data. To do so, select "Get Site Information from OIS." It will also update you as it runs. Please note it may take longer to run (~3-4 min) as it is calulcating summary information on all patients and courses over the last 4 years at your institution.
<p align="center">
  <img src="images/user-guide/get-site-info.png" alt="Get site info" height="400">
</p>

</details>

<details>
  <summary><strong>Using the Commandline</strong></summary>
This method allows you to bypass the application screen and export directly to an O3 JSON file.

To run the program from the command line, add the path to `PatCoursesToGet.txt` as a command line argument.

1. Open a Command Prompt in the `O3_Input` folder. To do this, open the folder in File Explorer, click the address bar at the top, type `cmd`, and press Enter.
2. Run `O3_Input.exe "<path to PatCoursesToGet>"`, for example:

   ```
   O3_Input.exe "C:\users\example\PatCoursesToGet.txt"
   ```

Once running, the program will output the results of each of the queries for each patient in `PatCoursesToGet.txt` file. Once you get the "Data collection complete." message, the process is complete. The record set is saved in the same folder as `O3_Input.exe`, in a file named `O3_Record_Set_` followed by the date, for example `O3_Record_Set_20261102.json`. The message shows the full path of the file. In the picture below, the path is from a developer's computer; yours will be your `O3_Input` folder.
<p align="center">
  <img src="images/user-guide/03-CLI-program-finished.png" alt="Command line output when the program has finished" width="720">
</p>

Note: File anonymization is not supported in this version.

</details>

## Step 7: Export the data in JSON format
To export the data in the application, go to the O3 Input Output tab. Then, select "Write to O3 JSON." To export an anonymized version of your input, select "Write to Anonymized O3 JSON."
<p align="center">
    <img src="images/user-guide/export-from-o3-input.png" alt="Export patient" height="400">
</p>

A file directory window will then appear. Select where you would like the output JSON file to be saved, and then click Save. **The O3 JSON file can contain protected health information (PHI). Save it only in a location that your institution approves for patient data.**

Note: If you would like to view the O3 JSON file prior to export, select the O3 JSON tab at the top of the screen.
<p align="center">
    <img src="images/user-guide/o3-json-view.png" alt="View O3 JSON" height="400">
</p>

## Troubleshooting Notes
You may receive a few errors on this step if the queries are incompatible with your OIS. A few helpful tips for discovering and fixing the issue:

1) To find out which query is causing the problem, you can move each individual query in `O3_Input_QuerySet.json` from the `ActiveQuery_List` to `ParkedQuery_List`. Queries in the `Parked_QueryList` will not be run by O3_Input. Here is an example of `GetSessionInfo` moved to the `ParkedQuery_List`:
<p align="center">
  <img src="images/user-guide/session-info-parked.png" alt="GetSessionInfo in ParkedQuery_List" height="400">
</p>
2) O3_Input creates a log file containing the outputs of each query and extra details on the program results. `O3_Input_Log.txt`, in the same folder as `O3_Input.exe`, contains this information and more about when this application was run, which can be useful for troubleshooting. The log file is replaced each time the application starts, and it can contain patient information.
