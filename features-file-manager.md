# File Manager

<img src="https://github.com/user-attachments/assets/59ff542c-79a5-4e13-89b2-8bfec12263f5" />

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
* Reactive Copy / Move (Cut) / Paste a file or directory (if permitted). "Reactive" means that file manager windows within the current user session remain synchronized: delete, create, and modify events are reflected across all open windows. The virtual clipboard is also shared between file manager windows.
* Delete a file or directory (if permitted).
* Rename a file or directory (if permitted).
* Create a new directory (if permitted).

## ACL (Access Control List) Visibility

Optionally (disabled by default), folders can be color-coded based on their access rights, allowing you to quickly see where you can navigate and what actions are permitted:

### Legend

* Red: No Access
* Yellow: Read and Execute
* Orange: Execute Only
* Blue: Read Only
* Green: Full Access

<img src="https://github.com/user-attachments/assets/8a2e8ada-c82f-4400-b342-f13de18c2fed" />

## Copy / Move (Cut) and Paste

The file currently in the virtual clipboard is visually represented by a copy icon with a blue foreground (for copied files) or a scissor icon with a red foreground (for cut files). These visual indicators are synchronized across all file manager windows within the current user session.

You can paste the same copied file multiple times without resetting the virtual clipboard. In case of name collisions, the system automatically handles this by renaming the copied file or directory. This behavior uses the default naming method, where a new copy is created with a modified name (e.g., "file (1)", "file (2)", etc.).

For cut items, you can paste them only once. This action resets the virtual clipboard, and, like with copied files, any name collisions are automatically resolved in the same way.

## Cut (Move) File Example

<img src="https://github.com/user-attachments/assets/6bb18a56-8a50-4270-b624-da489027e8f6" />


## Copy File Example

<img src="https://github.com/user-attachments/assets/86d96b55-959d-4088-ad2a-d8529020c664" />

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
- [x] Stream readable file content to the Optix content streaming feature
- [ ] Resolve file attributes (e.g. hidden, archived, system etc..)
- [x] Create new folder
- [x] Delete folder / file
- [x] Copy / Cut item [folder / file]
- [x] Paste item [folder / file]
- [x] Rename file or directory name
- [ ] User-defined favorite remote system locations (tied to remote machine)
- [ ] Generic list of locations of interest that can be extended and shared across all machines
- [ ] Create new plain text file
- [ ] Read / write plain text file
- [ ] Browsing history like web browsers (tied to remote machine)
- [ ] Bulk Download files (via checkbox)
- [ ] Bulk Upload ("multi-select" open dialog)
- [ ] ZIP file or directory

### Legend
- [x] Implemented (Latest version)
- [ ] Planned for a future release