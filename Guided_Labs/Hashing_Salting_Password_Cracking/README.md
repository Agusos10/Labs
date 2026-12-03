# Hashing, Salting, and Password Cracking with John the Ripper

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
**md5sum** · **OpenSSL** · **John the Ripper** · **OPSWAT MetaDefender**

> Guided lab, completed in a virtualized CompTIA Security+ lab environment.

## Scenario & Objective
Used hashing to verify file integrity, checked a suspicious binary against a threat-intel service by hash, and demonstrated how salting raises the cost of brute-force password cracking by orders of magnitude.

## Environment
| Host | OS | Tools |
|------|----|-------|
| KALI | Kali Linux (root) | `md5sum`, `sha1sum`, `openssl`, `john` |

## Execution Methodology

### Phase 1: Verify a download with hashing
```bash
cp /media/cdrom0/* /root/Downloads/
cd /root/Downloads && unzip 4-kwsrch-ext3.zip
md5sum 4-kwsrch-ext3/ext3-img-kw-1.dd >> 4-kwsrch-ext3-hash.txt
cat 4-kwsrch-ext3-hash.txt   # compare the site's published hash to the computed one
```
Computed MD5 matched the published value (`30e7f792cc853e34e17335b243605d3a`), confirming integrity.

| Algorithm | Bit length | Hex length |
|-----------|-----------|-----------|
| MD5 | 128 | 32 |
| SHA-1 | 160 | 40 |
| SHA-256 | 256 | 64 |
| SHA-512 | 512 | 128 |

### Phase 2: Triage a suspicious file by hash
```bash
cd /usr/share/windows-resources/binaries
sha1sum nc.exe   # 57F0839433234285CC9DF96198A6CA58248A4707
```
Looked the SHA-1 up in **OPSWAT MetaDefender** Threat Intelligence. Several, but not all, engines flagged it, consistent with a dual-use tool (netcat) rather than outright malware.

### Phase 3: Demonstrate the value of salt
```bash
grep '$' /etc/shadow                              # modern Linux: yescrypt ($y$), salted by default
openssl passwd -salt "" pass1 > hash.txt          # UNSALTED MD5
john -incremental hash.txt                         # cracked in < 10 s
openssl passwd -salt SALT pass1 > salted-hash.txt  # salted, salt KNOWN
john -incremental salted-hash.txt                  # still < 10 s (salt is in the file)
cat salted-hash.txt | sed "s/SALT//g" > salt-secret-hash.txt   # salt UNKNOWN to the cracker
john -incremental salt-secret-hash.txt             # ~814,506,250 s (~25.8 years)
```

| Scenario | Time to crack `pass1` |
|----------|----------------------|
| Unsalted MD5 | < 10 seconds |
| Salted, salt known to attacker | < 10 seconds |
| Salted, salt unknown (4-char) | ~25.8 years |


## Finding (RCA)
- **Symptom:** A salted hash cracked just as fast as an unsalted one.
- **Investigation:** The salt (`SALT`) was stored in the same file John read, so John already had it.
- **Root Cause:** Salt slows attackers only when it is **not known in advance**; it defeats precomputed/rainbow attacks, not a cracker that is handed the salt.
- **Fix:** Stripped the known salt (`sed`), forcing John to brute-force the extra characters; the search space grew by 95^4, pushing the time to ~25.8 years.

## Enterprise Remediation
- Store passwords with a **slow, salted** KDF (bcrypt, scrypt, Argon2, or Linux yescrypt); never plain MD5/SHA.
- Use a **unique random salt per password** (plus a server-side pepper where feasible) so identical passwords hash differently and rainbow tables are useless.
- Verify downloads against the vendor's published hash using the vendor's algorithm; treat MD5 as integrity-only, not security.
- Use hash-based threat intel (MetaDefender/VirusTotal) as one input; a dual-use flag is not proof of malice, so confirm before wiping.

## Lessons Learned
- MD5 is deprecated for security due to collision weakness but still appears for integrity checks; match whatever algorithm the source uses.
- Salt's protection comes from secrecy and uniqueness, which is why real systems store per-user random salts, not a shared constant.

## Skills & Technologies
Cryptographic Hashing, MD5, SHA-1/256/512, Salting, Password Cracking, John the Ripper, OpenSSL, File Integrity Verification, Threat Intelligence, OPSWAT MetaDefender, Key Derivation Functions, Kali Linux
