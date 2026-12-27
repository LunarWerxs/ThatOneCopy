# ThatOneCopy from the command line and AI tools

Both use the same copier as the window, with the same history.

## Command line

Setup puts `t1c` on the PATH. It checks every copy before it says that it is done, and it ends with an error code if anything went wrong, so a script can rely on it.

| Command | Does |
| --- | --- |
| `t1c copy C:\Photos E:\Backup --keep-name` | Copies the folder and checks every file. Without `--keep-name`, only what is in it |
| `t1c copy C:\Photos D:\One --dest E:\Two` | Copies to two places from one read |
| `t1c preflight C:\Photos E:\Backup` | Shows what a copy would do, and writes nothing |
| `t1c move C:\Old E:\Archive` | Moves, and removes an original only after its copy is proven right |
| `t1c sync C:\Work E:\Work` | Brings over what is new or changed |
| `t1c sync C:\Work E:\Work --mirror --dry-run` | Lists what a mirror would delete, and deletes nothing. A mirror does not ask first, so look at this before the first one |
| `t1c verify C:\Photos E:\Backup` | Compares a copy with its original |
| `t1c verify-manifest D:\files.sha256` | Checks files against a list of checksums |
| `t1c diff C:\Work E:\Work` | Shows which files differ |
| `t1c locks C:\file.pst` | Names the program that is using a file |
| `t1c history` | Past copies, with their ids |
| `t1c undo <job-id>` | Undoes one. Files changed since then are left alone |
| `t1c report <job-id> csv --out report.csv` | Saves a report, also as `json`, `html` or `checksum` |

These need a plan after their free trial:

| Command | Does |
| --- | --- |
| `t1c copy C:\Documents E:\Backups --dated --keep 14` | A backup by date, keeping the last 14 (Plus) |
| `t1c copy C:\Mail E:\Backup --in-use` | Files that another program has open too (Plus) |
| `t1c sync C:\Work E:\Work --both-ways` | Keeps two folders the same, whichever side changed (Plus) |
| `t1c proof <job-id> --out proof.html` | Signed proof of what was copied (Work) |
| `t1c proof-check proof.html --files` | Says whether the proof was changed, and whether the copies are still the same |

`--json` answers in JSON, `--exclude "*.tmp"` leaves files out, `--limit-mb 50` sets the most MB a second, and `--queue` lets the open window do the copy. `t1c --help` lists everything.

## AI assistants (MCP)

The MCP server has 16 tools: plan a copy, start it, watch it, check it, undo it, compare folders, find what is using a file, and more. This connects it to Claude Code while ThatOneCopy is open:

```powershell
claude mcp add --transport http thatonecopy http://127.0.0.1:17422/mcp
```

Or let the assistant start it by itself:

```powershell
claude mcp add thatonecopy -- "C:\Program Files\ThatOneCopy\ThatOneCopy.exe" --mcp
```

Then ask things like "copy my photos to the backup drive and tell me if any came out wrong", "which files are missing on E:?" or "what is using this file?".

Copying, mirroring and undoing change files. The assistant is told to look at the plan first when a mirror would delete something.

## Scripts (HTTP)

The window answers at `http://127.0.0.1:17422`, only to programs on the same PC. `GET /api/status` shows what is being copied, and `GET /api/history` what was. Requests that a website makes through your browser are refused.

[Back to ThatOneCopy](../README.md)
