# FoaxsTidyPC
Windows 10/11 PC maintenance, cleanup, diagnostics, data recovery, hardware-tool integration, and optional OpenRGB support in a safety-focused PowerShell GUI.

## Foax’s Tidy Pc

Foax’s Tidy Pc is a Windows maintenance, cleanup, diagnostics, recovery, and hardware-tools utility built for **Windows 10 20H2+ and Windows 11** using Windows PowerShell 5.1.

It brings common PC maintenance tasks together in one dark-themed, standalone interface while keeping potentially destructive operations visible, optional, and confirmation-based.

### Features

- **PC cleanup and maintenance**
  - Preview temporary files, browser caches, thumbnails, logs, update leftovers, and other safe cleanup targets.
  - Review estimated sizes before deleting anything.
  - Select individual cleanup categories.
  - Uses allowlisted locations and avoids personal files and system-critical paths.
  - Requires confirmation before cleanup.
  - Skips locked or inaccessible files instead of forcing removal.

- **Data recovery tools**
  - Quick and deep scan workflows.
  - Support for Windows-visible hard drives, SSDs, USB flash drives, SD cards, volumes, and unlettered disks.
  - Read-only disk and partition discovery.
  - File recovery for common photos, videos, music, documents, and archive formats.
  - File condition and confidence indicators.
  - Photo previews where safe.
  - Lost-partition candidate detection without repairing, initializing, or formatting drives.
  - Conservative disk imaging support for damaged media.
  - Saved scan sessions and resumable deep-scan checkpoints.
  - Recovery destination protection requiring a different destination from the source drive.
  - Optional Windows File Recovery integration when `winfr.exe` is installed.

- **Hardware Tools tab**
  - Detects and launches optional third-party tools:
    - HWiNFO
    - CPU-Z
    - CrystalDiskInfo
    - MSI Afterburner
  - Shows whether each tool is installed and its detected path.
  - Provides official publisher/download links.
  - Does not bundle, silently download, or install third-party software.
  - HWiNFO sensor data is not directly read through shared memory in this build; the safe fallback is launching HWiNFO.
  - MSI Afterburner is clearly marked as high risk for overclocking. Foax does not provide overclocking, voltage, fan-control, or tuning controls.

- **OpenRGB integration**
  - Available through the separate OpenRGB installer variant.
  - Detects and launches a separately installed OpenRGB copy.
  - Supports the project’s OpenRGB integration configuration and installation marker.
  - OpenRGB itself is not bundled or silently downloaded.
  - Actual device support depends on OpenRGB, the connected hardware, drivers, permissions, and vendor software conflicts.

- **System and driver utilities**
  - Windows Update and driver-related diagnostics.
  - Hardware and storage inventory.
  - Windows compatibility checks and feature detection.
  - Graceful handling when optional Windows components or external tools are unavailable.

- **Recovery and safety**
  - Read-only discovery before recovery operations.
  - No automatic formatting, initialization, partition repair, source-drive writes, or destructive recovery actions.
  - Explicit warnings for SSD TRIM, failing drives, damaged media, and recovery limitations.
  - Separate-disk recovery safeguards.
  - Risky actions require user selection and confirmation.

- **User interface**
  - Dark and light theme support.
  - Organized tabs for cleanup, recovery, hardware tools, diagnostics, drivers, and utilities.
  - Status messages and actionable diagnostics instead of silently failing.
  - About section credited to **Made By Darkfoax**.
  - YouTube link: `https://www.youtube.com/@DarkfoaxProductions`

### Important limitations

Foax’s Tidy Pc is designed as a practical safety-focused utility, not a replacement for specialized commercial recovery suites or manufacturer diagnostic tools. Recovery success depends on the drive condition, filesystem state, overwritten data, SSD TRIM behavior, available permissions, and optional Windows tools. Always recover files to a different physical disk whenever possible.

Third-party applications are intentionally not redistributed. Install them from their official publisher websites and review their licenses before use.

### Requirements

- Windows 10 version 20H2/build 19042 or newer, or Windows 11
- Windows PowerShell 5.1
- Administrator privileges for some diagnostics and maintenance operations
- Optional:
  - Windows File Recovery (`winfr.exe`)
  - HWiNFO
  - CPU-Z
  - CrystalDiskInfo
  - MSI Afterburner
  - OpenRGB for the separate OpenRGB installer variant


