# How to run ArtCraft Launcher and Apps on legacy Metal (e.g. OCLP Sequoia)

Use this quick reference on a legacy Mac running macOS Sequoia via OpenCore Legacy Patcher (OCLP) when starting the launcher normally fails 
(the error log typically shows `wgpu` / `egui` requesting `-std=metal3.2`).


## 1. Set `SYSTEM_VERSION_COMPAT=1` for GUI Apps via LaunchAgent (Recommended)

Shell files like `~/.zshrc` only apply to Terminal shells, not GUI apps opened from Finder, Spotlight, or the Dock. A LaunchAgent sets `SYSTEM_VERSION_COMPAT=1` in your user session at login.

1. **Create the LaunchAgent file:** Run this in **Terminal**:
```bash
mkdir -p ~/Library/LaunchAgents
cat <<'EOF' > ~/Library/LaunchAgents/local.systemversioncompat.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>local.systemversioncompat</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/launchctl</string>
    <string>setenv</string>
    <string>SYSTEM_VERSION_COMPAT</string>
    <string>1</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
</dict>
</plist>
EOF

```

*Verification:* Running `ls -la ~/Library/LaunchAgents/local.systemversioncompat.plist` shows the `.plist` file exists.


2. **Load it immediately:** Run this command (it will also run automatically on future logins):
```bash
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/local.systemversioncompat.plist

```

*Verification:* Running `launchctl getenv SYSTEM_VERSION_COMPAT` outputs `1`.


3. **Launch normally:** Quit and reopen **ArtCraft Launcher** (and any already-running apps) from Finder, Spotlight, or the Dock.
*Verification:* ArtCraft Launcher opens without the `invalid value 'metal3.2'` error.

To remove the global LaunchAgent later, run:

```bash
launchctl bootout "gui/$(id -u)" ~/Library/LaunchAgents/local.systemversioncompat.plist
rm -f ~/Library/LaunchAgents/local.systemversioncompat.plist

```

## 2. Launch from Terminal (One-Off Testing or Extra Flags)

To test manually or pass `WGPU_VALIDATION_INDIRECT_CALL=0` for shader validation or device-lost startup errors:

```bash
SYSTEM_VERSION_COMPAT=1 "/Applications/ArtCraft Launcher.app/Contents/MacOS/ArtCraft Launcher"

```

```bash
SYSTEM_VERSION_COMPAT=1 WGPU_VALIDATION_INDIRECT_CALL=0 "/Applications/ArtCraft Launcher.app/Contents/MacOS/ArtCraft Launcher"

```

## 3. How Environment Variables Behave with Launched Apps

* **Direct child processes (usually inherited):** Apps spawned directly as child processes by ArtCraft Launcher typically inherit `SYSTEM_VERSION_COMPAT=1` and `WGPU_VALIDATION_INDIRECT_CALL=0`.
* **LaunchServices / detached helpers (may not inherit):** Apps opened through macOS LaunchServices or detached background helpers can start with a clean environment instead.
* **Global LaunchAgent vs. command-line flags:** The LaunchAgent covers `SYSTEM_VERSION_COMPAT=1` for GUI launches in your user session, whereas flags passed only to a one-off Terminal command apply only to that run and its inherited child processes.

## 4. Troubleshooting a Specific App

1. **Test the app directly:** If a specific app still fails with a `metal3.2` or `wgpu` error, run that app's binary inside its `.app/Contents/MacOS/` folder from Terminal with `SYSTEM_VERSION_COMPAT=1` (and `WGPU_VALIDATION_INDIRECT_CALL=0` if needed).
2. **Watch for side effects & keep patches current:** Because a LaunchAgent applies `SYSTEM_VERSION_COMPAT=1` to other apps in your user session, remove it if another app misbehaves with it set. Ensure OCLP graphics root patches are installed and check for updates to ArtCraft Launcher and its apps.
