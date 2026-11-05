The __UI_MacShortcuts global variable enables macOS-style keyboard shortcuts. When set to True (automatically set on macOS by the UI editor and preview), Cmd works like Ctrl for shortcuts and key combinations.

Features when enabled:

- Cmd works like Ctrl for standard shortcuts (Cmd+C for copy, Cmd+V for paste, etc.)
- Text boxes get Option+Left/Right for word jumps
- Cmd+Left/Right/Up/Down jumps to line and text edges
- Option/Cmd+Backspace deletes a word or line
- Using Option in a key combination no longer opens the menu bar
- Ctrl+Shift+Z redoes (Cmd+Shift+Z on macOS)
- DataGrid: Cmd works like Ctrl for Home/End; Cmd+arrows go to first/last row or column (Shift selects)
- Holding Cmd bypasses snapping on macOS

This variable is set automatically on macOS by the UI editor and preview, but can be set manually if needed for cross-platform applications that want to use macOS-style shortcuts on all platforms.
