### Can I run it on Windows XP?
NO, you can't. We will NOT support it, don't even ask.

### I had this message error: "Login page is incorrect or has been changed [WRONG_PAGE]". How to fix it?

Sometimes this can happen for Aeria. You can try following:

1. Try to use your email instead of login name
2. If it doesn't help, try to enable "Manual authentication" option in profile settings. This will redirect you to native Aeria login page just like original launcher.

If it still doesn't help, open an [Issue](https://github.com/GoldRenard/DMOAdvancedLauncher/issues).

### Launcher crashes at startup without any message

There is a chance to catch some crash information.

- First of all, delete existent logs from the folder:
`C:\Users\<YOUR_PROFILE>\AppData\Roaming\GoldRenard\AdvancedLauncher\Logs` (or just enter `%APPDATA%\GoldRenard\AdvancedLauncher\Logs` in address bar of Windows Explorer. Open the launcher to reproduce the crash and look for new log files.

- Second, open a Windows Event Viewer (`eventvwr.msc` in command line) and find some useful information about `AdvancedLauncher.exe` crash in Windows Logs > Application. You need the content of details tab in XML mode.

![Event Viewer](http://cdn.windowsreport.com/wp-content/uploads/2014/09/clear-event-log-in-Windows-8.png)

- Send these logs, event info and your OS information to goldrenard@gmail.com or open an [Issue](https://github.com/GoldRenard/DMOAdvancedLauncher/issues).
