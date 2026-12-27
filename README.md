<a href="https://thatonecopy.lunarwerx.com"><img src="assets/readme.webp" alt="ThatOneCopy: know your copy is right" width="100%"></a>

# ThatOneCopy

Copy files on Windows and know that every copy is right. It reads each one back from the drive, and copies it again if it came out different. A native program, written in Rust.

**[Download for Windows](https://github.com/LunarWerxs/ThatOneCopy/releases/latest/download/ThatOneCopy-Setup.exe)** · [Try to break a copy, in your browser](https://thatonecopy.lunarwerx.com/#try)

There is also [one file to run without installing](https://github.com/LunarWerxs/ThatOneCopy/releases/latest/download/ThatOneCopy.exe). Free at home; [$5 a month or $50 a year](https://thatonecopy.lunarwerx.com/#pricing) for each PC at work. To hear about new versions, choose **Watch › Custom › Releases** at the top of this page.

[What it does](#what-it-does) · [Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/PsWpeNUzhk)

<img src="assets/screenshots/windows.webp" alt="Two ThatOneCopy windows: a dark one copying a folder of photos, and a light one with the choices Copy, Move, Update, Mirror, Sync, Backup and Check" width="100%">

## What it does

- **Checks every copy.** It reads each file back from the drive and compares it with the original. One that came out wrong is copied again by itself.
- **Does not keep you waiting.** The files go over first. The check goes on quietly, also when you close the window.
- **Carries on.** Pull the drive out during the check, and it goes on when the drive is back. A copy that was cut off goes on where it stopped.
- **Names the program in the way** when a file is in use, and tries again just that file.
- **Copies to several places** from one read.
- **Undoes a copy.** The files go to the Recycle Bin, and older versions come back.
- **Compares two folders**, and shows what a copy would do before it does it.
- **Runs by itself** (Plus): at a time, every few minutes, or when a drive is plugged in.
- **Makes backups by date** (Plus), where files that did not change take no extra room.
- **Keeps two folders the same, both ways** (Plus). It does this between folders your PC can reach, not over the internet.
- **Works with AI assistants and scripts** through a built-in MCP server and the `t1c` command.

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
