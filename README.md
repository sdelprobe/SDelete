# SDelete 2.06 Download for Windows (x64)

![version](https://img.shields.io/badge/version-2.06-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-328_KB_336%2C182_bytes-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

SDelete is Microsoft's command-line tool for removing files so their contents cannot be recovered, and for scrubbing the free space of a disk that already holds deleted data.

<p align="center">
  <a href="https://download.sysinternals.com/files/SDelete.zip" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-SDelete_2.06_%C2%B7_328_KB_336,182_bytes-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download SDelete">
  </a>
</p>

| | |
|---|---|
| **Version** | 2.06 (published 5 March 2026) |
| **OS** | Windows 11, Windows 10, Windows Server 2016–2025 |
| **License** | Free, Sysinternals terms; business use allowed |
| **Size** | 328 KB (336,182 bytes) |
| **SHA-256** | `c6b2518d217c8619f11543d59ed014d57c0afacafef453af56db9daf287edede` |

## Description

Windows deletes a file by removing its directory entry and marking the clusters as free. The bytes stay on the disk until another write lands on the same sectors, which is why recovery software can rebuild documents, database files and browser profiles hours or weeks after a delete.

SDelete overwrites the file before NTFS releases its space. It writes a pattern across every allocated cluster, flushes the data, and only then lets the file go. The name goes too: the utility renames the file 26 times, each pass replacing every character with a successive letter, so a directory listing no longer hints at what used to be there.

Compressed, encrypted and sparse files need a different route. NTFS keeps those in 16-cluster blocks and allocates new space whenever the content changes, leaving the old blocks behind. SDelete fills the new allocation before the file is deleted, so the previous contents do not survive in clusters that no longer belong to anything.

Free space is the other half of the job. A volume that has been in use for years is full of deleted fragments, and `-c` writes over every free cluster. On NTFS the utility also fills free records in the Master File Table with small files, because a deleted file can leave its name and timestamps inside a 1 KB MFT record. The `-z` switch does the same work with zeroes instead of a pattern, which is what you want before compacting a virtual disk: the hypervisor can then drop blocks that are entirely zero.

The archive holds two binaries, `sdelete.exe` and `sdelete64.exe`, plus the EULA. There is no installer, no service and no registry footprint. The tool runs from a folder, needs an elevated prompt for free-space work, and accepts wildcards in file and directory arguments.

## Works with

| | |
|---|---|
| Windows client | Windows 11 (all current builds), Windows 10 22H2 |
| Windows Server | 2016, 2019, 2022, 2025 |
| Architecture | x64 and x86 binaries in the same ZIP |
| File systems | NTFS, FAT32, exFAT; the MFT pass applies to NTFS only |
| Rights | Administrator for `-c`, `-z` and files owned by other users |
| Dependencies | None; a single executable per architecture |

## Install

1. Download `SDelete.zip` and save it to a local folder.
2. Unblock the archive: `Unblock-File .\SDelete.zip` in PowerShell.
3. Expand it to a permanent location, for example `C:\Tools\SDelete`.
4. Add that folder to the machine `PATH`, or call the executable by full path.
5. Open an elevated Command Prompt and run a first pass on a test volume.

```cmd
sdelete64.exe -c C:
```

## Silent install

SDelete has no MSI, so a silent rollout means copying two files and setting a path. The snippet below works from a logon script, Intune Win32 app or SCCM package:

```powershell
Expand-Archive .\SDelete.zip -DestinationPath C:\Tools\SDelete -Force
$old = [Environment]::GetEnvironmentVariable("Path", "Machine")
[Environment]::SetEnvironmentVariable("Path", "$old;C:\Tools\SDelete", "Machine")
```

The command line is silent by nature. There is no UI to suppress, and the only console output is progress text. Add `-q` when a scheduled task should run without a banner, and `-nobanner` when the output is parsed by a script. No reboot is required at any point.

## Verify the download

```powershell
Get-FileHash .\SDelete.zip -Algorithm SHA256
Get-AuthenticodeSignature .\SDelete.zip
```

The hash must match the value in the table above. The signature check should report `Microsoft Corporation` as the signer; an archive that fails either test did not come from Redmond and should be deleted.

## Troubleshooting

**Access denied.** Free-space cleaning and deletion of files owned by another account need an elevated shell. Read-only files also need `-r`, otherwise the utility stops at the attribute.

**The volume is not cleaned.** A physical disk must have no mounted volumes before `-c` can work on it. Pass drive letters instead, for example `sdelete64.exe -c D:`.

**Antivirus quarantines the executable.** SDelete is signed but its behaviour — opening files for write, covering free space — matches several heuristic rules. Check the signature and hash, then add a narrow exclusion for the folder rather than disabling protection.

**File in use.** A running process keeps a handle open, and SDelete cannot overwrite a file that is still mapped. Close the process or schedule the pass for a maintenance window.

**Long paths.** Version 2.06 accepts paths beyond 260 characters; prefix them with `\\?\` when the shell still refuses.

**SSD wear.** Overwriting is not a guarantee on flash storage. Wear levelling maps writes to different cells, so the original data may survive. Full-disk encryption plus a crypto erase covers that case better than repeated passes.

## FAQ

**Is SDelete free for company use?**
Yes. The Sysinternals licence covers personal and business use, and no licence key is involved.

**Does it work on solid-state drives?**
Partly. The tool overwrites what the file system can address, but the controller may remap blocks. Treat encryption and secure erase as the real answer for SSDs.

**Can I clean free space without deleting files?**
Yes. `-c` cleans free space, `-z` zeroes it for virtual disk compaction. Neither touches existing files.

**Which binary should I run on 64-bit Windows?**
`sdelete64.exe`. The 32-bit build stays in the archive for older systems and for recovery environments.

Unpack the archive into `C:\Tools\SDelete`, open an elevated Command Prompt and run `sdelete64.exe -c C:` on a test machine before you put the same command into a scheduled task.
