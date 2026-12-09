# O3_Input: ready-to-run packages

O3_Input is a Windows application that collects radiation oncology research data for a group of patients and saves it as a standardized O3 JSON file. O3 stands for [Operational Ontology for Oncology](http://o3standard.net), a shared standard for describing cancer treatment data.

This repository is for people who want to **use** O3_Input without installing developer tools or compiling code. If you want to read or change the code, go to the source code repository: <https://github.com/o3-core/O3_Input-SourceCode>.

## Download

Select a link to download that package. Use the latest one unless you need an earlier version.

| Package date | Download | Notes |
|:--|:--|:--|
| 2026-12-08 (latest) | [O3_Input_2026-12-08.zip](releases/O3_Input_2026-12-08.zip?raw=true) | Built from source code commit [`b4a11fe`](https://github.com/o3-core/O3_Input-SourceCode/commit/b4a11fe077e0759aea1b6825386f64f06b07d7f6). Licensed under Apache License 2.0. The user guides in this repository describe this package. |
| 2026-07-23 | [O3_Input_2026-07-23.zip](releases/O3_Input_2026-07-23.zip?raw=true) | The first published package. Licensed under GNU General Public License 3.0. Its instructions are in `O3_Input_ReadMe.docx` inside the zip file. |

The date in each file name is the date the package was added to this repository. Both packages report application version 1.5.1.0, so use the date to tell them apart.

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

- [User Guide](docs/User_Guide.md): start here. It describes the three ways to enter data and how to save your work.
  - [Manual input](docs/User_Guide_Manual_Input.md): type data directly into the application.
  - [Spreadsheet input](docs/User_Guide_Spreadsheet_Input.md): import data from tab-separated text files.
  - [Oncology Information System (OIS) input](docs/User_Guide_OIS_Input.md): pull data from an ARIA or Mosaiq database, from the application or the command line.
- [Query Specifications](docs/Query_Specifications.md): the values each query or spreadsheet file must provide.

## What is in the latest package

| File or folder | Purpose |
|:--|:--|
| `O3_Input.exe` | The application. |
| `O3_Input.exe.config` | Settings the application needs to start. Do not delete or edit. |
| `*.dll` files | Software libraries the application uses. Do not delete. |
| `O3_Input_QuerySet.json` | Database queries for ARIA. The application reads this file every time it starts, so it must be present even if you never use a database. |
| `O3_Input_QuerySet_Mosaiq.json` | Database queries for Mosaiq. The [OIS guide](docs/User_Guide_OIS_Input.md) explains how to use it. |
| `SampleData\TSVInputFiles_NoPHI` | Example input files for the spreadsheet method. They contain no protected health information. |
| `LICENSE.txt` | The license for O3_Input. |
| `THIRD-PARTY-NOTICES.txt` and `Licenses` | Licenses for the libraries included with O3_Input. |
| `CITATION.cff` | How to cite O3 and O3_Input. |

## Where your data goes

- **O3 JSON files** are saved only where you choose when you select Write to O3 JSON or Write to Anonymized O3 JSON. O3_Input does not save your work automatically, so save before closing.
- **`O3_Input_Log.txt`** is created next to `O3_Input.exe` and is replaced each time the application starts. It records what the application did, including query results, so it can contain patient information.
- O3_Input has no upload or online features. The only connection it makes is to the database you set up in `O3_Input_QuerySet.json`.

O3 JSON files and the log file can contain protected health information (PHI). Handle them according to your institution's rules.

## Troubleshooting

| Problem | What to do |
|:--|:--|
| Nothing happens, or an error appears right after double-clicking. | Make sure you extracted the whole zip file and that `O3_Input_QuerySet.json`, `O3_Input.exe.config` and the `.dll` files are still next to `O3_Input.exe`. |
| "Windows protected your PC". | See [If Windows shows a warning](#if-windows-shows-a-warning). |
| A message says .NET Framework 4.8 is required. | Install it from [Microsoft](https://dotnet.microsoft.com/download/dotnet-framework/net48). You may need your IT department to do this. |
| The command line reports that access is denied when saving. | Move the `O3_Input` folder to a place you can save files in, such as Documents. |
| Database queries fail. | See the [troubleshooting notes](docs/User_Guide_OIS_Input.md#troubleshooting-notes) in the OIS guide, and check `O3_Input_Log.txt`. |

## Updating to a newer version

Download the newer package and extract it to a new folder. If you edited `O3_Input_QuerySet.json`, copy your edited file from the old `O3_Input` folder into the new one. Then delete the old folder.

## Questions and problems

Report problems and ask questions on the [issues page of the source code repository](https://github.com/o3-core/O3_Input-SourceCode/issues). Never include patient data, connection strings or encryption keys in a report. Contact details for the project maintainers are in the [source code README](https://github.com/o3-core/O3_Input-SourceCode#readme).

## License and citation

O3_Input is licensed under the Apache License 2.0; see [LICENSE.txt](LICENSE.txt). The package dated 2026-07-23 was published under the GNU General Public License 3.0, and that license text is inside its zip file. The libraries included in each package have their own licenses, listed in `THIRD-PARTY-NOTICES.txt` inside the zip file.

If you publish work that uses O3 or O3_Input, please cite:

> Mayo CS, Feng MU, Brock KK, et al. Operational Ontology for Oncology (O3): A Professional Society-Based, Multistakeholder, Consensus-Driven Informatics Standard Supporting Clinical and Research Use of Real-World Data From Patients Treated for Cancer. Int J Radiat Oncol Biol Phys. 2023 Nov 1;117(3):533-550. doi: 10.1016/j.ijrobp.2023.05.033.

The full citation is in [CITATION.cff](CITATION.cff). To support the project, see [SUPPORT.md](SUPPORT.md).
