<a href="https://thatonecopy.lunarwerx.com"><img src="assets/readme.webp" alt="ThatOneCopy: copy, sync and back up, and know it is right" width="100%"></a>

# ThatOneCopy

Copy, move, sync, compare and back up files on Windows, to several drives at once. Every copy is read back, and made again if it came out wrong.

**[Download for Windows](https://github.com/LunarWerxs/ThatOneCopy/releases/latest/download/ThatOneCopy-Setup.exe)** · [Try it in your browser](https://thatonecopy.lunarwerx.com/#what)

Free at home, [$50 a year](https://thatonecopy.lunarwerx.com/#pricing) for each PC at work. Also as [one single file](https://github.com/LunarWerxs/ThatOneCopy/releases/latest/download/ThatOneCopy.exe).

[All 62 features](#everything-it-does) · [Pictures](#one-byte-was-wrong-and-it-noticed) · [Plans](#plans) · [Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/PsWpeNUzhk)

<img src="assets/screenshots/windows.webp" alt="Two ThatOneCopy windows: a dark one copying a folder of photos, and a light one with the choices Copy, Move, Update, Mirror, Sync, Backup and Check" width="100%">

## Everything it does

<table>
<tr><td valign="top" width="33%"><h4>Copy and move</h4><ul><li>Folders, files, or both</li><li>To many places from one read</li><li>Many small files at once</li><li>Speed limit</li><li>Pause, and a queue</li><li>Instant copies on one drive</li><li>Very long paths</li><li>Keeps permissions and hidden data</li><li>Safe move</li></ul></td><td valign="top" width="33%"><h4>Be sure</h4><ul><li>Checks every copy</li><li>Fixes a wrong copy by itself</li><li>Goes on checking when a drive returns</li><li>No half files</li><li>Checks an old copy again</li><li>SHA-256, BLAKE3, XXH3, MD5, .sfv</li><li>Signed proof (Work)</li></ul></td><td valign="top" width="33%"><h4>Back up</h4><ul><li>When you plug the drive in (Plus)</li><li>At a time, or every few minutes (Plus)</li><li>A folder for each day (Plus)</li><li>Keeps the last 3, 7, 14 or 30 (Plus)</li><li>Makes up for a missed run (Plus)</li><li>Files that are open elsewhere (Plus)</li><li>Email when something fails (Plus)</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>Keep folders the same</h4><ul><li>Update: only what changed</li><li>Mirror: also removes what you deleted</li><li>Sync: both ways (Plus)</li><li>Both sides changed? Keeps both</li><li>Compares two folders</li><li>Shows it before it happens</li></ul></td><td valign="top" width="33%"><h4>Names and choices</h4><ul><li>Adds to every name</li><li>Find and replace in names</li><li>All into one folder</li><li>Repairs bad names</li><li>Only some files</li><li>Skips system clutter</li><li>Stores the same file twice only once</li></ul></td><td valign="top" width="33%"><h4>A file is already there</h4><ul><li>Replace if newer or larger</li><li>Replace if different</li><li>Keep both</li><li>Old one to the Recycle Bin</li><li>Keep every old version</li><li>Never replace</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>When something is in the way</h4><ul><li>Names the program that has it open</li><li>Tries failed files again</li><li>Waits for a loose drive</li><li>Waits when a drive is full</li><li>Goes on after a restart</li><li>Undo</li></ul></td><td valign="top" width="33%"><h4>See what happened</h4><ul><li>Live speed</li><li>The slowest files</li><li>A list of everything before</li><li>Reports for web, Excel, JSON</li><li>A small window in the corner</li><li>Light, dark, soft dark, black</li></ul></td><td valign="top" width="33%"><h4>Fits in with the rest</h4><ul><li>In the right-click menu</li><li>Saved setups and folders</li><li>Starts your program afterwards</li><li>A command for scripts: t1c</li><li>16 tools for AI assistants (MCP)</li><li>Same settings on every PC (Work)</li><li>Setup or single file</li><li>Updates itself</li></ul></td></tr>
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

## Plans

| | Price | For |
| --- | --- | --- |
| **Free** | $0 | Yourself, at home |
| **Plus** | $2 a month or $20 a year | Automatic and dated backups, two-way sync, files in use, email reports |
| **Work** | $5 a month or $50 a year for each PC | Any use at work. Plus, shared settings and signed proof |

Try Plus for 14 days and Work for 30. Both are in the program, under **Settings › Plan**.

## Questions

<details>
<summary><b>How is it different from Explorer, TeraCopy, FreeFileSync or Robocopy?</b></summary>

[This table](https://thatonecopy.lunarwerx.com/#compare) shows it. For Mac or Linux, or free two-way sync, take FreeFileSync.

</details>

<details>
<summary><b>Which Windows, and why does it warn me?</b></summary>

Windows 10 or 11, 64-bit. It warns about new programs: choose **More info**, then **Run anyway**. It is signed by LUNARWERX LLC.

</details>

<details>
<summary><b>Does it need an account?</b></summary>

It asks once, after 30 days. The account is free.

</details>

<details>
<summary><b>What does it send?</b></summary>

Nothing about your files. It looks for updates, and checks your account or plan with our server. Email reports go from your own mailbox.

</details>

<details>
<summary><b>Where are my settings and history?</b></summary>

In `%LOCALAPPDATA%\ThatOneCopy`. A folder called `data` beside the program keeps everything there.

</details>

## Ideas

Tell us what you want from it on the [Issues tab](https://github.com/LunarWerxs/ThatOneCopy/issues), or on [Discord](https://discord.gg/PsWpeNUzhk).

This repository holds the documentation and the releases. The source code is not here. © 2026 LunarWerx LLC. All rights reserved. [License](LICENSE.md) · [Terms of use in short](https://thatonecopy.lunarwerx.com/terms/)

<div align="center">

[thatonecopy.lunarwerx.com](https://thatonecopy.lunarwerx.com) &middot; Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [ThatOneFile](https://github.com/LunarWerxs/ThatOneFile) &middot; [ThatOneProcess](https://github.com/LunarWerxs/ThatOneProcess) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com)

</div>
