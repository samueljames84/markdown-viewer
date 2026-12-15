# MdViewer v0.1.2

## What's new since v0.1.1

- **Heading separator fix:** Standard Markdown Heading 1 (`#`) retains its
  separator line. Heading 2 (`##`) and other heading levels render without one.
- **Print and save as PDF:** Use **File > Print** (`Ctrl+P`) for the Windows
  printer dialog, or **File > Save as PDF** (`Ctrl+Shift+S`) to export directly.
  PDF export supports A4 Portrait (default) and Landscape with 15 mm margins.
  Optional page numbers use the format `Page 1 of 10`. Output uses a white
  background, includes the active document only, and does not modify Markdown.
- **Sepia and custom themes:** Choose Light, Dark, Sepia or configure 14 custom
  colors. Reset to Sepia previews the complete Sepia palette without closing
  the theme dialog.
- **File paths and links:** The title bar shows the active file's absolute path.
  Link destinations appear in the status bar on hover or keyboard focus.
  Right-click a link to Open Link, Copy Link Address or Copy Link Text.
  Relative Markdown links open in a new tab or activate an already-open tab.

## Requirements

Windows 10 or 11 (x64) with the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
The portable release is a single `mdviewer.exe`; no installer is required.
