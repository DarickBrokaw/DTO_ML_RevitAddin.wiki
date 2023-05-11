# DTOPostAction Usage Guide

The optional `DTOPostAction` feature allows BIM Managers to execute custom scripts or applications after the main file management operations have completed. This can be useful for performing additional tasks such as sending notifications, updating databases, or generating reports.

## How to Use DTOPostAction

1. Create a script or application named `DTOPostAction` with one of the following supported file extensions: `.bat`, `.py`, or `.exe`.
2. Place the `DTOPostAction` file in the specified `LogFilePath` directory.
3. The application will automatically detect and execute the `DTOPostAction` file silently after completing the main file management operations.

Note
The DTOPostAction feature is optional. If no DTOPostAction file is found in the LogFilePath directory, the application will continue to function without any issues.