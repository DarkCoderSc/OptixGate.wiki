# File Manager

<img alt="sshot-1" src="https://github.com/user-attachments/assets/165a2b30-5cda-4490-8615-ac8c1bb9aeaf" />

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

<img alt="sshot-1" src="https://github.com/user-attachments/assets/4c2169ca-3254-4aae-acf1-099f7b381858" />

---

## Feature Roadmap

- [x] Enumerate folders and files
- [x] Upload file
- [x] Download file
- [x] Resolve current working directory permissions
- [x] Resolve folder / file permissions (SDDL format + human-readable)
- [x] Color folders based on permissions
- [x] Go to folder (support expanding environment variables)
- [x] Browsing history for Go back / Go forward
- [x] Folder tree mode: display browsed folder hierarchy as a tree (default: no)
- [x] Resolve file size
- [x] Resolve file creation, last modification, and last access dates
- [x] Stream readable file content to the Optix content streaming feature.
- [ ] Resolve file attributes (e.g. hidden, archived, system etc..)
- [x] Create new folder
- [x] Delete folder / file
- [x] Copy / Cut item [folder / file]
- [x] Paste item [folder / file]
- [ ] Rename file or directory name
- [ ] User-defined favorite remote system locations (tied to remote machine)
- [ ] Generic list of locations of interest that can be extended and shared across all machines
- [ ] Create new plain text file
- [ ] Read / write plain text file
- [ ] Browsing history like web browsers (tied to remote machine)

### Legend
- [x] Implemented (Latest version)
- [ ] Planned for a future release