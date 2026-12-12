---
name: flashclean
description: >-
  Safely scan macOS, Windows, or Linux for regenerable system/developer caches,
  Flutter projects (flutter clean), and trash/temp folders without deleting any
  user data or source code. Always scans first, reports sizes, and asks for
  explicit user confirmation before deleting anything.
---

# FlashClean — Safe System & Developer Cleanup (`flashclean`)

Scan the current OS (**macOS**, **Windows**, or **Linux**) for safe-to-delete caches, temporary files, and Flutter/Android build artifacts, present a clear breakdown with exact sizes, and **only delete or clean items after explicit user confirmation**.

---

## Core Safety Rules (Non-Negotiable)

1. **Read-Only Scan First:** Never delete files, empty trash, or run `flutter clean` during the initial scan. Always report what was found and wait for the user to confirm.
2. **Ask Before Deleting:** Present numbered categories and projects with exact sizes and impact. Wait for the user to approve `"all"` or specific numbers/items before executing any cleanup.
3. **Never Touch Personal Data or Code:**
   - NEVER suggest or delete personal files: Photos, Videos, Movies, Music, Pictures, Documents, Desktop files, Downloads, `.zip` backups, or source code.
   - NEVER delete app user profiles/data (e.g., `~/Library/Application Support`, `%APPDATA%` user configs, browser bookmarks/logins/sessions), `.env` files, keystores (`.jks`, `.keystore`), SSH keys, or database files.
   - NEVER delete Android AVDs/keystores or iOS Simulators/SDKs without explicitly flagging them as optional and requiring separate confirmation.
4. **Verify Afterward:** Report available disk space before and after cleanup.

---

## Step 1: Detect OS & Scan Disk Usage

Run read-only commands appropriate to the OS to check:
- Total and available disk space.
- Top-level home/user directory usage.
- OS-specific safe caches (see Step 2).
- All Flutter projects across the user's machine (see Step 3).

---

## Step 2: OS-Specific Safe Caches to Inspect

### macOS
- **System & App Caches:** `~/Library/Caches/*` (e.g., `Google`, `BraveSoftware`, `com.spotify.client`, `CocoaPods`, `Homebrew`) — *note: never touch `~/Library/Application Support`*.
- **Gradle:** `~/.gradle/caches`, `~/.gradle/wrapper`, `~/.gradle/daemon`.
- **Flutter / Dart:** `~/.pub-cache`, `~/.dartServer`.
- **Xcode:** `~/Library/Developer/Xcode/DerivedData`, `~/Library/Developer/Xcode/iOS DeviceSupport`, `~/Library/Developer/Xcode/DocumentationCache`.
- **CocoaPods:** `~/.cocoapods`, `~/Library/Caches/CocoaPods`.
- **Node / Python / Generic:** `~/.npm`, `~/.cache`.
- **Logs & Crash Dumps:** `~/Library/Logs`, `~/java_error_in_studio.hprof`.
- **Trash:** `~/.Trash` — check size; suggest emptying only if non-empty.
- *(Optional, flag separately)*: `~/Library/Developer/CoreSimulator/Devices` and `~/Library/Android/sdk/system-images` / `ndk`.

### Windows (PowerShell)
- **User Temp (`%TEMP%`):** `$env:TEMP` (`%USERPROFILE%\AppData\Local\Temp`) — skip files currently locked by running processes.
- **System Temp (`TEMP`):** `C:\Windows\Temp` — skip locked files.
- **Prefetch:** `C:\Windows\Prefetch` — safe to clear; Windows rebuilds prefetch entries automatically as apps launch.
- **Recycle Bin:** Check if items exist in the Recycle Bin (e.g., via `(New-Object -ComObject Shell.Application).NameSpace(10).Items().Count` or `Get-ChildItem 'C:\$Recycle.Bin' -Force`). If non-empty, list it and ask before emptying (`Clear-RecycleBin -Force`).
- **Gradle:** `$env:USERPROFILE\.gradle\caches`, `$env:USERPROFILE\.gradle\wrapper`, `$env:USERPROFILE\.gradle\daemon`.
- **Flutter / Dart:** `$env:LOCALAPPDATA\Pub\Cache`, `$env:APPDATA\Pub\Cache`, `$env:USERPROFILE\.dartServer`.
- **Node / Python / IDE Caches:** `$env:LOCALAPPDATA\npm-cache`, `$env:APPDATA\npm-cache`, `$env:LOCALAPPDATA\pip\Cache`, `$env:LOCALAPPDATA\Google\AndroidStudio*\caches`.
- **Browser Caches Only:** Chrome/Edge/Brave `Cache` / `Code Cache` folders under `$env:LOCALAPPDATA` (never delete `User Data\Default` profiles, bookmarks, or logins).

### Linux
- **User & System Caches:** `~/.cache/*` (e.g., `pip`, `yarn`, `mozilla`, `google-chrome` cache), `/var/tmp` or user-owned `/tmp` files.
- **Gradle:** `~/.gradle/caches`, `~/.gradle/wrapper`, `~/.gradle/daemon`.
- **Flutter / Dart:** `~/.pub-cache`, `~/.dartServer`.
- **Node / Package Managers:** `~/.npm`, `apt` / `pacman` / `dnf` package caches (ask before running `sudo apt-get clean`, etc.).
- **Trash:** `~/.local/share/Trash` — check size; suggest emptying only if non-empty.

---

## Step 3: Scan Entire Machine for Flutter & Android Projects

Search the entire user home directory (`~` on macOS/Linux, `$env:USERPROFILE` on Windows — or all local drives if requested) for `pubspec.yaml` files that contain `flutter:`.
- **Prune/skip** SDK, dependency, and cache directories during search: `Library`, `.pub-cache`, `Pub\Cache`, `flutter` SDK folder, `fvm`, `.gradle`, `.Trash`, `$Recycle.Bin`, `node_modules`, `.git`, `Pods`, `.symlinks`, `build`, `.dart_tool`.
- For each Flutter project found, measure `build/` and `.dart_tool/` (and optionally `android/.gradle/` and `ios/Pods/`).
- Also check native Android/Gradle projects for `app/build/` and `.gradle/` folders.
- Present projects with significant cleanable artifacts (e.g., `> 10 MB`) in a table showing project path, `build/` size, and `.dart_tool/` size.
- Remind the user that `flutter clean` **does not delete any source code**—it only removes build outputs and `.dart_tool/`, and `flutter pub get` will restore packages when they next run the project.

---

## Step 4: Present Report & Wait for Confirmation

Format your report clearly:
1. **Current Disk Space** (used / available).
2. **Numbered List of Safe Caches** (with exact sizes and what happens next time—e.g., re-downloaded/rebuilt automatically).
3. **Numbered Table of Flutter / Android Projects** (with path and cleanable size).
4. **Prompt:** Ask the user which numbered cache items and which Flutter projects they want cleaned (e.g., *"Reply with `all`, or specific numbers/project names"*).

---

## Step 5: Execute Approved Cleanup & Report Results

Only after the user confirms:
1. Delete only the approved caches (never touch unapproved items).
2. Run `flutter clean` in each approved Flutter project directory.
   - If `flutter clean` fails on a project (e.g., due to a `pubspec.yaml` syntax error), do **not** edit `pubspec.yaml`; report the failure and ask the user if they want you to remove only `build/` and `.dart_tool/` manually.
3. Re-check disk space and show **Before vs. After** available space.

---

## Setup / Installation (For Any AI Agent)

If the user downloaded or cloned this skill (e.g., into `~/Downloads/flashclean`) and asks you to **set up `flashclean`**, install it as a **single canonical file** so all AI tools share the same source:

1. **Copy `SKILL.md` to the universal skills directory:**
   - macOS / Linux: `~/.agents/skills/flashclean/SKILL.md`
   - Windows: `%USERPROFILE%\.agents\skills\flashclean\SKILL.md`
2. **Symlink (or hardlink) into each AI tool's skill directory** (create parent folders if missing):
   - **Antigravity:** `~/.gemini/config/skills/flashclean` → `~/.agents/skills/flashclean` (and `~/.gemini/antigravity/skills/flashclean`)
   - **Codex:** `~/.codex/skills/flashclean` → `~/.agents/skills/flashclean`
   - **Claude Code:** `~/.claude/skills/flashclean` → `~/.agents/skills/flashclean` and `~/.claude/commands/flashclean.md` → `~/.agents/skills/flashclean/SKILL.md`
   - *(On Windows PowerShell, use `New-Item -ItemType SymbolicLink` or `mklink /D` / `mklink` as Administrator or with Developer Mode enabled; fall back to copying only if symlinks are blocked by OS permissions.)*
3. **Verify** that all links resolve to the single `SKILL.md` file and report the installed paths to the user.
