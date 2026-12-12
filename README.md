# FlashClean (`flashclean`) — Safe Cross-Platform AI Cleanup Skill

**FlashClean** is an open-source, cross-platform AI agent skill (`SKILL.md`) for **Antigravity**, **Claude Code**, **OpenAI Codex**, and any AI coding assistant that supports `SKILL.md` or `~/.agents/skills/`.

It safely reclaims gigabytes of disk space on **macOS**, **Windows**, and **Linux** by cleaning regenerable system/developer caches and running `flutter clean` across all Flutter projects on your machine — **without ever touching your source code or personal data**, and **always asking for your confirmation before deleting anything**.

---

## What FlashClean Does

- **Read-Only Scan First:** Inspects disk usage and reports exact sizes before modifying anything.
- **Asks Before Deleting:** Presents numbered categories and project tables, then waits for your explicit approval (`all` or specific numbers/projects).
- **Full-Machine Flutter Project Cleanup (`flutter clean`):**
  - Scans your entire user directory (skipping SDK/cache folders) for all Flutter projects (`pubspec.yaml`).
  - Shows `build/` and `.dart_tool/` sizes and runs `flutter clean` only on approved projects.
  - Handles broken `pubspec.yaml` files safely without modifying code.
- **Cross-Platform Safe Cache Cleanup:**
  - **macOS:** `~/Library/Caches/*`, Gradle (`~/.gradle/caches`, `wrapper`, `daemon`), Flutter/Dart (`~/.pub-cache`, `~/.dartServer`), Xcode (`DerivedData`, `iOS DeviceSupport`, `DocumentationCache`), CocoaPods, `~/.npm`, `~/.cache`, `~/Library/Logs`, crash dumps, and `~/.Trash` (if non-empty).
  - **Windows:** `%TEMP%`, `C:\Windows\Temp`, `C:\Windows\Prefetch`, **Recycle Bin** (checks if non-empty and asks first), Gradle, Pub cache, `.dartServer`, npm/pip/Android Studio caches, and browser cache folders only.
  - **Linux:** `~/.cache/*`, Gradle, Pub cache, `.dartServer`, npm, package manager caches, and `~/.local/share/Trash`.
- **Before vs. After Verification:** Reports exact disk space freed after cleanup.

---

## What FlashClean Does NOT Do

- **Does NOT delete personal files:** Never touches Photos, Videos, Movies, Music, Pictures, Documents, Desktop files, Downloads, or `.zip` backups.
- **Does NOT delete source code or secrets:** Never deletes code, `.git` repositories, `.env` files, keystores (`.jks`, `.keystore`), SSH keys, or databases.
- **Does NOT delete app user data:** Never touches `~/Library/Application Support`, `%APPDATA%` user profiles, browser bookmarks, saved logins, or active sessions.
- **Does NOT auto-delete anything:** Nothing is ever removed without your explicit confirmation.
- **Does NOT remove SDKs/emulators silently:** Flags large optional items like `CoreSimulator/Devices` or Android SDK `system-images`/`ndk` separately instead of deleting them.

---

## Setup (Single Canonical File for All AI Tools)

### Option 1: Ask Your AI Assistant
Download or clone this repository anywhere (e.g., `~/Downloads/flashclean`) and tell **Antigravity**, **Claude Code**, or **Codex**:
> *"Set up the flashclean skill for me."*

The instructions in `SKILL.md` guide any AI agent to install it as a single canonical file and link it across your tools.

### Option 2: Manual Setup (macOS / Linux)
```bash
git clone https://github.com/Jaynale11/flashclean.git ~/.agents/skills/flashclean

mkdir -p ~/.gemini/config/skills ~/.gemini/antigravity/skills ~/.codex/skills ~/.claude/skills ~/.claude/commands
ln -sfn ~/.agents/skills/flashclean ~/.gemini/config/skills/flashclean
ln -sfn ~/.agents/skills/flashclean ~/.gemini/antigravity/skills/flashclean
ln -sfn ~/.agents/skills/flashclean ~/.codex/skills/flashclean
ln -sfn ~/.agents/skills/flashclean ~/.claude/skills/flashclean
ln -sfn ~/.agents/skills/flashclean/SKILL.md ~/.claude/commands/flashclean.md
```

Once installed, invoke it with `flashclean` (or `/flashclean` in Claude Code).

---

## License

MIT License — see [LICENSE](./LICENSE).
