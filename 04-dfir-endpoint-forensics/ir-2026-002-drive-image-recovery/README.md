# IR-2026-002: Hidden Partition, Deleted Files and Damaged Drive Image (Lab Dataset)

The Sleuth Kit · TestDisk · Kali Linux

## 1. Document Control & Lab Attribution

| Document ID | Version | Date (UTC) | Analyst | TLP | Frameworks |
|---|---|---|---|---|---|
| IR-2026-002 | v1.0 | 2026-12-08 | SOC Analyst Candidate | TLP:CLEAR | NIST SP 800-61r3 · SANS PICERL · MITRE ATT&CK v20.1 |

**Environment:** Guided analysis of pre-captured public test images in a virtualized CompTIA Security+ lab. This was not a real incident.
**Source:** [Digital Forensics Tool Testing](http://dftt.sourceforge.net/) images, used in the CompTIA Security+ lab "Performing Digital Forensics". Challenge answers withheld per platform rules.

## 2. Executive Summary (BLUF)

> [!IMPORTANT]
> **Verdict:** Inconclusive — P4 (test data, no affected asset) | **Confidence:** Low

Analysis of three drive images from a simulated intrusion recovered a hidden logical drive, 8 deleted files and 15 files from a damaged file system. Nothing examined ties these artifacts to an intruder. Analyst recommends hashing the images, examining them read-only and collecting timeline data before attributing any activity.

## 3. Environment & Telemetry Examined

| Source | Host / Sensor | Channel / Artifact path | Collection & integrity |
|---|---|---|---|
| Disk image | KALI | `ext-part-test-2.dd` | Provided on lab media; not hashed (EG-01) |
| Disk image | KALI | `7-ntfs-undel.dd` | Provided on lab media; not hashed (EG-01) |
| Disk image | KALI | `11-carve-fat.dd` | Provided on lab media; not hashed (EG-01) |

## 4. Hypothesis Evaluation & Deconfliction

| ID | Hypothesis | Supporting evidence | Refuting evidence | Confidence / Status |
|---|---|---|---|---|
| H-1 | An intruder hid or destroyed data on these drives | `testdisk` lists one entry more than `fdisk`; `tsk_recover` restores 8 deleted files; TestDisk rebuilt boot sector differs from the current one | The hidden drive listing holds only a marker file; no recovered artifact reviewed names an actor or action | Low |
| H-2 | Benign cause: unused space, routine deletion or accidental corruption | No timestamps or logs link the deletions or damage to the intrusion | Unused space is ruled out for image 1: `fsstat -o 262143` reads a file system there. Deletion and damage are not ruled out | Low |
| H-3 | Image 1 has a corrupted partition table, the lab text's reading of the `fsstat` error | `fsstat -f fat16` without an offset reports an invalid magic value | `fdisk` and `mmls` parse the same table, and `fsstat` succeeds with `-o 262143` | Refuted |

> [!NOTE]
> **Decisive deconfliction check:** Re-running `fsstat` at the sector offset reported by `mmls` read the file system, so the earlier error came from the missing offset.

## 5. Partitioned Attack Timeline

Absolute times were not recorded (EG-02). Rows are in analysis order; the intruder's own activity could not be placed in time.

| UTC Timestamp | Partition | Host / Source | Event ID / Artifact | Activity | ATT&CK / Phase |
|---|---|---|---|---|---|
| Not recorded (1) | Detection Anchor | Incident response team | Lab scenario | Investigation stalled; drive images handed over for analysis | NIST CSF 2.0 Detect (DE.AE) |
| Not recorded (2) | Post-Incident | KALI | `ext-part-test-2.dd` | Found and mounted the hidden logical drive | NIST CSF 2.0 Respond (RS.AN) |
| Not recorded (3) | Post-Incident | KALI | `7-ntfs-undel.dd` | Recovered 8 deleted files | NIST CSF 2.0 Respond (RS.AN) |
| Not recorded (4) | Post-Incident | KALI | `11-carve-fat.dd` | Rebuilt the boot sector in memory and copied out 15 files | NIST CSF 2.0 Respond (RS.AN) |

Techniques the scenario represents, not attributed to an observed actor: T1564.005 (Hidden File System) and T1070.004 (File Deletion).

## 6. Technical Analysis

### 6.1 Hidden logical drive
The extended partition spans 155232 sectors, while the two logical drives `fdisk` lists use 52353 and 50337.

```bash
fdisk -l ext-part-test-2.dd
testdisk -l ext-part-test-2.dd
mmls ext-part-test-2.dd
fsstat -f fat16 ext-part-test-2.dd -o 262143
fls -f fat16 ext-part-test-2.dd -o 262143
```

`fls` returns `second-3.txt` and file system metadata entries, which confirms a readable volume in the unlisted space.

### 6.2 Deleted files
The mounted image shows only `System Volume Information`.

```bash
tsk_recover 7-ntfs-undel.dd output
```

The tool reports `Files Recovered: 8`. The deletions are recoverable; their time and author are not established.

### 6.3 Damaged file system
`mount` fails, `fdisk` shows a zero disk identifier with no partition table, and `mmls` returns nothing.

```text
testdisk 11-carve-fat.dd > None > FAT16 > Boot > Rebuild BS > List > a > C
Copy done! 15 OK, 0 failed
```

Original filenames appear once the boot sector is rebuilt, so this is file system repair rather than signature carving.

## 7. Evidence Gaps & Limitations

| Gap ID | Question not answered | Technical cause | Data source / control to close it |
|---|---|---|---|
| EG-01 | Were the images unchanged by the analysis? | No hashes taken; images were mounted without read-only options | SHA-256 before and after; `mount -o ro`, `losetup --read-only` |
| EG-02 | When were files hidden, deleted or damaged? | No file system timeline was built | MFT and directory entry timestamps (`fls -m`, `mactime`) |
| EG-03 | Who performed the actions? | Test images carry no user, process or logon records | Host event logs and EDR telemetry |
| EG-04 | Is `SECOND-3.txt` (inode 4) a deleted file, as the lab text states? | Its `istat` output was not saved, and it could not be restored | Saved `istat` and `fls` output for the volume |

## 8. Defanged IOCs & Artifacts

> [!CAUTION]
> **OPSEC:** Network indicators are defanged per IETF draft-grimminck-safe-ioc-sharing (`hxxps`, `[.]`, `[@]`, `[:]`). Do not upload internal samples or memory images to public sandboxes, and do not notify affected users over potentially compromised channels.

N/A — offline test images; no network indicators or malicious file hashes were identified.

## 9. Containment, Eradication & Recovery

| Phase (NIST) | Priority | Action | Adversary capability closed | Owner & SLA | Status |
|---|---|---|---|---|---|
| Containment (RS.MI) | P2 | Preserve and hash the original media before any further work | Loss or alteration of evidence | SOC Tier 2, 1 hour | Recommended |
| Eradication (RS.MI) | P3 | Compare partition layouts against the build standard and remove unapproved volumes | T1564.005 | Server team, 7 days | Recommended |
| Recovery (RC.RP) | P3 | Restore deleted or damaged data from known-good backup | T1070.004 | Server team, 7 days | Recommended |
| Improvement (ID.IM) | P3 | Forward file audit events off-host | Deletion without an attributable record | SOC, 30 days | Recommended |

## 10. Detection Engineering & Lessons Learned

- One tool missed a volume that another listed → cross-check partition tools as a standard step → improves Section 6.
- Analysis commands allowed writes to the images → attach evidence read-only and hash it → improves Sections 3 and 7.
- A tool error looked like corruption → confirm offsets before drawing a conclusion → improves Section 4.

**Interview talking points**
- Hardest hypothesis to rule out: a benign cause for the deletions and damage; the images alone cannot exclude it, so the verdict is Inconclusive.
- Biggest evidence gap and how I'd close it: EG-02, by building a file system timeline.
- What I'd do differently: hash the images first and mount them read-only.
