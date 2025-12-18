# YtDownloader - Cross-Platform Video Archiver

## Overview
A versatile tool developed using **B4X (B4A & B4J)** to download and archive videos using `yt-dlp`. This project demonstrates the ability to integrate shell commands within a GUI application across different operating systems (Android & Windows).

## Project Structure
The repository is organized to support both mobile and desktop environments sharing a common asset pool.

### Source Code (Root)
 **`AndroidDownloader.b4a`**: Main logic for the **Android** application.
 **`Downloader.b4j`**: Main logic for the **Windows Desktop** application.

### Assets Folder (`/Files`)
This folder contains shared resources and platform-specific layouts mixed for easier access during the build process:

**Desktop Specific (B4J):**
* `*.bjl`: Layout files for JavaFX (Windows UI).
* `yt-dlp.exe`: Executable dependency for Windows.
* `yt-dlp.conf`: Configuration parameters.

**Mobile Specific (B4A):**
* `*.bal`: Layout files for Android views.

**Shared Resources:**
* `pirate.png` / `pirate.ico`: Application icons.
* `manifest.json`: Configuration manifest.

## Key Features
* **Cross-Platform Logic:** Shares code structure between mobile and desktop.
* **JSON Parsing:** Extracts video metadata from `yt-dlp` JSON output.
* **Shell Integration:** Manages process execution and permissions.
