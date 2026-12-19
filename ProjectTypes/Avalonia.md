# Avalonia Instructions

Application Name:  Stingray Password
Repository: https://github.com/GregFinzer/Stingray-Password

## File
* Add a File menu if one does not exist
* Under the File menu add a menu option named Exit that when clicked it will close the application. It should have a door icon.

## About
* Add an Help menu if one does not exist
* Under the Help menu add an menu option for About that has an information icon
    * When the user clicks About, display an About dialog
    * Display the application name as a large heading
    * Underneath the heading, display the application name and assembly version
    * Display a hyperlink named License that links to the application repository with /blob/main/LICENSE appended
    * Display a hyperlink named Website that links to the application repository
    * Display an Ok button when clicked, the dialog dismisses
* Under the Help menu add a menu option for Help that has a question mark icon
    *  When the user clicks on Help open the repository with #application-name appended.  application-name is the lower case version of the name of the application with spaces replaced with a dash.

## Logging
* Add the latest version Serilog as a Nuget package
* Log to the console
* Log to a file.  Keep the logs for 5 days and roll the logs
* Log at the start of any major operation as info
* Add an Help menu if one does not exist
* Under the Help menu, add an option to View Log Files that has an icon of files. When clicked, open the default file explorer application for Windows, Linux, or Mac for the directory where the log files are stored.

## Error Handling
* Catch exceptions
* Log exceptions
* After logging the exception display an Error Dialog which displays
    * Application Name
    * Application Assembly Version
    * Operating System
    * Operating System Version
    * Culture
    * Exception Type
    * Exception with Inner Exception and Stack Trace that is scrollable
    * Display a Copy to Clipboard button when clicked, it copies all Exception information to the clipboard
    * Display a HyperLink to the application repository with /issues appended
    * Display an Ok button when clicked, the dialog dismisses
