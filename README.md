# Browser Credential Extraction – ChromePass Research
### Team CyberHunters | Offensive Security Internship – Task 03

> ⚠️ **Disclaimer:** This project was completed in a **controlled lab environment** as part of an offensive security internship. All activities were authorized. No real users or systems were harmed. This repository is for **educational and research purposes only.** Unauthorized use of these techniques against systems you do not own is illegal.

---

## 📋 Overview

This project demonstrates how off-the-shelf password-recovery utilities (specifically NirSoft **ChromePass**) can be used to extract saved browser credentials from a Chromium-based browser profile. The goal is to understand attacker techniques so defenders can build better detection and hardening strategies.

**Team Members:**
| Role | Name |
|------|------|
| Team Lead | Mushaib Ahmad |
| Co-Lead | Mamoona |
| Member | Muhammad Hasnain |
| Member | Fawad Qureshi |
| Member | Muhammad Aeiyan |

**Submitted to:** Jafar Ali (Team Lead)

---

## 🗂️ Repository Structure

```
chromepass-research/
├── scripts/
│   └── chrome_extract.vbs     # VBS automation wrapper for ChromePass
├── docs/
│   └── report.md              # Full technical writeup
├── screenshots/               # Evidence screenshots (add manually)
└── README.md
```

---

## 🔍 Key Findings

### Where Chrome Stores Credentials
| OS | Path |
|----|------|
| Windows | `%LOCALAPPDATA%\Google\Chrome\User Data\Default\Login Data` |
| Linux | `~/.config/google-chrome/Default/Login Data` |
| macOS | `~/Library/Application Support/Google/Chrome/Default/Login Data` |

The database is a **SQLite file** containing encrypted credential blobs.

### Encryption Mechanism
- Chrome v80+ uses **AES-GCM** encryption.
- The key lives in Chrome's `Local State` file, protected by **Windows DPAPI**.
- Decryption requires the **same Windows user account** that saved the passwords.
- On Windows 11, ChromePass may fail to decrypt due to updated AES-GCM implementation.

---

## 🤖 Automation Script

`scripts/chrome_extract.vbs` automates the ChromePass workflow:

1. Searches `%USERPROFILE%\Downloads` for `ChromePass.exe`
2. Creates output folder `Downloads\ExtractedPasswords\`
3. Runs ChromePass **elevated** (triggers UAC prompt)
4. Exports all saved passwords to `ChromePasswords.txt`

### Usage
```
1. Place ChromePass.exe in your Downloads folder
2. Double-click chrome_extract.vbs
3. Accept the UAC elevation prompt
4. Check Downloads\ExtractedPasswords\ChromePasswords.txt
```

### ChromePass CLI Options Used
| Flag | Output | Description |
|------|--------|-------------|
| `/stext <file>` | Plain text | Export passwords as plain text |
| `/all` | — | Include all browser profiles |
| `/savesilent` | — | Run without GUI popup |

---

## 🔴 Red Team Assessment

### Legitimate Use Cases
- Forensics & incident response
- Profile migration / recovery
- Security research & teaching

### Attacker Abuse Scenarios
- Post-compromise credential harvesting → lateral movement
- Combining with credential stuffing / phishing
- Targeting high-value accounts (email, SSO, cloud)

### UAC Bypass (Referenced)
[UACMe](https://github.com/hfiref0x/UACME) can bypass UAC on Windows 7–11 when an admin account exists with default UAC settings, enabling silent elevation without user interaction.

---

## 🛡️ Detection Signals (Blue Team)

Monitor for:
- Execution of `ChromePass.exe` from `Downloads/Desktop`
- UAC elevation events (`runas`) for non-standard binaries
- File reads on `Login Data` and `Local State` by non-browser processes
- Creation of `ExtractedPasswords/` folders or `ChromePasswords.txt`
- CLI flags like `/stext`, `/shtml`, `/sxml` in process logs
- Outbound connections shortly after credential file creation

---

## 🔧 Remediation & Hardening

**Top Priority**
- Enforce **MFA** on all high-value services and SSO
- Disable browser password saving via enterprise policy; use a corporate password manager

**Endpoint Controls**
- Implement application allow-listing (AppLocker / WDAC) — block execution from user-writable paths
- Deploy EDR tuned to detect known exporter binaries
- Prevent users from disabling AV/EDR

**Privilege Hardening**
- Apply least privilege — remove local admin rights where unnecessary
- Harden UAC; alert on bypass attempts

**Data Protection**
- Enforce full-disk encryption (BitLocker / FileVault)
- Control access to browser profile backups

---

## 📚 References

- [NirSoft ChromePass](https://www.nirsoft.net/utils/chromepass.html)
- [NirSoft Password Recovery Tools](https://www.nirsoft.net/password_recovery_tools.html)
- [UACMe – UAC Bypass Tool](https://github.com/hfiref0x/UACME)
- MITRE ATT&CK: [T1555.003 – Credentials from Web Browsers](https://attack.mitre.org/techniques/T1555/003/)

---

## ⚖️ Legal Notice

This research was conducted in a **sandboxed, isolated lab environment** with explicit authorization as part of a structured internship program. Reproducing these techniques outside of an authorized environment is illegal under computer fraud and abuse laws in most jurisdictions. The authors and their organization assume no liability for misuse.
