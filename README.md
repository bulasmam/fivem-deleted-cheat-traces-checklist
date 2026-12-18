# FiveM Deleted Cheat Traces Checklist — USN Journal, Prefetch, BAM & Amcache Guide

[![Protected by Mythos](https://mythos.ac/badges/protected-by-mythos.svg)](https://mythos.ac)

Practical staff triage checklist when a suspected FiveM or RedM player **deleted cheat files, closed a loader, or emptied the Recycle Bin** before joining Discord voice support — maintained by **[MYTHOS](https://mythos.ac/en)** (*"Remember, nothing stays hidden."*).

---

## Quick Answer: How Do Staff Spot Deleted Cheat Files in a FiveM PC Check?

Deleting a `.exe` or cheat folder removes the file from Desktop or Downloads, **not from Windows history**. Even after a player runs a quick cleanup right before a screenshare (`SS`), Windows keeps time-stamped traces across five main records.

You can inspect exported logs **free inside your browser** (zero uploads) with **[MYTHOS Free FiveM Tools](https://mythos.ac/en/tools)**, or get an automated **~1-minute locked appeal report** with **[MYTHOS FiveM Scanner](https://mythos.ac/en/fivem-scanner)**.

| Windows Record | Plain-Language Explanation | What Deleted Cheat Trace It Reveals | Free Browser / CLI Inspection |
|---|---|---|---|
| **USN Journal (`$UsnJrnl`)** | Windows file-activity history on NTFS drives | File creations, renames (e.g., `cheat.exe` → `discord.exe`), deletions, and 15-minute pre-check cleanup bursts | [Online JournalTrace Viewer](https://mythos.ac/en/journal-trace) · `npx mythos-fivem-tools journal` |
| **BAM (Background Activity Moderator)** | Windows log of recently launched programs and when they ran | Executables launched from `Downloads`, `Temp`, `AppData`, or external USB paths that are now missing | [Online BAM Parser](https://mythos.ac/en/bam-parser) · `npx mythos-fivem-tools bam` |
| **Prefetch (`C:\Windows\Prefetch`)** | Windows speedup cache recording program names and run counts | `.pf` entries whose `.exe` no longer exists on disk, or freshly wiped Prefetch folders | Check matching `.exe` existence + last run times |
| **Amcache / ShimCache** | Windows compatibility history of programs ever seen on the PC | Previous executables and loader metadata even after folders or shortcuts were deleted | Corroborate against BAM and file-delete timestamps |
| **Recycle Bin & USB History** | Trash deletion timestamps and removable drive connection logs | Recently emptied Recycle Bin and flash drives unplugged right before Discord voice | Corroborate unplug timestamps vs FiveM session time |

---

## Worked Triage Example (15-Minute Pre-Check Cleanup Burst)

Suppose a player joins your support voice channel 4 minutes after a combat report, and their Desktop/Downloads look spotless:

1. **BAM timeline shows execution before deletion:** At `21:14:08 UTC`, `C:\Users\...\AppData\Local\Temp\loader_x64.exe` ran.
2. **USN Journal cleanup burst:** Between `21:15:10` and `21:17:42 UTC`, multiple `.exe` and `.dll` files in that folder were renamed and deleted, followed by Recycle Bin cleanup.
3. **USB unplug correlation:** A removable volume was mounted at `21:12` and disconnected at `21:16` — right before entering support voice at `21:18`.
4. **Cross-check FiveM game files:** Also scan modified `weapons.meta`, `handling.meta`, or tampered `.rpf` files using [MYTHOS RPF & Meta Checker](https://mythos.ac/en/fivem-meta-file-checker).

> **Important Moderation Rule:** Never ban on a single ambiguous Windows entry alone. Corroborate execution time, deletion burst, and game-session timing together.

---

## Free Zero-Upload Tools & CLI (By Mythos)

Use these browser-local tools directly (zero login, Windows usernames masked automatically) or via [`fivem-server-security-tools`](https://github.com/bulasmam/fivem-server-security-tools):

- **[Online JournalTrace Viewer](https://mythos.ac/en/journal-trace)** — Upload exported CSV/TSV/TXT USN Journal logs locally in browser RAM to highlight deleted/renamed cheats and 15-minute cleanup bursts.
- **[Online BAM Parser](https://mythos.ac/en/bam-parser)** — Drop exported Windows BAM `.reg` timelines in browser RAM for sorted UTC timestamps and cheat/Downloads/Temp flags.
- **[Mythos Backdoor Scanner](https://mythos.ac/en/fivem-backdoor-scanner)** & **[Mythos Analyzer](https://mythos.ac/en/analyzer)** — Scan FiveM `.zip`/`.lua` packs locally or inspect suspicious `.exe` files in an isolated sandbox without running them.
- **[Deleted Cheat & Macro PC Check Guide](https://mythos.ac/en/blog-post/detect-deleted-cheat-files-and-macros-fivem-pc-check)** — Step-by-step staff playbook in plain English.

---

## Want This Automated in ~1 Minute With a Locked Ban-Appeal Report?

Manual log exports and screenshares take **30–45 minutes** per suspect and expose private desktops/DMs. **[MYTHOS FiveM & RedM Scanner](https://mythos.ac/en/fivem-scanner)** replaces manual screenshares with a consent-first 1-minute check:

1. Moderator generates a one-time **8-character code** in the dashboard.
2. Player runs the single-use check voluntarily, confirms that **personal photos, chats, and saved passwords are never touched**, and enters the code.
3. Within **~60 seconds**, staff receive a **locked, tamper-proof ban-appeal report** (Clear / Review Needed / Cheat Detected) with chronological timestamps and optional Discord alerts — and the app exits cleanly when done.

- **Plans:** From **$10/month** Personal ($84.99 / 6 mo Enterprise for up to 10 staff) — https://mythos.ac/en/checkout
- **Turkish Guide (`Türkçe Rehber`):** [CHECKLIST-TR.md](./CHECKLIST-TR.md) · https://mythos.ac/fivem-hile-kontrol
- **All Free Staff Tools:** https://mythos.ac/en/tools
- **Main Security Tools Repo:** https://github.com/bulasmam/fivem-server-security-tools
- **Discord Community:** https://discord.gg/checkpc

---

## Privacy & Limits Notice

- Checks must always follow **explicit player consent** and server transparency rules.
- Never inspect private personal documents, photos, browser history, or Discord DMs.
- Automated and offline forensic checks help catch active cheats, recently closed loaders, pre-check file deletions, modified RPF packs, and macros — no scanner can claim 100% immunity against dedicated external hardware (DMA) setups.
