# Drive Sanitization: Deletion vs. Shred vs. Full Overwrite

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
**fdisk** · **shred** · **dd** · **TestDisk**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Demonstrated why deletion and formatting do not destroy data, and which methods actually do, by attempting recovery after each sanitization technique.

## Environment
| Host | OS | Target drive |
|------|----|--------------|
| KALI | Kali Linux (root) | `/dev/sdb` (80 GiB external), partition `/dev/sdb1` (FAT32) |

## Execution Methodology

### Phase 1: Prepare the drive
```bash
fdisk /dev/sdb        # n -> p -> 1 -> defaults -> w  (create primary partition)
mkfs -t fat /dev/sdb1 # FAT32 for cross-OS use
mkdir /mnt/SalesStorage && mount /dev/sdb1 /mnt/SalesStorage
cp -r /usr/share/seclists/* /mnt/SalesStorage/
```

### Phase 2: Recovery tests after each method
| Method | Command | Recovery attempt (TestDisk) |
|--------|---------|------------------------------|
| **Delete** | `rm -r .../Miscellaneous` | Files **fully recovered** |
| **Shred (zeroize)** | `find .../Passwords -type f -exec shred -uvz {} \;` | Filenames recovered but **contents empty** |
| **Format** | `mkfs -t fat /dev/sdb1` | "No file found" with TestDisk (but other tools may recover) |
| **Overwrite** | `dd if=/dev/zero of=/dev/sdb bs=1M status=progress` | **No partitions, no data** recoverable |

### Phase 3: Verify sanitization
```bash
fdisk /dev/sdb     # p/v -> no partition table remains after dd
testdisk /dev/sdb  # Analyse -> no partitions found
```


## Finding (RCA)
- **Symptom:** `rm` and even a format left data (or structure) recoverable with TestDisk.
- **Investigation:** Recovered deleted files intact; recovered shredded filenames but with zeroed contents; `dd` left nothing.
- **Root Cause:** Deletion only marks clusters/blocks reusable and formatting resets filesystem metadata; the underlying data remains until **overwritten**.
- **Fix:** Used `shred` to zeroize file contents and `dd if=/dev/zero of=/dev/sdb` to overwrite the entire device, which is what actually destroys data.

## Enterprise Remediation
- Match the method to data sensitivity: formatting is fine only for low-value data; sensitive data requires secure overwrite or cryptographic erase.
- For **SSDs**, prefer the drive's ATA Secure Erase / crypto-erase; wear-leveling means `dd`/`shred` may miss remapped blocks.
- For highest classifications, follow **NIST SP 800-88** (Clear/Purge/Destroy); physical destruction (shred/degauss) when purge cannot be assured.
- Keep a documented, auditable media-sanitization process with certificates of destruction for compliance.

## Lessons Learned
- Deletion and formatting are not data destruction; only overwriting (or crypto-erase) removes recoverable data.
- `shred` works on files but leaves filenames, directory structure and sizes; whole-device `dd` removes the structure too.
- `shred`/`dd` assumptions break on SSDs due to wear-leveling, so use hardware secure-erase there.

## Skills & Technologies
Data Sanitization, Secure Deletion, shred, dd, Zeroization, Data Remanence, File Recovery, TestDisk, fdisk, FAT32, NIST SP 800-88, Media Destruction, SSD Secure Erase, Kali Linux
