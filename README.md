# Finterm Desktop

Desktop builds of [Finterm](https://finterm.xyz) — the keyboard-first
financial terminal — packaged for macOS, Linux, and Windows.

The full source lives in a private repo; only built artifacts land here.

## Install

Grab the latest build from the **Releases** tab for your OS:

| OS      | File                                 |
|---------|--------------------------------------|
| macOS   | `Finterm_<version>_universal.dmg`    |
| Linux   | `finterm_<version>_amd64.AppImage`   |
| Windows | `Finterm_<version>_x64_en-US.msi`    |

### First-run notes (unsigned during alpha)

- **macOS**: right-click the `.app` → *Open*, or run
  `xattr -d com.apple.quarantine /Applications/Finterm.app` after
  moving the app to Applications.
- **Windows**: SmartScreen warning — click *More info* → *Run anyway*.
- **Linux**: `chmod +x Finterm_*.AppImage && ./Finterm_*.AppImage`.
