<p align="center">
  <img src="assets/scenepass-logo.png" alt="ScenePass" width="180">
</p>

<h1 align="center">ScenePass</h1>

<p align="center">
  <b>Automatic intro &amp; recap detection for your TV library.</b><br>
  Audio fingerprinting, speech recognition, and OCR find the boundaries.<br>
  Your video files are never altered.
</p>

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-32C8FF">
  <img alt="install" src="https://img.shields.io/badge/install-per--user%2C%20no%20admin-FF981E">
  <img alt="cloud" src="https://img.shields.io/badge/runs-100%25%20local-32C8FF">
  <img alt="modification" src="https://img.shields.io/badge/video%20files-never%20modified-FF981E">
</p>

<p align="center">
  <a href="https://github.com/lynxstrike/ScenePass.repo/releases/latest"><b>Download Latest Release</b></a>
  &nbsp;·&nbsp;
  <a href="https://lynxstrike.github.io/ScenePass.repo/ScenePass_Website/">Website</a>
  &nbsp;·&nbsp;
  <a href="#installing-it">Install Guide</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/lynxstrike/ScenePass.repo/issues">Report an Issue</a>
</p>

<p align="center">
  <img src="assets/scenepass-banner.jpg" alt="ScenePass" width="720">
</p>

This repository is ScenePass's **update and release channel** — where the app downloads
new versions from, and where its issue tracker lives. It doesn't hold the source.

---

## Newest Version — 0.9.7 RC-1

ScenePass offers this **release candidate** through **⬆ Updates**, or [download it here](https://github.com/lynxstrike/ScenePass.repo/releases/tag/v0.9.7-rc.1).

- **Fixes:** Database Backup and Restore work again; an intro or recap you marked as *not present* no longer comes back after a rescan, a moved show or Reapply Gold Ledger; a whole-library Refresh notices moved and deleted files; Delete Sidecars also removes the `.edl` and chapters files, so a player stops skipping.
- **New look:** **Tide**, the new default theme, with its own palettes. The other five themes are still there, and a theme you picked yourself stays.
- **Quicker reviewing:** **Undo** (Ctrl+Z) for your last 10 changes, keyboard shortcuts, and Confirm Held and Bulk Review on a whole season or show.
- **Easier to find your way:** a **Get started** card on the Dashboard, the number of ticked episodes on the **Scan** button, and rarely used actions under **☰ More**.
- **Faster scans:** the next season starts decoding early, the same pictures are no longer decoded several times, and repeated checks are remembered.
- **Detection:** more accurate starts and ends for intros and recaps, fewer false ones, and more of those that used to be missed.

**Previous version, 0.9.6:** the **Schedule Scan** window (scan now, in the scan window, once, daily or weekly), plus better intro and recap detection.

Full notes for every version are on the [Releases page](https://github.com/lynxstrike/ScenePass.repo/releases).

## Highlights

ScenePass finds intros and recaps automatically, then keeps working after the scan:

| | | |
|---|---|---|
| **Background Monitor** — watches your mounted libraries from the system tray and scans new episodes the moment they land, no manual re-scan. | **Scheduled Scans** — scan in a nightly window, or once, daily or weekly at a time you pick, so scans never compete with the TV you're actually watching. | **Family Share** — several PCs that use the same library share results and edits. A season scanned on one PC isn't scanned again on another. |
| **Mobile Remote** — follow your scans from your phone: see progress, pause or resume, browse the episodes on hold, and get a notification when a scan finishes. | **App Themes** — six themes, light and dark. Tide, the default, comes with five palettes or builds one from four colors you pick. | **Localization** — the full interface in English or Spanish today, with more languages on the way. |

## Core Engine

- **Consensus intro engine** — a pure-Python variance-map engine built on Chromaprint audio fingerprinting plus silence/black-frame fusion, cross-checked across a season.
- **Three-lane recap detection** — falls through embedded subtitles, then Whisper speech-to-text, then Tesseract OCR on burned-in "Previously on" cards, whichever the episode actually has.
- **Confidence tiers, not guesses** — uncertain calls sit in Hold until you confirm them. Nothing deploys silently on shaky evidence.
- **Multi-format export** — ScenePass JSON, Kodi/MPlayer EDL, and ffmpeg-style chapters, written beside your episodes and never into them.
- **Sidecar-safe** — reads and writes metadata next to your files only. It never modifies, re-encodes, or deletes the video itself.
- **Health scan** — a read-only audit that catches orphaned sidecars, drift between the database and disk, and missing source files, with one-click fixes.
- **Three-layer disaster recovery** — restore from a backup, rebuild straight from sidecar files, or reapply the gold ledger of every human-confirmed boundary.
- **Self-installing dependencies** — FFmpeg, fpcalc, VLC, Tesseract, and Whisper models download into ScenePass's own folder. Nothing touches your system PATH.
- **Clean install, clean uninstall** — a standard Windows setup that installs just for you, no admin rights needed. It adds a Start-menu entry and removes itself cleanly from Apps & features.

Today, [Kodi](https://kodi.tv/) is the only player wired up, via a companion service addon that
reads ScenePass's sidecar markers and shows a real Skip Intro / Skip Recap button during
playback. Jellyfin, Emby, and Plex would each need their own bridge, which doesn't exist yet.

## Installing It

One setup file, a few clicks, no admin rights — ScenePass installs just for your user account.

1. **Download** the latest `ScenePass-<version>-Setup.exe` from [Releases](https://github.com/lynxstrike/ScenePass.repo/releases/latest).
2. **Run the setup** — double-click it and follow the steps. It installs for your account only, no admin prompt.
3. **Launch ScenePass** — from the last setup page, the Start menu, or the optional desktop shortcut.
4. **Fill in Dependencies** — first run opens straight into Settings → Dependencies. Click Download on each row.
5. **Mount your library** — point ScenePass at the folder that holds your TV shows.
6. **Scan** — check the episodes you want and hit Scan. Intros and recaps get found automatically.

| | |
|---|---|
| **OS** | Windows 10 / 11 (64-bit) |
| **Install type** | Per-user installer — no admin rights |
| **Disk** | Base app is small; Dependencies add up to a few GB |
| **Updates** | Built-in updater — installs new versions from this repo automatically |

## Before You Rely On It

ScenePass is a personal project: the concept, design decisions, and testing are the
author's — every line of code is AI-written. There's no traditional dev team and no
formal QA process; it's tested against a hand-graded benchmark set, not a commercial
test matrix. That's also why confidence tiers exist: the detection is heuristic (audio
fingerprinting, speech-to-text, OCR), it will occasionally be wrong, and Hold status is
the app telling you so rather than guessing silently.

Provided "as is," with no warranty of accuracy, merchantability, or fitness for a
particular purpose.

- Back up your library and any sidecar metadata before bulk scans or imports.
- Review Hold-tier results before trusting them, especially on content you haven't manually confirmed.
- The author isn't liable for data loss, mis-placed markers, or downstream effects in players that consume ScenePass's output.

## License

ScenePass is **proprietary software — all rights reserved** (© 2026 lynxstrike). It is free to
download and use on your own computers. It is not open source: the source code is not
published, and the program may not be redistributed, sold or modified without the author's
written permission. See [LICENSE.md](LICENSE.md); every download also carries `LICENSE.txt`
and the disclaimer, `DISCLAIMER.txt`.

ScenePass includes third-party components under their own licenses, including Qt / PySide6
(LGPL-3.0, used unmodified as separate replaceable library files), faster-whisper,
CTranslate2, ONNX Runtime, NumPy and SciPy. The full notices and license texts are inside
every download (`THIRD_PARTY_NOTICES.txt` and the `licenses` folder). FFmpeg, VLC, Tesseract,
fpcalc and the Whisper models are not included; ScenePass downloads them from their
publishers on request. Nothing in ScenePass's license limits the rights those licenses give you.

## 🤖 AI-Generated Content Disclosure

Every line of code in ScenePass — the desktop app, the Kodi addon, this repository's
tooling, and this README — was written by an AI coding assistant (Claude), directed and
reviewed by the author. There is no separate human-written codebase underneath it; the
author sets the direction, tests the results against a hand-graded benchmark, and decides
what ships, but does not hand-write the implementation.

Practically, that means:

- Commits, comments, and docs read as AI-authored because they are.
- Features and fixes alike are made by directing the AI, not by manual debugging.
- See **Before You Rely On It** above for what this means for the detection results themselves.

## Support

- **Built-in help guide** — click **Help** in the toolbar for a full walkthrough with screenshots, search, and a table of contents. No browser needed.
- **Health scan & logs** — run **Health Scan** to catch drift between disk, database, and sidecars. Logs live in the `logs\` folder; attach the latest one when asking for help.
- **GitHub Issues** — [open an issue](https://github.com/lynxstrike/ScenePass.repo/issues) here for bugs or update-channel problems.

<p align="center">
  <img src="assets/scenepass-poster.png" alt="ScenePass" width="160">
  <br>
  <sub>Built for people who just want to get to the story.</sub>
</p>

<p align="center"><sub>© 2026 lynxstrike — ScenePass. All rights reserved. Update &amp; release channel only — source code is not published.</sub></p>
