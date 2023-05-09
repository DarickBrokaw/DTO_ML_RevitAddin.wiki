### **Introduction**
Revit Event Logger is a simple add-in for Autodesk Revit that logs specific document-related events to a CSV file. The add-in is designed to monitor and log the following events:

- Document Created
- Document Opened
- Document Closing (when the document is saved or closed)
- OnShutdown

The resulting log file is a comma-delimited CSV file containing the following fields:

- Date
- User
- Event
- Revit Version Build
- Revit Version Number
- Application
- Document Path Name (Only if saved)
- GitHubReleaseLatestVersion (Only with OnShutdown event)

### **Prerequisites**
This add-in is compatible with Autodesk Revit 2023 and its API (.NET Framework 4.8). Ensure you have a compatible version of Revit installed on your system.

### **Installation**
To install the Revit Event Logger add-in, follow these steps:
1. Download the repository **v0.0.0.zip** containing the add-in files. 
2. Copy **DTO.dll**, **DTO.dll.config**, **DTO.addin**, and the **DTOFileManager.exe** files to your Revit Add-Ins folder (usually _`%USERPROFILE%\Documents\Revit\Addins\[Revit_version]`_).
3. Launch Revit. The add-in will be loaded automatically.
4. As the software is unsigned, you will receive a "Security - Unsigned Add-in" popup asking if you want to "Always Load", yes.

### **Configuration**
The log file path is specified in the **DTO.dll.config** file. To change the path, open the file in a text editor and modify the value for the LogFilePath key: 

```
<appSettings>
    <add key="LogFilePath" value="T:\WIP\`Logs\SPOT_Revit.csv" />
</appSettings> 
```

Save and close the file. The new path will be used for logging events the next time Revit is started.

### **Usage**
The Revit Event Logger add-in runs automatically in the background when Revit is launched. There is no need for user interaction. The add-in will log the specified events to the CSV file at the configured file path.

### **Troubleshooting**
If the add-in does not appear to be logging events, check the following:
1. Ensure the add-in files are correctly placed in the Revit Add-Ins folder.
2. Check the file path specified in the **DTO.dll.config** file. Make sure the directory exists and has the appropriate permissions for writing files.
3. If problems persist, check the Revit journal files for error messages related to the add-in.

### **Maintenance**
The Add-in will, when shutdown, check for updates and install them as they become available.

### **Comments**
All C# class.cs files are excessively commented to assist new programmers or non-programmers in working on the project. 

### **Note**
This is my (Darick Brokaw) first Github project.