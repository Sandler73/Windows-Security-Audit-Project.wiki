# Usage Guide

Comprehensive guide to using the Windows Security Audit Script for various security assessment scenarios.

## Table of Contents

- [Command-Line Parameters](#command-line-parameters)
- [Module Selection](#module-selection)
- [Output Configuration](#output-configuration)
- [Common Use Cases](#common-use-cases)
- [Interpreting Results](#interpreting-results)
- [Remediation Workflow](#remediation-workflow)
- [Automation and Scheduling](#automation-and-scheduling)
- [Best Practices](#best-practices)

## Command-Line Parameters

### Full Syntax

```powershell
.\Windows-Security-Audit-Script.ps1 
    [-Modules <String[]>]
    [-OutputPath <String>]
    [-OutputFormats <String[]>]
    [-NoConsoleOutput]
    [-Verbose]
    [-Debug]
    [-WhatIf]
```

### Parameter Details

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-Modules` | String[] | All | Modules to execute (Core, STIG, NIST, CIS, NSA, CISA, MS) |
| `-OutputPath` | String | `.\Reports` | Directory for report files |
| `-OutputFormats` | String[] | HTML,JSON,CSV | Report formats to generate |
| `-NoConsoleOutput` | Switch | False | Suppress real-time console output |
| `-Verbose` | Switch | False | Show detailed progress information |
| `-Debug` | Switch | False | Show debug information for troubleshooting |
| `-WhatIf` | Switch | False | Show what would be checked without running |

## Module Selection

### Available Modules

| Module | Framework | Checks | Primary Use Case |
|--------|-----------|--------|------------------|
| **Core** | Essential Windows Security | 40+ | Quick baseline assessment |
| **STIG** | DISA STIGs (CAT I/II/III) | 90+ | DoD/Federal compliance |
| **NIST** | NIST 800-53 Rev 5, CSF | 50+ | FISMA, FedRAMP compliance |
| **CIS** | CIS Benchmarks | 100+ | Industry best practices |
| **NSA** | NSA Cybersecurity Guidance | 60+ | Nation-state threat mitigation |
| **CISA** | CISA Performance Goals | 80+ | Critical infrastructure protection |
| **MS** | Microsoft Security Baselines | 80+ | Microsoft recommendations |

### Module Selection Examples

**Run all modules (comprehensive audit):**
```powershell
.\Windows-Security-Audit-Script.ps1
# OR explicitly:
.\Windows-Security-Audit-Script.ps1 -Modules Core,STIG,NIST,CIS,NSA,CISA,MS
```

**Government/Federal systems:**
```powershell
.\Windows-Security-Audit-Script.ps1 -Modules STIG,NIST,CISA
```

**Enterprise best practices:**
```powershell
.\Windows-Security-Audit-Script.ps1 -Modules CIS,MS
```

**Quick security check:**
```powershell
.\Windows-Security-Audit-Script.ps1 -Modules Core
```

**Critical infrastructure:**
```powershell
.\Windows-Security-Audit-Script.ps1 -Modules CISA,NSA
```

**Multiple specific modules:**
```powershell
.\Windows-Security-Audit-Script.ps1 -Modules STIG,CIS,MS
```

## Output Configuration

### Output Formats

**HTML Report (Interactive, Human-Readable)**
- Best for manual review and reporting
- Color-coded findings with searchable content
- Executive summary dashboard
- Detailed remediation guidance

**JSON Report (Machine-Readable, API-Friendly)**
- Structured data for automation
- SIEM integration
- Ticketing system import
- Custom analysis tools

**CSV Report (Spreadsheet-Compatible)**
- Excel import/analysis
- Remediation tracking
- Dashboard creation
- Trend analysis over time

### Format Selection Examples

**Generate all formats (default):**
```powershell
.\Windows-Security-Audit-Script.ps1
```

**HTML only (management reporting):**
```powershell
.\Windows-Security-Audit-Script.ps1 -OutputFormats HTML
```

**JSON only (automation):**
```powershell
.\Windows-Security-Audit-Script.ps1 -OutputFormats JSON
```

**CSV only (Excel analysis):**
```powershell
.\Windows-Security-Audit-Script.ps1 -OutputFormats CSV
```

**HTML and JSON:**
```powershell
.\Windows-Security-Audit-Script.ps1 -OutputFormats HTML,JSON
```

### Custom Output Directory

**Specify custom output path:**
```powershell
.\Windows-Security-Audit-Script.ps1 -OutputPath "C:\SecurityAudits\$(Get-Date -Format 'yyyy-MM')"
```

**Network share:**
```powershell
.\Windows-Security-Audit-Script.ps1 -OutputPath "\\FileServer\AuditReports\$env:COMPUTERNAME"
```

**Create timestamped folders:**
```powershell
$timestamp = Get-Date -Format "yyyyMMdd"
.\Windows-Security-Audit-Script.ps1 -OutputPath "C:\Audits\$timestamp"
```

## Common Use Cases

### 1. Initial Security Assessment

**Scenario:** New system or never-audited environment

```powershell
# Run comprehensive audit
.\Windows-Security-Audit-Script.ps1

# Review HTML report
# Focus on FAIL status items
# Prioritize CAT I (STIG) findings
```

**Next steps:**
1. Review executive summary for overall posture
2. Filter by "Fail" status in each module
3. Create remediation plan prioritizing critical issues
4. Document baseline for future comparisons

### 2. Compliance Validation

**Scenario:** NIST 800-53 compliance assessment

```powershell
# Run NIST module
.\Windows-Security-Audit-Script.ps1 -Modules NIST -OutputFormats HTML,JSON

# Generate evidence package
$date = Get-Date -Format "yyyy-MM-dd"
Compress-Archive -Path ".\Reports\*" -DestinationPath "NIST_Compliance_$date.zip"
```

**For different frameworks:**
```powershell
# DISA STIG compliance
.\Windows-Security-Audit-Script.ps1 -Modules STIG

# CIS Benchmarks compliance
.\Windows-Security-Audit-Script.ps1 -Modules CIS

# CISA Performance Goals
.\Windows-Security-Audit-Script.ps1 -Modules CISA
```

### 3. Pre-Deployment Validation

**Scenario:** Validate gold image or template before deployment

```powershell
# Run all modules for comprehensive validation
.\Windows-Security-Audit-Script.ps1

# Verify no FAIL status items
$results = Get-Content ".\Reports\SecurityAudit_Report_*.json" | ConvertFrom-Json
$failures = $results.AllResults | Where-Object { $_.Status -eq "Fail" }

if ($failures.Count -eq 0) {
    Write-Host "✓ Gold image passed all security checks" -ForegroundColor Green
} else {
    Write-Host "✗ $($failures.Count) security issues found" -ForegroundColor Red
    $failures | Format-Table Module, Category, Message
}
```

### 4. Continuous Monitoring

**Scenario:** Weekly security posture monitoring

```powershell
# Create scheduled task
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument "-NoProfile -ExecutionPolicy Bypass -File C:\SecurityAudit\Windows-Security-Audit-Script.ps1 -OutputPath C:\AuditReports -OutputFormats HTML,JSON"

$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 2AM

$principal = New-ScheduledTaskPrincipal `
    -UserId "SYSTEM" `
    -LogonType ServiceAccount `
    -RunLevel Highest

Register-ScheduledTask `
    -TaskName "Weekly Security Audit" `
    -Action $action `
    -Trigger $trigger `
    -Principal $principal `
    -Description "Automated security compliance audit"
```

### 5. Remediation Verification

**Scenario:** Verify fixes after remediation

```powershell
# Run audit before remediation (baseline)
.\Windows-Security-Audit-Script.ps1 -OutputPath "C:\Audits\Before"

# Perform remediation actions...

# Run audit after remediation
.\Windows-Security-Audit-Script.ps1 -OutputPath "C:\Audits\After"

# Compare results
$before = Get-Content "C:\Audits\Before\SecurityAudit_Report_*.json" | ConvertFrom-Json
$after = Get-Content "C:\Audits\After\SecurityAudit_Report_*.json" | ConvertFrom-Json

$beforeFail = ($before.AllResults | Where-Object { $_.Status -eq "Fail" }).Count
$afterFail = ($after.AllResults | Where-Object { $_.Status -eq "Fail" }).Count

Write-Host "Failed checks before: $beforeFail"
Write-Host "Failed checks after: $afterFail"
Write-Host "Improvement: $($beforeFail - $afterFail) issues resolved"
```

### 6. Incident Response

**Scenario:** Assess compromised or suspicious system

```powershell
# Quick focused assessment
.\Windows-Security-Audit-Script.ps1 `
    -Modules Core,STIG,NSA `
    -OutputPath "C:\IR\$env:COMPUTERNAME" `
    -Verbose

# Look for:
# - Disabled security features (Defender, Firewall, UAC)
# - Weak authentication settings
# - Logging disabled
# - Unauthorized accounts
# - Suspicious service configurations
```

### 7. SIEM Integration

**Scenario:** Send audit results to SIEM

```powershell
# Generate JSON output only
.\Windows-Security-Audit-Script.ps1 `
    -OutputFormats JSON `
    -NoConsoleOutput `
    -OutputPath "C:\SIEM\Ingest"

# JSON can be ingested by:
# - Splunk (via HTTP Event Collector)
# - ELK Stack (via Filebeat)
# - Microsoft Sentinel (via Log Analytics)
# - QRadar (via Universal REST API)
```

### 8. Multi-System Auditing

**Scenario:** Audit multiple systems and aggregate results

```powershell
# Create audit script for remote execution
$systems = @("Server01", "Server02", "Workstation01")
$results = @()

foreach ($system in $systems) {
    Write-Host "Auditing $system..." -ForegroundColor Cyan
    
    # Copy script to remote system
    $session = New-PSSession -ComputerName $system
    Copy-Item -ToSession $session -Path ".\Windows-Security-Audit-Script.ps1" -Destination "C:\Temp\"
    Copy-Item -ToSession $session -Path ".\Modules" -Destination "C:\Temp\" -Recurse
    
    # Run audit remotely
    Invoke-Command -Session $session -ScriptBlock {
        Set-Location C:\Temp
        .\Windows-Security-Audit-Script.ps1 -OutputFormats JSON
    }
    
    # Retrieve results
    Copy-Item -FromSession $session -Path "C:\Temp\Reports\*.json" -Destination ".\AggregatedReports\$system\"
    
    Remove-PSSession $session
}

Write-Host "All audits complete. Results in .\AggregatedReports\"
```

## Interpreting Results

### Status Levels

| Status | Symbol | Meaning | Priority | Action Required |
|--------|--------|---------|----------|-----------------|
| **Pass** | ✅ | Compliant with security requirement | N/A | None |
| **Fail** | ❌ | Non-compliant, security issue | High | Immediate remediation |
| **Warning** | ⚠️ | Potential issue or best practice deviation | Medium | Review and consider fix |
| **Info** | ℹ️ | Informational, for awareness | Low | Note for reference |
| **Error** | 🔴 | Check could not complete | Variable | Investigate cause |

### STIG Severity Categories

| Category | Severity | Risk | Examples |
|----------|----------|------|----------|
| **CAT I** | High | System is vulnerable to immediate attack | Guest account enabled, UAC disabled, Firewall off |
| **CAT II** | Medium | Configuration weakness that could be exploited | Weak password policy, logging disabled, SMBv1 enabled |
| **CAT III** | Low | Configuration that slightly increases risk | Aesthetic settings, non-critical features |

### HTML Report Sections

**Executive Summary:**
- Overall compliance percentage
- Total checks run vs. passed
- Module-by-module statistics
- Trend indicators (if historical data available)

**Module Results:**
- Organized by framework (STIG, NIST, CIS, etc.)
- Color-coded status indicators
- Expandable detail sections
- Remediation commands

**System Information:**
- Computer name and domain
- Windows version and build
- Last boot time
- Audit timestamp

### Reading the JSON Output

```json
{
  "AuditDate": "2024-12-25T14:30:22",
  "ComputerName": "WORKSTATION01",
  "SystemInfo": { ... },
  "AllResults": [
    {
      "Module": "STIG",
      "Category": "STIG - V-220929 (CAT I)",
      "Status": "Fail",
      "Message": "Guest account is ENABLED",
      "Details": "STIG CAT I: Guest account must be disabled...",
      "Remediation": "Disable-LocalUser -Name Guest",
      "Timestamp": "2024-12-25 14:30:25"
    }
  ],
  "Summary": {
    "TotalChecks": 550,
    "PassedChecks": 487,
    "FailedChecks": 34
  }
}
```

## Remediation Workflow

### 1. Prioritize Findings

```
High Priority (Fix Immediately):
  1. CAT I STIG findings
  2. FAIL status items in critical areas:
     - Firewall disabled
     - Antivirus disabled
     - UAC disabled
     - Guest account enabled
     - SMBv1 enabled

Medium Priority (Fix Soon):
  1. CAT II STIG findings  
  2. FAIL status in authentication/audit areas
  3. WARNING status in critical areas

Low Priority (Address Over Time):
  1. CAT III STIG findings
  2. WARNING status in non-critical areas
  3. INFO items for future planning
```

### 2. Execute Remediation

Most findings include PowerShell remediation commands:

```powershell
# Example: Disable Guest account (CAT I finding)
Disable-LocalUser -Name Guest

# Example: Enable Windows Firewall
Set-NetFirewallProfile -Name Domain,Private,Public -Enabled True

# Example: Require SMB signing
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
```

For Group Policy remediation:
1. Note the GPO path provided in Details
2. Open `gpedit.msc` (or GPMC for domain)
3. Navigate to specified path
4. Configure as recommended

### 3. Verify Fixes

```powershell
# Re-run audit on specific module
.\Windows-Security-Audit-Script.ps1 -Modules STIG

# Check if specific finding is resolved
$results = Get-Content ".\Reports\SecurityAudit_Report_*.json" | ConvertFrom-Json
$guestCheck = $results.AllResults | Where-Object { $_.Category -like "*V-220929*" }
$guestCheck.Status  # Should now be "Pass"
```

### 4. Document Changes

Create remediation log:
```powershell
$remediationLog = @"
Date: $(Get-Date)
System: $env:COMPUTERNAME
Finding: V-220929 - Guest account enabled
Action Taken: Disabled-LocalUser -Name Guest
Verified: $(Get-Date)
Result: PASS
"@

Add-Content -Path "C:\AuditReports\RemediationLog.txt" -Value $remediationLog
```

## Automation and Scheduling

### Task Scheduler (GUI Method)

1. Open Task Scheduler (`taskschd.msc`)
2. Create Basic Task
3. Name: "Security Audit"
4. Trigger: Weekly (Monday, 2:00 AM)
5. Action: Start a program
   - Program: `PowerShell.exe`
   - Arguments: `-NoProfile -ExecutionPolicy Bypass -File "C:\SecurityAudit\Windows-Security-Audit-Script.ps1"`
6. Run with highest privileges

### Task Scheduler (PowerShell Method)

```powershell
# Weekly audit
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument '-NoProfile -ExecutionPolicy Bypass -File "C:\SecurityAudit\Windows-Security-Audit-Script.ps1" -OutputFormats HTML,JSON'

$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 2AM

$principal = New-ScheduledTaskPrincipal `
    -UserId "SYSTEM" `
    -RunLevel Highest

$settings = New-ScheduledTaskSettingsSet `
    -AllowStartIfOnBatteries `
    -DontStopIfGoingOnBatteries `
    -StartWhenAvailable

Register-ScheduledTask `
    -TaskName "Weekly Security Audit" `
    -Action $action `
    -Trigger $trigger `
    -Principal $principal `
    -Settings $settings
```

### Email Notifications

```powershell
# Run audit and email results
.\Windows-Security-Audit-Script.ps1

$reportPath = Get-ChildItem ".\Reports\SecurityAudit_Report_*.html" | Select-Object -First 1

Send-MailMessage `
    -To "security-team@company.com" `
    -From "security-audit@company.com" `
    -Subject "Security Audit - $env:COMPUTERNAME" `
    -Body "See attached security audit report" `
    -Attachments $reportPath.FullName `
    -SmtpServer "smtp.company.com"
```

## Best Practices

### 1. Regular Auditing
- **Weekly**: Critical production systems
- **Monthly**: Standard workstations and servers
- **Quarterly**: Low-risk systems
- **After changes**: System updates, configuration changes

### 2. Baseline and Track
```powershell
# Establish baseline
.\Windows-Security-Audit-Script.ps1 -OutputPath "C:\Baseline\$(Get-Date -Format 'yyyy-MM-dd')"

# Monthly comparisons
# Track trends: Are we improving or degrading?
```

### 3. Integrate with Change Management
- Audit before and after changes
- Include audit results in change records
- Require passing audit for production promotion

### 4. Secure Audit Reports
- Reports contain sensitive system information
- Store in secured location with access controls
- Consider encrypting reports:
  ```powershell
  Protect-CmsMessage -To "CN=SecurityTeam" -Path ".\Reports\*.html" -OutFile ".\Reports\Encrypted.cms"
  ```

### 5. Review with Security Team
- Don't rely solely on automated results
- Review findings with qualified personnel
- Consider context and business requirements
- Some "failures" may be acceptable risks

### 6. Test Remediation
- Never remediate directly in production
- Test fixes in dev/test environment first
- Verify no adverse impacts
- Document rollback procedures

### 7. Keep Script Updated
- Check GitHub for updates regularly
- Review changelog for new checks
- Test updates in non-production first
- Contribute improvements back to project

---

**Next Steps:**
- 📖 [Framework Reference](Framework-Reference) - Understand security frameworks in detail
- 🛠️ [Troubleshooting](Troubleshooting) - Solve common issues
- 📚 [Module Documentation](Module-Documentation) - Deep dive into specific modules