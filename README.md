# RideGo reconstruction

Android reconstruction workspace for the supplied RideGo 1.2.74 XAPK.

- Application ID: `online.ridego.lite`
- Version: `1.2.74` (versionCode `560`)
- Minimum SDK: 26
- Target SDK: 36
- Java: 17

## Reconstruction status

This is a decompiler-based recovery project, not a verified faithful source build. The supplied JADX report records 63 failed method reconstructions and 30 diagnostics errors. Smali recovery, dependency mapping, and runtime validation remain necessary.

The complete local recovery workspace was prepared separately as `RideGo-Reconstructed-Workspace.zip`. It contains decoded resources, app-owned Java/Smali recovery material, manifest, and reports. Those large recovery trees are not yet present in this GitHub repository; only the build scaffold and documentation are being committed here.

## Build

The GitHub Actions workflow runs:

```bash
gradle --no-daemon :app:assembleDebug
```

A successful build is not proof that all recovered runtime behavior works. The resulting debug APK is uploaded as a workflow artifact when the build reaches that step.
