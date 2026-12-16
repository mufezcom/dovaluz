<p align="center">
  <img src="assets/Dovaluz.png" alt="Dovaluz icon" width="128" height="128">
</p>

<h1 align="center">Dovaluz</h1>

<p align="center">
  A fast, native macOS file manager built in Rust.
</p>

Its name combines *dovela* (a stone that forms part of an arch) and *luz* (Spanish for light). The icon frames a sunrise through a courtyard arch.

> [!NOTE]
> Dovaluz is currently in **beta** and builds are **not signed or notarized with an Apple Developer ID yet**.

This repository hosts public releases and issue tracking for Dovaluz.

## Highlights

- **Single, split, or multi-window browsing** — Work in one folder, toggle a side-by-side split pane (`⌘D`), or open multiple independent windows (`⌘N`). Each pane keeps its own path, history, view, sort order, and filter.
- **Grid & List views** — Switch between Grid (`⌘1`) and List (`⌘2`) with image previews and native macOS Quick Look (`Space`).
- **Instant type-to-filter** — Start typing in any folder to filter filenames immediately, ignoring case, accents, and word order.
- **Keyboard-first file actions** — Copy or move between panes (`F5` / `F6`), rename (`F2`), create folders (`⇧⌘N`), drag and drop across apps, and open the shortcut guide (`⌘/`).
- **Favorites & Storage** — Pin and reorder sidebar Favorites synced across windows, browse mounted volumes, iCloud Drive, and CloudStorage folders, or connect to SMB, AFP, NFS, and WebDAV servers (`⌘K`).
- **Native appearance** — Follows macOS System, Light, or Dark mode.

## Download & Install

1. Download the latest `.dmg` (or `.zip`) for Apple Silicon Macs (`arm64`) from the [Releases](https://github.com/mufezcom/dovaluz/releases) page.
2. Open the disk image and drag **Dovaluz.app** into your **Applications** folder.
3. Because beta builds are not yet signed with an Apple Developer ID, macOS Gatekeeper may block the first launch. To allow it, open **System Settings → Privacy & Security** and click **Open Anyway**, or run:
   ```sh
   xattr -dr com.apple.quarantine /Applications/Dovaluz.app
   ```

SHA-256 checksums are included with each release.

## Feedback & Issues

Found a bug or have a suggestion? Please [open an issue](https://github.com/mufezcom/dovaluz/issues).
