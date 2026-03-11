# File Manager

<img src="https://github.com/user-attachments/assets/41b968e2-4c34-4aec-8c86-794d3e94fc64" />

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
* Uploading file(s) to the current folder (if permitted).
* Uploading file(s) to a selected folder (if permitted).
* Downloading a selected file (if permitted).
* Download multiple files at the same time using bulk actions.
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

<img src="https://github.com/user-attachments/assets/7176f220-2b95-4dfa-a438-467845ad36e9" />

## Copy / Move (Cut) and Paste

The file currently in the virtual clipboard is visually represented by a copy icon with a blue foreground (for copied files) or a scissor icon with a red foreground (for cut files). These visual indicators are synchronized across all file manager windows within the current user session.

You can paste the same copied file multiple times without resetting the virtual clipboard. In case of name collisions, the system automatically handles this by renaming the copied file or directory. This behavior uses the default naming method, where a new copy is created with a modified name (e.g., "file (1)", "file (2)", etc.).

For cut items, you can paste them only once. This action resets the virtual clipboard, and, like with copied files, any name collisions are automatically resolved in the same way.

## Cut (Move) File Example

<img src="https://github.com/user-attachments/assets/c8b72b50-602e-4fe0-b18e-2787aecbb09f" />

## Copy File Example

<img src="https://github.com/user-attachments/assets/056a9195-6bd6-4935-812d-9c6dc20612d3" />

## Bulk Actions

### Download Multiple Files

To enable bulk actions, you must check the "Enable Bulk Actions" option in the file manager's options popup menu (Options Button). This will display checkboxes on compatible files (which must be at least readable files).

<img src="https://github.com/user-attachments/assets/4ec3a1d9-9cca-420e-8188-f62802092f1a" />


After enabling bulk actions, you can tick the checkboxes next to the files you wish to act upon. These checkboxes will allow you to select multiple files for a single action (such as downloading).

**Key Feature:** You are not limited to selecting files from the current directory. The bulk actions feature supports cross-directory selection, meaning you can navigate to different directories while keeping your previous selections active.

<img src="https://github.com/user-attachments/assets/c246ef1c-8f39-485d-a7e8-171711b1258b" />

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
- [x] Bulk Download files (via checkbox)
- [x] Bulk Upload ("multi-select" open dialog)
- [ ] ZIP file or directory

### Legend
- [x] Implemented (Latest version)
- [ ] Planned for a future release