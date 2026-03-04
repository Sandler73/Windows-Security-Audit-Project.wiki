# Usage Guide

Comprehensive guide to using the Windows Security Audit Script for various security assessment scenarios.

## Table of Contents

- [Command-Line Parameters](#command-line-parameters)
- [Module Selection](#module-selection)
- [Output Configuration](#output-configuration)
- [Remediation Features](#remediation-features)
- [Export Options](#export-options)
- [Common Use Cases](#common-use-cases)
- [Interpreting Results](#interpreting-results)
- [Remediation Workflow](#remediation-workflow)
- [Automation and Scheduling](#automation-and-scheduling)
- [Best Practices](#best-practices)

## Command-Line Parameters

### Full Syntax
```powershell
.\Windows-Security-Audit.ps1 
    [-Modules <String[]>]
    [-OutputPath <String>]
    [-OutputFormat <String>]
    [-RemediateIssues]
    [-RemediateIssues_Fail]
    [-RemediateIssues_Warning]
    [-RemediateIssues_Info]
    [-AutoRemediate]
    [-RemediationFile <String>]
```

### Parameter Details

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-Modules` | String[] | All | Modules to execute (Core, STIG, NIST, CIS, NSA, CISA, MS, All) |
| `-OutputPath` | String | `.\Security-Audit-Report-[timestamp].[ext]` | Path for output file |
| `-OutputFormat` | String | HTML | Report format (HTML, JSON, CSV, XML, Console) |
| `-RemediateIssues` | Switch | False | Interactively remediate all issues (Fail, Warning, Info) |
| `-RemediateIssues_Fail` | Switch | False | Remediate only FAIL status issues |
| `-RemediateIssues_Warning` | Switch | False | Remediate only WARNING status issues |
| `-RemediateIssues_Info` | Switch | False | Remediate only INFO status issues |
| `-AutoRemediate` | Switch | False | Automatically remediate without prompting (requires confirmation) |
| `-RemediationFile` | String | "" | JSON file containing specific issues to remediate (exported from HTML report) |

## Module Selection

### Available Modules

| Module | Framework | Checks | Primary Use Case |
|--------|-----------|--------|------------------|
| **Core** | Essential Windows Security | 177 | Quick baseline assessment |
| **STIG** | DISA STIGs (CAT I/II/III) | 185 | DoD/Federal compliance |
| **NIST** | NIST 800-53 Rev 5, CSF | 474 | FISMA, FedRAMP compliance |
| **CIS** | CIS Benchmarks | 223 | Industry best practices |
| **NSA** | NSA Cybersecurity Guidance | 173 | Nation-state threat mitigation |
| **CISA** | CISA Performance Goals | 231 | Critical infrastructure protection |
| **MS** | Microsoft Security Baselines | 314 | Microsoft recommendations |
| **MS-DefenderATP** | Defender for Endpoint ATP | 86 | EDR, onboarding, TVM, advanced protection |

### Module Selection Examples

**Run all modules (comprehensive audit):**
```powershell
.\Windows-Security-Audit.ps1
# OR explicitly:
.\Windows-Security-Audit.ps1 -Modules Core,STIG,NIST,CIS,NSA,CISA,MS,MS-DefenderATP
```

**Government/Federal systems:**
```powershell
.\Windows-Security-Audit.ps1 -Modules STIG,NIST,CISA
```

**Enterprise best practices:**
```powershell
.\Windows-Security-Audit.ps1 -Modules CIS,MS
```

**Quick security check:**
```powershell
.\Windows-Security-Audit.ps1 -Modules Core
```

**Critical infrastructure:**
```powershell
.\Windows-Security-Audit.ps1 -Modules CISA,NSA
```

**Multiple specific modules:**
```powershell
.\Windows-Security-Audit.ps1 -Modules STIG,CIS,MS
```

## Output Configuration

### Output Formats

**HTML Report (Interactive, Human-Readable)** ⭐ **RECOMMENDED**
- Best for manual review and reporting
- Color-coded findings with interactive filtering
- Dark mode support
- Executive summary dashboard
- Built-in export functionality
- Detailed remediation guidance
- Row selection and targeted exports

**JSON Report (Machine-Readable, API-Friendly)**
- Structured data for automation
- SIEM integration
- Ticketing system import
- Custom analysis tools
- Remediation file format (can be used with `-RemediationFile` parameter)

**CSV Report (Spreadsheet-Compatible)**
- Excel import/analysis
- Remediation tracking
- Dashboard creation
- Trend analysis over time

**XML Report (SIEM-Optimized)**
- Standards-compliant format
- SIEM ingestion
- Security event management
- Compliance reporting systems

**Console Output**
- Real-time feedback
- Script debugging
- Quick status checks

### Format Selection Examples

**Generate HTML report (default):**
```powershell
.\Windows-Security-Audit.ps1
```

**JSON only (automation):**
```powershell
.\Windows-Security-Audit.ps1 -OutputFormat JSON
```

**CSV only (Excel analysis):**
```powershell
.\Windows-Security-Audit.ps1 -OutputFormat CSV
```

**XML for SIEM ingestion:**
```powershell
.\Windows-Security-Audit.ps1 -OutputFormat XML
```

**Console output only (no file):**
```powershell
.\Windows-Security-Audit.ps1 -OutputFormat Console
```

### Custom Output Directory

**Specify custom output path:**
```powershell
.\Windows-Security-Audit.ps1 -OutputPath "C:\SecurityAudits\$(Get-Date -Format 'yyyy-MM')\report.html"
```

**Network share:**
```powershell
.\Windows-Security-Audit.ps1 -OutputPath "\\FileServer\AuditReports\$env:COMPUTERNAME\report.html"
```

**Create timestamped folders:**
```powershell
$timestamp = Get-Date -Format "yyyyMMdd-HHmmss"
.\Windows-Security-Audit.ps1 -OutputPath "C:\Audits\$timestamp\SecurityAudit.html"
```

## Remediation Features

### Remediation Modes

The script offers multiple remediation modes to address security findings:

#### 1. Interactive Remediation (Manual Approval)

**Remediate all issues with prompts:**
```powershell
.\Windows-Security-Audit.ps1 -RemediateIssues
```
- Prompts for each remediation (Y/N/S=Skip remaining)
- Allows review before applying changes
- Generates remediation log
- Safest option for initial remediations

**Remediate only critical failures:**
```powershell
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail
```
- Only addresses FAIL status findings
- Best for focusing on critical issues
- Still prompts for confirmation

**Remediate warnings only:**
```powershell
.\Windows-Security-Audit.ps1 -RemediateIssues_Warning
```
- Addresses WARNING status findings
- Useful for incremental improvements

**Remediate informational items:**
```powershell
.\Windows-Security-Audit.ps1 -RemediateIssues_Info
```
- Addresses INFO status findings
- For optimizing configurations

#### 2. Automatic Remediation (Batch Processing)

**Auto-remediate with safety confirmations:**
```powershell
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail -AutoRemediate
```

⚠️ **IMPORTANT SAFETY FEATURES:**
- Requires TWO confirmations before proceeding
- First: Type 'YES' to continue
- Second: Type 'CONFIRM' within 10 seconds
- Shows list of all changes to be made
- Creates detailed remediation log
- Cannot be bypassed or scripted

**Example Auto-Remediation Session:**
```
+--------------------------------------------------------------------------------------------------+
|                                    WARNING - AUTO-REMEDIATION                                     |
+--------------------------------------------------------------------------------------------------+
|                                                                                                  |
| This will automatically apply 15 remediation(s) WITHOUT prompting for each one.                 |
|                                                                                                  |
| RISKS:                                                                                           |
| - System configuration will be modified automatically                                            |
| - Changes may affect system functionality or applications                                        |
| - Some changes may require system restart                                                        |
|                                                                                                  |
+--------------------------------------------------------------------------------------------------+

Issues to be remediated:
  - [Fail] STIG - Guest account is enabled
  - [Fail] Core - SMBv1 protocol is enabled
  ...

Do you want to proceed with AUTO-REMEDIATION? YES
Final confirmation required. Type 'CONFIRM' within 10 seconds to proceed: CONFIRM

[AUTO] Applying remediations...
```

#### 3. Targeted Remediation (JSON File)

**Step 1: Generate audit and review HTML report**
```powershell
.\Windows-Security-Audit.ps1
```

**Step 2: Select specific issues in HTML report**
- Check boxes next to findings you want to remediate
- Click "Export Selected" button
- Choose "JSON" format
- Save as `Selected-Issues.json`

**Step 3: Apply targeted remediations**
```powershell
.\Windows-Security-Audit.ps1 -AutoRemediate -RemediationFile "Selected-Issues.json"
```

**Benefits:**
- Surgical precision - only fixes what you selected
- Review and approve specific changes
- Perfect for phased remediation
- Ideal for production environments
- Audit trail of exactly what was changed

### Remediation Workflow Best Practices

**Recommended Approach:**

1. **Initial Audit** - Run without remediation
```powershell
   .\Windows-Security-Audit.ps1
```

2. **Review HTML Report** - Examine all findings carefully
   - Sort by severity (Status column)
   - Filter by module or category
   - Read details and remediation commands

3. **Test Environment First** - Start with non-production
```powershell
   .\Windows-Security-Audit.ps1 -RemediateIssues_Fail
```

4. **Verify Changes** - Run audit again to confirm
```powershell
   .\Windows-Security-Audit.ps1
```

5. **Production Deployment** - Use targeted approach
```powershell
   # Export selected issues from HTML
   .\Windows-Security-Audit.ps1 -AutoRemediate -RemediationFile "Approved-Changes.json"
```

### Remediation Logging

All remediation operations create a detailed log file:

**Log Location:**
```
.\Remediation-Log-[timestamp].json
```

**Log Contents:**
- Timestamp of each remediation attempt
- Module, status, category, and message
- Remediation command executed
- Success or failure status
- Error messages (if failed)

**Example Log Entry:**
```json
{
  "Timestamp": "2024-12-30 14:30:45",
  "Module": "STIG",
  "Status": "Fail",
  "Category": "STIG - V-220929 (CAT I)",
  "Message": "Guest account is ENABLED",
  "Remediation": "Disable-LocalUser -Name Guest",
  "Result": "SUCCESS",
  "Error": ""
}
```

## Export Options

### HTML Report Export Features

The interactive HTML report includes comprehensive export functionality:

#### Global Export Options

Located at the top of the results section:

**Export All**
- Exports all findings from all modules
- Includes all visible (non-filtered) results
- Supports all export formats

**Export Selected**
- Exports only checked rows across all modules
- Perfect for creating targeted reports
- Can be used for remediation planning

#### Module-Level Exports

Each module section has its own export buttons:

**Export Module**
- Exports all findings from that specific module
- Respects current filters
- Includes module statistics

**Export Selected from Module**
- Exports only checked rows from that module
- Useful for module-specific reporting

#### Available Export Formats

When you click any export button, a modal dialog appears with format options:

| Format | Use Case | Features |
|--------|----------|----------|
| **CSV** | Excel import, data analysis | Tab/comma delimited, preserves line breaks |
| **Excel** | Formatted reports | Styled tables, colored headers, HTML formatting |
| **JSON** | Automation, remediation | Machine-readable, can be used with `-RemediationFile` |
| **XML** | SIEM integration | Standards-compliant, hierarchical structure |
| **TXT** | Plain text reports | Fixed-width columns, human-readable |

#### Export Workflow Examples

**Scenario 1: Export Failed Checks for Management**
1. Open HTML report
2. Click "Status" column header to sort
3. Use filter to show only "Fail" status
4. Click "Export All" → "Excel"
5. Result: Formatted Excel report with only failures

**Scenario 2: Create Remediation File**
1. Open HTML report
2. Review findings
3. Check boxes for issues you want to fix
4. Click "Export Selected" → "JSON"
5. Save as `remediation-plan.json`
6. Run: `.\Windows-Security-Audit.ps1 -AutoRemediate -RemediationFile "remediation-plan.json"`

**Scenario 3: SIEM Integration**
1. Run audit: `.\Windows-Security-Audit.ps1 -OutputFormat XML`
2. Or from HTML: Click "Export All" → "XML"
3. Import XML into SIEM platform
4. Create correlation rules and alerts

### HTML Report Interactive Features

#### Dark Mode
- Toggle button in top-right corner
- Preference saved in browser
- Easy on the eyes for long review sessions

#### Sorting
- Click any column header to sort
- Click again to reverse sort
- Visual indicators (arrows) show sort direction

#### Filtering
- Type in filter boxes under each column header
- Real-time filtering as you type
- Case-insensitive search
- Works across all data fields

#### Row Selection
- Checkboxes for individual rows
- "Select All" checkbox in header
- Select across filtered results
- Selected rows highlighted

#### Collapsible Modules
- Click module header to collapse/expand
- Arrow icon indicates state
- Makes navigation easier in large reports

## Common Use Cases

### 1. Initial Security Assessment

**Scenario:** New system or never-audited environment
```powershell
# Run comprehensive audit
.\Windows-Security-Audit.ps1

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
.\Windows-Security-Audit.ps1 -Modules NIST -OutputFormat HTML,JSON

# Generate evidence package
$date = Get-Date -Format "yyyy-MM-dd"
Compress-Archive -Path ".\Security-Audit-Report-*.html", ".\Security-Audit-Report-*.json" -DestinationPath "NIST_Compliance_$date.zip"
```

**For different frameworks:**
```powershell
# DISA STIG compliance
.\Windows-Security-Audit.ps1 -Modules STIG

# CIS Benchmarks compliance
.\Windows-Security-Audit.ps1 -Modules CIS

# CISA Performance Goals
.\Windows-Security-Audit.ps1 -Modules CISA
```

### 3. Pre-Deployment Validation

**Scenario:** Validate gold image or template before deployment
```powershell
# Run all modules for comprehensive validation
.\Windows-Security-Audit.ps1

# Open HTML report and review findings
# Export only failed checks
# Create remediation plan

# Apply remediations interactively
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail

# Verify all checks pass
.\Windows-Security-Audit.ps1
```

**Automated validation script:**
```powershell
# Audit and check for failures
.\Windows-Security-Audit.ps1 -OutputFormat JSON -OutputPath ".\audit-result.json"

$results = Get-Content ".\audit-result.json" | ConvertFrom-Json
$failures = $results.Results | Where-Object { $_.Status -eq "Fail" }

if ($failures.Count -eq 0) {
    Write-Host "✓ Gold image passed all security checks" -ForegroundColor Green
    exit 0
} else {
    Write-Host "✗ $($failures.Count) security issues found" -ForegroundColor Red
    $failures | Format-Table Module, Category, Message
    exit 1
}
```

### 4. Continuous Monitoring

**Scenario:** Weekly security posture monitoring
```powershell
# Create scheduled task
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument "-NoProfile -ExecutionPolicy Bypass -File C:\SecurityAudit\Windows-Security-Audit.ps1 -OutputFormat HTML,JSON -OutputPath C:\AuditReports\Weekly-Report.html"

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
.\Windows-Security-Audit.ps1 -OutputPath "C:\Audits\Before\audit.html"

# Review report and select issues to fix
# Export selected issues to JSON

# Apply targeted remediation
.\Windows-Security-Audit.ps1 -AutoRemediate -RemediationFile "C:\Audits\selected-issues.json"

# Run audit after remediation
.\Windows-Security-Audit.ps1 -OutputPath "C:\Audits\After\audit.html"

# Compare results
$before = Get-Content "C:\Audits\Before\audit.json" | ConvertFrom-Json
$after = Get-Content "C:\Audits\After\audit.json" | ConvertFrom-Json

$beforeFail = ($before.Results | Where-Object { $_.Status -eq "Fail" }).Count
$afterFail = ($after.Results | Where-Object { $_.Status -eq "Fail" }).Count

Write-Host "Failed checks before: $beforeFail"
Write-Host "Failed checks after: $afterFail"
Write-Host "Improvement: $($beforeFail - $afterFail) issues resolved"
```

### 6. Incident Response

**Scenario:** Assess compromised or suspicious system
```powershell
# Quick focused assessment
.\Windows-Security-Audit.ps1 `
    -Modules Core,STIG,NSA `
    -OutputPath "C:\IR\$env:COMPUTERNAME\forensic-audit.html"

# Look for:
# - Disabled security features (Defender, Firewall, UAC)
# - Weak authentication settings
# - Logging disabled
# - Unauthorized accounts
# - Suspicious service configurations

# Export all findings to JSON for analysis
# From HTML report: Export All → JSON
```

### 7. SIEM Integration

**Scenario:** Send audit results to SIEM
```powershell
# Generate XML output for SIEM ingestion
.\Windows-Security-Audit.ps1 `
    -OutputFormat XML `
    -OutputPath "C:\SIEM\Ingest\security-audit-$env:COMPUTERNAME.xml"

# XML can be ingested by:
# - Splunk (via HTTP Event Collector or file monitoring)
# - ELK Stack (via Filebeat)
# - Microsoft Sentinel (via Log Analytics)
# - QRadar (via Universal REST API)
# - Any SIEM supporting XML ingestion
```

**Automated SIEM forwarding:**
```powershell
# Run audit and forward to SIEM
.\Windows-Security-Audit.ps1 -OutputFormat XML -OutputPath ".\audit.xml"

# Upload to SIEM (example using REST API)
$xmlContent = Get-Content ".\audit.xml" -Raw
$headers = @{
    "Content-Type" = "application/xml"
    "Authorization" = "Bearer $SIEMToken"
}
Invoke-RestMethod -Uri "https://siem.company.com/api/ingest" -Method Post -Headers $headers -Body $xmlContent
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
    Copy-Item -ToSession $session -Path ".\Windows-Security-Audit.ps1" -Destination "C:\Temp\"
    Copy-Item -ToSession $session -Path ".\Modules" -Destination "C:\Temp\" -Recurse
    
    # Run audit remotely
    Invoke-Command -Session $session -ScriptBlock {
        Set-Location C:\Temp
        .\Windows-Security-Audit.ps1 -OutputFormat JSON -OutputPath "C:\Temp\audit-result.json"
    }
    
    # Retrieve results
    Copy-Item -FromSession $session -Path "C:\Temp\audit-result.json" -Destination ".\Reports\$system-audit.json"
    
    # Cleanup
    Invoke-Command -Session $session -ScriptBlock { Remove-Item C:\Temp\*.ps1, C:\Temp\Modules -Recurse -Force }
    Remove-PSSession $session
}

Write-Host "All audits complete. Results in .\Reports\"

# Generate consolidated report
$allResults = Get-ChildItem ".\Reports\*-audit.json" | ForEach-Object {
    $data = Get-Content $_.FullName | ConvertFrom-Json
    $data.Results | Add-Member -NotePropertyName "ComputerName" -NotePropertyValue $data.ExecutionInfo.ComputerName -PassThru
}

$allResults | Export-Csv ".\Reports\Consolidated-Audit-$(Get-Date -Format 'yyyyMMdd').csv" -NoTypeInformation
```

### 9. Phased Remediation Project

**Scenario:** Large-scale remediation across multiple systems

**Phase 1: Discovery and Planning**
```powershell
# Audit all systems
.\Windows-Security-Audit.ps1

# Review HTML report
# Group issues by:
# - Severity (Fail, Warning, Info)
# - Impact (requires restart, affects applications, etc.)
# - Module (STIG, CIS, etc.)

# Export critical failures to JSON
# From HTML: Filter Status=Fail, Export Selected → JSON
```

**Phase 2: Test Environment**
```powershell
# Apply remediations in test
.\Windows-Security-Audit.ps1 -AutoRemediate -RemediationFile "critical-fixes.json"

# Test for 1-2 weeks
# Monitor for issues
# Run audit again to verify
.\Windows-Security-Audit.ps1
```

**Phase 3: Production Pilot**
```powershell
# Select pilot systems
$pilotSystems = @("PROD-WEB01", "PROD-APP01")

foreach ($system in $pilotSystems) {
    # Run on pilot system
    Invoke-Command -ComputerName $system -FilePath ".\Windows-Security-Audit.ps1" -ArgumentList "-AutoRemediate", "-RemediationFile critical-fixes.json"
    
    # Verify
    Invoke-Command -ComputerName $system -FilePath ".\Windows-Security-Audit.ps1" -ArgumentList "-OutputFormat JSON"
}
```

**Phase 4: Full Deployment**
```powershell
# Deploy to all production systems
# Use Configuration Management tools:
# - GPO for registry/policy changes
# - SCCM/Intune for system configurations
# - Puppet/Chef/Ansible for server fleets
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
- Visual status breakdown

**System Information:**
- Computer name and domain
- Windows version and build
- Last boot time
- Audit timestamp
- Execution duration

**Module Results:**
- Organized by framework (STIG, NIST, CIS, etc.)
- Color-coded status indicators
- Expandable detail sections
- Inline remediation commands
- Interactive filtering and sorting

**Export Options:**
- Global exports (all data)
- Module-specific exports
- Selected row exports
- Multiple format support

### Reading the JSON Output

**Standard JSON Structure:**
```json
{
  "ExecutionInfo": {
    "ComputerName": "WORKSTATION01",
    "OSVersion": "Microsoft Windows 10 Pro",
    "ScanDate": "2024-12-30 14:30:22",
    "Duration": "00:05:34",
    "ModulesRun": ["Core", "STIG", "NIST"],
    "TotalChecks": 3199,
    "PassCount": 487,
    "FailCount": 34,
    "WarningCount": 21,
    "InfoCount": 5,
    "ErrorCount": 3
  },
  "Results": [
    {
      "Module": "STIG",
      "Category": "STIG - V-220929 (CAT I)",
      "Status": "Fail",
      "Message": "Guest account is ENABLED",
      "Details": "STIG CAT I: Guest account must be disabled...",
      "Remediation": "Disable-LocalUser -Name Guest",
      "Timestamp": "2024-12-30 14:30:25"
    }
  ]
}
```

**Remediation File JSON Structure:**
```json
{
  "exportDate": "2024-12-30T14:30:22Z",
  "modules": [
    {
      "moduleName": "STIG",
      "results": [
        {
          "Status": "Fail",
          "Category": "STIG - V-220929 (CAT I)",
          "Finding": "Guest account is ENABLED"
        }
      ]
    }
  ]
}
```

### XML Report Structure

**SIEM-Optimized Format:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<security_audit>
  <metadata>
    <export_date>2024-12-30T14:30:22Z</export_date>
    <computer_name>WORKSTATION01</computer_name>
    <operating_system>Microsoft Windows 10 Pro</operating_system>
    <scan_date>2024-12-30 14:30:22</scan_date>
    <duration>00:05:34</duration>
    <total_checks>3199</total_checks>
    <pass_count>487</pass_count>
    <fail_count>34</fail_count>
  </metadata>
  <events>
    <event>
      <timestamp>2024-12-30T14:30:25Z</timestamp>
      <module>STIG</module>
      <status>Fail</status>
      <category>STIG - V-220929 (CAT I)</category>
      <message>Guest account is ENABLED</message>
      <details>STIG CAT I: Guest account must be disabled...</details>
      <remediation>Disable-LocalUser -Name Guest</remediation>
    </event>
  </events>
</security_audit>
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

#### Option A: Interactive Remediation (Recommended for First Time)
```powershell
# Start interactive remediation for failures
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail

# Review each finding
# Press Y to apply, N to skip, S to skip all remaining
# System will prompt before each change
```

#### Option B: Targeted Remediation (Recommended for Production)
```powershell
# Step 1: Generate audit
.\Windows-Security-Audit.ps1

# Step 2: Review HTML report
# - Check boxes next to issues you want to fix
# - Click "Export Selected"
# - Choose JSON format
# - Save as "approved-fixes.json"

# Step 3: Apply selected remediations
.\Windows-Security-Audit.ps1 -AutoRemediate -RemediationFile "approved-fixes.json"

# Requires two confirmations before proceeding
```

#### Option C: Fully Automated (Use with Caution)
```powershell
# Auto-remediate critical failures
# Requires two confirmations
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail -AutoRemediate

# This will:
# 1. Show all changes to be made
# 2. Require typing 'YES' to proceed
# 3. Require typing 'CONFIRM' within 10 seconds
# 4. Apply all remediations automatically
# 5. Generate detailed log file
```

### 3. Verify Fixes
```powershell
# Re-run audit to verify remediations
.\Windows-Security-Audit.ps1

# Check specific findings in HTML report
# Compare before/after statistics

# Or programmatically:
$results = Get-Content ".\Security-Audit-Report-*.json" | ConvertFrom-Json
$remainingFails = ($results.Results | Where-Object { $_.Status -eq "Fail" }).Count
Write-Host "Remaining failures: $remainingFails"
```

### 4. Document Changes

**Review Remediation Log:**
```powershell
# Remediation log is automatically created
Get-Content ".\Remediation-Log-*.json" | ConvertFrom-Json | Format-Table

# Create change report
$log = Get-Content ".\Remediation-Log-*.json" | ConvertFrom-Json
$log | Where-Object { $_.Result -eq "SUCCESS" } | Export-Csv "Changes-Applied.csv" -NoTypeInformation
```

**Create Change Ticket:**
```powershell
$changeLog = @"
CHANGE RECORD
=============
Date: $(Get-Date)
System: $env:COMPUTERNAME
Performed By: $env:USERNAME

Changes Applied:
$(Get-Content ".\Remediation-Log-*.json" | ConvertFrom-Json | 
  Where-Object { $_.Result -eq "SUCCESS" } | 
  ForEach-Object { "- [$($_.Module)] $($_.Message)" })

Verification:
- Re-ran security audit
- Confirmed all changes successful
- No system issues detected

Restart Required: [YES/NO]
"@

$changeLog | Out-File "Change-Record-$(Get-Date -Format 'yyyyMMdd').txt"
```

### 5. Remediation Rollback

If remediation causes issues, you can roll back changes:

**For Registry Changes:**
```powershell
# Export registry before remediation
reg export "HKLM\SYSTEM\CurrentControlSet" ".\Backup\system-before.reg"

# If rollback needed
reg import ".\Backup\system-before.reg"
```

**For Service Changes:**
```powershell
# Document original service states before remediation
Get-Service | Select-Object Name, Status, StartType | 
  Export-Csv ".\Backup\services-before.csv"

# Restore if needed
$original = Import-Csv ".\Backup\services-before.csv"
foreach ($svc in $original) {
    Set-Service -Name $svc.Name -StartupType $svc.StartType
}
```

**System Restore:**
```powershell
# Create restore point before major changes
Checkpoint-Computer -Description "Before Security Remediation" -RestorePointType "MODIFY_SETTINGS"

# Restore if needed
# Use System Restore UI or:
Get-ComputerRestorePoint | Format-Table
Restore-Computer -RestorePoint <SequenceNumber>
```

## Automation and Scheduling

### Task Scheduler (GUI Method)

1. Open Task Scheduler (`taskschd.msc`)
2. Create Basic Task
3. Name: "Security Audit"
4. Trigger: Weekly (Monday, 2:00 AM)
5. Action: Start a program
   - Program: `PowerShell.exe`
   - Arguments: `-NoProfile -ExecutionPolicy Bypass -File "C:\SecurityAudit\Windows-Security-Audit.ps1" -OutputFormat HTML`
6. Run with highest privileges

### Task Scheduler (PowerShell Method)

**Weekly Audit:**
```powershell
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument '-NoProfile -ExecutionPolicy Bypass -File "C:\SecurityAudit\Windows-Security-Audit.ps1" -OutputFormat HTML,JSON'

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

**Daily Quick Check:**
```powershell
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument '-NoProfile -ExecutionPolicy Bypass -File "C:\SecurityAudit\Windows-Security-Audit.ps1" -Modules Core -OutputFormat JSON'

$trigger = New-ScheduledTaskTrigger -Daily -At 6AM

Register-ScheduledTask `
    -TaskName "Daily Security Check" `
    -Action $action `
    -Trigger $trigger `
    -Principal (New-ScheduledTaskPrincipal -UserId "SYSTEM" -RunLevel Highest)
```

### Email Notifications

**Send Results via Email:**
```powershell
# Run audit
.\Windows-Security-Audit.ps1

# Get latest report
$report = Get-ChildItem ".\Security-Audit-Report-*.html" | Sort-Object LastWriteTime -Descending | Select-Object -First 1

# Read summary from JSON
$json = Get-ChildItem ".\Security-Audit-Report-*.json" | Sort-Object LastWriteTime -Descending | Select-Object -First 1
$summary = Get-Content $json.FullName | ConvertFrom-Json

$emailBody = @"
Security Audit Report for $env:COMPUTERNAME

Summary:
- Total Checks: $($summary.ExecutionInfo.TotalChecks)
- Passed: $($summary.ExecutionInfo.PassCount)
- Failed: $($summary.ExecutionInfo.FailCount)
- Warnings: $($summary.ExecutionInfo.WarningCount)

Full report attached.
"@

Send-MailMessage `
    -To "security-team@company.com" `
    -From "security-audit@$env:COMPUTERNAME" `
    -Subject "Security Audit - $env:COMPUTERNAME - $(Get-Date -Format 'yyyy-MM-dd')" `
    -Body $emailBody `
    -Attachments $report.FullName `
    -SmtpServer "smtp.company.com"
```

### SIEM Integration

**Automated XML Export to SIEM:**
```powershell
# Generate XML for SIEM
.\Windows-Security-Audit.ps1 -OutputFormat XML -OutputPath "C:\SIEM\Ingest\audit-$env:COMPUTERNAME.xml"

# Upload to SIEM (example - adjust for your SIEM)
$xml = Get-Content "C:\SIEM\Ingest\audit-$env:COMPUTERNAME.xml" -Raw
Invoke-RestMethod -Uri "https://siem.company.com/api/ingest" -Method Post -Body $xml -ContentType "application/xml"
```

**Scheduled SIEM Forwarding:**
```powershell
$action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument '-NoProfile -ExecutionPolicy Bypass -Command "& { .\Windows-Security-Audit.ps1 -OutputFormat XML -OutputPath temp.xml; Invoke-RestMethod -Uri https://siem/api/ingest -Method Post -Body (Get-Content temp.xml -Raw) -ContentType application/xml }"'

$trigger = New-ScheduledTaskTrigger -Daily -At 3AM

Register-ScheduledTask `
    -TaskName "SIEM Security Audit Feed" `
    -Action $action `
    -Trigger $trigger `
    -Principal (New-ScheduledTaskPrincipal -UserId "SYSTEM" -RunLevel Highest)
```

## Best Practices

### 1. Regular Auditing
- **Weekly**: Critical production systems
- **Monthly**: Standard workstations and servers
- **Quarterly**: Low-risk systems
- **After changes**: System updates, configuration changes, patches

### 2. Baseline and Track

**Establish Initial Baseline:**
```powershell
.\Windows-Security-Audit.ps1 -OutputPath "C:\Baseline\Baseline-$(Get-Date -Format 'yyyy-MM-dd').html"
```

**Monthly Comparisons:**
```powershell
# Track trends over time
# Create folder structure: C:\Audits\2024-01, 2024-02, etc.
# Compare month-over-month improvements

# Example comparison script:
$thisMonth = Import-Csv ".\Audits\2024-12\audit.csv"
$lastMonth = Import-Csv ".\Audits\2024-11\audit.csv"

$improvement = ($lastMonth | Where-Object Status -eq "Fail").Count - ($thisMonth | Where-Object Status -eq "Fail").Count
Write-Host "Month-over-month improvement: $improvement fewer failures"
```

### 3. Integrate with Change Management

**Pre-Change Audit:**
```powershell
.\Windows-Security-Audit.ps1 -OutputPath "C:\Changes\CHG001-Before.html"
```

**Post-Change Verification:**
```powershell
.\Windows-Security-Audit.ps1 -OutputPath "C:\Changes\CHG001-After.html"
# Compare to ensure no security regressions
```

### 4. Secure Audit Reports

**Encrypt Sensitive Reports:**
```powershell
# Reports contain sensitive system information
# Store in secured location with access controls

# Option 1: EFS encryption
cipher /e ".\Reports"

# Option 2: CMS encryption
$report = Get-Item ".\Security-Audit-Report-*.html"
Protect-CmsMessage -To "CN=SecurityTeam" -Path $report.FullName -OutFile "$($report.FullName).cms"

# Option 3: ZIP with password
Compress-Archive -Path ".\Reports\*" -DestinationPath "Audit-$(Get-Date -Format 'yyyyMMdd').zip"
# Then use 7-Zip or similar to add password
```

### 5. Review with Security Team

- Don't rely solely on automated results
- Review findings with qualified personnel
- Consider context and business requirements
- Some "failures" may be acceptable risks
- Document exceptions and approvals

### 6. Test Remediation First

**Always test in non-production:**
```powershell
# Test environment
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail

# Monitor for 24-48 hours
# Test applications
# Verify no adverse impacts

# Then proceed to production with targeted approach
.\Windows-Security-Audit.ps1 -AutoRemediate -RemediationFile "approved-changes.json"
```

### 7. Maintain Audit Trail

**Keep Historical Records:**
```powershell
# Archive old reports
$archivePath = "\\FileServer\AuditArchive\$env:COMPUTERNAME"
Copy-Item ".\Security-Audit-Report-*.html" -Destination $archivePath

# Maintain for compliance periods:
# - SOX: 7 years
# - HIPAA: 6 years
# - GDPR: Varies by data type
# - PCI DSS: 1 year minimum
# - SOC 2: Per audit period
# - PCI DSS: 1 year (3 months immediately available)
```

### 8. Keep Script Updated
```powershell
# Check for updates on GitHub
# https://github.com/Sandler73/Windows-Security-Audit-Project

# Review changelog for new features
# Test updates in non-production first
# Update scheduled tasks with new version
```

### 9. Document Your Process

**Create Runbook:**
```
SECURITY AUDIT RUNBOOK
=====================

1. Schedule:
   - Weekly: Production servers (Monday 2 AM)
   - Monthly: Workstations (First Sunday 1 AM)
   
2. Review Process:
   - Open HTML report
   - Review failed checks
   - Create remediation plan
   - Get approvals
   
3. Remediation:
   - Test in lab environment
   - Apply to pilot group
   - Roll out to production
   
4. Verification:
   - Re-run audit
   - Compare results
   - Document changes
   
5. Reporting:
   - Email summary to security team
   - Export to compliance management system
   - Archive reports

6. Escalation:
   - CAT I failures: Immediate notification
   - New vulnerabilities: Emergency change process
```

### 10. Integration with Security Stack

**Combine with Other Tools:**
```powershell
# Run security audit
.\Windows-Security-Audit.ps1 -OutputFormat JSON

# Import into vulnerability management
Import-SecurityFindings -Source ".\audit.json" -System "VulnMgmt"

# Create tickets for failures
$findings = Get-Content ".\audit.json" | ConvertFrom-Json
$findings.Results | Where-Object Status -eq "Fail" | ForEach-Object {
    New-ServiceNowTicket -Title $_.Message -Description $_.Details -Priority "High"
}

# Update CMDB
Update-CMDBSecurityPosture -System $env:COMPUTERNAME -Audit $findings
```

---

## Additional Resources

### Documentation
- 📖 [Framework Reference](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Framework-Reference) - Detailed framework information
- 🛠️ [Troubleshooting Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Troubleshooting-Guide) - Common issues and solutions
- 📚 [Module Documentation](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Module-Documentation) - Deep dive into each module
- 👨‍💻 [Development Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Development-Guide) - Contribute to the project

### Support
- 🐛 [Report Issues](https://github.com/Sandler73/Windows-Security-Audit-Project/issues)
- 💡 [Feature Requests](https://github.com/Sandler73/Windows-Security-Audit-Project/discussions)
- ⭐ [GitHub Repository](https://github.com/Sandler73/Windows-Security-Audit-Project)

### Compliance Resources
- [DISA STIGs](https://public.cyber.mil/stigs/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/)
- [NSA Cybersecurity Guidance](https://www.nsa.gov/cybersecurity-guidance/)
- [CISA Resources](https://www.cisa.gov/cybersecurity)