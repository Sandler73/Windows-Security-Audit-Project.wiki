# Windows Security Audit Tool - Usage Guide

Detailed usage examples and best practices for the modular security audit system.

## Installation & Setup

### 1. Download Files
Place all files in the same directory:
- `Windows-Security-Audit.ps1` (main script)
- `Module-Core.ps1`
- `Module-CIS.ps1`
- `Module-NIST.ps1`
- `Module-STIG.ps1`
- `Module-MS.ps1`

### 2. Unblock Files (if downloaded from internet)
```powershell
Get-ChildItem -Path "C:\SecurityAudit" -Filter *.ps1 | Unblock-File
```

### 3. Set Execution Policy (if needed)
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 4. Run as Administrator
Right-click PowerShell → Run as Administrator

## Basic Usage Scenarios

### Scenario 1: First-Time Complete Audit
```powershell
# Create baseline assessment
.\Windows-Security-Audit.ps1 -Framework ALL -AutoSave -Format HTML

# Output: Desktop\SecurityAudit_HOSTNAME_20241222_153045.html
# Review findings, identify priorities
```

### Scenario 2: CIS Benchmark Compliance
```powershell
# Audit against CIS Benchmark only
.\Windows-Security-Audit.ps1 -Framework CIS -AutoSave -Format HTML

# For compliance documentation
.\Windows-Security-Audit.ps1 -Framework CIS -AutoSave -Format JSON
```

### Scenario 3: Critical Issues Only
```powershell
# View only critical severity findings
.\Windows-Security-Audit.ps1 -Severity Critical

# Fix critical issues interactively
.\Windows-Security-Audit.ps1 -Severity Critical -Remediate
```

### Scenario 4: Multiple Frameworks
```powershell
# Audit CIS and NIST together
.\Windows-Security-Audit.ps1 -Framework CIS,NIST -AutoSave

# All frameworks except MS Baseline
.\Windows-Security-Audit.ps1 -Framework CIS,NIST,STIG -AutoSave
```

### Scenario 5: Automated Reporting
```powershell
# Generate reports in multiple formats
.\Windows-Security-Audit.ps1 -Framework ALL -AutoSave -Format HTML
.\Windows-Security-Audit.ps1 -Framework ALL -AutoSave -Format JSON
.\Windows-Security-Audit.ps1 -Framework ALL -AutoSave -Format CSV
```

## Interactive Remediation

### How It Works
1. Script identifies all failed checks with automated fixes
2. Groups by severity (Critical → High → Medium → Low)
3. Presents each issue with:
   - Current vs Expected values
   - Framework mappings
   - Remediation command
4. Prompts: Apply fix? (y/n/q)
5. Executes approved fixes
6. Shows manual fixes at end

### Example Session
```
═══ Critical Severity Issues (3 items) ═══

[1/3] Windows Defender: Real-time protection DISABLED
    Current: Disabled | Expected: Enabled
    Frameworks: CIS 18.9.45.4.1 | NIST SI-3 | STIG V-220744
    Remediation command:
    Set-MpPreference -DisableRealtimeMonitoring $false

    Apply fix? (y/n/q to quit): y
    Applying fix...
    ✓ Fix applied successfully

[2/3] UAC: User Account Control DISABLED
    Current: Disabled | Expected: Enabled
    ...
```

### Safety Features
- Shows command before execution
- Allows selective application
- Can quit anytime (q)
- Separates automated vs manual fixes
- Manual fixes summarized at end

## Advanced Usage

### Custom Module Path
```powershell
# Use modules from different location
.\Windows-Security-Audit.ps1 -ModulePath "D:\CustomModules" -Framework ALL
```

### Filtering Examples
```powershell
# Only high and critical
.\Windows-Security-Audit.ps1 -Severity Critical
.\Windows-Security-Audit.ps1 -Severity High

# Specific framework + severity
.\Windows-Security-Audit.ps1 -Framework STIG -Severity High -Remediate
```

### Batch Processing
```powershell
# Audit multiple systems (run on each)
$systems = @("SERVER01", "SERVER02", "WORKSTATION01")
foreach($system in $systems) {
    Invoke-Command -ComputerName $system -ScriptBlock {
        C:\SecurityAudit\Windows-Security-Audit.ps1 -AutoSave -Format JSON
    }
}
```

## Report Interpretation

### Status Meanings
- **PASS** (Green) - Configuration meets security standard
- **FAIL** (Red) - Security issue found, fix recommended
- **WARN** (Yellow) - Could be improved, assess risk
- **INFO** (Cyan) - Informational, no action required

### Severity Levels
- **Critical** - Immediate risk (disabled security features)
- **High** - Significant risk (weak configurations)
- **Medium** - Moderate risk (missing best practices)
- **Low** - Minor improvements (convenience vs security)

### Framework Mappings
Each finding shows which frameworks require it:
```
Frameworks: CIS 1.1.1 | NIST IA-5(1)(a) | STIG V-220718
```

Use this to:
- Track compliance requirements
- Prioritize based on your standards
- Document regulatory compliance
- Map to control requirements

## Best Practices

### Before First Run
1. **Backup System**
   ```powershell
   Checkpoint-Computer -Description "Before Security Audit"
   ```

2. **Document Current State**
   ```powershell
   # Save baseline report
   .\Windows-Security-Audit.ps1 -AutoSave -Format HTML
   ```

3. **Review Findings**
   - Open HTML report
   - Identify critical issues
   - Plan remediation order

### Remediation Workflow
1. **Fix Critical First**
   ```powershell
   .\Windows-Security-Audit.ps1 -Severity Critical -Remediate
   ```

2. **Verify No Breaking Changes**
   - Test key applications
   - Check network connectivity
   - Verify user access

3. **Continue with High Severity**
   ```powershell
   .\Windows-Security-Audit.ps1 -Severity High -Remediate
   ```

4. **Re-audit**
   ```powershell
   .\Windows-Security-Audit.ps1 -AutoSave -Format HTML
   ```

5. **Address Medium/Low**
   - Based on risk tolerance
   - Business requirements
   - Operational impact

### Ongoing Maintenance
```powershell
# Monthly audit
$taskName = "Monthly Security Audit"
$action = New-ScheduledTaskAction -Execute "PowerShell.exe" `
    -Argument "-File C:\SecurityAudit\Windows-Security-Audit.ps1 -AutoSave -Format HTML"
$trigger = New-ScheduledTaskTrigger -Monthly -DaysOfMonth 1 -At 9am
$principal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest
Register-ScheduledTask -TaskName $taskName -Action $action -Trigger $trigger -Principal $principal
```

## Troubleshooting

### Module Not Found
```
Error: Module 'CIS' not found (expected Module-CIS.ps1)
```
**Solution:** Ensure all Module-*.ps1 files are in same directory as main script

### Access Denied
```
Error: This script requires Administrator privileges
```
**Solution:** Run PowerShell as Administrator

### Execution Policy Error
```
Error: Cannot be loaded because running scripts is disabled
```
**Solution:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### No Results
```
Total Checks: 0
```
**Solution:** Check that modules contain `Invoke-{Name}Checks` functions

## Understanding Output

### Console Output
Real-time feedback as checks run:
```
Running Core Security Checks...
[PASS] Windows Defender - Real-time protection enabled
[FAIL] UAC - User Account Control DISABLED
[WARN] Remote Desktop - RDP is enabled
Core checks complete: 25 passed, 8 failed
```

### HTML Report Structure
- **Summary** - Pass/fail counts
- **Failed Checks Table** - Issues requiring attention
- **Warnings Table** - Items to review
- **Passed Checks Table** - Verified configurations

### JSON Structure
```json
{
  "Metadata": {
    "Hostname": "WORKSTATION01",
    "Frameworks": ["CIS", "NIST"],
    "TotalChecks": 95
  },
  "Summary": {
    "Passed": 72,
    "Failed": 18,
    "Warnings": 5
  },
  "Results": {
    "Failed": [ /* array of finding objects */ ]
  }
}
```

## Common Fixes

### Quick Wins (High Impact, Low Risk)
```powershell
# Enable Windows Defender real-time
Set-MpPreference -DisableRealtimeMonitoring $false

# Disable SMBv1
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -NoRestart

# Require SMB signing
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force

# Enable UAC
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -Name "EnableLUA" -Value 1

# Disable Guest account
Disable-LocalUser -Name "Guest"

# Disable PowerShell v2
Disable-WindowsOptionalFeature -Online -FeatureName MicrosoftWindowsPowerShellV2 -NoRestart
```

### Manual Configuration Required
- **Password Complexity:** secpol.msc → Account Policies → Password Policy
- **BitLocker:** Control Panel → System and Security → BitLocker
- **Audit Policies:** Use remediation commands provided in report
- **Firewall Rules:** Windows Defender Firewall with Advanced Security

## Compliance Scenarios

### PCI DSS Compliance
```powershell
# Focus on CIS and NIST
.\Windows-Security-Audit.ps1 -Framework CIS,NIST -AutoSave -Format HTML
# Address all Critical and High findings
```

### HIPAA Compliance
```powershell
# All frameworks, focus on encryption and access control
.\Windows-Security-Audit.ps1 -Framework ALL -AutoSave
# Ensure BitLocker, audit policies, access controls pass
```

### DoD/Military
```powershell
# STIG compliance required
.\Windows-Security-Audit.ps1 -Framework STIG -AutoSave
# All STIG findings must be remediated or formally documented as exceptions
```

### Enterprise IT
```powershell
# CIS + Microsoft Baselines
.\Windows-Security-Audit.ps1 -Framework CIS,MS -AutoSave
# Balance security with usability
```

## Integration Examples

### With Configuration Management
```powershell
# Export to JSON for processing
.\Windows-Security-Audit.ps1 -AutoSave -Format JSON

# Parse with PowerShell
$audit = Get-Content "SecurityAudit_*.json" | ConvertFrom-Json
$criticalIssues = $audit.Results.Failed | Where-Object {$_.Severity -eq "Critical"}
```

### With Ticketing Systems
```powershell
# Generate CSV for import
.\Windows-Security-Audit.ps1 -AutoSave -Format CSV

# Import to Excel/ServiceNow/Jira
# Each row = one finding ticket
```

### With SIEM
```powershell
# JSON output for log ingestion
.\Windows-Security-Audit.ps1 -AutoSave -Format JSON

# Configure log forwarder to send to SIEM
# Parse JSON for security metrics
```

---
**For additional support, see README.md**
