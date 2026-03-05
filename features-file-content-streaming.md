# File Content Streamer

<img alt="sshot-1" src="https://github.com/user-attachments/assets/24b35be6-238b-47c0-ab5d-80f866addefd" />

---

⚙️ The File Content Streamer eliminates the need to download a file in order to view its contents locally. With this feature, you can open and inspect any file, even binary ones as plain text, without transferring the entire file first.

The content is streamed directly to a dedicated viewer window and displayed in a paginated format, similar to reading a book. Pagination plays a key role in optimizing performance: it accelerates the streaming process and allows files of any size, from just a few bytes to several terabytes, to be opened instantly without consuming excessive bandwidth, CPU, or RAM.

---

## Implemented By

- File Manager

## Strings View

<img alt="sshot-2" src="https://github.com/user-attachments/assets/eb99abd3-aeee-44bb-8585-dc868addd0c6" />

Displays extracted ANSI and Unicode strings from the current page. This view is useful for examining text files or analyzing binary files to identify embedded strings. It allows filtering by string type (ANSI, Unicode, or both) and by minimum string length.

## Actions

<img src="https://github.com/user-attachments/assets/84cca316-84cf-48c2-ac59-68dce2a4b89c" />

1. Browse previous page (Grayed if browsing first page)
2. Browse next page (Grayed if browsing last page)
3. Download the entire file through the Optix transfer system for local use or analysis.
4. Instead of navigating sequentially (previous/next), you can jump directly to a specific page by entering its number.
5. The page size can be adjusted dynamically to increase or decrease the amount of content displayed. The maximum limit is 400 KiB to prevent performance or memory issues.
6. Displays the available options, including the ability to view the string extracted from the current page.

---

## Feature Roadmap

- [x] Display remote file content as hex table
- [x] Show ANSI or Unicode encoded strings from the current page
- [x] Download the currently opened file from the remote system
- [x] Adjust the size of the display page
- [ ] Enable write access to the file system (if allowed by file ACL)
- [ ] Maintain a history of streamed file names, similar to web browsers, tied to the remote machine

### Legend
- [x] Implemented (Latest version)
- [ ] Planned for a future release