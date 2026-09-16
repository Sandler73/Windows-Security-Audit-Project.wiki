# Frequently Asked Questions (FAQ)

Common questions and answers about the Windows Security Audit Project.

## Table of Contents

- [General Questions](#general-questions)
- [Installation and Setup](#installation-and-setup)
- [Running the Script](#running-the-script)
- [Understanding Results](#understanding-results)
- [Remediation](#remediation)
- [Reports and Exports](#reports-and-exports)
- [Integration and Automation](#integration-and-automation)
- [Troubleshooting](#troubleshooting)
- [Security and Privacy](#security-and-privacy)
- [Compliance and Frameworks](#compliance-and-frameworks)

---

## General Questions

### What is this tool?

The Windows Security Audit Project is a PowerShell-based security compliance auditing tool that evaluates Windows configurations against 16 major security frameworks (DISA STIG, NIST 800-53, CIS Benchmarks, NSA, CISA, Microsoft Baselines, Microsoft Defender ATP, Core, ACSC Essential Eight, CMMC, ENISA, GDPR, HIPAA, ISO 27001, PCI DSS, and SOC 2). It performs 4,065 automated checks and generates interactive reports in HTML, JSON, CSV, and XML formats.

**Key Features :**
- ✅ 4,065 automated security checks across 16 frameworks
- ✅ Interactive HTML reports with dark mode and live filtering
- ✅ Advanced remediation system (interactive, automatic, and targeted)
- ✅ Multiple export formats (HTML, JSON, CSV, XML, TXT)
- ✅ Result validation and normalization
- ✅ SIEM-ready XML output
- ✅ Remediation logging and tracking

### Is this tool free to use?

Yes, this is an open-source project released under the MIT License. It's completely free for personal, commercial, and government use.

### Does this tool make any changes to my system?

**By default, no.** The script is strictly **read-only** unless you explicitly use remediation features. It only checks configurations and generates reports.

**With v6.1.x remediation features:**
- ❌ Does NOT auto-remediate by default
- ✅ Requires explicit `-RemediateIssues` or `-AutoRemediate` flags
- ✅ Interactive mode prompts for each fix
- ✅ Auto mode requires double confirmation
- ✅ All remediation actions are logged
- ✅ You control which issues to fix

**Without remediation flags, it does not:**
- Modify registry settings
- Change Group Policy
- Enable/disable features
- Install/uninstall software
- Alter security settings

### How long does an audit take?

**Typical execution times (v6.7.0):**
- Core module only: ~20-35 seconds
- Single small module (e.g., cmmc, soc2): ~15-25 seconds
- Single large module (e.g., nist, ms): ~30-75 seconds
- All 16 modules sequential: ~75-150 seconds
- All 16 modules with `-Parallel -Workers 8`: ~60-90 seconds

Factors affecting speed:
- System performance (CPU cores, disk speed)
- Number of modules selected (16 modules total = 4,065 checks)
- Event log sizes
- Whether parallel execution is enabled (`-Parallel`)
- Whether shared cache is warmed (default ON)

The shared data cache typically delivers ~3.3× speedup over uncached execution. Use `-ShowProfile` to see per-module timing breakdown.

### Can I run this on production systems?

**Yes**, but with considerations:
- ✅ Read-only operation is safe (without remediation flags)
- ✅ Low CPU/memory impact (typically < 10% CPU)
- ✅ No service interruptions
- ⚠️ May generate audit logs (expected behavior)
- ⚠️ Some checks briefly access sensitive info (credential policies, etc.)
- ⚠️ Test remediation in dev/test first
- ⚠️ Always review changes before applying

### What's new in the current release?

The current release (v6.7.0) provides coverage with **4,065 security checks** across **16 compliance modules**. Key capabilities introduced over the v6.x release lineage:

**Severity Classification (since v6.0):**
- Every check includes a Severity field (Critical, High, Medium, Low, Informational)
- Severity maps to framework-native risk levels (e.g., STIG CAT I → Critical/High)
- Summary banners display severity distribution for failed checks

**Cross-Framework Correlation (since v6.0):**
- Cross-reference mappings linking checks to equivalent controls across all 16 frameworks
- Enables multi-framework compliance scoring from a single audit run
- `CrossReferences` field in every result object

**Microsoft Defender for Endpoint module (154 checks as of v6.7.0):**
- EDR onboarding, Sense service health, block mode
- Threat and Vulnerability Management (TVM)
- Automated Investigation and Response (AIR)
- Tamper protection, custom indicators, device control
- All 15 ASR rule GUIDs individually checked

**Architecture (since v6.0):**
- Cache-aware registry helpers for performance optimization
- Standalone module execution (run any module without the orchestrator)
- 9-field result objects (Module, Category, Status, Severity, Message, Details, Remediation, CrossReferences, Timestamp)
- Enhanced Add-Result function with ValidateSet parameters
- All `$null` comparisons corrected to left-side placement
- Reserved variable conflicts eliminated across all modules

**v6.0.5 Module Expansion:**
- Added 8 new compliance modules: ACSC, CMMC, ENISA, GDPR, HIPAA, ISO27001, PCI-DSS, SOC2
- Total checks expanded from 1,855 (v6.0.0) to 3,199 (v6.0.5)

**v6.1.0 Cross-Cutting Capabilities:**
- Risk Priority Scoring (`-ShowRiskPriority`) -- 1-100 score
- Cross-Framework Correlations (`-ShowCorrelations`) -- group same-control findings
- Compensating Control Detection (`-ShowCompensatingControls`)
- Baseline Drift Comparison (`-Baseline`)
- Rollback Script Generation (`-RollbackPath`)
- Group Policy Export (`-ExportGPO`)
- Remediation Bundles -- 5 predefined hardening packages
- 10 new helper functions in shared library (39 total)
- Total checks expanded from 3,199 (v6.0.5) to 3,994 (v6.1.0); the current total is 4,065

**v6.1.1 Help System:**
- Multiple help invocation forms: `-Help`, `-H`, `-?`, `-ShowHelp`, `help`, `-help`, `--help`, `--h`, `/?`, `/help`, `/h`
- 10-section help screen
- Fixed `Get-CachedAuditPolicy` automation regression

**v6.1.2 Reliability and Logging:**
- Auto-create log file when `-LogFile` omitted
- Color-coded console output (suppressible via `-Quiet`)
- 15 DEBUG-level statements at major flow points
- `Get-BitLockerStatus`, `Get-OSInfo` accept `-Cache` parameter
- 27 unsafe `[int]` casts replaced with `ConvertTo-SafeInt`
- `Get-CachedAuditPolicy` Subcategory parameter optional

### What are the system requirements?

**Minimum:**
- Windows 10 21H2 or Windows Server 2016
- PowerShell 5.1
- 100 MB free disk space (200 MB+ recommended for log/baseline retention)
- Administrator privileges (for most checks; standard user gets many `Error` results)

**Recommended:**
- Windows 11 23H2 / 24H2 or Server 2022 / 2025
- PowerShell 7.x (still works fine on 5.1)
- 500 MB free disk space (for baselines and rolling reports)
- 4+ CPU cores for `-Parallel -Workers 8`
- Administrator privileges

**Currently Supported (full feature set):**
- Windows 10: 21H2, 22H2, IoT LTSC 2021
- Windows 11: 21H2, 22H2, 23H2, 24H2
- Windows Server: 2016, 2019, 2022, 2025
- All Server Core variants of the above

**Not Currently Supported (deferred to potential future work):**
- Windows 7 SP1, 8.1, 10 < 21H2
- Windows Server 2008 R2, 2012, 2012 R2
- PowerShell ≤ 5.0

For deferred legacy support analysis, see [Future Compatibility and Testing](Future-Compatibility-and-Testing).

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
- Remediation requires admin privileges

You can run without admin, but:
- Some checks will return "Error" status
- Remediation will not work
- Results will be incomplete

### How do I update the script to the latest version?
```powershell
# If using Git
cd Windows-Security-Audit-Project
git pull origin main

# If downloaded manually
# 1. Download latest release from GitHub
# 2. Extract to temporary location
# 3. Replace files in your installation directory
# 4. Keep your custom reports/data
```

Check [CHANGELOG.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CHANGELOG.md) for version history and changes.

---

## Running the Script

### How do I run all checks?
```powershell
# Navigate to script directory
cd C:\Path\To\Windows-Security-Audit-Project

# Run with defaults (all modules, HTML output)
.\Windows-Security-Audit.ps1
```

### How do I run specific modules only?
```powershell
# Single module
.\Windows-Security-Audit.ps1 -Modules STIG

# Multiple modules
.\Windows-Security-Audit.ps1 -Modules STIG,NIST,CIS

# All modules explicitly
.\Windows-Security-Audit.ps1 -Modules All

# All except one (example: all but MS)
.\Windows-Security-Audit.ps1 -Modules Core,STIG,NIST,CIS,NSA,CISA
```

### Can I run this on multiple computers at once?

**Yes, using PowerShell remoting:**
```powershell
# Single remote system
Invoke-Command -ComputerName SERVER01 -FilePath .\Windows-Security-Audit.ps1

# Multiple systems
$computers = @("SERVER01", "SERVER02", "WORKSTATION01")
Invoke-Command -ComputerName $computers -FilePath .\Windows-Security-Audit.ps1

# With parameters
Invoke-Command -ComputerName SERVER01 -ScriptBlock {
    param($Module)
    C:\SecurityAudit\Windows-Security-Audit.ps1 -Modules $Module
} -ArgumentList "STIG"
```

See [Usage Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide#multi-system-auditing) for detailed examples.

### Can I schedule this to run automatically?

**Yes, using Task Scheduler:**
```powershell
# Create scheduled task (weekly on Mondays at 2 AM)
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument "-NoProfile -ExecutionPolicy Bypass -File C:\SecurityAudit\Windows-Security-Audit.ps1"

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
    -Description "Automated Windows Security Audit"
```

### How do I specify a custom output path?
```powershell
# Custom file path
.\Windows-Security-Audit.ps1 -OutputPath "C:\Reports\Security-Audit.html"

# Path with timestamp (recommended for scheduled tasks)
$timestamp = Get-Date -Format "yyyyMMdd-HHmmss"
.\Windows-Security-Audit.ps1 -OutputPath "C:\Reports\Audit-$timestamp.html"
```

---

## Understanding Results

### What do the different status levels mean?

| Status | Meaning | Action Required | Priority |
|--------|---------|-----------------|----------|
| **Pass** | Configuration meets requirement | None - compliant | N/A |
| **Fail** | Security issue detected | Remediate immediately | High |
| **Warning** | Potential issue or best practice deviation | Review and consider fixing | Medium |
| **Info** | Informational, for awareness | Note for future reference | Low |
| **Error** | Check could not complete | Investigate why check failed | Review |

### What is a CAT I/II/III finding?

These are STIG severity categories from DISA:

| Category | Severity | Description | Example |
|----------|----------|-------------|---------|
| **CAT I** | High | Critical vulnerabilities providing immediate unauthorized access | Guest account enabled, UAC disabled, Firewall off |
| **CAT II** | Medium | Vulnerabilities that could provide significant unauthorized access | Weak passwords, inadequate logging, unpatched systems |
| **CAT III** | Low | Vulnerabilities that degrade security posture | Non-critical configuration items, informational settings |

**Remediation Priority:** CAT I → CAT II → CAT III

### Why are there "Error" status results?

Common reasons:

| Reason | Example | Solution |
|--------|---------|----------|
| **Feature not available** | BitLocker on Windows 10 Home | Expected - document as N/A |
| **Service not running** | Third-party AV instead of Defender | Expected - note alternative control |
| **Insufficient permissions** | Not running as administrator | Run as admin |
| **System state** | Service disabled by policy | Review if intentional |
| **Module unavailable** | PowerShell module not installed | Install if needed |

**Note:** Errors don't necessarily indicate security problems, just that the check couldn't complete.

### Should I fix all "Warning" items?

**Not necessarily.** Warnings indicate:
- Potential issues to review
- Deviations from strict best practices
- Configuration that may be acceptable in your environment
- Areas for improvement

**Evaluate each warning** based on:
- Your organization's risk tolerance
- Operational requirements
- Compensating controls
- Cost/benefit of remediation

### What compliance percentage should I aim for?

**General guidance:**
- **< 70%**: Significant security gaps, prioritize remediation
- **70-85%**: Acceptable baseline, room for improvement
- **85-95%**: Good security posture
- **> 95%**: Excellent security posture

**Remember:** 
- Some "failures" may be acceptable based on your environment
- Document risk acceptance for items you won't fix
- Focus on CAT I and high-impact failures first
- Quality matters more than quantity

### How does result validation work?

The current version (6.6.0) includes automatic validation with enhanced 9-field result objects (Module, Category, Status, Severity, Message, Details, Remediation, CrossReferences, Timestamp):

**What it checks:**
- Required properties present (Module, Category, Message, Status)
- Status values are valid (Pass, Fail, Warning, Info, Error)
- Proper data structure

**What it does:**
- Automatically repairs minor issues (case sensitivity, missing properties)
- Normalizes Status values
- Logs validation issues
- Ensures report consistency

**Benefits:**
- Consistent reports across modules
- Better error detection
- Improved data quality
- Easier integration with other tools

---

## Remediation

### How do I fix failed checks?

The current version (6.6.0) offers three remediation approaches:

**Approach 1: Manual Remediation**
```powershell
# 1. Review finding in HTML report
# 2. Copy remediation command
# Example: Disable-LocalUser -Name Guest
# 3. Execute in PowerShell
# 4. Re-run audit to verify
```

**Approach 2: Interactive Remediation**
```powershell
# Prompt for each issue
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail

# You'll see:
# [*] Issue: Guest account is ENABLED
#     Apply remediation? (Y/N/S=Skip remaining): _
```

**Approach 3: Automatic Remediation**
```powershell
# Auto-fix with safety confirmations
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail -AutoRemediate

# Requires:
# 1. Type "YES" to confirm
# 2. Type "CONFIRM" within 10 seconds
# 3. All actions logged to JSON file
```

### What's the difference between RemediateIssues and AutoRemediate?

| Parameter | Behavior | When to Use |
|-----------|----------|-------------|
| `-RemediateIssues` | Prompts for EACH issue (Y/N/Skip) | First-time remediation, careful review |
| `-RemediateIssues_Fail` | Prompts only for failures | Focus on critical issues |
| `-RemediateIssues_Warning` | Prompts only for warnings | Best practice improvements |
| `-AutoRemediate` | Fixes automatically after confirmation | Bulk remediation, tested environments |
| `-RemediationFile` | Fixes only selected issues from JSON | Targeted, controlled remediation |

**Combinations:**
```powershell
# Interactive - failures only
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail

# Interactive - failures and warnings
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail -RemediateIssues_Warning

# Automatic - all remediable items
.\Windows-Security-Audit.ps1 -RemediateIssues -AutoRemediate

# Targeted - specific issues only
.\Windows-Security-Audit.ps1 -AutoRemediate -RemediationFile "Selected-Report.json"
```

### How does targeted remediation work?

**Workflow:**
```powershell
# Step 1: Run initial audit
.\Windows-Security-Audit.ps1

# Step 2: Open HTML report and review findings
# - Use filters to find specific issues
# - Check boxes next to issues you want to fix
# - Click "Export Selected" button
# - Save as "Selected-Report.json"

# Step 3: Auto-remediate only selected issues
.\Windows-Security-Audit.ps1 -AutoRemediate -RemediationFile "Selected-Report.json"

# Step 4: Review remediation log
Get-Content "Remediation-Log-*.json"
```

**Benefits:**
- ✅ Precise control over what gets fixed
- ✅ Review before bulk changes
- ✅ Test subset of fixes first
- ✅ Document exactly what was changed

### Are the remediation commands safe to run?

**Generally yes**, but always:

**✅ DO:**
- Read and understand what the command does
- Test in dev/test environment first
- Create system restore point
- Have rollback plan
- Document changes
- Review remediation log after

**❌ DON'T:**
- Blindly run auto-remediation in production
- Skip confirmation prompts without reading
- Remediate without backups
- Ignore warnings about required reboots
- Apply fixes you don't understand

**Safety features:**
- Double confirmation for auto-mode
- Per-issue prompts in interactive mode
- Detailed remediation logging
- Success/failure tracking
- Optional restart prompt

### What if a fix breaks something?

**Prevention:**
```powershell
# 1. Create System Restore point
Checkpoint-Computer -Description "Before Security Remediation" -RestorePointType MODIFY_SETTINGS

# 2. Test in non-production first
.\Windows-Security-Audit.ps1 -Modules Core -RemediateIssues_Fail

# 3. Make changes incrementally
# Use targeted remediation to fix one category at a time

# 4. Document everything
# Keep remediation logs: Remediation-Log-*.json
```

**Rollback:**
```powershell
# System Restore
Get-ComputerRestorePoint
Restore-Computer -RestorePoint 1

# Manual registry rollback (if documented)
Set-ItemProperty -Path "HKLM:\..." -Name "..." -Value $OriginalValue

# Re-enable disabled services
Set-Service -Name "ServiceName" -StartupType Automatic
Start-Service -Name "ServiceName"
```

### Where are remediation actions logged?

**Log Location:**
```
Remediation-Log-[timestamp].json
```

**Log Contains:**
```json
{
  "Timestamp": "2026-04-25 14:30:25",
  "Module": "STIG",
  "Status": "Fail",
  "Category": "STIG - V-220929 (CAT I)",
  "Message": "Guest account is ENABLED",
  "Remediation": "Disable-LocalUser -Name Guest",
  "Result": "SUCCESS",
  "Error": ""
}
```

**View logs:**
```powershell
# View last remediation log
Get-Content (Get-ChildItem "Remediation-Log-*.json" | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName | ConvertFrom-Json | Format-Table

# Count successes/failures
$log = Get-Content "Remediation-Log-*.json" | ConvertFrom-Json
$log | Group-Object Result | Select-Object Name, Count
```

### How do I track remediation progress?

**Method 1: Before/After Comparison**
```powershell
# Before remediation
.\Windows-Security-Audit.ps1 -OutputPath ".\Before-Remediation.html"

# Perform remediation
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail

# After remediation
.\Windows-Security-Audit.ps1 -OutputPath ".\After-Remediation.html"

# Compare in browser side-by-side
```

**Method 2: Tracking Spreadsheet**
```powershell
# Export findings to CSV
.\Windows-Security-Audit.ps1 -OutputFormat CSV

# In Excel:
# - Add columns: "Assigned", "Status", "Due Date", "Notes"
# - Track remediation progress
# - Re-export periodically to update
```

**Method 3: Remediation Dashboard**
```powershell
# Parse multiple remediation logs
$allLogs = Get-ChildItem "Remediation-Log-*.json" | 
    ForEach-Object { Get-Content $_.FullName | ConvertFrom-Json }

$allLogs | Group-Object Result | 
    Select-Object Name, Count, @{N='Percentage';E={($_.Count/$allLogs.Count*100).ToString("0.0")+'%'}}
```

---

## Reports and Exports

### What report formats are available?

| Format | Use Case | Features |
|--------|----------|----------|
| **HTML** | Human review, presentations | Interactive, filterable, dark mode, exports |
| **JSON** | Automation, SIEM integration | Structured data, programmatic access |
| **CSV** | Excel analysis, tracking | Tabular, easy filtering, charts |
| **XML** | SIEM ingestion, compliance tools | Standards-compliant, structured events |
| **Console** | Quick checks, CI/CD | Terminal output only |

### How do I export specific findings from the HTML report?

**In the HTML report:**

1. **Filter results** using search boxes in column headers
2. **Select findings** by checking boxes in the first column
3. **Click "Export Selected"** button
4. **Choose format**: CSV, Excel, JSON, XML, or TXT
5. **File downloads** automatically to your Downloads folder

**Export options:**
- **Export All** - All findings from all modules
- **Export Selected** - Only checked findings
- **Export Module** - All findings from one module
- **Export Module Selected** - Checked findings from one module

### Can I customize the HTML report appearance?

**Yes, using browser features:**
```
✅ Dark Mode Toggle - Click button in top-right
✅ Column Sorting - Click any column header
✅ Live Filtering - Type in column search boxes
✅ Expand/Collapse Modules - Click module headers
✅ Select Individual Findings - Use checkboxes
```

**The HTML report includes:**
- Responsive design (works on mobile)
- Print-friendly layout
- Embedded JavaScript (works offline)
- No external dependencies
- Persistent theme preference (dark mode remembered)

### What's the best format for SIEM integration?

**XML format:**
```powershell
.\Windows-Security-Audit.ps1 -OutputFormat XML
```

**XML Structure:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<security_audit>
  <metadata>
    <export_date>2026-04-25T14:30:25Z</export_date>
    <computer_name>DESKTOP-ABC123</computer_name>
    <total_checks>687</total_checks>
    ...
  </metadata>
  <events>
    <event>
      <timestamp>2026-04-25T14:30:25Z</timestamp>
      <module>STIG</module>
      <status>Fail</status>
      <category>STIG - V-220929 (CAT I)</category>
      <message>Guest account is ENABLED</message>
      ...
    </event>
  </events>
</security_audit>
```

**Benefits for SIEM:**
- Standards-compliant XML
- Event-based structure
- Timestamp on every event
- Metadata for context
- Easy to parse and index

### How do I open old reports?

**HTML reports are self-contained:**
```powershell
# Open in default browser
Start-Process "audit-20260425-143022.html"

# Open in specific browser
Start-Process chrome.exe "audit-20260425-143022.html"

# Open from network path
Start-Process "\\server\share\Reports\Audit.html"
```

**JSON/CSV/XML reports:**
```powershell
# JSON - view in PowerShell
Get-Content "Report.json" | ConvertFrom-Json | Format-Table

# CSV - open in Excel
Start-Process excel.exe "Report.csv"

# XML - parse programmatically
[xml]$report = Get-Content "Report.xml"
$report.security_audit.events.event | Where-Object { $_.status -eq "Fail" }
```

---

## Integration and Automation

### Can I integrate this with my SIEM?

**Yes.** Best practices by platform:

**Splunk:**
```conf
# inputs.conf
[monitor://C:\SecurityAudit\Reports\*.xml]
sourcetype = windows:security:audit
index = security
disabled = false

# props.conf
[windows:security:audit]
SHOULD_LINEMERGE = false
KV_MODE = xml
```

**ELK Stack (Elasticsearch, Logstash, Kibana):**
```yaml
# Filebeat config
filebeat.inputs:
  - type: log
    paths:
      - C:\SecurityAudit\Reports\*.json
    json.keys_under_root: true
    json.add_error_key: true
```

**Microsoft Sentinel:**
```powershell
# Use Data Collection API or Log Analytics agent
# Configure custom log ingestion
# Parse JSON format for KQL queries
```

**QRadar, ArcSight, etc.:**
- Use XML format for best compatibility
- Configure file monitoring
- Parse events from `<event>` nodes

### Can I create tickets automatically from audit results?

**Yes.** Example with ServiceNow:
```powershell
# Run audit and get JSON
.\Windows-Security-Audit.ps1 -OutputFormat JSON
$report = Get-Content "reports\<HOSTNAME>\Windows-Security-Audit-*.json" | ConvertFrom-Json

# Get failures only
$failures = $report.AllResults | Where-Object { $_.Status -eq "Fail" }

# Create incidents
foreach ($failure in $failures) {
    $body = @{
        short_description = $failure.Message
        description = "$($failure.Details)`n`nRemediation: $($failure.Remediation)"
        category = "Security"
        subcategory = $failure.Module
        urgency = if ($failure.Category -match "CAT I") { 1 } else { 2 }
        assignment_group = "Security Team"
    } | ConvertTo-Json

    Invoke-RestMethod -Uri "https://instance.service-now.com/api/now/table/incident" `
        -Method Post -Body $body -ContentType "application/json" `
        -Headers @{Authorization = "Basic $encodedCredentials"}
}
```

### Can I send email reports automatically?

**Yes:**
```powershell
# Run audit
.\Windows-Security-Audit.ps1 -OutputPath "C:\Reports\Audit.html"

# Send email with attachment
$params = @{
    To = "security-team@company.com"
    From = "audit@company.com"
    Subject = "Security Audit - $env:COMPUTERNAME - $(Get-Date -Format 'yyyy-MM-dd')"
    Body = @"
Automated security audit completed.

Summary:
- Total Checks: 687
- Failures: Check attached report
- Report: Audit.html

Review the attached HTML report for details.
"@
    Attachments = "C:\Reports\Audit.html"
    SmtpServer = "smtp.company.com"
    Priority = "High"
}

Send-MailMessage @params
```

### Can I use this in CI/CD pipelines?

**Yes, multiple examples:**

**Azure DevOps:**
```yaml
# azure-pipelines.yml
trigger:
  - main

pool:
  vmImage: 'windows-latest'

steps:
- task: PowerShell@2
  displayName: 'Run Security Audit'
  inputs:
    targetType: 'filePath'
    filePath: 'Windows-Security-Audit.ps1'
    arguments: '-Modules Core,MS -OutputFormat JSON'
    
- task: PublishBuildArtifacts@1
  displayName: 'Publish Audit Report'
  inputs:
    PathtoPublish: '$(Build.SourcesDirectory)'
    ArtifactName: 'SecurityAudit'
    
- task: PowerShell@2
  displayName: 'Check Compliance'
  inputs:
    targetType: 'inline'
    script: |
      $report = Get-Content "reports\<HOSTNAME>\Windows-Security-Audit-*.json" | ConvertFrom-Json
      $failures = @($report.AllResults | Where-Object { $_.Status -eq "Fail" })
      if ($failures.Count -gt 10) {
        Write-Error "Too many failures: $($failures.Count)"
        exit 1
      }
```

**GitHub Actions:**
```yaml
# .github/workflows/security-audit.yml
name: Security Audit

on:
  schedule:
    - cron: '0 2 * * 1'  # Weekly on Mondays at 2 AM
  workflow_dispatch:

jobs:
  audit:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Run Security Audit
        shell: powershell
        run: |
          .\Windows-Security-Audit.ps1 -OutputFormat JSON
          
      - name: Upload Report
        uses: actions/upload-artifact@v2
        with:
          name: security-audit-report
          path: reports/**/Windows-Security-Audit-*.json
```

**Jenkins:**
```groovy
pipeline {
    agent { label 'windows' }
    
    triggers {
        cron('0 2 * * 1')  // Weekly
    }
    
    stages {
        stage('Security Audit') {
            steps {
                powershell '''
                    .\\Windows-Security-Audit.ps1 -OutputFormat JSON
                '''
            }
        }
        
        stage('Archive Report') {
            steps {
                archiveArtifacts artifacts: 'Windows-Security-Audit-*.json'
            }
        }
        
        stage('Check Compliance') {
            steps {
                powershell '''
                    $report = Get-Content Windows-Security-Audit-*.json | ConvertFrom-Json
                    $catI = @($report.AllResults | Where-Object { $_.Category -match "CAT I" -and $_.Status -eq "Fail" })
                    if ($catI.Count -gt 0) {
                        Write-Error "CAT I failures detected: $($catI.Count)"
                        exit 1
                    }
                '''
            }
        }
    }
}
```

### Can I compare audit results over time?

**Yes, using JSON format:**
```powershell
# Compare two audit reports
$before = Get-Content "Before.json" | ConvertFrom-Json
$after = Get-Content "After.json" | ConvertFrom-Json

# New failures
$newFailures = Compare-Object -ReferenceObject $before.AllResults -DifferenceObject $after.AllResults -Property Message, Status |
    Where-Object { $_.SideIndicator -eq "=>" -and $_.Status -eq "Fail" }

# Fixed issues
$fixed = Compare-Object -ReferenceObject $before.AllResults -DifferenceObject $after.AllResults -Property Message, Status |
    Where-Object { $_.SideIndicator -eq "=>" -and $_.Status -eq "Pass" }

Write-Host "New Failures: $($newFailures.Count)"
Write-Host "Fixed Issues: $($fixed.Count)"
```

---



### What compliance frameworks were added in 6.0.5?

Version 6.0.5 introduced 8 new compliance modules:

| Module | Framework | Checks | Primary Use Case |
|--------|-----------|--------|-----------------|
| **ACSC** | Australian CSC Essential Eight | 123 | Australian government, essential mitigation strategies |
| **CMMC** | CMMC 2.0 Level 2 | 103 | U.S. DoD contractors, CUI protection |
| **ENISA** | ENISA Good Practices | 198 | EU organizations, European cybersecurity standards |
| **GDPR** | GDPR Technical Controls | 133 | EU data protection, processing EU personal data |
| **HIPAA** | HIPAA Security Rule | 241 | Healthcare, handling electronic Protected Health Information |
| **ISO27001** | ISO 27001:2022 Annex A | 244 | International ISMS certification, multi-industry compliance |
| **PCI-DSS** | PCI DSS v4.0 | 227 | Payment card processing, merchant compliance |
| **SOC2** | SOC 2 Type II | 124 | Service organizations, SaaS providers, cloud services |

### Which modules should I run for specific industries?

| Industry / Need | Recommended Modules |
|----------------|-------------------|
| General hardening | `Core,CIS,MS` |
| U.S. Government / Federal | `NIST,STIG,CISA,NSA` |
| DoD Contractor | `CMMC,NIST,STIG` |
| Healthcare (U.S.) | `HIPAA,NIST,CIS` |
| Financial / Payment | `PCI-DSS,SOC2,ISO27001` |
| European Union | `GDPR,ENISA,ISO27001` |
| Australian Government | `ACSC,NIST,Core` |
| Microsoft Best Practices | `MS,MS-DefenderATP,CIS` |
| Quick health check | `Core` |

### What are the new HTML report features?

The v6.1 HTML report includes several new interactive elements:
- **Severity cards** -- clickable cards showing Critical/High/Medium/Low/Informational distribution
- **Category detail tables** -- per-module breakdown with per-category compliance scores
- **Export modal** -- "Export All" / "Export Selected" with 6 formats (CSV, XLS, JSON, XML Workbook, SIEM XML, TXT)
- **XML Workbook** -- XSL-styled XML that renders as a formatted table in browsers
- **Remediation Priority Ranking** -- Top 50 findings by severity
- **4-card compliance summary** -- Weighted Score, Overall Rating, Simple Score, Severity-Adjusted
- **Deep navy dark theme** -- matching Linux Security Audit styling
- **Automatic JSON companion** -- generated alongside every HTML report

## Troubleshooting

### "Script cannot be loaded because running scripts is disabled"

**Solution:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**What this does:**
- Allows locally-created scripts to run
- Still blocks unsigned downloaded scripts
- Scope limits to current user (no admin needed)

See [Troubleshooting Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Troubleshooting-Guide#execution-issues) for details.

### "Module not found" error

**Solutions:**
```powershell
# 1. Verify you're in correct directory
Get-Location
# Should show: C:\...\Windows-Security-Audit-Project

# 2. Check Modules folder exists
Test-Path ".\modules\"
Get-ChildItem ".\modules\"

# 3. Verify specific module exists
Test-Path ".\modules\module-stig.ps1"

# 4. Check file isn't blocked (if downloaded)
Get-ChildItem ".\modules\*.ps1" | Unblock-File
```

### Script takes longer than 10 minutes

**Normal duration:** 2-5 minutes for all modules

**If excessive (>10 minutes):**
```powershell
# 1. Test individual modules to isolate
Measure-Command { .\Windows-Security-Audit.ps1 -Modules Core }
Measure-Command { .\Windows-Security-Audit.ps1 -Modules STIG }

# 2. Check event log sizes
Get-WinEvent -ListLog * | Where-Object { $_.RecordCount -gt 100000 } | 
    Select-Object LogName, RecordCount, FileSize

# 3. Check Windows Update service
Get-Service wuauserv

# 4. Run with verbose output to see where it hangs
.\Windows-Security-Audit.ps1 -Verbose
```

**Common causes:**
- Very large event logs (>2 GB)
- Windows Update service hung
- Network timeouts on domain checks
- Antivirus scanning interference

### Many checks return "Error" status

**Common causes:**

| Scenario | Expected Errors | Solution |
|----------|----------------|----------|
| Not Administrator | BitLocker, Audit Policies | Run as Administrator |
| Windows Home Edition | BitLocker, Domain features | Expected - document |
| Third-party AV | Windows Defender checks | Expected - note alternative |
| Server Core | Some GUI features | Expected for Server Core |

**Check error details:**
```powershell
# View all errors from JSON report
$report = Get-Content "Report.json" | ConvertFrom-Json
$errors = $report.AllResults | Where-Object { $_.Status -eq "Error" }
$errors | Select-Object Module, Message, Details | Format-Table -Wrap
```

### HTML report won't open or looks broken

**Solutions:**
```powershell
# 1. Try different browser
Start-Process chrome.exe "Report.html"
Start-Process firefox.exe "Report.html"
Start-Process msedge.exe "Report.html"

# 2. Check file size (should be 200-800 KB)
Get-ChildItem "Report.html" | Select-Object Name, Length

# 3. Verify file isn't blocked
Unblock-File "Report.html"

# 4. Copy to different location
Copy-Item "Report.html" -Destination "$env:USERPROFILE\Desktop\"
Start-Process "$env:USERPROFILE\Desktop\Report.html"

# 5. Check browser console for JavaScript errors (F12)
```

### Remediation fails with "Access Denied"

**Causes and solutions:**
```powershell
# 1. Not running as Administrator
# Solution: Right-click PowerShell > Run as Administrator

# 2. Group Policy override
# Solution: Check for conflicting GPO settings
gpresult /h gpresult.html

# 3. File/registry in use
# Solution: Close applications, try in Safe Mode

# 4. Insufficient permissions
# Solution: Check account has necessary rights
whoami /priv
```

### "Validation issues detected" message

**What it means:**
The current version (6.6.0) includes automatic validation with enhanced 9-field result objects (Module, Category, Status, Severity, Message, Details, Remediation, CrossReferences, Timestamp). This message indicates some module results had minor issues that were automatically corrected.

**Check validation log:**
```powershell
# View validation statistics in console output
# Or check detailed log if created
```

**Usually not a concern** - the system auto-corrected the issues. If persistent, report as a bug.

---

## Security and Privacy

### Is it safe to run this script from the internet?

**Always review scripts before running:**

✅ **DO:**
1. Download from official GitHub repository only: https://github.com/Sandler73/Windows-Security-Audit-Project
2. Review code (it's open source - read it!)
3. Check file hashes against official release
4. Scan with antivirus
5. Test in isolated/non-production environment first
6. Verify digital signatures (if provided)

❌ **DON'T:**
- Run scripts from untrusted sources
- Execute without reviewing code
- Disable antivirus to run scripts
- Skip verification steps
- Trust "it worked for me" testimonials

### Does this script collect or transmit data?

**No.** The script:
- ✅ Only accesses local system data
- ✅ Generates reports locally
- ✅ Does not connect to external servers
- ✅ Does not send data anywhere
- ✅ Does not use analytics or telemetry
- ✅ Does not phone home
- ✅ No tracking or data collection

**You can verify:**
- Review source code (open source)
- Monitor network traffic during execution
- Run in air-gapped environment

### Are the reports sensitive?

**Yes.** Reports contain:
- System configuration details
- Security settings and policies
- Installed software inventory
- User account information
- Network configuration
- Service configurations
- Potential vulnerabilities

**Secure your reports:**
- ✅ Store in protected location with access controls
- ✅ Limit access to security team only
- ✅ Encrypt if sending via email
- ✅ Don't commit to public repositories
- ✅ Include in data classification (typically Confidential/Internal)
- ✅ Follow data retention policies
- ✅ Secure delete when no longer needed

### Can I use this on classified systems?

**Maybe.** Considerations:

**Check with your security office first:**
- Script is unclassified and open source
- Read-only operation (without remediation)
- No external communications
- May require air-gap testing/approval
- May need security review board approval

**For classified systems:**
1. Review with ISSO/ISSM
2. Test in isolated environment
3. Review all code
4. Document approval
5. Follow classification handling procedures
6. Secure reports at appropriate level

### What data does the script access?

**Read access to:**
- Registry (HKLM, HKCU)
- Group Policy settings
- Service configurations
- Windows Event Logs
- BitLocker status
- Firewall settings
- User account details
- Installed software
- Network configuration
- Security policies

**Does NOT access:**
- Passwords or credentials
- File contents (except policies)
- Email or personal data
- Browser history
- Application data
- Network traffic

---

## Compliance and Frameworks

### Which frameworks should I use for my organization?

**Depends on your requirements:**

| Organization Type | Recommended Modules | Priority |
|-------------------|---------------------|----------|
| **Federal agencies** | NIST, STIG, CISA | Required |
| **DoD/Contractors** | STIG, NIST | Required (STIG mandatory) |
| **Critical infrastructure** | CISA, NSA, NIST | High importance |
| **Financial services** | CIS, NIST, MS | Regulatory compliance |
| **Healthcare** | NIST, CIS, MS | HIPAA alignment |
| **General enterprise** | CIS, MS | Best practices |
| **High-security** | All modules | coverage |
| **Small business** | Core, CIS | Essential security |

### Do I need to pass all checks to be compliant?

**No.** Compliance is more nuanced:

**Compliance = Meeting requirements, not 100% pass rate**

**Acceptable reasons for non-100%:**
- ✅ Risk acceptance with documented rationale
- ✅ Compensating controls in place
- ✅ Environment-specific exceptions
- ✅ Temporary deviations with remediation plan
- ✅ Technical limitations (feature not available)
- ✅ Operational requirements override

**Document everything:**
- Why check doesn't apply
- Alternative control in place
- Risk acceptance approval
- Remediation timeline if applicable

### Can this replace a formal compliance audit?

**No.** This tool:

**What it DOES:**
- ✅ Identifies technical configuration issues
- ✅ Provides compliance evidence
- ✅ Supports audit preparation
- ✅ Tracks remediation progress
- ✅ Generates audit artifacts

**What it DOESN'T do:**
- ❌ Replace human auditor judgment
- ❌ Assess process/procedures
- ❌ Evaluate documentation
- ❌ Provide certification
- ❌ Review policies and procedures
- ❌ Assess organizational controls

**Use as part of compliance program:**
- Continuous monitoring
- Pre-audit assessment
- Gap analysis
- Remediation tracking
- Evidence collection

### Are these the official framework checklists?

**No, but substantial coverage.** This tool:
- ✅ Implements many (not all) framework requirements
- ✅ Focuses on technical Windows configuration
- ✅ Provides substantial compliance coverage
- ✅ Based on official documentation
- ❌ Not exhaustive of entire framework
- ❌ Not officially certified by framework organizations

**For official compliance:**
- **STIG**: Use DISA STIG Viewer for complete checklists
- **CIS**: Use CIS-CAT tool for official benchmarks
- **NIST**: Reference SP 800-53 directly for all controls
- **Others**: Consult official framework documentation

**This tool complements official tools:**
- Faster automated checks
- Combined framework view
- Easier remediation tracking
- Custom reporting

### What if my framework isn't included?

**Options:**

1. **Use similar framework**
   - CIS covers most general best practices
   - NIST provides broad security controls
   - Core module covers essentials

2. **Request feature**
   - Open GitHub Issue
   - Describe framework and requirements
   - Community may contribute

3. **Contribute your own module**
   - Follow [Development Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Development-Guide)
   - Create custom module
   - Submit pull request
   - Help others with same need

4. **Custom integration**
   - Parse JSON output
   - Map to your framework
   - Build custom dashboards

### How often should I run audits?

**Recommended frequency:**

| Environment | Frequency | Rationale |
|-------------|-----------|-----------|
| **Production servers** | Weekly | Detect drift, meet requirements |
| **Workstations** | Monthly | Balance overhead vs. detection |
| **Development/Test** | After changes | Validate configurations |
| **High-security** | Daily | Critical systems need constant monitoring |
| **Compliance deadline** | Weekly before audit | Ensure readiness |
| **Post-incident** | Immediately | Verify integrity |

**Also run after:**
- Windows updates
- Configuration changes
- New deployments
- Security incidents
- Policy updates
- Software installations

---

## Still Have Questions?

- 💬 **GitHub Discussions**: [Discussions](https://github.com/Sandler73/Windows-Security-Audit-Project/discussions)
- 🐛 **GitHub Issues**: [Issues](https://github.com/Sandler73/Windows-Security-Audit-Project/issues)
- 📚 **Documentation**: [Wiki](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki)
- 📖 **Quick Start**: [Quick Start Guide](Quick-Start-Guide)
- 📘 **Usage Guide**: [Usage Guide](Usage-Guide)
- 🛠️ **Development**: [Development Guide](Development-Guide)

---

**Can't find your question?** [Open a discussion on GitHub](https://github.com/Sandler73/Windows-Security-Audit-Project/discussions/new) - the community is here to help!

### What are CrossReferences and how do I use them?

CrossReferences are hashtable mappings that link each check to equivalent controls in other security frameworks. For example, a CIS password length check might include `@{ CIS='1.1.1'; NIST='IA-5'; STIG='V-220718' }`.

**Use cases:**
- **Multi-framework compliance:** Run one audit, score against multiple frameworks
- **Gap analysis:** Identify which frameworks cover which security areas
- **Remediation prioritization:** If a check fails and maps to 4+ frameworks, it represents a broad compliance gap

**Accessing in reports:**
- HTML reports display CrossReferences as a column
- JSON output includes the full hashtable
- CSV flattens the references into a delimited string

### What do the Severity levels mean?

| Severity | Meaning | Action Required |
|----------|---------|-----------------|
| **Critical** | Immediate security risk, active exploitation vector | Fix immediately |
| **High** | Significant security weakness, likely exploitation target | Fix within 24-72 hours |
| **Medium** | Notable security gap, moderate risk | Fix within 1-2 weeks |
| **Low** | Minor deviation from best practice | Fix during next maintenance window |
| **Informational** | Configuration detail, no action required | Review for awareness |

Severity is mapped from framework-native risk levels: STIG CAT I → Critical/High, CAT II → High/Medium, CAT III → Medium/Low. NIST and CIS severities follow the control's impact level.

### Can I run a single module without the full orchestrator?

Yes! The current version (6.6.0) supports standalone module execution. Any module can be invoked directly:

```powershell
# Run just the CIS module
.\modules\module-cis.ps1

# Run just the NIST module
.\modules\module-nist.ps1
```

Standalone mode automatically initializes SharedData (ComputerName, OSVersion, IPAddresses, IsAdmin) and produces a detailed analysis with status distribution and category coverage. If `shared_components\audit-common.ps1` is present, cache warmup is attempted automatically.

### What is the MS-DefenderATP module?

The `module-ms-defenderatp.ps1` module (154 checks as of v6.7.0) provides deep assessment of Microsoft Defender for Endpoint capabilities. It covers EDR onboarding, Sense service health, cloud connectivity, automated investigation and response (AIR), threat and vulnerability management (TVM), tamper protection, per-rule ASR analysis (all 15 GUIDs), Controlled Folder Access, Endpoint Privilege Management, WDAC integration, Live Response, Cloud Apps integration, MDI sensor evidence, custom indicators, device control, and web filtering. For broader endpoint coverage across all 16 modules, run with `-Modules All`.

This module complements (does not replace) the standard MS module's Defender AV checks. Use both together for endpoint protection assessment:

```powershell
.\Windows-Security-Audit.ps1 -Modules MS,MS-DefenderATP
```