<a href="https://thatonecopy.lunarwerx.com"><img src="assets/readme.webp" alt="ThatOneCopy: copy, sync and back up, and know it is right" width="100%"></a>

# ThatOneCopy

Copy, move, sync, compare and back up files on Windows, and know that every copy is right. It copies to several drives at once, keeps two folders the same, makes backups by itself, renames on the way, and can undo. Every copy is read back from the drive, and made again if it came out different. A native program, written in Rust.

**[Download for Windows](https://github.com/LunarWerxs/ThatOneCopy/releases/latest/download/ThatOneCopy-Setup.exe)** · [Try it in your browser](https://thatonecopy.lunarwerx.com/#what)

There is also [one file to run without installing](https://github.com/LunarWerxs/ThatOneCopy/releases/latest/download/ThatOneCopy.exe). Free at home; [$5 a month or $50 a year](https://thatonecopy.lunarwerx.com/#pricing) for each PC at work. To hear about new versions, choose **Watch › Custom › Releases** at the top of this page.

[All 62 features](#everything-it-does) · [Pictures](#one-byte-was-wrong-and-it-noticed) · [Plans](#plans) · [Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/PsWpeNUzhk)

<img src="assets/screenshots/windows.webp" alt="Two ThatOneCopy windows: a dark one copying a folder of photos, and a light one with the choices Copy, Move, Update, Mirror, Sync, Backup and Check" width="100%">

## Everything it does

<table>
<tr><td valign="top" width="33%"><h4>Copy and move</h4><ul><li>Whole folders, single files, or a mix of both</li><li>To as many places as you like, from one read</li><li>Many small files at the same time</li><li>A speed limit, also while it runs</li><li>Pause, go on, and a queue you can put in order</li><li>Instant copies on one drive, where Windows can do that</li><li>Very long paths</li><li>Permissions and hidden attached data come along</li><li>Move, with the originals gone only when the copy is there</li></ul></td><td valign="top" width="33%"><h4>Be sure</h4><ul><li>Reads every copy back and compares it</li><li>A wrong copy is made again by itself</li><li>Goes on with the check when a drive comes back</li><li>Half a file never looks like a whole one</li><li>Check an old copy again at any time</li><li>Makes and checks SHA-256, BLAKE3, XXH3, MD5 and .sfv lists</li><li>Signed proof of what was copied (Work)</li></ul></td><td valign="top" width="33%"><h4>Back up</h4><ul><li>When you plug the drive in (Plus)</li><li>At a time, or every few minutes (Plus)</li><li>A folder for each day, without using the room twice (Plus)</li><li>Only the last 3, 7, 14 or 30 are kept (Plus)</li><li>Makes up for a run you missed (Plus)</li><li>Files that are open in another program (Plus)</li><li>An email when something went wrong (Plus)</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>Keep folders the same</h4><ul><li>Update: only what is new or changed</li><li>Mirror: also removes what you deleted</li><li>Sync: changes go both ways (Plus)</li><li>If both sides changed, you keep both</li><li>Compare two folders without changing them</li><li>See what would happen before it happens</li></ul></td><td valign="top" width="33%"><h4>Names and choices</h4><ul><li>Put something before or after every name</li><li>Find and replace in names</li><li>Everything into one folder</li><li>Repairs names that Windows does not allow</li><li>Only some files, or all but some</li><li>Skips system clutter by itself</li><li>The same file twice? Copy it once, or store it once</li></ul></td><td valign="top" width="33%"><h4>A file is already there</h4><ul><li>Replace it if yours is newer, or larger</li><li>Replace it if the content differs</li><li>Keep both</li><li>Put the old one in the Recycle Bin</li><li>Keep every old version</li><li>Never replace anything</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>When something is in the way</h4><ul><li>Names the program that has the file open</li><li>Tries again just the files that failed</li><li>Waits for a drive that came loose</li><li>Waits when a drive is full</li><li>Goes on after the PC was off</li><li>Undo: files go to the Recycle Bin</li></ul></td><td valign="top" width="33%"><h4>See what happened</h4><ul><li>Live speed, and what it is waiting for</li><li>The slowest files</li><li>A list of everything you copied before</li><li>Reports as a web page, for Excel, or as JSON</li><li>A small window in the corner while it copies</li><li>Light, dark, soft dark or black</li></ul></td><td valign="top" width="33%"><h4>Fits in with the rest</h4><ul><li>In Explorer’s right-click menu</li><li>Saved setups and folders you use a lot</li><li>Starts a program of yours afterwards</li><li>A command for scripts: t1c</li><li>16 tools for AI assistants (MCP)</li><li>The same settings on every PC (Work)</li><li>Installed, or as one single file</li><li>Updates itself</li></ul></td></tr>
</table>

Plus and Work are the [paid plans](#plans). Everything else is free at home. Ten of these [run live on the website](https://thatonecopy.lunarwerx.com/#what), on a made-up PC.

### One byte was wrong, and it noticed

In this copy we changed one byte of a 900 MB video on the backup drive. The size and the date stayed the same.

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

Big files take longer because each one is read a second time. The files are there before that, and you do not have to wait for the check. Average of three runs on 27 December 2026 with version 0.7.2, on a rented PC with Windows Server 2025, 4 cores and 16 GB of memory, between two virtual drives, with nothing in memory beforehand.

## Plans

| | Price | For |
| --- | --- | --- |
| **Free** | $0 | Yourself, at home |
| **Plus** | $2 a month or $20 a year | Yourself, with backups that run by themselves, backups by date, syncing both ways, files in use and email reports |
| **Work** | $5 a month or $50 a year for each PC | Any use at work. Everything in Plus, the same settings on every PC, and signed proof of what was copied |

Each Plus extra is free for 14 days from the first time you use it, and you can try ThatOneCopy at work for 30 days. Get a plan in the program, under **Settings › Plan**.

## Questions

<details>
<summary><b>How is it different from copying in Explorer?</b></summary>

Explorer does not tell you whether it read the copy back and compared it. ThatOneCopy always does, unless you turn it off. It also keeps a list of what you copied, copies to several places at once, and can run by itself.

</details>

<details>
<summary><b>Is it an alternative to TeraCopy, FastCopy, FreeFileSync or Robocopy?</b></summary>

For copying, checking and backups on Windows, yes. If you want to pay once and not every year, look at TeraCopy. If you want to sync both ways for free at home, or need Mac or Linux, look at FreeFileSync. [The full comparison](https://thatonecopy.lunarwerx.com/#compare)

</details>

<details>
<summary><b>Which systems will it run on?</b></summary>

Windows 10 and 11, 64-bit. There is no version for Windows on Arm, Mac or Linux.

</details>

<details>
<summary><b>Windows says it does not know this program. Now what?</b></summary>

That happens with new programs, also when they are signed as this one is (by LUNARWERX LLC). Choose **More info**, then **Run anyway**.

</details>

<details>
<summary><b>Does it need an account?</b></summary>

Not for the first 30 days. After that it asks once for a free account.

</details>

<details>
<summary><b>Does it send anything about my files?</b></summary>

No. Names and contents of your files stay on your PC. It looks for updates once a day, and a plan or an account is checked with our server. Email reports, if you turn them on, go from your own mailbox to whom you choose.

</details>

<details>
<summary><b>Where are my settings and history?</b></summary>

In `%LOCALAPPDATA%\ThatOneCopy`. To keep everything next to the program instead, make a folder called `data` beside it.

</details>

## Ideas

Tell us what you want from it on the [Issues tab](https://github.com/LunarWerxs/ThatOneCopy/issues), or on [Discord](https://discord.gg/PsWpeNUzhk).

This repository holds the documentation and the releases. The source code is not here. © 2026 LunarWerx LLC. All rights reserved. [License](LICENSE.md) · [Terms of use in short](https://thatonecopy.lunarwerx.com/terms/)

<div align="center">

[thatonecopy.lunarwerx.com](https://thatonecopy.lunarwerx.com) &middot; Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [ThatOneFile](https://github.com/LunarWerxs/ThatOneFile) &middot; [ThatOneProcess](https://github.com/LunarWerxs/ThatOneProcess) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com)

</div>
