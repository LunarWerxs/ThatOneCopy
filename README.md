<a href="https://thatonecopy.lunarwerx.com"><img src="assets/readme.webp" alt="ThatOneCopy: copy, sync and back up, and know it is right" width="100%"></a>

# ThatOneCopy

Copy, move, sync, compare and back up files on Windows, to several drives at once. Every copy is read back, and made again if it came out wrong.

**[Download for Windows](https://github.com/LunarWerxs/ThatOneCopy/releases/latest/download/ThatOneCopy-Setup.exe)** · [Try it in your browser](https://thatonecopy.lunarwerx.com/#what)

Free at home, [$50 a year](https://thatonecopy.lunarwerx.com/#pricing) for each PC at work. Also as [one single file](https://github.com/LunarWerxs/ThatOneCopy/releases/latest/download/ThatOneCopy.exe).

[All 62 features](#everything-it-does) · [Pictures](#one-byte-was-wrong-and-it-noticed) · [Plans](#plans) · [Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/PsWpeNUzhk)

<img src="assets/screenshots/windows.webp" alt="Two ThatOneCopy windows: a dark one copying a folder of photos, and a light one with the choices Copy, Move, Update, Mirror, Sync, Backup and Check" width="100%">

## Everything it does

<table>
<tr><td valign="top" width="33%"><h4>Copy and move</h4>One place or many, in one go.<ul><li>Files, folders, or both</li><li>Several places at once</li><li>Many small files at once</li><li>Speed limit</li><li>Pause and queue</li><li>Instant copies on supported drives</li><li>Very long file paths</li><li>Keeps permissions</li><li>Moves: the original goes last</li></ul></td><td valign="top" width="33%"><h4>Checking</h4>Every copy is read back and compared.<ul><li>Checks every copy</li><li>Repairs a bad copy</li><li>Waits to check a drive you pulled out</li><li>Never leaves half a file</li><li>Rechecks old copies</li><li>Checksum lists: SHA-256, MD5 and more</li><li>Signed proof of a copy (Work)</li></ul></td><td valign="top" width="33%"><h4>Back up</h4>Set it once. It runs by itself.<ul><li>When you plug in a drive (Plus)</li><li>At a set time (Plus)</li><li>A dated folder for each day (Plus)</li><li>Keeps only the newest ones (Plus)</li><li>Catches up on a missed run (Plus)</li><li>Copies open files (Plus)</li><li>Emails you when it fails (Plus)</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>Sync folders</h4>Two folders, always alike.<ul><li>Update: copies what changed</li><li>Mirror: also deletes extras</li><li>Sync: both ways (Plus)</li><li>Both sides changed? Keeps both</li><li>Compares two folders</li><li>Shows the plan first</li></ul></td><td valign="top" width="33%"><h4>Rename and filter</h4>Rename and filter on the way.<ul><li>Adds text to names</li><li>Find and replace in names</li><li>Puts all files in one folder</li><li>Repairs names Windows refuses</li><li>Only some files, or all but some</li><li>Skips system clutter</li><li>Stores duplicates once</li></ul></td><td valign="top" width="33%"><h4>Existing files</h4>You decide what happens.<ul><li>Replace if newer or larger</li><li>Replace if different</li><li>Keep both</li><li>Old one to the Recycle Bin</li><li>Keep every version</li><li>Never replace</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>Problems</h4>It waits, retries, and says why.<ul><li>Names the program using a file</li><li>Retries failed files</li><li>Waits for a drive to come back</li><li>Waits when a drive is full</li><li>Continues after a restart</li><li>Undo</li></ul></td><td valign="top" width="33%"><h4>Reports</h4>Every copy leaves a record.<ul><li>Live speed</li><li>Slowest files</li><li>History of every copy</li><li>Reports for web, Excel and JSON</li><li>Small window in the corner</li><li>Light and dark</li></ul></td><td valign="top" width="33%"><h4>Extras</h4>Works the way you do.<ul><li>Right-click menu in Explorer</li><li>Saved setups</li><li>Runs a program afterwards</li><li>Works in scripts</li><li>AI assistants can run it</li><li>Same settings on every PC (Work)</li><li>Runs without installing</li><li>Updates itself</li></ul></td></tr>
</table>

Plus and Work are [paid](#plans), the rest is free at home. Ten of these [run live on the website](https://thatonecopy.lunarwerx.com/#what).

### One byte was wrong, and it noticed

We changed one byte of a 900 MB video on the backup drive.

<img src="assets/screenshots/repaired.webp" alt="A finished copy of 28 files that says: all checked, 1 repaired" width="100%">

### A file was open in another program

<img src="assets/screenshots/locked-file.webp" alt="Outlook.pst failed because Windows PowerShell 5.1 is using it, with a Try again button" width="100%">

### The drive was pulled out too soon

<img src="assets/screenshots/drive-out.webp" alt="A copy that says: not all checked yet, that goes on when the drive is back" width="100%">

### What is missing on the other side

<img src="assets/screenshots/compare.webp" alt="Two folders compared: one file differs, one is only on the left and one only on the right" width="100%">

### How long it takes

| | 20,000 small files | 300 photos, 2.6 GB | One 3 GB film |
| --- | --- | --- | --- |
| **ThatOneCopy**, copied and checked | 9.5 s | 31 s | 39 s |
| Robocopy with 8 files at once, not checked | 8.1 s | 21 s | 26 s |
| Copying built into Windows, not checked | 44 s | 21 s | 26 s |

Big files are read a second time, and you need not wait for that. Average of three runs on 27 December 2026, version 0.7.2, on a rented PC (Windows Server 2025, 4 cores, 16 GB), between two virtual drives, nothing in memory beforehand.

**Off a real hard disk it is the quickest of the three.** 2,000 scattered files, 18 TB Seagate to an SSD, version 0.7.5: **7.2 s** copied and checked, 10.6 s with Robocopy, 22.6 s with Windows. It reads them in the order they lie on the disk. When thousands of tiny files already lie neatly, Robocopy is quicker.

## Plans

| | Price | For |
| --- | --- | --- |
| **Free** | $0 | Yourself, at home |
| **Plus** | $2 a month or $20 a year | Automatic and dated backups, two-way sync, files in use, email reports |
| **Work** | $5 a month or $50 a year for each PC | Any use at work. Plus, shared settings and signed proof |

Try Plus for 14 days and Work for 30. Both are in the program, under **Settings › Plan**.

## Questions

**Which PCs?** Windows 10 and 11, 64-bit.

**Wait for the check?** No. It runs quietly by itself.

**Are my files sent anywhere?** No. They stay on your PC.

**Windows warns me?** It is new. Choose More info, then Run anyway.

**Where are my settings?** In `%LOCALAPPDATA%\ThatOneCopy`.

**An account?** Free, and it asks once after 30 days.

## Ideas

Tell us what you want from it on the [Issues tab](https://github.com/LunarWerxs/ThatOneCopy/issues), or on [Discord](https://discord.gg/PsWpeNUzhk).

This repository holds the documentation and the releases. The source code is not here. © 2026 LunarWerx LLC. All rights reserved. [License](LICENSE.md) · [Terms of use in short](https://thatonecopy.lunarwerx.com/terms/)

<div align="center">

[thatonecopy.lunarwerx.com](https://thatonecopy.lunarwerx.com) &middot; Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [ThatOneFile](https://github.com/LunarWerxs/ThatOneFile) &middot; [ThatOneProcess](https://github.com/LunarWerxs/ThatOneProcess) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com)

</div>
