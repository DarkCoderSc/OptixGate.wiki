# Registry Manager

<img alt="sshot-1" src="https://github.com/user-attachments/assets/4f69a2ce-4b11-4d80-8af7-c05deba5bc84" />

---

⚙️ The Registry Manager feature provides an intuitive interface for viewing and managing Windows registry hives on a remote machine. Its graphical design closely resembles the native Windows Registry Editor, ensuring users feel immediately familiar with the environment.

---

## Collected Information

- Key names
- Value names
- Value type
- Value content (string / printable representation)
- Key permissions, which are not currently displayed but are used by the interface to determine which actions are allowed on a given  hive or key (for example, enumerating sub-keys, creating or editing values, or deleting keys or values).

## Implemented Functions

- Navigate to a registry location using the full path (for example: `HKEY_CURRENT_USER\Software`) or its shortened form (for example: `HKCU\Software`).
- Create a new key.
- Delete a key.
- Rename a key.
- Create a new value: DWORD, QWORD, String (SZ), Multi-String (MSZ), or Binary.
- Edit the content of a value.
- Convert a value (switch its type) with automatic conversion when supported (for example: String to Binary, String to DWORD when  possible, etc.).
- Rename a value.
- Delete a value.

### String (SZ)

<p align="center">
<img alt="sshot-3" src="https://github.com/user-attachments/assets/d8336f3f-dc34-4583-b0cf-318480180d22" />
</p>

### Multi Line String (MSZ)

<p align="center">
<img alt="sshot-2" src="https://github.com/user-attachments/assets/435c9ee5-dcb9-4871-96f0-7a39c273ddec" />
</p>

### DWORD / QWORD

<p align="center">
<img alt="sshot-4" src="https://github.com/user-attachments/assets/9925ef67-d619-43fe-93e0-e8a8f7a740d6" />
</p>

### Binary

<p align="center">
<img alt="sshot-5" src="https://github.com/user-attachments/assets/2d1a076b-5783-4fe7-963f-874648c8733c" />
</p>

## Value Converter (Switch)

The value converter is an interesting feature not available in the native Windows Registry Editor. It allows converting an existing value type into another when the transformation is technically feasible. Key rules include:

- Any value type can always be converted to Binary.
- If a string or multi-string represents a valid DWORD or QWORD, it can be converted to the corresponding numeric type.
- A DWORD or QWORD can always be converted to a string or a multi-string.
- When Binary data contains identifiable strings, they are extracted and converted into a String or Multi-String. Any binary segments that do not represent valid text are ignored.
- When Binary data can represent a DWORD or QWORD, the converter attempts a numeric transformation. If the Binary source contains a QWORD but the target is a DWORD, the value is split accordingly.

## Available Options

- Hide "unenumerable" keys (default: true): during key enumeration, the system checks the permissions associated with each key to determine which actions are available to the user. When this option is enabled, only hives or keys with sufficient read permissions are displayed in the registry tree, ensuring that inaccessible locations remain hidden.

---

## Feature Roadmap

- [x] Enumerate registry keys
- [x] Enumerate registry key values (Name, Type, and Preview Data)
- [x] Resolve registry key DACL (SDDL format) to define authorized actions
- [x] Rename a registry key
- [x] Rename a registry key value
- [x] Delete a registry key
- [x] Delete a registry key value
- [x] Create a new registry key
- [x] Create or modify a registry value (types: SZ, MSZ, DWORD, QWORD, Binary)
- [x] Convert a registry value type to another (when applicable)
- [ ] Perform a registry search (for key, value, or data)
- [ ] User-defined favorite remote system locations (tied to remote machine)
- [ ] Generic list of locations of interest that can be extended and shared across all machines
- [ ] Browsing history like web browsers (tied to remote machine)

### Legend
- [x] Implemented (Latest version)
- [ ] Planned for a future release
