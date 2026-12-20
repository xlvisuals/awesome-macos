# How to run ArtCraft Launcher and Apps on legacy Metal (e.g. OCLP Sequoia)

Use this quick reference on a legacy Mac running macOS Sequoia via OpenCore Legacy Patcher (OCLP) when starting the launcher normally fails 
(the error log typically shows `wgpu` / `egui` requesting `-std=metal3.2`).


## 1. Launch ArtCraft Launcher from Terminal

Run the launcher executable with `SYSTEM_VERSION_COMPAT=1`:

```bash
SYSTEM_VERSION_COMPAT=1 "/Applications/ArtCraft Launcher.app/Contents/MacOS/ArtCraft Launcher"

```

If you still hit shader validation or device-lost errors at startup, include `WGPU_VALIDATION_INDIRECT_CALL=0`:

```bash
SYSTEM_VERSION_COMPAT=1 WGPU_VALIDATION_INDIRECT_CALL=0 "/Applications/ArtCraft Launcher.app/Contents/MacOS/ArtCraft Launcher"

```

## 2. How Environment Variables Behave with Launched Apps

* **Direct child processes (usually inherited):** Apps spawned directly as child processes by ArtCraft Launcher typically inherit `SYSTEM_VERSION_COMPAT=1` and `WGPU_VALIDATION_INDIRECT_CALL=0`.
* **LaunchServices / detached helpers (may not inherit):** Apps opened through macOS LaunchServices or detached background helpers can start with a clean environment instead.
* **Direct app launches (not inherited):** Opening an app later from Finder, Spotlight, or the Dock will not include flags passed only to the launcher command unless set for your session.


## 3. Troubleshooting a Specific App

1. **Test the app directly:** If an app launched from ArtCraft still fails with a `metal3.2` or `wgpu` error, locate its executable inside its `.app/Contents/MacOS/` folder and run it with the same flags in Terminal.
2. **Keep OCLP & app builds current:** Verify OCLP root patches for graphics are applied and check for updates to ArtCraft Launcher and its apps.


## 4. Optional: Set `SYSTEM_VERSION_COMPAT=1` at Login via LaunchAgent

Once you are comfortable with the Terminal steps and want GUI apps launched from Finder, Spotlight, or the Dock to get `SYSTEM_VERSION_COMPAT=1` automatically at login (since `~/.zshrc` only applies to Terminal shells):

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

*Note:* Because a LaunchAgent applies `SYSTEM_VERSION_COMPAT=1` across your user session, remove it if any other app misbehaves with it set.
