# Registry Manager

<img alt="Registry Manager" src="https://github.com/user-attachments/assets/e56f5aa3-a7f3-4b91-83b6-6053f667a1d9" />

---

⚙️ The Registry Manager feature provides an intuitive interface for viewing and managing Windows registry hives on a remote machine. Its graphical design closely resembles the native Windows Registry Editor, ensuring users feel immediately familiar with the environment.

---

# Collected Information

- Key names
- Value names
- Value type
- Value content (string / printable representation)
- Key permissions, which are not currently displayed but are used by the interface to determine which actions are allowed on a given  hive or key (for example, enumerating sub-keys, creating or editing values, or deleting keys or values).

# Implemented Functions

- Navigate to a registry location using the full path (for example: `HKEY_CURRENT_USER\Software`) or its shortened form (for example: `HKCU\Software`).
- Create a new key.
- Delete a key.
- Rename a key.
- Create a new value: DWORD, QWORD, String (SZ), Multi-String (MSZ), or Binary.
- Edit the content of a value.
- Convert a value (switch its type) with automatic conversion when supported (for example: String to Binary, String to DWORD when  possible, etc.).
- Rename a value.
- Delete a value.

## String (SZ)

<p align="center">
<img max-width="100%" src="https://github.com/user-attachments/assets/9096dff4-3a2c-4151-9eb6-f2f7647876c1" />
</p>

## Multi Line String (MSZ)

<p align
<img max-width="100%" src="https://github.com/user-attachments/assets/462fa37a-e891-4f67-8d86-9ffba7acf2b1" />
="center">

</p>

## DWORD / QWORD

<p align="center">
<img max-width="100%" src="https://github.com/user-attachments/assets/9bf7109f-cbc5-46a3-a1ad-0185c8fa86c0" />
</p>

## Binary

<p align="center">
<img max-width="100%" src="https://github.com/user-attachments/assets/1b643c95-664d-496a-9400-29384b1b05c1" />
</p>

## Value Converter (Switch)

The value converter is an interesting feature not available in the native Windows Registry Editor. It allows converting an existing value type into another when the transformation is technically feasible. Key rules include:

- Any value type can always be converted to Binary.
- If a string or multi-string represents a valid DWORD or QWORD, it can be converted to the corresponding numeric type.
- A DWORD or QWORD can always be converted to a string or a multi-string.
- When Binary data contains identifiable strings, they are extracted and converted into a String or Multi-String. Any binary segments that do not represent valid text are ignored.
- When Binary data can represent a DWORD or QWORD, the converter attempts a numeric transformation. If the Binary source contains a QWORD but the target is a DWORD, the value is split accordingly.

# Available Options

- Hide "unenumerable" keys (default: true): during key enumeration, the system checks the permissions associated with each key to determine which actions are available to the user. When this option is enabled, only hives or keys with sufficient read permissions are displayed in the registry tree, ensuring that inaccessible locations remain hidden.
