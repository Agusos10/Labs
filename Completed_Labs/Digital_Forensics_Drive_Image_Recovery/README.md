# Digital Forensics: Hidden Partitions, Deleted Files and Damaged Drive Images

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
**The Sleuth Kit** · **TestDisk** · **FAT16 / NTFS**

> Guided **digital forensics** lab, completed in a virtualized CompTIA Security+ lab environment using public [Digital Forensics Tool Testing](http://dftt.sourceforge.net/) images. No real incident evidence was involved.

## Scenario & Objective
Analyzed three raw drive images from a simulated intrusion to find a hidden partition, recover deleted files and regain access to a damaged file system.

**SOC case report:** [IR-2026-002](../../04-dfir-endpoint-forensics/ir-2026-002-drive-image-recovery/README.md) covers the same lab as an incident report.

## Environment
| Item | Detail |
|------|--------|
| KALI | Kali Linux analysis workstation |
| `ext-part-test-2.dd` | MBR image with an extended partition |
| `7-ntfs-undel.dd` | NTFS image with deleted files |
| `11-carve-fat.dd` | FAT image that does not mount |

## Execution Methodology

### Phase 1: Hidden partition
Compared the partition listings of several tools. `testdisk` reported one entry more than `fdisk`.

```bash
fdisk -l ext-part-test-2.dd
testdisk -l ext-part-test-2.dd
mmls ext-part-test-2.dd                          # sector offsets
fsstat -f fat16 ext-part-test-2.dd -o 262143
fls -f fat16 ext-part-test-2.dd -o 262143
istat -f fat16 ext-part-test-2.dd -o 262143 3
```

Mounted the hidden logical drive through a loop device and confirmed its file listing.

```bash
losetup --partscan --find --show ext-part-test-2.dd
mkdir /mnt/p6 && mount /dev/loop0p7 /mnt/p6
```

### Phase 2: Deleted file recovery
The mounted NTFS image showed only `System Volume Information`. `tsk_recover` restored 8 deleted files, including files in subdirectories.

```bash
mount 7-ntfs-undel.dd /mnt/temp7
tsk_recover 7-ntfs-undel.dd output
ls -lR output
```

### Phase 3: Damaged file system
`mount` failed, `fdisk` showed no partition table, and `mmls` returned nothing. Used TestDisk interactively:

1. Selected partition table type `None`, then file system `FAT16`.
2. `Undelete` found no files.
3. Ran `Boot` > `Rebuild BS`, which reported that the extrapolated and current boot sectors differ.
4. Listed the files through the rebuilt boot sector and copied them out: **15 recovered, 0 failed** (images, a PDF, a video and a ZIP among them).

## Finding (RCA): Damaged boot sector, not lost data
- **Symptom:** `11-carve-fat.dd` would not mount, and `fiwalk` and `fsstat` reported possible encryption.
- **Investigation:** TestDisk's rebuilt boot sector differed from the one on the image. With the rebuilt copy, the file list appeared with its original names.
- **Root Cause:** The boot sector could not be used to read the file system. The "possible encryption" message was misleading.
- **Fix:** Rebuild the boot sector in memory and copy the files out, leaving the image unchanged.

The lab calls this step file carving. Strictly, carving rebuilds files from content signatures without file system metadata (for example with PhotoRec). The original filenames show that this recovery used the repaired file system.

## Enterprise Remediation
- Hash every image (SHA-256) before and after analysis and keep a chain-of-custody record.
- Work on copies and attach them read-only (`losetup --read-only`, `mount -o ro`). The lab commands above allow writes.
- Cross-check partition layouts with more than one tool.
- Use sanitization that overwrites data when it must not be recoverable; deletion is not enough.

## Lessons Learned
- A tool that reports nothing has not proved that nothing is there.
- `fsstat` on a partitioned disk image needs the partition offset (`-o`); without it, an error is expected.

## Skills & Technologies
Digital Forensics, Disk Image Analysis, The Sleuth Kit, mmls, fsstat, fls, istat, tsk_recover, fiwalk, TestDisk, File Recovery, Hidden Partitions, MBR, NTFS, FAT16, Incident Response, Kali Linux
