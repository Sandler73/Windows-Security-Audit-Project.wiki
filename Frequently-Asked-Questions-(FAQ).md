# Frequently Asked Questions (FAQ)

Common questions and answers about the Windows Security Audit Script.

## Table of Contents

- [General Questions](#general-questions)
- [Installation and Setup](#installation-and-setup)
- [Running the Script](#running-the-script)
- [Understanding Results](#understanding-results)
- [Remediation](#remediation)
- [Integration and Automation](#integration-and-automation)
- [Troubleshooting](#troubleshooting)
- [Security and Privacy](#security-and-privacy)
- [Compliance and Frameworks](#compliance-and-frameworks)

---

## General Questions

### What is this tool?

The Windows Security Audit Script is a PowerShell-based security compliance auditing tool that evaluates Windows configurations against 7 major security frameworks (DISA STIG, NIST 800-53, CIS Benchmarks, NSA guidance, CISA Performance Goals, Microsoft Baselines, and core security essentials). It performs 550+ automated checks and generates reports in HTML, JSON, and CSV formats.

### Is this tool free to use?

Yes, this is an open-source project released under the MIT License. It's completely free for personal, commercial, and government use.

### Does this tool make any changes to my system?

**No.** The script is strictly **read-only**. It only checks configurations and generates reports. It does not:
- Modify registry settings
- Change Group Policy
- Enable/disable features
- Install/uninstall software
- Alter security settings

The script provides remediation commands in reports, but you must execute them manually.

### How long does an audit take?

**Typical execution times:**
- Core module only: ~30 seconds
- Single framework module: 1-2 minutes
- All modules (550+ checks): 2-5 minutes

Factors affecting speed:
- System performance
- Number of modules selected
- Event log sizes
- Network connectivity (for some checks)

### Can I run this on production systems?

**Yes**, but with considerations:
- ✅ Read-only operation is safe
- ✅ Low CPU/memory impact (typically < 10% CPU)
- ✅ No service interruptions
- ⚠️ May generate audit logs (expected behavior)
- ⚠️ Some checks may briefly access sensitive info (credentials policies, etc.)
- ⚠️ Test in dev/test first as best practice

---

## Installation and Setup

### What are the system requirements?

**Minimum:**
- Windows 10 or Windows Server 2016
- PowerShell 5.1
- 50 MB free disk space
- Administrator privileges (for most checks)

**Recommended:**
- Windows 10/11 or Server 2019/2022
- PowerShell 7.x
- 200 MB free disk space

### Do I need to install anything?

**No external dependencies required.** The script uses:
- Built-in PowerShell cmdlets
- Native Windows APIs
- Standard registry access
- WMI/CIM queries

No third-party modules, libraries, or tools needed.

### Why does the script require administrator privileges?

Many security configurations can only be read with administrator rights:
- BitLocker status
- Audit policies
- Event log configurations
- Windows Defender settings
- Service configurations
- Some registry paths

You can run without admin, but some checks will return "Error" status.

### How do I update the script to the latest version?

```powershell
# If using Git
cd Windows-Security-Audit-Script
git pull origin main

# If downloaded manually
# Download latest release from GitHub
# Extract and replace files
```

Check [CHANGELOG.md](../../CHANGELOG.md) for version history and changes.

---

## Running the Script

### How do I run all checks?

```powershell
# Navigate to script directory
cd C:\Path\To\Windows-Security-Audit-Script

# Run with defaults (all modules, all output formats)
.\Windows-Security-Audit-Script.ps1
```

### How do I run specific modules only?

```powershell
# Single module
.\Windows-Security-Audit-Script.ps1 -Modules STIG

# Multiple modules
.\Windows-Security-Audit-Script.ps1 -Modules STIG,NIST,CIS

# All except one (run all minus MS)
.\Windows-Security-Audit-Script.ps1 -Modules Core,STIG,NIST,CIS,NSA,CISA
```

### Can I run this on multiple computers at once?

**Yes, using PowerShell remoting:**

```powershell
# Single remote system
Invoke-Command -ComputerName SERVER01 -ScriptBlock {
    C:\SecurityAudit\Windows-Security-Audit-Script.ps1
}

# Multiple systems
$computers = @("SERVER01", "SERVER02", "WORKSTATION01")
Invoke-Command -ComputerName $computers -ScriptBlock {
    C:\SecurityAudit\Windows-Security-Audit-Script.ps1
}
```

See [Usage Guide](Usage-Guide#multi-system-auditing) for detailed examples.

### Can I schedule this to run automatically?

**Yes, using Task Scheduler:**

```powershell
# Create scheduled task (weekly on Mondays at 2 AM)
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument "-NoProfile -ExecutionPolicy Bypass -File C:\SecurityAudit\Windows-Security-Audit-Script.ps1"

$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 2AM

$principal = New-ScheduledTaskPrincipal `
    -UserId "SYSTEM" `
    -LogonType ServiceAccount `
    -RunLevel Highest

Register-ScheduledTask `
    -TaskName "Weekly Security Audit" `
    -Action $action `
    -Trigger $trigger `
    -Principal $principal
```

### Can I run this without console output?

```powershell
# Silent mode (no console output)
.\Windows-Security-Audit-Script.ps1 -NoConsoleOutput

# Useful for scheduled tasks and automation
```

---

## Understanding Results

### What do the different status levels mean?

| Status | Meaning | Action Required |
|--------|---------|-----------------|
| **Pass** | Configuration meets requirement | None - compliant |
| **Fail** | Security issue detected | Remediate immediately |
| **Warning** | Potential issue or best practice deviation | Review and consider fixing |
| **Info** | Informational, for awareness | Note for future reference |
| **Error** | Check could not complete | Investigate why check failed |

### What is a CAT I/II/III finding?

These are STIG severity categories:

- **CAT I (High)**: Critical vulnerabilities that provide immediate unauthorized access or control. Examples: Guest account enabled, UAC disabled, Firewall off.
- **CAT II (Medium)**: Vulnerabilities that could provide significant unauthorized access. Examples: Weak passwords, inadequate logging.
- **CAT III (Low)**: Vulnerabilities that degrade security posture. Examples: Non-critical configuration items.

**Priority:** Fix CAT I first, then CAT II, then CAT III.

### Why are there "Error" status results?

Common reasons:
- **Feature not available** - BitLocker on Windows 10 Home
- **Service not running** - Third-party AV instead of Defender
- **Insufficient permissions** - Not running as administrator
- **System state** - Service disabled by policy

**Note:** Errors don't necessarily indicate security problems, just that the check couldn't complete.

### Should I fix all "Warning" items?

**Not necessarily.** Warnings indicate:
- Potential issues to review
- Deviations from strict best practices
- Configuration that may be acceptable in your environment

**Evaluate each warning** based on your risk tolerance and requirements.

### What compliance percentage should I aim for?

**General guidance:**
- **< 70%**: Significant security gaps, prioritize remediation
- **70-85%**: Acceptable baseline, room for improvement
- **85-95%**: Good security posture
- **> 95%**: Excellent security posture

**Remember:** Some "failures" may be acceptable based on your environment and risk acceptance.

---

## Remediation

### How do I fix failed checks?

Each failure includes remediation guidance:

**Example:**
```
Category: STIG - V-220929 (CAT I)
Message: Guest account is ENABLED
Remediation: Disable-LocalUser -Name Guest
```

**Steps:**
1. Review the finding
2. Understand the impact of the fix
3. Test the remediation in dev/test first
4. Execute the remediation command
5. Re-run audit to verify fix

### Are the remediation commands safe to run?

**Generally yes**, but always:
- ✅ Read and understand what the command does
- ✅ Test in non-production first
- ✅ Have rollback plan
- ✅ Document changes
- ⚠️ Some changes require reboot
- ⚠️ Some may impact functionality

**Never blindly copy-paste commands without understanding them.**

### Can the script fix issues automatically?

**No.** Auto-remediation is intentionally not included because:
- Changes should be reviewed and approved
- Some fixes may impact functionality
- Environment-specific considerations exist
- Compliance ≠ always applying every fix

However, you can create your own remediation scripts using the provided commands.

### What if a fix breaks something?

**Prevention:**
1. Take System Restore point before changes
2. Test in non-production first
3. Document what you're changing
4. Make changes one at a time
5. Verify functionality after each change

**Rollback:**
```powershell
# If you created a restore point
Get-ComputerRestorePoint
Restore-Computer -RestorePoint X

# If you documented registry changes
Set-ItemProperty -Path "HKLM:\..." -Name "..." -Value OriginalValue
```

### How do I track remediation progress?

**Method 1: Baseline Comparison**
```powershell
# Run audit before remediation
.\Windows-Security-Audit-Script.ps1 -OutputPath ".\Before"

# Perform remediation

# Run audit after remediation
.\Windows-Security-Audit-Script.ps1 -OutputPath ".\After"

# Compare CSV files in Excel
```

**Method 2: Use CSV for Tracking**
1. Export failures to CSV
2. Add columns: "Assigned", "Status", "Due Date"
3. Track remediation progress
4. Re-audit periodically

---

## Integration and Automation

### Can I integrate this with my SIEM?

**Yes.** Use the JSON output:

**Splunk:**
```conf
[monitor://C:\SecurityAudit\Reports\*.json]
sourcetype = windows:security:audit
index = security
```

**ELK Stack:**
Configure Filebeat to watch the Reports directory.

**Microsoft Sentinel:**
Use Log Analytics agent or custom connector.

### Can I create tickets from audit results?

**Yes.** Parse the JSON output:

```powershell
$report = Get-Content ".\Reports\*.json" | ConvertFrom-Json
$failures = $report.AllResults | Where-Object { $_.Status -eq "Fail" }

foreach ($fail in $failures) {
    # Create ticket in your system
    New-ServiceNowIncident -Title $fail.Message -Description $fail.Details
}
```

### Can I send email reports automatically?

**Yes:**

```powershell
# Run audit
.\Windows-Security-Audit-Script.ps1

# Get latest HTML report
$report = Get-ChildItem ".\Reports\*.html" | Sort-Object LastWriteTime -Descending | Select-Object -First 1

# Send email
Send-MailMessage `
    -To "security-team@company.com" `
    -From "audit@company.com" `
    -Subject "Security Audit - $env:COMPUTERNAME" `
    -Body "See attached audit report" `
    -Attachments $report.FullName `
    -SmtpServer "smtp.company.com"
```

### Can I use this in CI/CD pipelines?

**Yes:**

```yaml
# Azure DevOps example
steps:
- task: PowerShell@2
  inputs:
    targetType: 'filePath'
    filePath: 'Windows-Security-Audit-Script.ps1'
    arguments: '-OutputFormats JSON -NoConsoleOutput'
    
- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: '$(Build.SourcesDirectory)\Reports'
    ArtifactName: 'SecurityAudit'
```

---

## Troubleshooting

### "Script cannot be loaded because running scripts is disabled"

**Solution:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

See [Troubleshooting Guide](Troubleshooting#execution-issues) for details.

### "Module not found" error

**Solutions:**
1. Verify you're in the correct directory
2. Check `Modules` folder exists
3. Verify module files are present

```powershell
# Check
Test-Path ".\Modules\Module-STIG.ps1"
Get-ChildItem ".\Modules\"
```

### Script takes longer than 10 minutes

**Normal duration:** 2-5 minutes for all modules

**If excessive:**
- Check Windows Update service isn't hung
- Event logs may be very large (>2 GB)
- Network timeouts on domain checks
- Try running single modules to isolate

### Many checks return "Error" status

**Common causes:**
- Not running as administrator
- Feature not available (BitLocker on Home edition)
- Third-party software (alternative AV instead of Defender)

**Review error messages** to determine if these are expected for your environment.

### HTML report won't open or looks broken

**Solutions:**
1. Open with specific browser: `Start-Process chrome.exe report.html`
2. Copy to different location (may be browser security)
3. Check file isn't corrupted (should be 200-500 KB)

---

## Security and Privacy

### Is it safe to run this script from the internet?

**Always review scripts before running:**
1. Download from official GitHub repository only
2. Review code (it's open source!)
3. Check file hashes match official release
4. Scan with antivirus
5. Test in isolated environment first

**Never:**
- Run scripts from untrusted sources
- Execute without reviewing
- Disable antivirus to run scripts

### Does this script collect or transmit data?

**No.** The script:
- ✅ Only accesses local system data
- ✅ Generates reports locally
- ✅ Does not connect to external servers
- ✅ Does not send data anywhere
- ✅ Does not use analytics or telemetry

### Are the reports sensitive?

**Yes.** Reports contain:
- System configuration details
- Security settings
- Installed software
- User account information
- Network configuration

**Secure your reports:**
- Store in protected location
- Limit access to security team
- Encrypt if sending via email
- Don't commit to public repositories

### Can I use this on classified systems?

**Maybe.** Considerations:
- Script is unclassified and open source
- Read-only operation
- No external communications
- Check with your security office
- May require air-gap testing/approval

---

## Compliance and Frameworks

### Which frameworks should I use for my organization?

**Depends on your requirements:**

- **Federal agencies**: NIST, STIG, CISA (required)
- **DoD/Contractors**: STIG (required), NIST
- **Critical infrastructure**: CISA, NSA, NIST
- **General enterprise**: CIS, MS (best practices)
- **High-security**: All frameworks

### Do I need to pass all checks to be compliant?

**No.** Compliance considerations:
- Some checks may not apply to your environment
- Risk-based approach allows exceptions
- Compensating controls may be acceptable
- Document rationale for deviations

**Compliance = Meeting requirements, not necessarily 100% pass rate**

### Can this replace a formal compliance audit?

**No.** This tool:
- ✅ Identifies technical configuration issues
- ✅ Provides compliance evidence
- ✅ Supports audit preparation
- ❌ Does not replace human auditor judgment
- ❌ Does not assess process/procedures
- ❌ Does not provide certification

Use this as part of your compliance program, not as a replacement for formal audits.

### Are these the official framework checklists?

**No.** This tool:
- Implements many (not all) framework requirements
- Focuses on Windows configuration checks
- Provides substantial coverage
- Should not be considered exhaustive

For official compliance, reference:
- Official STIG checklists from DISA
- CIS-CAT tool for CIS Benchmarks
- Framework documentation directly

### What if my framework isn't included?

**Options:**
1. Use similar framework (CIS covers most best practices)
2. Request feature [GitHub Issues](https://github.com/Sandler73/Windows-Security-Audit-Script/issues)
3. Contribute your own module ([Development Guide](https://github.com/Sandler73/Windows-Security-Audit-Script/wiki/Development-Guide/Development-Guide))

---

## Still Have Questions?

- **GitHub Discussions**: https://github.com/Sandler73/Windows-Security-Audit-Script/discussions
- **GitHub Issues**: https://github.com/Sandler73/Windows-Security-Audit-Script/issues
- **Documentation**: https://github.com/Sandler73/Windows-Security-Audit-Script/wiki

---

**Can't find your question?** [Open a discussion on GitHub](https://github.com/Sandler73/Windows-Security-Audit-Script/discussions/new)