# Introduction
Revit Event Logger is a simple add-in for Autodesk Revit that logs specific document-related events to a CSV file. The add-in is designed to monitor and log the following events:

* Document Created
* Document Opened
* Document Closing (when the document is saved or closed)

The resulting log file is a comma-delimited CSV file containing the following fields:

* Date
* User
* Event
* Version Build
* Version Number
* Product
* Document Path Name (if applicable)

## Prerequisites
This add-in is compatible with Autodesk Revit 2023 and its API (.NET Framework 4.8). Ensure you have a compatible version of Revit installed on your system.

## Installation
To install the Revit Event Logger add-in, follow these steps:

1. Download the repository v0.0.0.zip containing the add-in files.
1. Copy DTO.dll, DTO.dll.config, and DTO.addin files to your Revit Add-Ins folder (usually %USERPROFILE%\Documents\Revit\Addins\[Revit_version]).
1. Launch Revit. The add-in will be loaded automatically.
1. Configuration. The log file path is specified in the DTO.dll.config file. To change the path, open the file in a text editor and modify the value for the LogFilePath 
   key:



Save and close the file. The new path will be used for logging events the next time Revit is started.

## Usage
The Revit Event Logger add-in runs automatically in the background when Revit is launched. There is no need for user interaction. The add-in will log the specified events to the CSV file at the configured file path.

## Troubleshooting
If the add-in does not appear to be logging events, check the following:

Ensure the add-in files are correctly placed in the Revit Add-Ins folder.
Check the file path specified in the DTO.dll.config file. Make sure the directory exists and has the appropriate permissions for writing files.
If problems persist, check the Revit journal files for error messages related to the add-in.
Comments
All C# class.cs files are excessively commented to assist new programmers or non-programmers in working on the project.

### Note
This is my (Darick Brokaw) first Github project.