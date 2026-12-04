# Spear Phishing Simulation: Payload Delivery with the Social-Engineering Toolkit

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white)
**SET** · **Meterpreter** · **Apache**

> Guided **offensive-security** lab, completed in an isolated virtualized CompTIA Security+ lab environment. For authorized training only.

## Scenario & Objective
Built an authorized spear-phishing attack chain against a simulated employee: generate a reverse-shell payload, host it, and send a spoofed email that lures the target into running it. The point is to understand the attacker workflow so it can be defended against.

## Environment
| Host | IP | Role |
|------|----|------|
| KALI | 10.1.16.66 | Attacker (SET, Metasploit, Apache) |
| Target workstation | 10.1.16.2 | Victim (user `jaime@structureality.com`) |

## Execution Methodology

### Phase 1: Build the payload and start the listener (SET instance #1)
- SET → **Create a Payload and Listener** → **Windows Reverse_TCP Meterpreter**.
- LHOST `10.1.16.66`, LPORT `443`. Payload written to `/root/.set/payload.exe`.
- Started the payload/listener, which launches `msf6 exploit(multi/handler)`.

> Two SET instances are needed: one holds the listener open, the second crafts and sends the email. A single instance locks while waiting for the callback.

### Phase 2: Package and host the payload
```bash
cd /root/.set
zip /var/www/html/acctupd.zip payload.exe   # zip evades naive executable-attachment filters
service apache2 start                        # serve it from the Kali web server
```

### Phase 3: Craft and send the phishing email (SET instance #2)
- SET → Social-Engineering Attacks → **Mass Mailer Attacks** → Single Email Address.
- **To:** `jaime@structureality.com`
- **Spoofed From:** `support@structurealty.com` ("Support Department") — a **typosquatted** domain missing the "i" in *structureality*.
- Flagged **high priority**, HTML body with a download link to `http://10.1.16.66/acctupd.zip` and the urgency lure *"Otherwise, your certs will automatically expire!"*
- SET reported the email sent.


## Attacker Techniques Demonstrated
| Technique | Role in the attack |
|-----------|--------------------|
| Reverse TCP shell on port 443 | Callback blends in with normal HTTPS egress |
| Zip wrapper | Bypasses filters that block raw `.exe` attachments |
| Domain typosquatting | Makes the sender look legitimate |
| Urgency + authority pretext | Pressures the victim past local warnings |

## Enterprise Remediation (Blue Team)
- **Email auth:** enforce SPF, DKIM and DMARC (reject) to block spoofed senders; flag or quarantine look-alike/typosquatted domains.
- **Attachment/link controls:** inspect inside archives at the gateway, detonate attachments in a sandbox, rewrite and scan URLs.
- **Egress filtering:** restrict outbound traffic, including 443, through a proxy and alert on unexpected destinations to break reverse-shell callbacks.
- **Endpoint:** EDR/AV with behavior detection, application allow-listing, and block execution from user temp/download paths.
- **People:** recurring security-awareness training and phishing simulations; make reporting suspicious mail one click.

## Lessons Learned
- A reverse shell on 443 is chosen specifically to hide inside allowed HTTPS egress; monitoring outbound connections matters as much as inbound.
- The whole chain depends on the human running the file, which is why awareness training and email authentication are the highest-leverage controls.

## Skills & Technologies
Social Engineering, Phishing, Social-Engineering Toolkit (SET), Metasploit, Meterpreter, Reverse Shell, Payload Generation, Email Spoofing, Typosquatting, SPF/DKIM/DMARC, Kali Linux, Apache, Blue Team Remediation
