# Output Reference

Comprehensive guide to understanding and using the audit report outputs.

## Table of Contents

- [Output Formats Overview](#output-formats-overview)
- [HTML Report](#html-report)
- [JSON Report](#json-report)
- [CSV Report](#csv-report)
- [Console Output](#console-output)
- [Report Locations](#report-locations)
- [Parsing and Integration](#parsing-and-integration)
- [Report Retention](#report-retention)

---

## Output Formats Overview

The Windows Security Audit Script generates reports in three formats, plus real-time console output:

| Format | Best For | File Extension | Typical Size |
|--------|----------|----------------|--------------|
| **HTML** | Human review, management reporting | `.html` | 200-500 KB |
| **JSON** | Automation, SIEM integration, APIs | `.json` | 100-300 KB |
| **CSV** | Excel analysis, tracking, dashboards | `.csv` | 50-150 KB |
| **Console** | Real-time monitoring, quick checks | N/A | N/A |

### File Naming Convention

```
SecurityAudit_Report_YYYYMMDD_HHMMSS.{html|json|csv}

Examples:
SecurityAudit_Report_20241225_143022.html
SecurityAudit_Report_20241225_143022.json
SecurityAudit_Report_20241225_143022.csv
```

**Naming Pattern:**
- `YYYYMMDD` - Date (Year, Month, Day)
- `HHMMSS` - Time (Hour, Minute, Second in 24-hour format)
- Same timestamp for all three formats from single run

---

## HTML Report

### Overview

The HTML report is a **self-contained, interactive web page** designed for human consumption. It requires no external resources and opens in any modern web browser.

### Opening the HTML Report

**Method 1: Double-click**
- Navigate to Reports folder
- Double-click the `.html` file
- Opens in default browser

**Method 2: Specify Browser**
```powershell
# Chrome
Start-Process "chrome.exe" ".\Reports\SecurityAudit_Report_*.html"

# Edge
Start-Process "msedge.exe" ".\Reports\SecurityAudit_Report_*.html"

# Firefox
Start-Process "firefox.exe" ".\Reports\SecurityAudit_Report_*.html"
```

### HTML Report Structure

#### 1. Executive Summary (Top Section)

**System Information Card:**
```
Computer Name: WORKSTATION01
Domain: CORP.LOCAL
Windows Version: Windows 11 Pro (Build 22631)
Last Boot: 2024-12-20 08:15:32
Report Generated: 2024-12-25 14:30:22
```

**Compliance Statistics:**
```
Overall Results:
├─ Total Checks: 550
├─ Passed: 487 (88.5%)
├─ Failed: 34 (6.2%)
├─ Warnings: 18 (3.3%)
├─ Info: 9 (1.6%)
└─ Errors: 2 (0.4%)
```

**Module Breakdown Table:**
| Module | Total | Pass | Fail | Warning | Info | Error |
|--------|-------|------|------|---------|------|-------|
| Core   | 42    | 38   | 2    | 1       | 1    | 0     |
| STIG   | 92    | 78   | 8    | 4       | 2    | 0     |
| ...    | ...   | ...  | ...  | ...     | ...  | ...   |

#### 2. Module Results (Main Content)

**Each module section contains:**
- Module header with check count
- Color-coded results table
- Expandable detail sections

**Result Row Format:**
```
Status | Category | Message | Details | Remediation
───────┼──────────┼─────────┼─────────┼────────────
  ✅   | STIG - V-220929 (CAT I) | Guest account is disabled | ... | ...
```

**Color Coding:**
- 🟢 **Green** (Pass) - Check passed, compliant
- 🔴 **Red** (Fail) - Check failed, needs remediation
- 🟡 **Yellow** (Warning) - Potential issue or deviation
- 🔵 **Blue** (Info) - Informational only
- 🟣 **Purple** (Error) - Check could not complete

#### 3. Details Sections (Expandable)

Click any row to expand details:

```
┌─────────────────────────────────────────────────┐
│ STIG - V-220718 (CAT II)                       │
│ Minimum password length: 14 characters          │
├─────────────────────────────────────────────────┤
│ Details:                                        │
│ STIG CAT II: Passwords must be at least 14     │
│ characters to resist brute force attacks.       │
│                                                 │
│ Remediation:                                    │
│ net accounts /minpwlen:14                       │
│                                                 │
│ Timestamp: 2024-12-25 14:30:25                 │
└─────────────────────────────────────────────────┘
```

### Using the HTML Report

#### Filtering by Status

The HTML report includes interactive filtering (if implemented):
```javascript
// Filter to show only failures
Click "Fail" filter button

// Show only CAT I findings
Search for "CAT I"

// Show specific module
Scroll to module section
```

#### Searching

Use browser's built-in search (Ctrl+F / Cmd+F):
- Search for "Fail" to find all failures
- Search for "CAT I" for critical STIG findings
- Search for specific V-IDs: "V-220929"
- Search for technology: "BitLocker", "Firewall", "UAC"

#### Printing/Exporting

**Print to PDF:**
```
File → Print → Save as PDF
or
Ctrl+P → Destination: Save as PDF
```

**Copy specific sections:**
- Select text in browser
- Right-click → Copy
- Paste into Word, email, ticket, etc.

#### Sharing

**Email:**
- Attach HTML file to email
- Recipient can open directly in browser
- No external dependencies needed

**Teams/Slack:**
- Upload HTML file
- Others can download and view
- Or copy/paste relevant sections

### HTML Report Tips

✅ **Do:**
- Open in modern browser (Chrome, Edge, Firefox)
- Use Ctrl+F to search within report
- Print to PDF for archival
- Share file directly (self-contained)

❌ **Don't:**
- Edit HTML manually (regenerate instead)
- Open from untrusted sources (security risk)
- Rely solely on HTML for automation
- Expect real-time updates (point-in-time snapshot)

---

## JSON Report

### Overview

The JSON report contains **structured, machine-readable data** designed for automation, integration, and programmatic analysis.

### JSON Structure

```json
{
  "AuditMetadata": {
    "ScriptVersion": "5.0",
    "AuditDate": "2024-12-25T14:30:22",
    "Hostname": "WORKSTATION01",
    "ExecutionTime": "00:02:34"
  },
  "SystemInfo": {
    "ComputerName": "WORKSTATION01",
    "Domain": "CORP.LOCAL",
    "WindowsVersion": "Windows 11 Pro",
    "BuildNumber": "22631",
    "LastBootTime": "2024-12-20T08:15:32",
    "TimeZone": "Eastern Standard Time"
  },
  "Modules": [
    {
      "Name": "STIG",
      "ExecutionTime": "00:00:45",
      "TotalChecks": 92,
      "Summary": {
        "Pass": 78,
        "Fail": 8,
        "Warning": 4,
        "Info": 2,
        "Error": 0
      }
    }
  ],
  "AllResults": [
    {
      "Module": "STIG",
      "Category": "STIG - V-220929 (CAT I)",
      "Status": "Fail",
      "Message": "Guest account is ENABLED",
      "Details": "STIG CAT I: Guest account must be disabled to prevent anonymous access",
      "Remediation": "Disable-LocalUser -Name Guest",
      "Timestamp": "2024-12-25T14:30:25"
    }
  ],
  "Summary": {
    "TotalChecks": 550,
    "PassedChecks": 487,
    "FailedChecks": 34,
    "Warnings": 18,
    "Informational": 9,
    "Errors": 2,
    "CompliancePercentage": 88.5
  }
}
```

### Reading JSON in PowerShell

```powershell
# Load JSON file
$report = Get-Content ".\Reports\SecurityAudit_Report_*.json" | ConvertFrom-Json

# Access properties
$report.Summary.TotalChecks
$report.Summary.FailedChecks

# Get all failures
$failures = $report.AllResults | Where-Object { $_.Status -eq "Fail" }
$failures | Format-Table Module, Category, Message

# Get CAT I STIG findings
$catI = $report.AllResults | Where-Object { $_.Category -like "*CAT I*" }

# Filter by module
$stigResults = $report.AllResults | Where-Object { $_.Module -eq "STIG" }

# Count by status
$report.AllResults | Group-Object Status | Format-Table Count, Name

# Export specific findings
$failures | Select-Object Module, Message, Remediation | Export-Csv "Failures.csv"
```

### JSON in Python

```python
import json

# Load JSON
with open('SecurityAudit_Report_20241225_143022.json', 'r') as f:
    report = json.load(f)

# Access data
print(f"Total Checks: {report['Summary']['TotalChecks']}")
print(f"Failed: {report['Summary']['FailedChecks']}")

# Filter failures
failures = [r for r in report['AllResults'] if r['Status'] == 'Fail']
for fail in failures:
    print(f"{fail['Category']}: {fail['Message']}")

# Group by module
from collections import defaultdict
by_module = defaultdict(list)
for result in report['AllResults']:
    by_module[result['Module']].append(result)
```

### JSON Schema (TypeScript/JavaScript)

```typescript
interface AuditReport {
  AuditMetadata: {
    ScriptVersion: string;
    AuditDate: string;
    Hostname: string;
    ExecutionTime: string;
  };
  SystemInfo: {
    ComputerName: string;
    Domain: string;
    WindowsVersion: string;
    BuildNumber: string;
    LastBootTime: string;
    TimeZone: string;
  };
  Modules: Module[];
  AllResults: Result[];
  Summary: {
    TotalChecks: number;
    PassedChecks: number;
    FailedChecks: number;
    Warnings: number;
    Informational: number;
    Errors: number;
    CompliancePercentage: number;
  };
}

interface Result {
  Module: string;
  Category: string;
  Status: "Pass" | "Fail" | "Warning" | "Info" | "Error";
  Message: string;
  Details: string;
  Remediation: string;
  Timestamp: string;
}
```

### JSON Use Cases

**1. SIEM Integration (Splunk)**
```bash
# Index JSON files
/opt/splunk/bin/splunk add oneshot /path/to/reports/*.json -sourcetype windows:security:audit
```

**2. Ticketing System (ServiceNow)**
```javascript
// Create incidents from failures
const failures = report.AllResults.filter(r => r.Status === 'Fail');
failures.forEach(fail => {
  createIncident({
    short_description: fail.Message,
    description: fail.Details,
    work_notes: fail.Remediation,
    priority: getCategoryPriority(fail.Category)
  });
});
```

**3. Dashboard/Metrics (Grafana)**
```sql
-- Store in database for trending
INSERT INTO audit_results (date, module, status, count)
SELECT 
  '2024-12-25',
  Module,
  Status,
  COUNT(*)
FROM json_extract(report_data)
GROUP BY Module, Status;
```

**4. Email Notifications**
```powershell
$report = Get-Content ".\Reports\*.json" | ConvertFrom-Json
$failures = $report.AllResults | Where-Object { $_.Status -eq "Fail" }

if ($failures.Count -gt 0) {
    $body = "Security audit found $($failures.Count) failures:`n`n"
    $failures | ForEach-Object {
        $body += "$($_.Category): $($_.Message)`n"
    }
    
    Send-MailMessage -To "security@company.com" `
        -Subject "Security Audit Failures - $($report.SystemInfo.ComputerName)" `
        -Body $body
}
```

---

## CSV Report

### Overview

The CSV report provides **tabular data** optimized for spreadsheet analysis, tracking remediation over time, and creating dashboards.

### CSV Structure

```csv
Module,Category,Status,Message,Details,Remediation,Timestamp
STIG,STIG - V-220929 (CAT I),Fail,Guest account is ENABLED,"STIG CAT I: Guest account must be disabled to prevent anonymous access",Disable-LocalUser -Name Guest,2024-12-25 14:30:25
STIG,STIG - V-220718 (CAT II),Pass,Minimum password length: 14 characters,"STIG: Passwords must be at least 14 characters",,2024-12-25 14:30:25
```

### Opening in Excel

**Method 1: Double-click**
- File opens directly in Excel
- Auto-detects columns

**Method 2: Import Data**
```
Excel → Data → From Text/CSV
→ Select file
→ Delimiter: Comma
→ Text qualifier: "
→ Load
```

### Excel Analysis Examples

#### 1. Filter by Status

```
1. Select data range
2. Data → Filter
3. Click Status column dropdown
4. Select "Fail" only
```

#### 2. Count by Module

```
1. Insert → PivotTable
2. Rows: Module
3. Values: Count of Status
4. Filters: Status (select specific)
```

#### 3. Create Compliance Dashboard

```
1. Calculate pass rate: =COUNTIF(Status,"Pass")/COUNTA(Status)
2. Create charts:
   - Pie chart: Status distribution
   - Bar chart: Failures by module
   - Line chart: Trend over time (if multiple audits)
```

#### 4. Conditional Formatting

```
1. Select Status column
2. Home → Conditional Formatting → Highlight Cell Rules
3. Text that Contains "Fail" → Red fill
4. Text that Contains "Pass" → Green fill
5. Text that Contains "Warning" → Yellow fill
```

### Tracking Remediation Progress

**Workflow:**
1. Run initial audit → Save as `Baseline_YYYYMMDD.csv`
2. Filter to show failures → Export to `Remediation_List.xlsx`
3. Add columns: "Assigned To", "Due Date", "Status", "Completion Date"
4. After remediation, run audit again → Save as `Post_Remediation_YYYYMMDD.csv`
5. Compare baseline vs post-remediation

**Comparison Formula:**
```excel
=VLOOKUP(A2, Baseline!A:C, 3, FALSE)
// Shows original status from baseline
```

### CSV in PowerShell

```powershell
# Import CSV
$audit = Import-Csv ".\Reports\SecurityAudit_Report_*.csv"

# Count by status
$audit | Group-Object Status | Format-Table Count, Name

# Get failures
$failures = $audit | Where-Object { $_.Status -eq "Fail" }

# Export filtered results
$failures | Export-Csv "Failures_Only.csv" -NoTypeInformation

# Create summary report
$summary = $audit | Group-Object Module | Select-Object Name, Count
$summary | Export-Csv "Summary_by_Module.csv" -NoTypeInformation
```

### CSV Use Cases

**1. Remediation Tracking Database**
```sql
-- Import to SQL database
BULK INSERT audit_results
FROM 'C:\Reports\SecurityAudit_Report_20241225.csv'
WITH (FORMAT = 'CSV', FIRSTROW = 2);

-- Track changes over time
SELECT Module, Status, COUNT(*)
FROM audit_results
WHERE AuditDate = '2024-12-25'
GROUP BY Module, Status;
```

**2. PowerBI Dashboard**
```
1. PowerBI Desktop → Get Data → CSV
2. Load CSV file
3. Create visualizations:
   - Card: Total Failures
   - Donut: Status distribution
   - Bar: Failures by module
   - Table: Detailed findings
```

**3. Compliance Tracking**
```excel
// Track compliance trend
Date       | Total | Pass | Fail | Compliance %
-----------|-------|------|------|-------------
2024-11-25 | 550   | 450  | 100  | 81.8%
2024-12-25 | 550   | 487  | 63   | 88.5%
2025-01-25 | 550   | 520  | 30   | 94.5%
```

---

## Console Output

### Overview

Real-time progress display during script execution with color-coded status indicators.

### Console Output Format

```
[MAIN] Starting Windows Security Audit Script v5.0
[MAIN] Output Directory: C:\SecurityAudit\Reports
[MAIN] Running Modules: Core, STIG, NIST, CIS, NSA, CISA, MS

[Core] Starting Core security baseline checks...
[Core] Checking User Accounts...
[Core] Checking Account Policies...
[Core] Checking Windows Defender...
[Core] Module completed:
  Total Checks: 42
  Passed: 38
  Failed: 2
  Warnings: 1
  Info: 1
  Errors: 0

[STIG] Starting DISA STIG compliance checks...
[STIG] Checking Account Policies...
[STIG] Checking Audit Policy Configuration...
[STIG] Module completed:
  Total Checks: 92
  Passed: 78
  Failed: 8
  Warnings: 4
  Info: 2
  Errors: 0

...

[MAIN] ========================================
[MAIN] Audit Complete!
[MAIN] ========================================
[MAIN] Total Checks: 550
[MAIN] Passed: 487 (88.5%)
[MAIN] Failed: 34 (6.2%)
[MAIN] Warnings: 18 (3.3%)
[MAIN] Info: 9 (1.6%)
[MAIN] Errors: 2 (0.4%)
[MAIN] 
[MAIN] Reports generated:
[MAIN]   HTML: C:\SecurityAudit\Reports\SecurityAudit_Report_20241225_143022.html
[MAIN]   JSON: C:\SecurityAudit\Reports\SecurityAudit_Report_20241225_143022.json
[MAIN]   CSV:  C:\SecurityAudit\Reports\SecurityAudit_Report_20241225_143022.csv
```

### Color Coding

- **Cyan** - Module names and section headers
- **Yellow** - Category/check group names
- **Green** - Pass status, success messages
- **Red** - Fail status, error messages
- **Magenta** - Module completion summaries
- **White** - Neutral information

### Suppressing Console Output

```powershell
# Run silently
.\Windows-Security-Audit-Script.ps1 -NoConsoleOutput

# Redirect to file
.\Windows-Security-Audit-Script.ps1 > audit_log.txt 2>&1

# Run in background job
Start-Job -ScriptBlock { 
    C:\SecurityAudit\Windows-Security-Audit-Script.ps1 
}
```

### Verbose Output

```powershell
# Detailed progress information
.\Windows-Security-Audit-Script.ps1 -Verbose

# Shows:
# - Each check as it executes
# - Registry paths accessed
# - WMI queries executed
# - Error details
# - Timing information
```

---

## Report Locations

### Default Output Directory

```
.\Reports\

Full path example:
C:\SecurityAudit\Reports\
```

### Custom Output Directory

```powershell
# Specify custom location
.\Windows-Security-Audit-Script.ps1 -OutputPath "C:\AuditReports"

# Network share
.\Windows-Security-Audit-Script.ps1 -OutputPath "\\FileServer\Security\Audits"

# Timestamped folders
$date = Get-Date -Format "yyyy-MM-dd"
.\Windows-Security-Audit-Script.ps1 -OutputPath "C:\Audits\$date"

# Per-computer folders
.\Windows-Security-Audit-Script.ps1 -OutputPath "C:\Audits\$env:COMPUTERNAME"
```

### Finding Reports

```powershell
# List recent reports
Get-ChildItem ".\Reports\SecurityAudit_Report_*.html" | 
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 5

# Find today's reports
$today = Get-Date -Format "yyyyMMdd"
Get-ChildItem ".\Reports\SecurityAudit_Report_$today*.html"

# Find all reports
Get-ChildItem ".\Reports\*.html"
Get-ChildItem ".\Reports\*.json"
Get-ChildItem ".\Reports\*.csv"
```

---

## Parsing and Integration

### PowerShell Integration

```powershell
# Load and analyze JSON
$report = Get-Content ".\Reports\*.json" | ConvertFrom-Json

# Extract key metrics
$metrics = @{
    Hostname = $report.SystemInfo.ComputerName
    TotalChecks = $report.Summary.TotalChecks
    Failures = $report.Summary.FailedChecks
    ComplianceRate = $report.Summary.CompliancePercentage
    AuditDate = $report.AuditMetadata.AuditDate
}

# Store in database
Invoke-SqlCmd -Query "
    INSERT INTO AuditMetrics (Hostname, Date, Total, Failures, Compliance)
    VALUES ('$($metrics.Hostname)', '$($metrics.AuditDate)', 
            $($metrics.TotalChecks), $($metrics.Failures), $($metrics.ComplianceRate))
"
```

### REST API Example (Node.js)

```javascript
const fs = require('fs');
const express = require('express');
const app = express();

// Endpoint to retrieve audit results
app.get('/api/audit/:hostname', (req, res) => {
  const reportPath = `./Reports/SecurityAudit_Report_*.json`;
  const report = JSON.parse(fs.readFileSync(reportPath, 'utf8'));
  
  if (report.SystemInfo.ComputerName === req.params.hostname) {
    res.json({
      hostname: report.SystemInfo.ComputerName,
      date: report.AuditMetadata.AuditDate,
      compliance: report.Summary.CompliancePercentage,
      failures: report.AllResults.filter(r => r.Status === 'Fail')
    });
  } else {
    res.status(404).send('Report not found');
  }
});

app.listen(3000);
```

### Splunk Integration

```conf
# inputs.conf
[monitor://C:\SecurityAudit\Reports\*.json]
sourcetype = windows:security:audit
index = security

# props.conf
[windows:security:audit]
SHOULD_LINEMERGE = false
KV_MODE = json
TIME_PREFIX = "AuditDate"\s*:\s*"
TIME_FORMAT = %Y-%m-%dT%H:%M:%S
```

### Elasticsearch Ingestion

```python
from elasticsearch import Elasticsearch
import json

es = Elasticsearch(['http://localhost:9200'])

with open('SecurityAudit_Report_20241225.json') as f:
    report = json.load(f)
    
# Index document
es.index(
    index='security-audits',
    document={
        'hostname': report['SystemInfo']['ComputerName'],
        'audit_date': report['AuditMetadata']['AuditDate'],
        'results': report['AllResults'],
        'summary': report['Summary']
    }
)
```

---

## Report Retention

### Recommended Retention Policy

| Purpose | Retention | Reasoning |
|---------|-----------|-----------|
| **Active Analysis** | 30 days | Recent trend analysis |
| **Compliance Evidence** | 1-3 years | Audit requirements |
| **Historical Trending** | 1 year monthly | Long-term metrics |
| **Baseline Snapshots** | Indefinite | Gold image validation |

### Archival Strategy

```powershell
# Compress old reports (>90 days)
$oldReports = Get-ChildItem ".\Reports\*" | 
    Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-90) }

$archiveName = "SecurityAudits_Archive_$(Get-Date -Format 'yyyyMM').zip"
Compress-Archive -Path $oldReports -DestinationPath ".\Archives\$archiveName"

# Delete originals after successful compression
if (Test-Path ".\Archives\$archiveName") {
    $oldReports | Remove-Item
}
```

### Storage Requirements

**Typical sizes per audit:**
- HTML: 200-500 KB
- JSON: 100-300 KB
- CSV: 50-150 KB
- Total: ~500 KB - 1 MB

**Annual storage (weekly audits):**
- 52 weeks × ~1 MB = ~52 MB per system
- 100 systems × 52 MB = ~5 GB per year

---

## Best Practices

### Security

✅ **Do:**
- Store reports in secured location with access controls
- Consider encrypting sensitive reports
- Implement proper file permissions
- Audit access to report directories

❌ **Don't:**
- Email reports unencrypted to large distribution lists
- Store reports in publicly accessible shares
- Commit reports to version control
- Share reports outside organization without review

### Organization

```
Recommended folder structure:
Reports/
├── Active/          # Last 30 days
├── Monthly/         # Monthly baseline snapshots
├── Archives/        # Compressed older reports
└── Remediation/     # Tracking spreadsheets
```

### Automation

```powershell
# Automated weekly report generation and archival
$scriptPath = "C:\SecurityAudit\Windows-Security-Audit-Script.ps1"
$outputPath = "\\FileServer\Security\Audits\$env:COMPUTERNAME"

# Run audit
& $scriptPath -OutputPath $outputPath

# Copy to monthly snapshot if first week of month
if ((Get-Date).Day -le 7) {
    $monthlyPath = "\\FileServer\Security\Monthly\$env:COMPUTERNAME"
    Copy-Item "$outputPath\*.html" -Destination $monthlyPath
}

# Email summary to security team
$report = Get-Content "$outputPath\*.json" | ConvertFrom-Json
if ($report.Summary.FailedChecks -gt 10) {
    Send-MailMessage -To "security@company.com" `
        -Subject "Security Audit Alert - $env:COMPUTERNAME" `
        -Body "Audit found $($report.Summary.FailedChecks) failures"
}
```

---

**Related Documentation:**
- [Usage Guide](https://github.com/Sandler73/Windows-Security-Audit-Script/wiki/Windows-Security-Audit-Tool-%E2%80%90-Usage-Guide) - How to generate reports
- [Troubleshooting](https://github.com/Sandler73/Windows-Security-Audit-Script/wiki/Troubleshooting-Guide) - Report generation issues
- [Development Guide](https://github.com/Sandler73/Windows-Security-Audit-Script/wiki/Development-Guide) - Adding new output formats