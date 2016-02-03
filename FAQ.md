### Launcher crashes at startup without any message

There is a chance to catch some crash information.

- First of all, delete existent logs from the folder:
`C:\Users\Renard\AppData\Roaming\<YOU_PROFILE>\AdvancedLauncher\Logs`. Open the launcher to reproduce the crash and look for new log file.

- Second, open a Windows Event Viewer (`eventvwr.msc` in command line) and find some useful information about `AdvancedLauncher.exe` crash in Windows Logs > Application. You need the content of details tab in XML mode.

![Event Viewer](http://cdn.windowsreport.com/wp-content/uploads/2014/09/clear-event-log-in-Windows-8.png)

- Send these logs, event info and your OS information to goldrenard@gmail.com