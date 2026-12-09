# O3_Input: ready-to-run packages

This repository provides O3_Input as zip packages that run on Windows without compiling anything. For the source code and information about the project, go to the source code repository: <https://github.com/o3-core/O3_Input-SourceCode>.

## Download

| Package date | Download | Notes |
|:--|:--|:--|
| 2026-12-08 (latest) | [O3_Input_2026-12-08.zip](releases/O3_Input_2026-12-08.zip?raw=true) | Built from source code commit [`b4a11fe`](https://github.com/o3-core/O3_Input-SourceCode/commit/b4a11fe077e0759aea1b6825386f64f06b07d7f6). |
| 2026-07-23 | [O3_Input_2026-07-23.zip](releases/O3_Input_2026-07-23.zip?raw=true) | First published package, under the GPL-3.0 license. Its instructions are inside the zip file. |

## What you need

- Windows 10 (version 1903 or later) or Windows 11.
- Microsoft .NET Framework 4.8. This is already part of the Windows versions above. If your computer reports that it is missing, download it from [Microsoft](https://dotnet.microsoft.com/download/dotnet-framework/net48).

You do not need an installer or administrator rights.

## Getting started

1. **Download** the latest package from the [Download](#download) table.
2. **Unblock the zip file.** Right-click the zip file, select Properties, tick **Unblock** near the bottom of the window, and select OK. If there is no Unblock box, skip this step.
3. **Extract everything.** Right-click the zip file and select **Extract All**. Choose a folder you are allowed to save files in, such as Documents. Do not use `C:\Program Files`, and do not run the application from inside the zip file.
4. **Start the application.** Open the extracted folder, open the `O3_Input` folder inside it, and double-click `O3_Input.exe`.

Keep all the files in the `O3_Input` folder together. `O3_Input.exe` will not start without the files next to it.

### If Windows shows a warning

The application is not digitally signed, so the first time you start it Windows may show a blue window titled "Windows protected your PC". Select **More info**, then **Run anyway**.

If there is no "Run anyway" button, or the application is blocked in another way, your organization restricts which programs can run. Ask your information technology (IT) department to approve O3_Input.

## How to use O3_Input

The guides describe the latest package.

- [User Guide](docs/User_Guide.md): start here. It describes the three ways to enter data and how to save your work.
  - [Manual input](docs/User_Guide_Manual_Input.md): type data directly into the application.
  - [Spreadsheet input](docs/User_Guide_Spreadsheet_Input.md): import data from tab-separated text files.
  - [Oncology Information System (OIS) input](docs/User_Guide_OIS_Input.md): pull data from an ARIA or Mosaiq database, from the application or the command line.
- [Query Specifications](docs/Query_Specifications.md): the values each query or spreadsheet file must provide.

## Updating to a newer version

Download the newer package and extract it to a new folder. If you edited `O3_Input_QuerySet.json`, copy your edited file from the old `O3_Input` folder into the new one. Then delete the old folder.

## Questions and problems

Report problems and ask questions on the [issues page of the source code repository](https://github.com/o3-core/O3_Input-SourceCode/issues). Never include patient data, connection strings or encryption keys in a report.
