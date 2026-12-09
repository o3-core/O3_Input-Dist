# O3_Input User Guide

Thank you for using O3_Input! This tool allows users to import or enter oncology data and transform it to the standardized O3 model.

This guide is for the ready-to-run package. To download and start the application, see [Getting started](../README.md#getting-started) on the front page. If you want to work with the code instead, go to the [source code repository](https://github.com/o3-core/O3_Input-SourceCode).

To support the various levels of data access across institutions, O3_Input allows several different kinds of data input.
1) **[Fully manual input:](User_Guide_Manual_Input.md)** Enter data directly into the application, which then transforms it into an O3 JSON file. 
2) **[Partial input from a spreadsheet:](User_Guide_Spreadsheet_Input.md)** Upload a spreadsheet of data to this tool, which then converts it to the O3 JSON format. The spreadsheet input supports clinics that are not allowed to connect to their OIS database.
3) **[Input from an Oncology Information System (OIS) (ARIA/Mosaiq):](User_Guide_OIS_Input.md)** Connect your OIS to this tool, and then run queries to automatically pull data into the O3 format. You can also run this method from the command line.

## Saving Progress
**O3_Input does not automatically save your progress when you close the application.** To continue working on the same dataset later, save it before closing by selecting Write to O3 JSON or Write to Anonymized O3 JSON. When you want to return to your work, select Open Existing Data Set. You will then be able to see your JSON file in the application. 
<p align="center">
  <img src="images/user-guide/open-existing-dataset.png" alt="Open Existing Data Set" height="400">
</p>
Note: The contents of the O3_JSON file and any queries you allow it to run are fully visible to the O3_Input application.

O3_Input has no upload or online features. The only connection it makes is to the database you set up for [OIS input](User_Guide_OIS_Input.md).
