# Command-Line (Windows PowerShell) Practice Notes

**Domain 3 — Snapdragon AI Lab Build & Present Challenge 2026 (Qualcomm)**

## Core Navigation & File Commands
| Command | Purpose | Example |
| :--- | :--- | :--- |
| `Get-Location` (alias `pwd`) | Print the current working directory | `pwd` |
| `Get-ChildItem` (alias `ls` / `dir`) | List files and folders | `ls` |
| `Set-Location` (alias `cd`) | Change directory | `cd notes` |
| `cd ..` | Move up one parent folder | `cd ..` |
| `New-Item -ItemType Directory` (`mkdir`) | Create a new folder | `mkdir test-folder` |
| `Get-Content` (`type` / `cat`) | Read a text file | `Get-Content README.md` |
| `Select-String` | Search for text inside files | `Select-String "RAM" notes\*.md` |

## Useful Safety Habits in the Terminal
- Always run `pwd` and `ls` before deleting or moving files.
- Check `git status` before staging or committing files so no private files are included.
- Never paste passwords, OTPs, or personal tokens into terminal scripts or Markdown notes.

## Practised Commands
During Week 1 verification on this laptop, PowerShell commands were used to:
- Check the workspace folder contents (`Get-ChildItem`)
- Check installed tool versions (`git --version`, `code --version`, Python executable path)
- Inspect the PATH entries to locate Python `3.15.0` vs the WindowsApps alias
