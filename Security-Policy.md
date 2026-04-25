# Security Policy

This page covers security considerations, vulnerability reporting, and the security guarantees of the Windows Security Audit Project. It mirrors the canonical [SECURITY.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/docs/project/SECURITY.md).

**Version:** 6.1.2
**Last Updated:** 2026-04-25

## Table of Contents

1. [Our Commitment](#our-commitment)
2. [Supported Versions](#supported-versions)
3. [Security Considerations for Users](#security-considerations-for-users)
4. [Reporting a Vulnerability](#reporting-a-vulnerability)
5. [Disclosure Process](#disclosure-process)
6. [Security Architecture](#security-architecture)
7. [Known Security Limitations](#known-security-limitations)
8. [Compliance and Standards](#compliance-and-standards)

---

## Our Commitment

The security of the Windows Security Audit Project and the systems it runs on is the top priority. The maintainers take all security vulnerabilities seriously and are committed to responsible disclosure and timely remediation.

This project's design principles directly support security:

- **Zero external runtime dependencies** — no supply-chain risk from third-party packages
- **Read-only by default** — system changes require explicit opt-in
- **Multiple safety gates** — auto-remediation requires `YES` confirmation
- **Rollback support** — every remediation can generate inverse-operations script
- **Comprehensive audit logging** — all actions logged to file
- **Open source** — full code transparency for inspection

---

## Supported Versions

| Version | Supported | Notes |
|---------|-----------|-------|
| 6.1.x | ✅ Yes | Current release, actively maintained |
| 6.0.x | ✅ Yes | Maintained for security fixes only |
| 5.x | ❌ No | Upgrade strongly recommended |
| < 5.0 | ❌ No | No longer supported |

We recommend always using the latest release version for the most up-to-date security features and protections.

---

## Security Considerations for Users

### Before Running the Script

**Verify Source:**
- Only download from the official GitHub repository: https://github.com/Sandler73/Windows-Security-Audit-Project
- Verify file integrity using checksums (provided in each release)
- Review the code before execution (open source for transparency)

**Understand What It Does:**

- **Audit mode (default):** Script is **read-only** when run without remediation switches. It queries system configuration but makes no changes.
- **Remediation modes:** When any of `-RemediateIssues`, `-RemediateIssues_Fail`, `-RemediateIssues_Warning`, `-RemediateIssues_Info`, `-AutoRemediate`, or `-RemediationBundle` are specified, the script **modifies system configuration** (registry, services, audit policy, firewall). Always test in non-production first.
- **Auto-remediation requires explicit `YES` confirmation** before any changes are applied; pre-confirmation impact analysis displays reboot/logoff/service/network/destructive impact summary.
- **Rollback support:** When `-RollbackPath <path>` is specified, an inverse-script is generated alongside auto-remediation for reversal.
- Accesses system configuration and security settings (registry, services, audit policy, WMI/CIM, certificates, etc.)
- Generates reports containing sensitive system information
- Requires administrator privileges for comprehensive checks
- All remediations are logged to the audit log file

**Test First:**
- Run in test/dev environment before production
- Verify behavior matches expectations
- Review generated reports for sensitive information

### When Running the Script

**Execution Environment:**
- Run only on systems you have authorization to audit
- Use latest PowerShell version (5.1+ or 7.x)
- Execute from trusted location on disk
- Do not run from network shares or untrusted sources

**Privilege Management:**
- Use admin account only when necessary
- Consider using managed service accounts for scheduled runs
- Audit script execution in your environment
- Follow principle of least privilege

### Handling Reports

**Reports Contain Sensitive Information:**

- System configuration details
- Security settings and weaknesses (Fail-status findings expose exploitable configuration gaps)
- User account information (local users, group memberships, last logon dates)
- Network configuration (IP addresses, listening ports, firewall state)
- Installed software inventory
- Service inventory and startup configuration
- Registry contents (security-relevant keys)

**Secure Report Storage:**

- Store in protected directory with appropriate ACLs
- Limit access to security team members only
- Encrypt reports if transmitting via email
- Do not commit reports to version control
- Implement retention policy and secure deletion

**Report Transmission:**

```powershell
# Example: Encrypt before sending
Protect-CmsMessage -To "CN=SecurityTeam" -Path ".\Reports\*.html" -OutFile ".\Reports\Encrypted.cms"
```

---

## Reporting a Vulnerability

We appreciate responsible disclosure of security vulnerabilities. If you discover a security issue, please report it privately.

### What to Report

Please report any issues that could:

- Allow unauthorized access to systems
- Cause data leakage or exposure
- Enable privilege escalation
- Bypass security controls in the script's safety gates
- Cause denial of service
- Execute arbitrary code
- Result in incorrect compliance assessment (false negatives that mask real findings)
- Permit injection of malicious remediation commands

### What NOT to Report Publicly

Please do not open public GitHub issues for:

- Security vulnerabilities (use private disclosure)
- Theoretical issues without proof of concept
- Issues in dependencies (this project has zero runtime dependencies; report to your environment's PowerShell/Windows OS maintainer)
- Social engineering attempts

### How to Report

**Preferred:** Use [GitHub Private Vulnerability Reporting](https://github.com/Sandler73/Windows-Security-Audit-Project/security/advisories/new) on the repository's Security tab.

**Alternative:** Open a GitHub issue with the label `security` and minimal public-facing details, then provide reproduction steps via private channel.

### Information to Include

When reporting, please provide:

- **Description** of the vulnerability
- **Affected version(s)** (script version, PowerShell version, Windows version)
- **Reproduction steps** (the more detail, the faster we can verify)
- **Impact assessment** (what an attacker could do)
- **Proposed mitigation** (if you have suggestions)
- **Your contact information** (for follow-up questions and disclosure credit)

---

## Disclosure Process

Our typical timeline:

| Phase | Target Time |
|-------|-------------|
| Initial acknowledgment | 48 hours |
| Triage and severity assessment | 7 days |
| Fix development | Severity-dependent (1-30 days) |
| Patch release | After fix verified |
| Public disclosure | Coordinated with reporter; typically 30-90 days post-fix |

**Severity Guidelines (CVSS-aligned):**

| Severity | Examples | Target Fix Window |
|----------|----------|-------------------|
| **Critical** | Arbitrary code execution, privilege escalation | 1-7 days |
| **High** | Information disclosure of credentials, audit log tampering | 7-14 days |
| **Medium** | Bypass of safety gates, false-negative compliance findings | 14-30 days |
| **Low** | Configuration leakage, denial of service requiring local admin | 30+ days |

We will keep you informed of progress throughout.

---

## Security Architecture

### Read-Only Audit by Default

The script's primary mode is **read-only**. Without remediation switches, no system state is modified. All checks query existing configuration through:

- `Get-CimInstance` / `Get-WmiObject` for WMI queries
- `Get-ItemProperty` for registry reads (never `Set-ItemProperty` in audit mode)
- `Get-Service` for service queries (never `Set-Service` in audit mode)
- `auditpol /get` for audit policy queries (read sub-command)
- `secedit /export` for security policy queries (read-only operation)
- `net accounts` (no parameters; query mode)
- `Get-LocalUser`, `Get-LocalGroupMember` for account queries

### Defense-in-Depth Remediation Gates

When remediation is enabled, the script applies multiple safety layers:

1. **Mode opt-in required** — at least one of `-RemediateIssues`, `-RemediateIssues_Fail`, `-RemediateIssues_Warning`, `-RemediateIssues_Info`, or `-RemediationBundle` must be present
2. **Pre-execution impact summary** — reboot, logoff, service-restart, network, and destructive-action counts are displayed
3. **Mandatory `YES` confirmation** — auto-remediation cannot proceed without explicit user confirmation
4. **Per-item prompting** in interactive mode — every remediation is reviewed individually
5. **Rollback script generation** — `-RollbackPath` captures pre-state before any modifications
6. **Logging** — every action is recorded with timestamp, severity, target, and result

### Zero External Dependencies

The framework runs on pure PowerShell standard library. No external HTTP requests are made at runtime. No third-party PowerShell modules are imported. This eliminates supply-chain risk inherent to package-manager-dependent tools.

### Threat Model

The framework's threat model assumes:

- **Trusted operator** — the user invoking the script is authorized to audit/remediate the target system
- **Untrusted target** — the system being audited may have compromised configuration (this is what the audit detects)
- **Trusted host PowerShell** — the host PowerShell environment is not adversarial
- **Trusted disk** — the script files have not been tampered with (verify checksums)
- **Authenticated session** — the user has authenticated to the system (Windows logon)

---

## Known Security Limitations

### Scope Limitations

The script focuses on Windows configuration security. It does NOT:

- Detect malware or active intrusions (use AV/EDR for this)
- Perform network penetration testing
- Validate cryptographic implementations
- Audit application-level security
- Replace traditional vulnerability scanners
- Perform CVE-by-CVE exploitation testing
- Assess physical security controls
- Audit cloud-only configuration (the framework runs on the Windows endpoint, not cloud APIs)

### Detection Limitations

- **False negatives**: A passing check does not guarantee absence of a vulnerability — only that the specific configuration item under test is set as expected. Use multiple frameworks via `-Modules All` to maximize coverage.
- **False positives**: Some checks may flag findings that are mitigated by compensating controls in your environment. The `-ShowCompensatingControls` switch helps identify these.
- **Environmental context**: Some findings have different severity in different environments (e.g., a domain controller vs. a workstation). The `-ShowRiskPriority` switch incorporates exposure context.
- **Snapshot in time**: A clean audit at one moment doesn't guarantee continued compliance. Schedule regular re-audits and use `-Baseline` for drift detection.

### Privilege Requirements

- Many checks require administrator privileges for accurate results
- Standard user execution will produce many `Status=Error` results due to access denials
- Some checks (e.g., reading SACL audit settings, accessing protected SIDs) require specific privileges beyond plain administrator

### Supply Chain Considerations

- **Verify checksums** of downloaded releases against published values
- **Review release notes** for any newly added remediation actions before deploying
- **Test in non-production** environments before applying to production
- **Limit `-AutoRemediate` use** to known-stable remediation bundles in your specific environment

---

## Compliance and Standards

This project follows industry security best practices:

- **OWASP Secure Coding Practices** — input validation, error handling, least privilege
- **CWE/SANS Top 25** — defense against common weakness enumeration
- **NIST SP 800-53 controls** for software development:
  - SA-11 Developer Security Testing
  - SA-15 Development Process, Standards, and Tools
  - SI-10 Information Input Validation
  - SI-11 Error Handling
- **CIS Controls** for software:
  - CIS Control 16: Application Software Security
- **NIST SSDF (SP 800-218)** Secure Software Development Framework alignment

The shared library and modules are themselves periodically audited using the same techniques the framework applies to Windows systems.

---

## Security Updates

To stay informed about security updates:

- Watch the GitHub repository for security advisories
- Subscribe to release notifications
- Check the [Changelog](Changelog) regularly
- Review the [SECURITY.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/docs/project/SECURITY.md) file for the latest published policy

---

## Acknowledgments

We thank the security research community for responsible disclosure and contributions to making this project more secure. Researchers who report verified vulnerabilities will be credited in the [Changelog](Changelog) (with permission).

---

**Canonical security policy:** [docs/project/SECURITY.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/docs/project/SECURITY.md)
