# File Manager

<img alt="sshot-8" src="https://github.com/user-attachments/assets/1d1a781b-8032-4917-bd84-675865a0585e" />

---

⚙️ The File Manager feature provides an intuitive interface for browsing and managing remote file systems.

---

## Collected Information

* File or Folder Name
* File Type
* File Size
* Access Rights (R: Read, W: Write, E: Execute)
* [DACL](https://learn.microsoft.com/en-us/windows/win32/secauthz/dacls-and-aces) in [SDDL](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptor-string-format) format
* Creation Date
* Last Modified Date
* Last Access Date

## Implemented Functions

* Browsing the remote file system.
* Uploading a file to the current folder (if permitted).
* Uploading a file to a selected folder (if permitted).
* Downloading a selected file (if permitted).
* Navigate to the specified user folder (Go To), supporting relative paths and environment variables (e.g., %TEMP%).
* Optionally (enabled by default), a browsed path tree view can be displayed to provide a hierarchical view of previously accessed paths.
* Streaming file content (if permitted) allows reading files of any size in pages, similar to a book. Even files larger than several gigabytes can be read efficiently without heavy CPU, memory, or network usage, and without downloading the entire file.

## ACL (Access Control List) Visibility

Optionally (disabled by default), folders can be color-coded based on their access rights, allowing you to quickly see where you can navigate and what actions are permitted:

### Legend

* Red: No Access
* Yellow: Read and Execute
* Orange: Execute Only
* Blue: Read Only
* Green: Full Access

<img alt="sshot-1" src="https://github.com/user-attachments/assets/9e241077-ec4e-4219-8c90-8d767a81165e" />
