# Changelog

What changes in ThatOneCopy, newest first.

## 0.7.8, 1 January 2027

- Buying a plan and typing in a license key work again. Please update: older versions can no longer buy.

## 0.7.7, 1 January 2027

Please update, above all if you mirror folders. Up to 0.7.6, the first three faults below could lose files.

- **Fixed: a source folder that is itself a link or junction was read as empty.** A mirror then deleted what was at the destination, and a plain copy copied nothing and still said it was finished.
- **Fixed: a network drop while a folder was being listed** looked like the end of the list, so a mirror could delete files that were only out of reach.
- **Fixed: two different files could be taken for duplicates** when duplicates were set to be linked or skipped and the checksum was CRC32. They are now compared byte for byte first.
- Fixed: a mirror could remove links and junctions you had put at the destination.
- Fixed: in a sync both ways, a long run could be joined by a second one, and a rename that failed was undone by the next sync.
- New: a source can be a pattern, such as `D:\Photos\*.jpg`.

## 0.7.6, 30 December 2026

- **Faster, smarter copying and sync:** replaced `walkdir` with a native Win32 directory walker, added duplicate prefiltering, sparse file coalescing, `RenameRule` new-extension support, and `TwoWay` rename detection and locking.
- **About section in Settings.** Added LunarWerx branding and company links (GitHub, Privacy, and Terms) in Settings.
- **Connections licensing endpoint.** Moved enterprise seat key activation to `licensing.connectionsapi.com`.

## 0.7.5, 27 December 2026

- Hard disks: files are read in the order they lie on the disk. Scattered small files copy to an SSD more than twice as fast, and about twice as fast to a hard disk.
- Many small files copy faster on SSDs too, most of all with the check.
- Fixed: some half-copied small files started over instead of going on.

## 0.7.4, 27 December 2026

- Fixed: after a screen went off and on, the small window could be three times its size and stay that way. It now goes back by itself.

## 0.7.3, 27 December 2026

The first public version.

- Copies, moves, updates and mirrors files and folders, to several places from one read.
- Reads every copy back after copying, and copies it again if it came out different.
- Goes on with the check when a drive that was pulled out is back, and tells you when you can unplug it.
- Names the program that is using a file, and tries again just the files that failed.
- Undo, compare two folders, check a list of checksums, and look at what a copy would do before it does it.
- Plus: backups that run by themselves or when a drive is plugged in, backups by date, two folders kept the same both ways, files in use, and email reports.
- Work: the same settings on every PC, and signed proof of what was copied.
- `t1c` command, local web API and MCP server.
- Dark, light and two more looks. A small window while it copies.
- Updates itself, and is signed by LUNARWERX LLC.
