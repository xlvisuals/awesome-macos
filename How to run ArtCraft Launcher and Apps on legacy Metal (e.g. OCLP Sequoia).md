# Quick Guide: Running ArtCraft Launcher & Apps on Legacy Metal (e.g. OCLP Sequoia)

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
* **Direct app launches (not inherited):** Opening an app later from Finder, Spotlight, or the Dock will not include flags passed only to the launcher command.

## 3. Troubleshooting a Specific App

1. **Test the app directly:** If an app launched from ArtCraft still fails with a `metal3.2` or `wgpu` error, locate its executable inside its `.app/Contents/MacOS/` folder and run it with the same flags in Terminal.
2. **Keep OCLP & app builds current:** Verify OCLP root patches for graphics are applied and check for updates to ArtCraft Launcher and its apps.