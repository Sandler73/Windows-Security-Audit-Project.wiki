# Quick Start Guide

Get up and running with the Windows Security Audit Script in under 5 minutes.

## Prerequisites Check

Before starting, verify you have:

✅ **Windows 10/11 or Windows Server 2016+**
```powershell
# Check Windows version
[System.Environment]::OSVersion.Version
```

✅ **PowerShell 5.1 or later**
```powershell
# Check PowerShell version
$PSVersionTable.PSVersion
```

✅ **Administrator privileges**
```powershell
# Verify admin rights
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
# Should return: True
```

## Installation

### Step 1: Download the Script

**Option A: Using Git (Recommended)**
```powershell
# Clone the repository
git clone https://github.com/Sandler73/Windows-Security-Audit-Script.git
cd Windows-Security-Audit-Script
```

**Option B: Manual Download**
1. Visit https://github.com/Sandler73/Windows-Security-Audit-Script
2. Click **Code** → **Download ZIP**
3. Extract to a folder (e.g., `C:\SecurityAudit`)
4. Open PowerShell as Administrator
5. Navigate to the extracted folder

### Step 2: Set Execution Policy

If this is your first time running PowerShell scripts:

```powershell
# Check current execution policy
Get-ExecutionPolicy

# If it shows "Restricted", set it to allow scripts
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Confirm the change by typing: Y
```

**What does this do?** Allows locally-created scripts to run while still blocking unsigned downloaded scripts for security.

### Step 3: Run Your First Audit

```powershell
# Navigate to the script directory
cd C:\Path\To\Windows-Security-Audit-Script

# Run the audit with all default settings
.\Windows-Security-Audit-Script.ps1
```

**What happens next:**
1. ⏱️ Script runs for 2-5 minutes (550+ checks)
2. 📊 Progress displays in real-time with color-coded results
3. 📁 Three report files are generated in `.\Reports\` folder
4. ✅ Summary statistics displayed in console

## Understanding the Output

After the audit completes, you'll see three files in the `Reports` folder:

### 📄 HTML Report (Most Common)
```
SecurityAudit_Report_20241225_143022.html
```
- **Open in browser** for interactive viewing
- Contains executive summary, all findings, and remediation guidance
- Best for human review and management reporting

### 📋 JSON Report
```
SecurityAudit_Report_20241225_143022.json
```
- **Structured data** for automation and integration
- Use with SIEM, ticketing systems, or custom analysis tools
- Machine-readable format

### 📊 CSV Report
```
SecurityAudit_Report_20241225_143022.csv
```
- **Open in Excel** for filtering and analysis
- Great for tracking remediation over time
- Easy to create charts and dashboards

## Reading the Results

Results are categorized into 5 status levels:

| Status | Meaning | Action |
|--------|---------|--------|
| ✅ **Pass** | Configuration meets security requirement | None needed |
| ❌ **Fail** | Security issue detected | Remediate immediately |
| ⚠️ **Warning** | Potential issue or deviation from best practice | Review and consider fixing |
| ℹ️ **Info** | Informational finding for awareness | Note for future reference |
| 🔴 **Error** | Check could not be completed | Investigate why check failed |

## Common First-Run Scenarios

### Scenario 1: "I want to see what's wrong with my system"

```powershell
# Run with all modules (default)
.\Windows-Security-Audit-Script.ps1
```

Look for **❌ Fail** items in the HTML report - these are security issues that need attention.

### Scenario 2: "I only care about critical security issues"

```powershell
# Run STIG module (includes CAT I critical findings)
.\Windows-Security-Audit-Script.ps1 -Modules STIG
```

In the HTML report, filter for **"CAT I"** findings - these are the most critical.

### Scenario 3: "I need to assess NIST 800-53 compliance"

```powershell
# Run NIST module only
.\Windows-Security-Audit-Script.ps1 -Modules NIST
```

Results will show NIST control family mappings (AC, AU, IA, SC, etc.).

### Scenario 4: "I want just a quick JSON output"

```powershell
# Generate JSON only, suppress console output
.\Windows-Security-Audit-Script.ps1 -OutputFormats JSON -NoConsoleOutput
```

Perfect for automated scheduled tasks or CI/CD pipelines.

## Next Steps

### 1. Review Critical Findings
Open the HTML report and look for:
- ❌ **Failed checks** (red) - Security issues
- ⚠️ **Warnings** (yellow) - Best practice deviations

### 2. Understand Remediation
Each finding includes:
- **Details** - Why it matters
- **Remediation** - Specific PowerShell commands or GPO settings to fix

### 3. Fix Issues
For example, if "Guest account is enabled" failed:
```powershell
# Remediation command (from report)
Disable-LocalUser -Name Guest
```

### 4. Re-Run Audit
After fixing issues, run the audit again to verify:
```powershell
.\Windows-Security-Audit-Script.ps1
```

Compare the before/after reports to track progress!

### 5. Schedule Regular Audits
**Option A: Task Scheduler**
```powershell
# Create a scheduled task to run weekly
$action = New-ScheduledTaskAction -Execute "PowerShell.exe" -Argument "-File C:\SecurityAudit\Windows-Security-Audit-Script.ps1"
$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At 2am
Register-ScheduledTask -TaskName "Security Audit" -Action $action -Trigger $trigger -RunLevel Highest
```

**Option B: Manual Monthly Review**
- Run audit at the start of each month
- Compare results to track security posture over time

## Troubleshooting Quick Fixes

### "Script cannot be loaded because running scripts is disabled"
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### "Access is denied" errors
- Right-click PowerShell → **Run as Administrator**
- Some checks require admin privileges

### "Module not found" error
```powershell
# Ensure you're in the correct directory
cd C:\Path\To\Windows-Security-Audit-Script

# Verify Modules folder exists
Get-ChildItem .\Modules\
```

### Script runs but takes a very long time
- First run may be slower (loading modules)
- Subsequent runs should be faster
- If checking 550+ items, 2-5 minutes is normal

### Want to see detailed progress?
```powershell
# Run with verbose output
.\Windows-Security-Audit-Script.ps1 -Verbose
```

## Quick Reference Commands

```powershell
# Run all modules (default)
.\Windows-Security-Audit-Script.ps1

# Run specific modules
.\Windows-Security-Audit-Script.ps1 -Modules STIG,NIST,CIS

# Change output directory
.\Windows-Security-Audit-Script.ps1 -OutputPath "C:\AuditReports"

# Generate HTML only
.\Windows-Security-Audit-Script.ps1 -OutputFormats HTML

# Silent mode (no console output)
.\Windows-Security-Audit-Script.ps1 -NoConsoleOutput

# Verbose mode (detailed progress)
.\Windows-Security-Audit-Script.ps1 -Verbose

# Get help
Get-Help .\Windows-Security-Audit-Script.ps1 -Full
```

## What's Next?

📖 **[Usage Guide](https://github.com/Sandler73/Windows-Security-Audit-Script/wiki/Windows-Security-Audit-Tool-%E2%80%90-Usage-Guide)** - Detailed usage instructions and advanced scenarios

🔍 **[Framework Reference](https://github.com/Sandler73/Windows-Security-Audit-Script/wiki/Framework-Reference)** - Understand what each module checks

🛠️ **[Troubleshooting](https://github.com/Sandler73/Windows-Security-Audit-Script/wiki/Troubleshooting-Guide)** - Solve common issues

📚 **[Module Documentation](https://github.com/Sandler73/Windows-Security-Audit-Script/wiki/Module-Documentation)** - Deep dive into each security module

---

**🎉 Congratulations!** You've completed your first security audit. Review the HTML report to start improving your Windows security posture.