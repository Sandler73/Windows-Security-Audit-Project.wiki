# Module Documentation

Detailed documentation for each security audit module.

## Table of Contents

- [module-core.ps1](#module-coreps1)
- [module-stig.ps1](#module-stigps1)
- [module-nist.ps1](#module-nistps1)
- [module-cis.ps1](#module-cisps1)
- [module-nsa.ps1](#module-nsaps1)
- [module-cisa.ps1](#module-cisaps1)
- [module-ms.ps1](#module-msps1)
- [module-ms-defenderatp.ps1](#module-ms-defenderatpps1)

---

## module-core.ps1

**Purpose:** Essential Windows security baseline checks  
**Checks:** 176  
**Execution Time:** ~30-60 seconds  
**Severity Coverage:** 176/176 (100%)  
**Cross-References:** 127 mappings  
**Best For:** Quick security assessments, workstation baselines

### Overview

The Core module contains fundamental security checks that every Windows system should pass regardless of industry or compliance requirements. These represent the "must-have" security configurations.

### Check Categories

| Category | Checks | Description |
|----------|--------|-------------|
| **User Accounts** | 6 | Local user enumeration, built-in account status |
| **Account Policy** | 5 | Password and lockout policies |
| **Windows Defender** | 5 | Antivirus status, signatures, scans |
| **Windows Firewall** | 3 | Firewall status across profiles |
| **Windows Update** | 4 | Update service, configuration, recent updates |
| **System Security** | 8 | UAC, SMB, RDP, audit policies |
| **Services** | 5 | Critical service status |
| **Network Security** | 4 | SMB protocols, signing |

### Key Checks

#### User Account Security
- Lists all enabled local accounts
- Checks Administrator account status (should be disabled)
- Checks Guest account status (must be disabled)
- Enumerates local administrators group
- Detects accounts with never-expiring passwords
- Identifies inactive accounts (>90 days)

#### Authentication & Access Control
- Minimum password length (≥14 characters)
- Password complexity requirements
- Password history (≥24 passwords)
- Account lockout threshold (≤5 attempts)
- Lockout duration (≥15 minutes)

#### Endpoint Protection
- Windows Defender real-time protection enabled
- Antivirus signatures age (<7 days)
- Last scan status and age
- Cloud-delivered protection enabled
- Behavior monitoring enabled

#### Network Protection
- Firewall enabled on Domain, Private, Public profiles
- Default inbound action (should be Block)
- SMBv1 protocol disabled
- SMB signing enabled
- Network Level Authentication for RDP

### Usage

```powershell
# Run Core module only
.\Windows-Security-Audit.ps1 -Modules Core

# Core module as baseline + another framework
.\Windows-Security-Audit.ps1 -Modules Core,STIG
```

### When to Use

- **Daily/frequent checks** - Fast execution suitable for regular audits
- **User workstations** - Covers essential endpoint security
- **Quick triage** - Rapid assessment of unknown system
- **Baseline validation** - Verify fundamental security before deeper audit

---

## module-stig.ps1

**Purpose:** DISA STIG (Security Technical Implementation Guide) compliance  
**Checks:** 184  
**Execution Time:** ~2-3 minutes  
**Best For:** DoD, Federal contractors, high-security environments

### Overview

DISA STIGs provide prescriptive security guidance for Department of Defense information systems. This module checks configuration against Windows 10/11 and Server STIGs with proper V-ID references and CAT severity ratings.

### STIG Categories

| Severity | Description | Risk Level | Count |
|----------|-------------|------------|-------|
| **CAT I** | High severity vulnerabilities | Immediate threat | ~10 |
| **CAT II** | Medium severity vulnerabilities | Significant risk | ~75 |
| **CAT III** | Low severity vulnerabilities | Minor risk | ~5 |

### Check Categories

| V-ID Range | Category | Focus Area |
|------------|----------|------------|
| V-220718-726 | Account Policies | Password requirements, lockout |
| V-220729-734 | Windows Firewall | All profiles, inbound/outbound rules |
| V-220755-772 | Audit Policy | 18 audit subcategories |
| V-220858-860 | Event Logs | Application, Security, System log sizes |
| V-220908-928 | Security Options | LM auth, UAC, anonymous restrictions |
| V-220929-931 | User Rights | Built-in accounts (Administrator, Guest) |
| V-220964-970 | Remote Access | RDP security, NLA, encryption |
| V-220968-970 | SMB Security | SMBv1, signing, client/server |
| V-220971-972 | PowerShell | PSv2 removal, Script Block Logging |
| V-220973-984 | Miscellaneous | AutoPlay, Secure Boot, VBS, services |

### Example V-IDs

**CAT I (Critical):**
- **V-220929** - Guest account must be disabled
- **V-220926** - User Account Control must be enabled
- **V-220729/730/731** - Windows Firewall must be enabled (all profiles)

**CAT II (Important):**
- **V-220718** - Minimum password length: 14 characters
- **V-220726** - Password history: 24 passwords
- **V-220968** - SMBv1 must be disabled
- **V-220967** - RDP must require Network Level Authentication

### Log Size Requirements

Per STIG requirements:
- **Application Log:** ≥32 MB
- **Security Log:** ≥1024 MB (1 GB)
- **System Log:** ≥32 MB

### Audit Subcategories

All 18 required audit subcategories with Success/Failure requirements:
- Credential Validation
- Security Group Management
- User Account Management
- Plug and Play Events
- Process Creation
- Account Lockout
- Logon/Logoff/Special Logon
- Removable Storage
- Policy Changes (Audit, Authentication, Authorization)
- Sensitive Privilege Use
- IPsec Driver
- Security State/System Changes
- System Integrity

### Usage

```powershell
# Full STIG assessment
.\Windows-Security-Audit.ps1 -Modules STIG

# STIG + related frameworks
.\Windows-Security-Audit.ps1 -Modules STIG,NIST
```

### Output Interpretation

Results include:
- **V-ID** - STIG vulnerability ID
- **CAT Level** - Severity (I/II/III)
- **Status** - Pass/Fail/Warning/Info/Error
- **Remediation** - Exact commands or GPO paths

### When to Use

- **DoD systems** - Required for DoD information systems
- **Federal contractors** - Handling CUI (Controlled Unclassified Information)
- **High-security environments** - Most rigorous publicly available baseline
- **Compliance audits** - Evidence for RMF/ATO processes

---

## module-nist.ps1

**Purpose:** NIST 800-53 and Cybersecurity Framework compliance  
**Checks:** 473  
**Execution Time:** ~1-2 minutes  
**Best For:** Federal agencies (FISMA), FedRAMP, risk-based frameworks

### Overview

Implements NIST SP 800-53 Revision 5 security controls and aligns with NIST Cybersecurity Framework core functions. Provides control family mappings for compliance documentation.

### NIST 800-53 Control Families

| Family | Code | Focus Area | Checks |
|--------|------|------------|--------|
| Access Control | AC | Account management, remote access, device lock | 5 |
| Audit & Accountability | AU | Audit events, storage, protection, generation | 4 |
| Identification & Authentication | IA | User ID, passwords, authenticators | 3 |
| System & Communications Protection | SC | Boundary, transmission, cryptographic protection | 4 |
| Configuration Management | CM | Baseline config, settings, least functionality | 4 |
| Incident Response | IR | Incident handling, monitoring | 2 |
| Media Protection | MP | Removable media controls | 1 |
| System & Information Integrity | SI | Flaw remediation, malware, monitoring, integrity | 5 |

### Control Examples

**AC-2: Account Management**
- Active local account enumeration
- Inactive account detection (>90 days)
- Account review procedures

**AU-2: Audit Events**
- Critical audit categories configured
- Comprehensive logging of security events
- Event correlation capabilities

**IA-5: Authenticator Management**
- Password length (≥14 characters)
- Password history (≥24 passwords)
- Password age/expiration policies

**SC-13: Cryptographic Protection**
- BitLocker encryption status
- Encryption methods and algorithms
- Data-at-rest protection

**SI-2: Flaw Remediation**
- Windows Update status and configuration
- Recent update history (last 30 days)
- Pending critical updates

### NIST Cybersecurity Framework (CSF)

| Function | Description | Module Coverage |
|----------|-------------|-----------------|
| **Identify** | Asset management, risk assessment | Asset inventory, system enumeration |
| **Protect** | Access control, data security | Authentication, encryption, firewalls |
| **Detect** | Anomaly detection, monitoring | Audit logging, Defender monitoring |
| **Respond** | Response planning, analysis | Incident handling capabilities |
| **Recover** | Recovery planning | System Restore, backup verification |

### NIST 800-171 Overlap

Many NIST 800-171 requirements (for CUI protection) overlap with 800-53 controls checked by this module:
- 3.1.x - Access Control
- 3.3.x - Audit and Accountability
- 3.5.x - Identification and Authentication
- 3.13.x - System and Communications Protection
- 3.14.x - System and Information Integrity

### Usage

```powershell
# NIST assessment
.\Windows-Security-Audit.ps1 -Modules NIST

# NIST + FISMA-related frameworks
.\Windows-Security-Audit.ps1 -Modules NIST,CISA
```

### Control Mapping

Each finding maps to specific NIST control(s):
```
Category: NIST - AC-7
Message: Account lockout threshold: 3 attempts
Details: NIST 800-53 AC-7: Account lockout protects against brute force attacks
```

### When to Use

- **Federal agencies** - FISMA compliance (required)
- **FedRAMP** - Cloud service provider authorization
- **DoD contractors** - NIST 800-171 assessment
- **Risk-based approach** - Flexible framework implementation
- **Audit preparation** - Control evidence collection

---

## module-cis.ps1

**Purpose:** CIS (Center for Internet Security) Benchmarks compliance  
**Checks:** 222  
**Execution Time:** ~2-3 minutes  
**Best For:** Industry best practices, all organizations

### Overview

CIS Benchmarks represent consensus-based security configuration guidance developed by cybersecurity professionals worldwide. This module implements Windows 10/11 and Server CIS Benchmarks.

### CIS Benchmark Sections

| Section | Category | Checks |
|---------|----------|--------|
| 1 | Account Policies | Password, lockout, Kerberos |
| 2 | Local Policies | Audit, user rights, security options |
| 5 | System Services | Service configuration and hardening |
| 9 | Windows Firewall | Domain, Private, Public profiles |
| 17 | Advanced Audit Policy | Granular audit subcategories |
| 18 | Administrative Templates | System, network, Windows components |
| 19 | Credential Protection | WDigest, LSASS, Credential Guard |
| 19 | BitLocker | Disk encryption configuration |

### Recommendation Levels

**Level 1:**
- Basic security requirements
- Minimal functionality impact
- Recommended for all environments
- Most checks in this module

**Level 2:**
- Defense-in-depth measures
- May reduce functionality or usability
- High-security environments
- Marked in check details

### Key Coverage Areas

**Account Policies (Section 1)**
- Minimum password length: ≥14 characters
- Password history: ≥24 passwords
- Maximum password age: ≤365 days
- Minimum password age: ≥1 day
- Account lockout: ≤5 attempts, ≥15 minute duration
- Password complexity enabled
- Reversible encryption disabled

**Audit Policy (Section 2 & 17)**
- Basic audit policy vs Advanced Audit Policy
- Critical audit categories enabled
- 18+ audit subcategories configured
- Success and/or Failure auditing per category

**Security Options (Section 2.3)**
- LAN Manager authentication level: NTLMv2 only
- Anonymous SAM/share enumeration restricted
- NTLM SSP minimum security configured
- Machine inactivity limit: ≤15 minutes
- UAC configuration (multiple settings)
- Interactive logon messages

**Event Logs (Section 5)**
- Application log: ≥32 MB
- Security log: ≥196 MB (recommended ≥1 GB)
- System log: ≥32 MB
- Log retention policies

**Windows Firewall (Section 9)**
- All profiles enabled (Domain, Private, Public)
- Default inbound action: Block
- Default outbound action: Allow (or Block for Level 2)
- Logging enabled for blocked connections
- Log file sizes adequate (≥16 MB)
- Notifications configured appropriately

**Administrative Templates (Section 18)**
- AutoPlay/Autorun disabled
- Always Install Elevated disabled
- Printer driver installation restricted
- Windows Update configuration
- Windows Error Reporting settings
- Remote Assistance configuration

**Credential Protection (Section 19)**
- WDigest authentication disabled
- LSASS running as Protected Process (PPL)
- Credential Guard enabled (if supported)

**BitLocker (Section 19)**
- System drive encryption enabled
- Recovery keys configured
- Encryption methods appropriate

### Scored vs Not Scored

CIS Benchmarks include:
- **Scored** - Impact CIS Benchmark compliance score
- **Not Scored** - Recommendations that may not apply universally

This module primarily implements **Scored** recommendations.

### Usage

```powershell
# CIS assessment
.\Windows-Security-Audit.ps1 -Modules CIS

# CIS + related standards
.\Windows-Security-Audit.ps1 -Modules CIS,MS
```

### CIS-CAT Integration

For official CIS scoring:
- Use CIS-CAT Pro tool (paid)
- This module provides similar checks
- Results can guide CIS-CAT remediation

### When to Use

- **All organizations** - Industry-recognized baseline
- **No formal compliance requirement** - Best practice guide
- **Audit preparation** - Pre-assessment before formal CIS-CAT
- **Security baseline** - Well-balanced security vs usability
- **Cyber insurance** - Often referenced in requirements

---

## module-nsa.ps1

**Purpose:** NSA Cybersecurity guidance and best practices  
**Checks:** 172  
**Execution Time:** ~1-2 minutes  
**Best For:** Nation-state threat mitigation, critical infrastructure

### Overview

Implements NSA Cybersecurity Information Sheets and guidance documents focused on defending against sophisticated nation-state adversaries. Emphasis on advanced persistent threats (APTs) and zero-trust principles.

### NSA Focus Areas

| Area | Purpose | Checks |
|------|---------|--------|
| Boot Security | Prevent bootkits/rootkits | Secure Boot, BitLocker, TPM |
| Application Control | Block unauthorized software | AppLocker, WDAC/Device Guard |
| Credential Protection | Defeat credential theft | Credential Guard, LSASS PPL, WDigest |
| Remote Access Security | Secure remote connections | RDP NLA, encryption levels |
| PowerShell Security | Prevent PowerShell abuse | PSv2 removal, logging, transcription |
| SMB Security | Stop lateral movement | SMBv1 removal, signing, encryption |
| Endpoint Protection | Malware defense | Defender comprehensive config |
| Audit & Logging | Enable threat detection | Advanced audit policies |
| Network Hardening | Reduce attack surface | Firewall, LLMNR/NetBIOS |

### Key Security Controls

**Boot Integrity:**
- Secure Boot status (UEFI required)
- BitLocker on system drive
- TPM chip utilization
- Boot configuration protection

**Application Whitelisting:**
- AppLocker service running
- AppLocker policies configured
- WDAC/Device Guard status
- Code Integrity Policy enforcement

**Credential Theft Prevention:**
- Credential Guard running (VBS-based)
- LSASS as Protected Process Light (PPL)
- WDigest disabled (prevents plaintext creds in memory)
- Cached credential limit reduced

**Remote Desktop Hardening:**
- RDP disabled if not needed
- Network Level Authentication (NLA) required
- High encryption level enforced
- RDP session timeout configured

**PowerShell Attack Surface Reduction:**
- PowerShell v2 removed (lacks logging, can bypass)
- Script Block Logging enabled
- Module Logging enabled
- Transcription enabled (optional but recommended)

**SMB Protocol Security:**
- SMBv1 completely disabled
- SMB signing required (client and server)
- SMB encryption enabled
- Anonymous SMB access blocked

**Windows Defender Configuration:**
- Real-time protection active
- Cloud-delivered protection (MAPS) enabled
- Behavior monitoring active
- IOAV (download/attachment scanning) enabled
- Signatures current (<1 day old)
- Exploit Protection configured

**Advanced Logging:**
- Advanced Audit Policy in use
- Critical audit subcategories enabled
- PowerShell logging comprehensive
- Process creation auditing with command line

**Network Protocol Hardening:**
- All firewall profiles enabled
- LLMNR disabled (prevents name resolution poisoning)
- NetBIOS over TCP/IP disabled
- IPv6 configured or disabled

### NSA Guidance Documents Referenced

- **Mitigating Cloud Vulnerabilities**
- **Securing Wireless Devices in Public Settings**
- **Defensive Best Practices for Destructive Malware**
- **Mitigating Recent VPN Vulnerabilities**
- **Adopting Encrypted DNS**
- **Selecting and Hardening Remote Access VPNs**

### Usage

```powershell
# NSA assessment
.\Windows-Security-Audit.ps1 -Modules NSA

# NSA + critical infrastructure frameworks
.\Windows-Security-Audit.ps1 -Modules NSA,CISA
```

### Threat Focus

NSA guidance specifically addresses:
- Advanced Persistent Threats (APTs)
- Nation-state actors
- Sophisticated malware (NotPetya, WannaCry, etc.)
- Supply chain attacks
- Lateral movement techniques
- Credential theft and reuse
- Living-off-the-land attacks

### When to Use

- **National Security Systems** - NSS information (required)
- **Critical infrastructure** - High-value targets
- **Defense Industrial Base** - DoD contractors
- **Advanced threat environment** - Facing nation-state actors
- **Zero trust architecture** - Implementing ZTA principles

---

## module-cisa.ps1

**Purpose:** CISA Cybersecurity Performance Goals  
**Checks:** 230  
**Execution Time:** ~2 minutes  
**Best For:** Critical infrastructure, small/medium businesses, high-ROI security

### Overview

Implements CISA's Cybersecurity Performance Goals (CPGs) - a prioritized subset of security practices representing minimum baseline security for critical infrastructure and organizations of all sizes.

### CISA CPG Priority Areas

| Area | Focus | Checks |
|------|-------|--------|
| Account Security | MFA, passwords, privilege | 7 |
| Patch Management | Updates, Known Exploited Vulnerabilities | 5 |
| Logging & Monitoring | Centralized logging, retention | 8 |
| Endpoint Detection & Response | Antivirus, behavior monitoring | 12 |
| Data Encryption | BitLocker, data-at-rest/in-transit | 5 |
| Network Security | Firewall, SMB, protocols | 8 |
| Secure Configuration | UAC, Secure Boot, defaults | 10 |
| Access Control | Admin accounts, shares, privileges | 8 |
| Incident Response | Defender, logging, System Restore | 5 |

### Multi-Factor Authentication

- Network Level Authentication for RDP
- Smart Card Policy service status
- Windows Hello for Business configuration
- Cached credential limits

### Patch Management & KEV Catalog

- Windows Update service running
- Automatic updates configured
- Recent update history (last 30 days)
- Pending critical updates
- Update failure detection

**Known Exploited Vulnerabilities (KEV):**
CISA maintains catalog of actively exploited CVEs. This module checks patch management processes to ensure rapid response to KEV additions.

### Centralized Logging

**Event Log Configuration:**
- Security log: ≥1024 MB (1 GB)
- Application log: ≥32 MB
- System log: ≥32 MB
- Circular vs archive-on-full mode

**PowerShell Logging:**
- Script Block Logging enabled
- Module Logging configured
- Transcription enabled (optional)
- Log output directory specified

**Advanced Logging:**
- Process Creation auditing (Event ID 4688)
- Command line in process events
- Sysmon installation detected
- Windows Event Forwarding configured

### Endpoint Detection & Response

**Windows Defender Comprehensive:**
- Real-time protection enabled
- Cloud protection (MAPS) - Basic or Advanced
- Behavior monitoring active
- On-access protection enabled
- Signature age (<7 days optimal)
- Recent scans (full and quick)
- Network Protection (Block mode)
- Controlled Folder Access (ransomware protection)
- Attack Surface Reduction rules configured

**Microsoft Defender for Endpoint:**
- Sense service running
- System onboarded to MDE
- Advanced EDR capabilities active

### Data Protection

**Encryption:**
- BitLocker on all volumes
- Encryption methods (XtsAes256 recommended)
- Recovery keys configured
- EFS usage detection

### Network Security

**Windows Firewall:**
- All profiles enabled (Domain, Private, Public)
- Default inbound: Block
- Outbound rules reviewed
- Logging for blocked/allowed connections

**Protocol Security:**
- SMBv1 completely disabled
- SMB signing required
- SMB encryption enabled
- LLMNR disabled
- NetBIOS over TCP/IP disabled

### Secure Configuration

**Essential Settings:**
- User Account Control enabled
- Secure Boot (UEFI)
- Built-in accounts (Administrator, Guest) disabled/renamed
- Password complexity meets requirements
- Automatic updates enabled

### Access Control

- Local administrator group enumeration
- Remote Desktop Users group review
- Inactive account detection
- Network share permissions
- "Everyone" group usage detected

### Incident Response Capabilities

- Windows Defender active and current
- Security event log enabled and sized
- System Restore points available
- Windows Error Reporting status
- Backup services (wbengine)
- Volume Shadow Copy Service

### Usage

```powershell
# CISA CPG assessment
.\Windows-Security-Audit.ps1 -Modules CISA

# Critical infrastructure combo
.\Windows-Security-Audit.ps1 -Modules CISA,NSA
```

### High-ROI Focus

CISA CPGs prioritize controls that:
- Provide maximum security benefit
- Are achievable by organizations of all sizes
- Don't require extensive resources
- Protect against most common threats

### When to Use

- **Critical infrastructure sectors** (16 identified by CISA)
- **State/local governments** - Limited cybersecurity resources
- **Small/medium businesses** - Cost-effective security
- **Shields Up guidance** - Heightened threat environment
- **Ransomware defense** - Focus on ransomware prevention

---

## module-ms.ps1

**Purpose:** Microsoft Security Baselines and recommendations  
**Checks:** 230  
**Execution Time:** ~1-2 minutes  
**Best For:** All Windows environments, Microsoft ecosystem

### Overview

Implements Microsoft's Security Compliance Toolkit (SCT) baselines and security recommendations. Represents vendor-recommended configurations optimized for Windows features and modern security capabilities.

### Microsoft Security Features

| Feature | Purpose | Checks |
|---------|---------|--------|
| Windows Defender AV | Antivirus, Anti-malware | 10 |
| Exploit Protection | EMET successor, memory protection | 5 |
| Attack Surface Reduction | Behavioral blocking | 3 |
| Network Protection | Block malicious sites/IPs | 2 |
| Controlled Folder Access | Ransomware protection | 3 |
| SmartScreen | Phishing/malware protection | 4 |
| Device Guard / WDAC | Application whitelisting | 6 |
| Credential Guard | Credential isolation (VBS) | 3 |
| Windows Hello | Passwordless authentication | 4 |
| Remote Desktop Security | RDP hardening | 5 |
| PowerShell Security | Script execution protection | 4 |
| Windows Firewall | Network segmentation | 6 |
| SMB Security | File sharing protection | 4 |

### Windows Defender Antivirus

**Protection Layers:**
- Real-time protection (file and process scanning)
- Behavior monitoring (machine learning)
- IOAV protection (downloads and attachments)
- On-access protection (file access events)
- Cloud-delivered protection (MAPS)
- Automatic sample submission
- PUA (Potentially Unwanted Applications) protection

**Signature Management:**
- Antivirus signature age
- NIS signature age
- Update frequency and source
- Fallback update order

**Scanning:**
- Quick scan schedule and history
- Full scan schedule and history
- Custom scan support

### Exploit Protection

**System-wide Mitigations:**
- DEP (Data Execution Prevention)
- SEHOP (Structured Exception Handler Overwrite Protection)
- ASLR (Address Space Layout Randomization)
- Control Flow Guard (CFG)
- Arbitrary code guard
- Block low integrity images
- Validate exception chains
- Validate image dependency integrity

### Attack Surface Reduction Rules

**15 Microsoft-recommended ASR rules:**
1. Block executable content from email/webmail
2. Block Office apps from creating child processes
3. Block Office from creating executable content
4. Block Office from injecting code
5. Block JavaScript/VBScript from launching executables
6. Block execution of potentially obfuscated scripts
7. Block Win32 API calls from Office macros
8. Block executables unless they meet prevalence/age/trusted list
9. Use advanced protection against ransomware
10. Block credential stealing from lsass.exe
11. Block process creations from PSExec and WMI
12. Block untrusted/unsigned processes from USB
13. Block Office communication apps from creating child processes
14. Block Adobe Reader from creating child processes
15. Block persistence through WMI event subscription

### Network Protection

- Block connections to malicious domains/IPs
- SmartScreen integration
- Microsoft Defender SmartScreen filter
- Block mode vs Audit mode
- URL/IP reputation checks

### Controlled Folder Access

- Protected folders (default + custom)
- Allowed applications list
- Ransomware behavior blocking
- Block mode vs Audit mode
- Notification configuration

### SmartScreen

**Windows SmartScreen:**
- App and file SmartScreen filter
- Warn/Block unrecognized apps
- Admin approval for unrecognized apps

**Microsoft Edge SmartScreen:**
- Phishing and malware protection
- Download reputation checking
- PUA blocking in Edge

### Device Guard / WDAC

**Virtualization-based Security:**
- VBS status and configuration
- Secure Boot requirement
- DMA protection

**Code Integrity:**
- Hypervisor-protected Code Integrity (HVCI)
- Code Integrity Policy enforcement
- Audit vs Enforcement mode

**Credential Guard:**
- Credentials isolated in VBS container
- LSASS protection enhanced
- Credential theft mitigation

### Credential Protection

- LSASS as Protected Process Light (PPL)
- WDigest authentication disabled
- Cached logon credential count
- Smart card requirement options

### Windows Hello for Business

- WHFB policy configuration
- PIN complexity requirements
- Minimum PIN length
- Biometric anti-spoofing
- TPM requirement

### Remote Desktop Security

- RDP enablement status
- Network Level Authentication
- Encryption level (High/FIPS)
- Security Layer (RDP/SSL/TLS)
- Idle session timeout

### PowerShell Security

- PowerShell v2 removal
- Script Block Logging
- Module Logging
- Transcription
- Constrained Language Mode
- Execution Policy

### Usage

```powershell
# Microsoft baseline assessment
.\Windows-Security-Audit.ps1 -Modules MS

# Microsoft + industry standards
.\Windows-Security-Audit.ps1 -Modules MS,CIS
```

### Security Compliance Toolkit

Microsoft provides:
- Group Policy Objects (GPO packages)
- Policy Analyzer tool
- LGPO tool for local application
- Baseline documentation

This module checks if systems align with these baselines.

### When to Use

- **All Windows environments** - Vendor recommendations
- **Microsoft 365/Azure AD** - Ecosystem integration
- **Modern Windows features** - Takes advantage of latest security capabilities
- **Continuous updates** - Microsoft updates baselines with new Windows releases
- **Integration with Microsoft security stack** - Defender, Intune, Sentinel

---

## Module Comparison Matrix

| Feature | Core | STIG | NIST | CIS | NSA | CISA | MS |
|---------|------|------|------|-----|-----|------|-----|
| **Checks** | 176 | 184 | 473 | 222 | 172 | 230 | 80+ |
| **Execution Time** | ~30s | ~3m | ~2m | ~3m | ~2m | ~2m | ~2m |
| **Framework Specific** | No | Yes | Yes | Yes | Yes | Yes | Yes |
| **Severity Ratings** | No | CAT I/II/III | Control Families | Level 1/2 | Best Practices | CPGs | Recommendations |
| **Compliance Mapping** | No | V-IDs | Control IDs | Section Numbers | CSI References | Performance Goals | Feature Names |
| **Best For** | Quick checks | DoD/Federal | Federal/FISMA | All orgs | Nation-state threats | Critical infrastructure | Microsoft shops |

---

## Running Multiple Modules

### Comprehensive Audit
```powershell
# All modules (1,855 checks)
.\Windows-Security-Audit.ps1
```

### Federal/Government Systems
```powershell
# STIG, NIST, CISA combo
.\Windows-Security-Audit.ps1 -Modules STIG,NIST,CISA
```

### Enterprise Best Practices
```powershell
# CIS and Microsoft baselines
.\Windows-Security-Audit.ps1 -Modules CIS,MS
```

### High-Security Environment
```powershell
# STIG, NSA, CISA, MS
.\Windows-Security-Audit.ps1 -Modules STIG,NSA,CISA,MS
```

### Quick + Compliance
```powershell
# Core baseline + specific framework
.\Windows-Security-Audit.ps1 -Modules Core,STIG
```

---

**For detailed framework information:** See [Framework Reference](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Framework-Reference)  
**For usage examples:** See [Usage Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide)  
**For troubleshooting:** See [Troubleshooting](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Troubleshooting-Guide)

---

## module-ms-defenderatp.ps1

**Purpose:** Microsoft Defender for Endpoint (ATP/EDR) comprehensive assessment  
**Checks:** 85  
**Execution Time:** ~15-30 seconds  
**Severity Coverage:** 85/85 (100%)  
**Cross-References:** 71 mappings  
**Best For:** Organizations using Microsoft Defender for Endpoint, EDR validation

### Overview

The MS-DefenderATP module provides deep analysis of Microsoft Defender for Endpoint capabilities, covering EDR functionality, threat and vulnerability management, and advanced protection features that go beyond the standard Defender AV checks in the MS module.

### Check Categories

| Category | Checks | Description |
|----------|--------|-------------|
| **Onboarding** | 9 | Defender for Endpoint onboarding status, Sense service health |
| **EDR Block Mode** | 5 | EDR in block mode configuration and effectiveness |
| **Connectivity** | 8 | Cloud connectivity, telemetry, service URLs |
| **Scanning** | 13 | Advanced scanning capabilities, scan scheduling |
| **Tamper Protection** | 6 | Anti-tampering configuration and status |
| **ASR Details** | 5 | Advanced ASR rules analysis beyond basic MS module |
| **Exclusions** | 7 | Exclusions and exceptions audit (security risk assessment) |
| **AIR** | 6 | Automated Investigation and Response configuration |
| **TVM** | 6 | Threat and Vulnerability Management integration |
| **Custom Indicators** | 4 | Custom indicator (IoC) configuration |
| **Device Control** | 4 | Device control policies and USB restrictions |
| **Network Protection** | 3 | Network protection beyond standard firewall |
| **Web Filtering** | 4 | Web content filtering and category blocking |
| **Advanced Features** | 5 | Advanced ATP features and integrations |

### Key Checks

#### EDR and Onboarding
- Defender for Endpoint onboarding status verification
- Sense service (EDR agent) running and healthy
- EDR in block mode for passive-mode coverage
- Cloud connectivity to Defender for Endpoint service
- Telemetry and diagnostic data configuration

#### Threat and Vulnerability Management
- TVM integration health and feature availability
- Vulnerability assessment scanning status
- Security recommendations tracking
- Software inventory completeness
- Exposure score and risk assessment

#### Advanced Protection
- Automated Investigation and Response (AIR) enabled
- Tamper protection preventing security setting changes
- Custom IoC (Indicators of Compromise) configuration
- Device control policies for removable media
- Web content filtering categories

### Usage

```powershell
# Run Defender ATP module with standard MS module
.\Windows-Security-Audit.ps1 -Modules MS,MS-DefenderATP

# Run standalone for quick EDR health check
.\modules\module-ms-defenderatp.ps1
```

### Notes

- Requires systems enrolled in Microsoft Defender for Endpoint
- Some checks require Defender for Endpoint Plan 2 features
- Results may show "Info" status on systems not onboarded to MDE
- Complements (does not replace) the MS module Defender AV checks