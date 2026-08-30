  ## 📌 Summary

  When installed from the Microsoft Store, Windows security restrictions force the Helper process to launch with standard (non-elevated) user privileges. Because certain
  hardware features may require Administrator access, the helper must be launched at Windows startup via Windows Task Scheduler with elevated rights.

 ## 🚀 Setup Instructions

  Run the bundled registration script:
  1. Download from the latest release the zip file StoreVersionComplementaryFiles
  2. Extract it
  2. Right-click Register-AutostartTask.cmd and select "Run as Administrator"

  The script automatically locates the installed Microsoft Store package directory and creates the elevated task.