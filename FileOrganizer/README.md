📁 Project 3: Automated File Organizer & Cleanup Utility

A Python desktop automation script that cleans up cluttered directories such as the Downloads folder. It inspects each file's extension and sorts it into a category subfolder: Documents, Images, Videos, Archives, Code or Others.

Key features

Extension-to-category mapping, with category folders created automatically
Safe file relocation using os.scandir() and shutil.move()
Handles naming collisions by renaming duplicates (file (1).pdf) instead of overwriting
Exception handling for FileExistsError and PermissionError, so one bad file never stops the run
Logging to the console and an organizer.log file
Formatted execution summary showing files moved per category

Tech stack: Python 3, os, shutil, pathlib, logging

Usage

bash
python organizer.py                  # organizes ~/Downloads
python organizer.py "path/to/folder" # organizes a custom folder
