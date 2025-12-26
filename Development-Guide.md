# Development Guide

Comprehensive guide for developers contributing to the Windows Security Audit Script project.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Environment](#development-environment)
- [Project Architecture](#project-architecture)
- [Creating a New Module](#creating-a-new-module)
- [Adding New Checks](#adding-new-checks)
- [Testing Your Changes](#testing-your-changes)
- [Code Style and Standards](#code-style-and-standards)
- [Debugging Techniques](#debugging-techniques)
- [Performance Optimization](#performance-optimization)
- [Documentation Requirements](#documentation-requirements)
- [Submission Checklist](#submission-checklist)

---

## Getting Started

### Prerequisites for Development

**Required:**
- Windows 10/11 or Server 2016+ (for testing)
- PowerShell 5.1 or later
- Git for version control
- Administrator access for testing

**Recommended:**
- Visual Studio Code with PowerShell extension
- PSScriptAnalyzer for linting
- Pester for testing framework
- Multiple test systems (VMs recommended)

### Fork and Clone Repository

```powershell
# Fork on GitHub first, then clone your fork
git clone https://github.com/YOUR-USERNAME/Windows-Security-Audit-Script.git
cd Windows-Security-Audit-Script

# Add upstream remote
git remote add upstream https://github.com/Sandler73/Windows-Security-Audit-Script.git

# Verify remotes
git remote -v
```

### Install Development Tools

```powershell
# Install PSScriptAnalyzer
Install-Module -Name PSScriptAnalyzer -Scope CurrentUser -Force

# Install Pester (testing framework)
Install-Module -Name Pester -Scope CurrentUser -Force -SkipPublisherCheck

# Verify installations
Get-Module -ListAvailable PSScriptAnalyzer, Pester
```

---

## Development Environment

### Visual Studio Code Setup

**Install VS Code:**
- Download from https://code.visualstudio.com/

**Required Extensions:**
1. **PowerShell** (Microsoft)
   - Syntax highlighting
   - IntelliSense
   - Debugging support

2. **PowerShell Preview** (Microsoft)
   - Latest PowerShell features

**Recommended Extensions:**
3. **GitLens** - Enhanced Git integration
4. **Better Comments** - Highlight TODO, FIXME, etc.
5. **Trailing Spaces** - Highlight trailing whitespace
6. **EditorConfig** - Consistent formatting

### VS Code Settings

Create `.vscode/settings.json` in project root:

```json
{
  "editor.tabSize": 4,
  "editor.insertSpaces": true,
  "editor.trimAutoWhitespace": true,
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,
  "files.encoding": "utf8",
  "powershell.codeFormatting.preset": "OTBS",
  "powershell.scriptAnalysis.enable": true,
  "powershell.scriptAnalysis.settingsPath": "PSScriptAnalyzerSettings.psd1"
}
```

### PSScriptAnalyzer Configuration

Create `PSScriptAnalyzerSettings.psd1` in project root:

```powershell
@{
    Rules = @{
        PSAvoidUsingCmdletAliases = @{
            Enable = $true
        }
        PSAvoidTrailingWhitespace = @{
            Enable = $true
        }
        PSPlaceOpenBrace = @{
            Enable = $true
            OnSameLine = $true
        }
        PSPlaceCloseBrace = @{
            Enable = $true
            NewLineAfter = $true
        }
        PSUseConsistentIndentation = @{
            Enable = $true
            IndentationSize = 4
        }
        PSUseConsistentWhitespace = @{
            Enable = $true
        }
    }
}
```

---

## Project Architecture

### Directory Structure

```
Windows-Security-Audit-Script/
├── Windows-Security-Audit-Script.ps1    # Main orchestrator
├── Modules/                              # Security check modules
│   ├── Module-Core.ps1
│   ├── Module-STIG.ps1
│   ├── Module-NIST.ps1
│   ├── Module-CIS.ps1
│   ├── Module-NSA.ps1
│   ├── Module-CISA.ps1
│   └── Module-MS.ps1
├── Reports/                              # Generated reports (gitignored)
├── Tests/                                # Test scripts (future)
│   └── Module.Tests.ps1
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── SECURITY.md
└── .gitignore
```

### Component Responsibilities

**Main Orchestrator (`Windows-Security-Audit-Script.ps1`):**
- Parse command-line arguments
- Load and execute modules
- Aggregate results
- Generate output files (HTML, JSON, CSV)
- Display console summary

**Security Modules (`Modules/Module-*.ps1`):**
- Self-contained checks for specific framework
- Return standardized result objects
- Handle errors gracefully
- Provide remediation guidance

### Data Flow

```
┌─────────────────────────────────────────────────────┐
│  1. Main Script Starts                              │
│     - Parse parameters                              │
│     - Initialize shared data                        │
└─────────────────┬───────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────┐
│  2. For Each Selected Module                        │
│     - Import module                                 │
│     - Pass shared data                              │
│     - Execute module                                │
└─────────────────┬───────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────┐
│  3. Module Executes Checks                          │
│     - Run security checks                           │
│     - Collect results                               │
│     - Return results array                          │
└─────────────────┬───────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────┐
│  4. Main Script Aggregates                          │
│     - Collect all module results                    │
│     - Calculate statistics                          │
│     - Generate reports                              │
└─────────────────────────────────────────────────────┘
```

### Result Object Structure

Every check must return this standardized format:

```powershell
[PSCustomObject]@{
    Module = "STIG"                          # Module name
    Category = "STIG - V-220929 (CAT I)"     # Framework-specific category
    Status = "Fail"                          # Pass|Fail|Warning|Info|Error
    Message = "Guest account is ENABLED"     # Brief description
    Details = "STIG CAT I: Guest account..." # Full explanation
    Remediation = "Disable-LocalUser -Name..." # Fix command/guidance
    Timestamp = "2024-12-25 14:30:25"       # ISO 8601 format
}
```

---

## Creating a New Module

### Step 1: Choose Your Framework

Identify a security framework or standard to implement:
- ISO 27001 controls
- PCI-DSS requirements
- HIPAA Security Rule
- SOC 2 controls
- Custom organizational standard

### Step 2: Research Official Documentation

- Download official framework documentation
- Identify applicable controls for Windows
- Map controls to specific configurations
- Document check rationale with citations

### Step 3: Create Module File

```powershell
# Create new module file
New-Item -Path ".\Modules\Module-ISO27001.ps1" -ItemType File
```

### Step 4: Module Template

Copy this template to your new module:

```powershell
# Module-FrameworkName.ps1
# Brief Description
# Version: 5.0
# Based on: Framework Name and Version

<#
.SYNOPSIS
    Brief summary of what this module checks.

.DESCRIPTION
    Detailed description including:
    - Framework overview
    - Check categories covered
    - Applicable systems
    - Control mappings

.PARAMETER SharedData
    Hashtable containing shared data from the main script

.NOTES
    Author: Your Name
    Version: 5.0
    Based on: Framework Name Version X.X
    Last Updated: YYYY-MM-DD
#>

param(
    [Parameter(Mandatory=$false)]
    [hashtable]$SharedData = @{}
)

$moduleName = "FrameworkName"
$results = @()

# Helper function to add results
function Add-Result {
    param($Category, $Status, $Message, $Details = "", $Remediation = "")
    $script:results += [PSCustomObject]@{
        Module = $moduleName
        Category = $Category
        Status = $Status
        Message = $Message
        Details = $Details
        Remediation = $Remediation
        Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    }
}

Write-Host "`n[$moduleName] Starting checks..." -ForegroundColor Cyan

# ============================================================================
# Category 1: Description
# ============================================================================
Write-Host "[$moduleName] Checking Category 1..." -ForegroundColor Yellow

try {
    # Your check logic here
    $checkResult = Get-SomeConfiguration -ErrorAction Stop
    
    if ($checkResult -eq $expectedValue) {
        Add-Result -Category "$moduleName - Control 1.1" -Status "Pass" `
            -Message "Configuration meets requirement" `
            -Details "Framework Control 1.1: Detailed explanation of why this matters" `
            -Remediation ""
    } else {
        Add-Result -Category "$moduleName - Control 1.1" -Status "Fail" `
            -Message "Configuration does not meet requirement" `
            -Details "Framework Control 1.1: Explanation and impact" `
            -Remediation "Set-Configuration -Value ExpectedValue"
    }
} catch {
    Add-Result -Category "$moduleName - Control 1.1" -Status "Error" `
        -Message "Failed to check configuration: $_" `
        -Details "Framework Control 1.1: Check could not complete" `
        -Remediation "Verify permissions and system state"
}

# ============================================================================
# Summary Statistics
# ============================================================================
$passCount = ($results | Where-Object { $_.Status -eq "Pass" }).Count
$failCount = ($results | Where-Object { $_.Status -eq "Fail" }).Count
$warningCount = ($results | Where-Object { $_.Status -eq "Warning" }).Count
$infoCount = ($results | Where-Object { $_.Status -eq "Info" }).Count
$errorCount = ($results | Where-Object { $_.Status -eq "Error" }).Count
$totalChecks = $results.Count

Write-Host "`n[$moduleName] Module completed:" -ForegroundColor Cyan
Write-Host "  Total Checks: $totalChecks" -ForegroundColor White
Write-Host "  Passed: $passCount" -ForegroundColor Green
Write-Host "  Failed: $failCount" -ForegroundColor Red
Write-Host "  Warnings: $warningCount" -ForegroundColor Yellow
Write-Host "  Info: $infoCount" -ForegroundColor Cyan
Write-Host "  Errors: $errorCount" -ForegroundColor Magenta

return $results
```

### Step 5: Update Main Orchestrator

Add your module to the main script:

```powershell
# In Windows-Security-Audit-Script.ps1

# Add to ValidateSet in param block
[ValidateSet("Core", "STIG", "NIST", "CIS", "NSA", "CISA", "MS", "ISO27001")]
[string[]]$Modules = @("Core", "STIG", "NIST", "CIS", "NSA", "CISA", "MS", "ISO27001"),

# Add to module execution section
if ($Modules -contains "ISO27001") {
    $moduleResults = & "$PSScriptRoot\Modules\Module-ISO27001.ps1" -SharedData $sharedData
    $allResults += $moduleResults
}
```

---

## Adding New Checks

### Check Development Process

1. **Identify what to check**
   - Configuration setting
   - Registry value
   - Service status
   - File permission
   - Group Policy setting

2. **Determine expected value**
   - What's the secure configuration?
   - What's the framework requirement?
   - What's the default?

3. **Research how to check it**
   - PowerShell cmdlet available?
   - Registry path?
   - WMI query?
   - External tool needed?

4. **Implement the check**
5. **Test on multiple systems**
6. **Document with framework reference**

### Example: Adding a Registry Check

```powershell
# Check if screen saver is required
try {
    $screenSaver = Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\Control Panel\Desktop" `
        -Name "ScreenSaveActive" `
        -ErrorAction SilentlyContinue
    
    if ($screenSaver -and $screenSaver.ScreenSaveActive -eq "1") {
        Add-Result -Category "Framework - Control 5.3" -Status "Pass" `
            -Message "Screen saver is required" `
            -Details "Framework Control 5.3: Screen saver prevents shoulder surfing and provides automatic lock" `
            -Remediation ""
    } else {
        Add-Result -Category "Framework - Control 5.3" -Status "Fail" `
            -Message "Screen saver is not required" `
            -Details "Framework Control 5.3: Configure screen saver to activate after inactivity" `
            -Remediation "New-Item -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Control Panel\Desktop' -Force; Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Control Panel\Desktop' -Name ScreenSaveActive -Value 1"
    }
} catch {
    Add-Result -Category "Framework - Control 5.3" -Status "Error" `
        -Message "Failed to check screen saver configuration: $_"
}
```

### Example: Adding a Service Check

```powershell
# Check if Windows Update service is running
try {
    $wuService = Get-Service -Name "wuauserv" -ErrorAction Stop
    
    if ($wuService.Status -eq "Running") {
        Add-Result -Category "Framework - Control 8.2" -Status "Pass" `
            -Message "Windows Update service is running" `
            -Details "Framework Control 8.2: Automatic updates ensure timely security patches"
    } else {
        Add-Result -Category "Framework - Control 8.2" -Status "Fail" `
            -Message "Windows Update service is not running (Status: $($wuService.Status))" `
            -Details "Framework Control 8.2: Windows Update must run for patch management" `
            -Remediation "Start-Service wuauserv; Set-Service wuauserv -StartupType Automatic"
    }
} catch {
    Add-Result -Category "Framework - Control 8.2" -Status "Error" `
        -Message "Failed to check Windows Update service: $_"
}
```

### Example: Adding a WMI Check

```powershell
# Check if system is domain-joined
try {
    $computerSystem = Get-WmiObject -Class Win32_ComputerSystem -ErrorAction Stop
    
    if ($computerSystem.PartOfDomain) {
        Add-Result -Category "Framework - Control 2.1" -Status "Pass" `
            -Message "System is domain-joined: $($computerSystem.Domain)" `
            -Details "Framework Control 2.1: Centralized authentication via domain membership"
    } else {
        Add-Result -Category "Framework - Control 2.1" -Status "Warning" `
            -Message "System is not domain-joined (Workgroup: $($computerSystem.Workgroup))" `
            -Details "Framework Control 2.1: Standalone systems require additional local controls"
    }
} catch {
    Add-Result -Category "Framework - Control 2.1" -Status "Error" `
        -Message "Failed to check domain membership: $_"
}
```

---

## Testing Your Changes

### Manual Testing Checklist

```powershell
# 1. Syntax check
Get-Content ".\Modules\Module-YourModule.ps1" -Raw | 
    Invoke-Expression -ErrorAction Stop

# 2. PSScriptAnalyzer
Invoke-ScriptAnalyzer -Path ".\Modules\Module-YourModule.ps1"

# 3. Test module independently
$results = & ".\Modules\Module-YourModule.ps1"
$results | Format-Table

# 4. Test with main orchestrator
.\Windows-Security-Audit-Script.ps1 -Modules YourModule

# 5. Verify all output formats
# Check HTML report opens correctly
# Check JSON is valid (Get-Content *.json | ConvertFrom-Json)
# Check CSV opens in Excel
```

### Test on Multiple Systems

**Minimum test matrix:**
| OS | Edition | Result |
|----|---------|--------|
| Windows 10 22H2 | Pro | ✅ Passed |
| Windows 11 23H2 | Enterprise | ✅ Passed |
| Server 2019 | Standard | ✅ Passed |
| Server 2022 | Datacenter | ✅ Passed |

### Unit Testing with Pester

Create `Tests/Module-YourModule.Tests.ps1`:

```powershell
Describe "Module-YourModule" {
    BeforeAll {
        $results = & "$PSScriptRoot\..\Modules\Module-YourModule.ps1"
    }
    
    It "Returns results array" {
        $results | Should -Not -BeNullOrEmpty
        $results | Should -BeOfType [PSCustomObject]
    }
    
    It "Each result has required properties" {
        foreach ($result in $results) {
            $result.Module | Should -Not -BeNullOrEmpty
            $result.Category | Should -Not -BeNullOrEmpty
            $result.Status | Should -BeIn @("Pass", "Fail", "Warning", "Info", "Error")
            $result.Message | Should -Not -BeNullOrEmpty
            $result.Timestamp | Should -Not -BeNullOrEmpty
        }
    }
    
    It "Has at least 10 checks" {
        $results.Count | Should -BeGreaterOrEqual 10
    }
}

# Run tests
Invoke-Pester -Path ".\Tests\Module-YourModule.Tests.ps1"
```

---

## Code Style and Standards

### PowerShell Conventions

**Naming:**
```powershell
# Functions: Verb-Noun
function Get-SecurityConfig { }

# Variables: camelCase
$userName = "admin"
$isCompliant = $true

# Constants: UPPER_CASE
$MAX_RETRIES = 3

# Parameters: PascalCase
param([string]$ModuleName)
```

**Formatting:**
```powershell
# Opening braces on same line
if ($condition) {
    # Code
}

# 4-space indentation
function Test-Something {
    if ($test) {
        Write-Host "Testing"
    }
}

# Space after commas
$array = @("one", "two", "three")

# Spaces around operators
$result = $value1 + $value2
```

**Comments:**
```powershell
# Single-line for brief explanations
$result = Get-Data  # Retrieves configuration

<#
Multi-line comments for:
- Function documentation
- Complex logic
- Section headers
#>
```

### Error Handling

**Always use try/catch:**
```powershell
# Good
try {
    $value = Get-ItemProperty -Path "HKLM:\Path" -Name "Setting" -ErrorAction Stop
    Add-Result -Status "Pass" -Message "Found"
} catch {
    Add-Result -Status "Error" -Message "Failed: $_"
}

# Bad - no error handling
$value = Get-ItemProperty -Path "HKLM:\Path" -Name "Setting"
```

**Use appropriate ErrorAction:**
```powershell
# Stop on error (use in try/catch)
Get-Service -Name "Service" -ErrorAction Stop

# Continue silently
Get-Service -Name "Optional" -ErrorAction SilentlyContinue

# Inquire for user input
Remove-Item -Path "Important" -ErrorAction Inquire
```

### Status Level Guidelines

```powershell
# Pass - Configuration meets requirement
Add-Result -Status "Pass" -Message "UAC is enabled"

# Fail - Security issue, must remediate
Add-Result -Status "Fail" -Message "Guest account is ENABLED"

# Warning - Potential issue or non-critical deviation
Add-Result -Status "Warning" -Message "Password age is 90 days (recommend 60)"

# Info - For awareness, no action needed
Add-Result -Status "Info" -Message "RDP is enabled (verify authorized)"

# Error - Check could not complete
Add-Result -Status "Error" -Message "Failed to check BitLocker: Access denied"
```

---

## Debugging Techniques

### Debug Output

```powershell
# Add debug statements
Write-Debug "Checking registry path: HKLM:\Path"
Write-Debug "Retrieved value: $value"

# Run with -Debug
.\Windows-Security-Audit-Script.ps1 -Debug -Modules YourModule
```

### Verbose Output

```powershell
# Add verbose statements
Write-Verbose "Processing check 1 of 50"
Write-Verbose "Current status: $status"

# Run with -Verbose
.\Windows-Security-Audit-Script.ps1 -Verbose -Modules YourModule
```

### VS Code Debugging

1. Set breakpoint (F9) on line
2. Press F5 to start debugging
3. Step through code (F10/F11)
4. Inspect variables in Debug pane

### Common Issues

**Issue: Module not found**
```powershell
# Check module path
Test-Path ".\Modules\Module-YourModule.ps1"

# Verify current directory
Get-Location

# Run from correct directory
Set-Location "C:\Path\To\Project"
```

**Issue: Results not appearing**
```powershell
# Ensure module returns results
$results = & ".\Modules\Module-YourModule.ps1"
$results.Count  # Should be > 0
$results | Format-Table

# Check return statement at end
return $results
```

**Issue: Permission errors**
```powershell
# Verify running as administrator
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

# Some checks require admin
```

---

## Performance Optimization

### Best Practices

**1. Minimize WMI/CIM Calls**
```powershell
# Bad - Multiple calls
$os = Get-WmiObject Win32_OperatingSystem
$cs = Get-WmiObject Win32_ComputerSystem
$bios = Get-WmiObject Win32_BIOS

# Good - Single call with shared data
if (-not $SharedData.WMI) {
    $SharedData.WMI = @{
        OS = Get-WmiObject Win32_OperatingSystem
        CS = Get-WmiObject Win32_ComputerSystem
        BIOS = Get-WmiObject Win32_BIOS
    }
}
```

**2. Cache Registry Reads**
```powershell
# Bad - Read same path multiple times
$val1 = Get-ItemProperty "HKLM:\Path" -Name "Setting1"
$val2 = Get-ItemProperty "HKLM:\Path" -Name "Setting2"

# Good - Read once
$regPath = Get-ItemProperty "HKLM:\Path"
$val1 = $regPath.Setting1
$val2 = $regPath.Setting2
```

**3. Use -ErrorAction Appropriately**
```powershell
# Bad - Let errors write to console
Get-Service "NonExistent"

# Good - Suppress expected errors
Get-Service "NonExistent" -ErrorAction SilentlyContinue
```

### Measuring Performance

```powershell
# Time your module
Measure-Command {
    & ".\Modules\Module-YourModule.ps1"
}

# Target: < 1 minute for most modules
# Acceptable: < 3 minutes for comprehensive modules
```

---

## Documentation Requirements

### Module Header Documentation

```powershell
<#
.SYNOPSIS
    One-line summary (< 80 chars)

.DESCRIPTION
    Detailed description including:
    - What framework/standard is implemented
    - Major check categories
    - Applicable systems
    - Version of framework

.PARAMETER SharedData
    Hashtable for shared data between modules
    
.OUTPUTS
    Array of PSCustomObjects with check results

.EXAMPLE
    & .\Modules\Module-YourModule.ps1
    
.NOTES
    Author: Your Name
    Version: 5.0
    Based on: Framework Name Version 1.0
    Last Updated: 2024-12-25
    
.LINK
    https://framework-website.org/documentation
#>
```

### Check Documentation

Each check should have:
```powershell
# Control ID: Brief description
# Framework reference
try {
    # Check logic
    Add-Result -Category "Framework - Control 1.1" -Status "Pass" `
        -Message "Brief result message" `
        -Details "Framework Control 1.1: Why this matters and what it protects against" `
        -Remediation "Exact PowerShell command or GPO path to fix"
} catch {
    Add-Result -Status "Error" -Message "What failed: $_"
}
```

### Wiki Documentation

When adding a new module, create wiki page:
- Module overview
- Check categories
- Framework reference
- Usage examples
- When to use

---

## Submission Checklist

Before submitting a pull request:

### Code Quality
- [ ] Passes PSScriptAnalyzer with no errors
- [ ] Follows project coding standards
- [ ] No hardcoded paths or credentials
- [ ] Proper error handling (try/catch)
- [ ] Meaningful variable names
- [ ] Comments explain complex logic

### Testing
- [ ] Tested on Windows 10/11
- [ ] Tested on Windows Server (if applicable)
- [ ] Module runs independently
- [ ] Integrates with main orchestrator
- [ ] All output formats generate correctly
- [ ] No performance regression

### Documentation
- [ ] Module header documentation complete
- [ ] Each check properly documented
- [ ] Framework references included
- [ ] Remediation commands provided
- [ ] Wiki page created/updated
- [ ] CHANGELOG.md updated

### Git
- [ ] Committed to feature branch
- [ ] Descriptive commit messages
- [ ] Branch name follows convention
- [ ] No merge conflicts with main
- [ ] Squashed commits if needed

### Pull Request
- [ ] Clear title and description
- [ ] Links to related issues
- [ ] Screenshots if UI changes
- [ ] Test results included
- [ ] Reviewer assigned

---

## Getting Help

**Questions during development:**
- [GitHub Discussions](https://github.com/Sandler73/Windows-Security-Audit-Script/discussions) - General questions
- [GitHub Issues](https://github.com/Sandler73/Windows-Security-Audit-Script/issues) - Bugs or feature requests

**Resources:**
- [PowerShell Documentation](https://docs.microsoft.com/en-us/powershell/)
- [PSScriptAnalyzer Rules](https://github.com/PowerShell/PSScriptAnalyzer)
- [Pester Documentation](https://pester.dev/docs/quick-start)

---

**Ready to contribute?** See [CONTRIBUTING.md](https://github.com/Sandler73/Windows-Security-Audit-Script/wiki/CONTRIBUTING.md) or the [Development Guide](https://github.com/Sandler73/Windows-Security-Audit-Script/wiki/Development-Guide) for submission process!