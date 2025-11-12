# File Content Streamer

<img alt="File Content Streaming (Open File)" src="https://github.com/user-attachments/assets/9304f3f2-4953-4662-a015-5c4530e0b19f" />

---

⚙️ The File Content Streamer eliminates the need to download a file in order to view its contents locally. With this feature, you can open and inspect any file, even binary ones as plain text, without transferring the entire file first.

The content is streamed directly to a dedicated viewer window and displayed in a paginated format, similar to reading a book. Pagination plays a key role in optimizing performance: it accelerates the streaming process and allows files of any size, from just a few bytes to several terabytes, to be opened instantly without consuming excessive bandwidth, CPU, or RAM.

---

## Implemented By

- File Manager

## Supported View Modes

### Hex Table (Beta)

<img alt="Hex Table" src="https://github.com/user-attachments/assets/5959a930-3812-4d66-bbbd-933d4a651c22" />

Displays the file content in a hexadecimal table, ideal for analyzing binary files. This feature is currently in beta and lacks selection capabilities. Editing functionality will be introduced in a future release.

### Hex View

<img alt="Hex View" src="https://github.com/user-attachments/assets/fd8e702e-fbfc-4145-b8f3-c09904fbea7c" />

Displays the file content as a plain-text hexadecimal dump. 

### Strings View

<img alt="Strings View" src="https://github.com/user-attachments/assets/f225be49-cad8-4421-8c1d-b75ad0d2d42b" />

Displays extracted ANSI and Unicode strings from the current page. This view is useful for examining text files or analyzing binary files to identify embedded strings. It allows filtering by string type (ANSI, Unicode, or both) and by minimum string length.

## Available Options

* **Page Size Update:** The page size can be adjusted dynamically to increase or decrease the amount of content displayed. The maximum limit is 400 KiB to prevent performance or memory issues.
* **Go To Page:** Instead of navigating sequentially (previous/next), you can jump directly to a specific page by entering its number.
* **Download File:** At any time, you can download the entire file through the Optix transfer system for local use or analysis.