# Technical Report: Credentials Extraction via ChromePass

**Team:** CyberHunters  
**Submitted to:** Jafar Ali (Team Lead)  
**Environment:** Controlled lab – authorized testing only

---

## 1. Executive Summary

This project demonstrates how off-the-shelf password-recovery utilities (NirSoft ChromePass) can extract saved browser credentials from a user profile. We reproduced a proof-of-concept workflow: locate the binary, run it with elevated privileges, and export decrypted credentials from the browser profile database.

The work covers:
- Where browsers store credentials and how they encrypt them
- Platform protections (Local State + OS crypto: Windows DPAPI, macOS Keychain, Linux secret stores)
- Red-team assessment of attacker capabilities and typical impacts
- A VBS automation wrapper and risk analysis
- Concrete remediation and detection recommendations for defenders

---

## 2. Methodology

### 2.1 Part 1: Bypassing the Chrome Pop-up

**Process Used for Demonstration:**

1. **Tool:** ChromePass (NirSoft) – `https://www.nirsoft.net/utils/chromepass.html`
2. **Preparation:** Disable antivirus if flagged as suspicious
3. **Execution:** Run `chromepass.exe` as administrator
4. **Outcome:** Tool retrieves usernames and passwords stored by the browser

---

### 2.2 Part 2: Location of Stored Passwords + Red Teaming

#### 2.2.1 Location of Stored Credentials

Browsers save login entries in a local profile database file; password bytes are encrypted and protected by the OS.

| OS | Path |
|----|------|
| Windows (Chrome/Edge/Brave/Vivaldi) | `%LOCALAPPDATA%\Google\Chrome\User Data\Default\Login Data` |
| Linux (Chrome) | `~/.config/google-chrome/Default/Login Data` |
| macOS (Chrome) | `~/Library/Application Support/Google/Chrome/Default/Login Data` |

> **Note:** The database is a SQLite file containing metadata and encrypted blobs.

**Encryption Mechanism:**
- Modern Chrome (v80+) uses **AES-GCM** encryption
- The encryption key is stored in Chrome's `Local State` file, protected by **Windows DPAPI**
- Only the Windows user account that saved the passwords can decrypt them
- Tools like ChromePass may not display passwords on Windows 11 due to AES-GCM updates

The browser reads this SQLite database and calls the OS security service to decrypt passwords on demand.

---

#### 2.2.2 Red Teaming Assessment

##### Why Tools Like ChromePass Were Developed (Legitimate Motivations)
- Forensics & incident response
- Admin convenience (migration, recovery, auditing)
- Research and teaching
- Portability: single-file, no-install tools

##### Why They Attract Misuse
- Can yield plaintext credentials under the correct user context
- Low technical barrier — prebuilt binary
- Easily automated and integrated into post-exploit flows
- Legitimate vs. malicious activity looks similar in logs

##### How Attackers Might Use Them
- Post-compromise credential harvesting → lateral movement
- Combine with credential-stuffing / phishing for external access
- Identify high-value targets (email, SSO, cloud)

##### Limitations / Realistic Blockers
- DPAPI/Keychain tie to user account blocks offline decryption without keys
- Enterprise policies / hardware-backed keys (TPM) can prevent extraction
- EDR / allow-listing can block execution

##### Exemplary Attack Patterns
| Pattern | Description |
|---------|-------------|
| Ransomware | Harvest → lateral movement → domain compromise → encrypt/exfiltrate |
| APT Espionage | Collect browser & memory credentials for persistence |
| Insider Misuse | Employee runs tools to harvest coworkers' credentials |
| Stolen Devices | Offline extraction from stolen profile backups (if decryptable) |

---

## 3. Automation

ChromePass ships in two versions: a default GUI version and a command-line version that can save passwords to a file.

### 3.1 Download ChromePass with Command-Line Functionality

**Source:** `https://www.nirsoft.net/password_recovery_tools.html`

- Username: `download`
- Password: `nirsoft123!`
- Extract the package using the same password: `nirsoft123!`

### ChromePass CLI Options

| Option | Output Format | Description |
|--------|--------------|-------------|
| `/stext <Filename>` | Plain text | Save password list to a simple text file |
| `/stab <Filename>` | Tab-delimited | Save list as tab-separated columns |
| `/scomma <Filename>` | CSV | Save list as comma-separated values |
| `/stabular <Filename>` | Tabular text | Human-friendly aligned table |
| `/shtml <Filename>` | HTML (horizontal) | HTML file with horizontal layout |
| `/sverhtml <Filename>` | HTML (vertical) | HTML file with vertical layout |
| `/sxml <Filename>` | XML | Save list to XML |
| `/skeepass <Filename>` | KeePass CSV | Export in KeePass-compatible format |
| `/spassexp <Filename>` | Password Exporter XML | Firefox Password Exporter format |
| `/external <Profile Path> <Password>` | External profile | Load Chrome profile from external path |

---

### 3.2 VBS Automation Script

See `scripts/chrome_extract.vbs` for the full script.

**Script Behavior:**
1. Searches `Downloads` folder for `ChromePass.exe`
2. Shows an error and exits if not found
3. Sets output folder to `Downloads\ExtractedPasswords\` (creates it if missing)
4. Builds command: `/stext <file> /all /savesilent`
5. Properly quotes file paths (handles spaces)
6. Launches ChromePass elevated (UAC prompt)
7. Notifies user of output file location

**UAC Bypass Reference:** [UACMe](https://github.com/hfiref0x/UACME) — works on Windows 7/8/8.1/10/11 (x86/x64). Requires an admin account with UAC at default settings. Enables silent elevation to run the VBS script without user interaction.

---

#### 3.2.1 Why Attackers Automate
- Faster collection, standardization, scale (many hosts simultaneously)
- Easier integration into post-exploit automation and exfiltration pipelines

#### 3.2.2 Typical Misuse Scenarios
- Post-exploit credential harvest on compromised endpoints
- Malicious insider data collection
- Processing stolen profile backups offline (if DPAPI keys are available)

#### 3.2.3 Script Limitations for Attackers
- Binary must be present or deployable on the target
- Requires appropriate privileges / same user context
- Detectable by EDR (process creation, file reads/creates)
- Lacks robust completion confirmation; may need additional tooling

#### 3.2.4 What an Attacker Can Do with Recovered Passwords
- Account takeover (email, cloud, social media)
- Local privilege escalation & admin takeover
- Lateral movement to file shares & servers
- Establish persistence & exfiltrate data
- Abuse account-recovery flows or social-engineer MFA
- Sell credentials or run credential-stuffing campaigns
- Disable/evade defenses and tamper with logs
- Deploy ransomware or destructive payloads

---

#### 3.2.5 Detection Signals & Forensic Artifacts

| Signal | What to Monitor |
|--------|----------------|
| Binary execution | `ChromePass.exe` running from Downloads/Desktop |
| UAC elevation | `runas` events for non-standard binaries |
| File access | Reads on `Login Data` and `Local State` by non-browser processes |
| File creation | `ExtractedPasswords/` folder or `ChromePasswords.txt` appearing |
| Process CLI flags | `/stext`, `/shtml`, `/sxml` in process command-line logs |
| Network | Outbound connections shortly after credential file creation |

---

#### 3.2.6 Prioritized Remediation & Hardening

**Top Priority**
- Enforce MFA on all high-value services and SSO
- Disable browser password saving via enterprise browser policy; require a corporate password manager

**Endpoint & Execution Controls**
- Implement application allow-listing (AppLocker / WDAC) — block execution from `%USERPROFILE%\Downloads` and other user-writable locations
- Deploy & tune EDR to detect known exporter binaries and suspicious file-access patterns
- Prevent users from disabling AV/EDR; alert on AV stop events

**Privilege & UAC**
- Apply least privilege (remove local admin rights where unnecessary)
- Harden UAC; monitor for UAC bypass attempts

**Data Protection**
- Enforce full-disk encryption (BitLocker / FileVault)
- Protect backups; control access to profile copies

**Operational**
- Rotate/force-reset credentials after suspected exposure
- Use conditional access (device compliance, geolocation)
- Train users not to run/unblock unknown executables and to report AV/UAC prompts

---

## 4. Conclusion

Browser password storage is convenient but creates a high local attack surface. To mitigate credential-harvesting risk:

1. **Eliminate** local browser credential use for critical accounts
2. **Enforce MFA** across all services
3. **Harden endpoints** with application allow-listing and detection tooling

The combination of these controls significantly raises the cost and detectability of credential-harvesting attacks using tools like ChromePass.

---

## MITRE ATT&CK Mapping

| Technique | ID | Description |
|-----------|----|-------------|
| Credentials from Web Browsers | T1555.003 | ChromePass extraction from Login Data |
| Abuse Elevation Control Mechanism | T1548.002 | UAC bypass via UACMe |
| Automated Collection | T1119 | VBS wrapper automating credential export |
