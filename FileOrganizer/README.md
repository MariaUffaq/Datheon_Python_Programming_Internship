# 🗂️ Automated File Organizer & Cleanup Utility

> Tired of a Downloads folder that looks like a digital junk drawer? One command, and every file lands in the right place.

A Python automation script that scans a messy folder, reads each file's extension, and sorts it into a clean category subfolder, with logging and safe handling for every edge case.

## 📦 Before & After

```
BEFORE                         AFTER
Downloads/                     Downloads/
├── report.pdf                 ├── Documents/   (report.pdf)
├── photo.jpg                  ├── Images/      (photo.jpg)
├── movie.mp4                  ├── Videos/      (movie.mp4)
├── project.zip                ├── Archives/    (project.zip)
├── script.py                  ├── Code/        (script.py)
└── random.xyz                 └── Others/      (random.xyz)
```

## ✨ Features

- 🔍 **Smart categorization:** maps file extensions to Documents, Images, Videos, Archives, Code, or Others
- 📁 **Auto-created folders:** category folders appear only when needed
- 🛡️ **No overwrites:** duplicate names are renamed, e.g. `file (1).pdf`, instead of replacing existing files
- ⚠️ **Crash-proof:** handles `FileExistsError` and `PermissionError`, so one bad file never stops the run
- 📝 **Dual logging:** every action is printed to
