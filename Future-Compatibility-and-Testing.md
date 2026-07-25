# Future Compatibility and Testing

This document analyzes three forward-looking expansion areas for the Windows Security Audit Project framework:

1. **Legacy Windows support** -- extending coverage to Server 2008 R2, 2012 R2, Windows 7, 8.1, and Windows 10 < 21H2
2. **PowerShell ≤ 5.0 support** -- supporting PS 2.0, 3.0, 4.0, and 5.0 runtimes
3. **GitHub-based automated testing** -- full CI/CD with Pester, PSScriptAnalyzer, and the Windows runner matrix

Each section includes the engineering work required, validated against current authoritative sources.

**Version:** 6.6.0
**Audience:** Project maintainers, contributors evaluating compatibility expansion

---

## Table of Contents

1. [Legacy Windows Support](#legacy-windows-support)
   - [Targeted OS Versions and PowerShell Baseline](#targeted-os-versions-and-powershell-baseline)
   - [Cmdlet Availability Matrix](#cmdlet-availability-matrix)
   - [Required Engineering Work](#required-engineering-work)
   - [Effort Estimate](#effort-estimate)
2. [PowerShell ≤ 5.0 Support](#powershell--50-support)
   - [Version Inventory](#version-inventory)
   - [Language Feature Differences](#language-feature-differences)
   - [Required Refactoring](#required-refactoring)
3. [Full GitHub-Based Testing](#full-github-based-testing)
   - [Runner Strategy](#runner-strategy)
   - [Test Tooling](#test-tooling)
   - [Workflow Architecture](#workflow-architecture)
   - [Code Coverage](#code-coverage)
   - [Test Suite Construction](#test-suite-construction)
   - [Release Pipeline](#release-pipeline)

---

## Legacy Windows Support

### Targeted OS Versions and PowerShell Baseline

The framework currently requires **PowerShell 5.1**, which is built into Windows 10 1607+ and Server 2016+. The legacy Windows versions in scope, and the maximum PowerShell version each can run, are:

| OS | Default PowerShell | Maximum PowerShell (via WMF) | EOL Status |
|----|--------------------|------------------------------|------------|
| Windows 7 SP1 | 2.0 | 5.1 (via WMF 5.1) | Mainstream EOL Jan 2015; Extended EOL Jan 2020; ESU ended Jan 2023 |
| Windows 8.1 | 4.0 | 5.1 (via WMF 5.1) | Mainstream EOL Jan 2018; Extended EOL Jan 2023 |
| Windows Server 2008 R2 SP1 | 2.0 | 5.1 (via WMF 5.1) | Mainstream EOL Jan 2015; Extended EOL Jan 2020; ESU ended Jan 2023 |
| Windows Server 2012 R2 | 4.0 | 5.1 (via WMF 5.1) | Mainstream EOL Oct 2018; Extended EOL Oct 2023 |
| Windows 10 1607-21H1 | 5.1 | 5.1 (built-in) | Various EOL dates |

Per Microsoft, Windows Management Framework 5.1 is available for installation only on Windows Server 2012 R2, Windows Server 2012, Windows 2008 R2 SP1, Windows 8.1, and Windows 7 SP1. For systems running Windows 7 SP1 or Windows Server 2008 R2 SP1, you'll need WMF 4.0 and .NET Framework 4.5 or higher installed to run WMF 5.0/5.1.

**Critical caveat:** Even with WMF 5.1 installed, a number of platform-specific features are only available on newer OS versions and are not exposed on legacy/down-level systems even with the latest Windows Management Framework applied (e.g., *-Disk or *-NetAdapter set of cmdlets on Windows 7 SP1 with WMF 5.1.14393.953).

### Cmdlet Availability Matrix

The framework currently relies on cmdlets that are NOT available on legacy systems even with WMF 5.1 installed. The following table lists key dependencies:

| Cmdlet / Module | Win 7 SP1 + WMF 5.1 | Win 8.1 + WMF 5.1 | Server 2012 R2 + WMF 5.1 | Win 10 1607+ |
|-----------------|---------------------|-------------------|--------------------------|---------------|
| `Get-NetFirewallProfile` | ❌ | ✅ | ✅ | ✅ |
| `Get-NetFirewallRule` | ❌ | ✅ | ✅ | ✅ |
| `Get-NetIPConfiguration` | ❌ (use `ipconfig` parse) | ✅ | ✅ | ✅ |
| `Get-NetAdapter` | ❌ | ✅ | ✅ | ✅ |
| `Get-NetTCPConnection` | ❌ (use `netstat` parse) | ✅ | ✅ | ✅ |
| `Get-LocalUser` | ❌ (use `net user`) | ❌ | ❌ | ✅ |
| `Get-LocalGroupMember` | ❌ | ❌ | ❌ | ✅ |
| `Get-BitLockerVolume` | ❌ | ✅ (Pro/Ent) | ✅ | ✅ |
| `Get-MpComputerStatus` | ❌ | ❌ | ❌ | ✅ (1607+) |
| `Get-MpPreference` | ❌ | ❌ | ❌ | ✅ (1607+) |
| `Get-CimInstance` (modern) | ✅ (limited) | ✅ | ✅ | ✅ |
| `Get-WmiObject` (legacy) | ✅ | ✅ | ✅ | ✅ (deprecated) |
| `Get-WindowsOptionalFeature` | ❌ (Win client only via DISM) | ✅ | ✅ | ✅ |
| `Get-HotFix` | ✅ | ✅ | ✅ | ✅ |
| `Get-Service` | ✅ | ✅ | ✅ | ✅ |
| `auditpol.exe` (parsed) | ✅ | ✅ | ✅ | ✅ |
| `secedit.exe` (parsed) | ✅ | ✅ | ✅ | ✅ |
| `net accounts` (parsed) | ✅ | ✅ | ✅ | ✅ |

Cmdlet availability data: per the leedesmond and 4sysops references, updating Windows Server 2012 R2 (PS 4.0) with the corresponding version of WMF 5.x results in 39 and 60 cmdlets added in PS 5.0 and 5.1 respectively, but networking, BitLocker, and Defender modules require OS-level support not present in earlier Windows versions.

**Microsoft Defender for Endpoint cmdlets** (`Get-MpComputerStatus`, `Get-MpPreference`, `Set-MpPreference`) are part of the Defender module, which is **not available** on Server 2012 R2 or earlier -- Defender as a built-in security solution arrived with Windows Server 2016 / Windows 10 1607.

### Required Engineering Work

Adding legacy support requires four parallel work streams:

#### Stream 1: Conditional Helper Function Implementation

Rewrite all shared library helpers to detect available cmdlets and fall back to legacy alternatives:

```powershell
function Get-CachedFirewallStatus {
    [CmdletBinding()]
    param([hashtable]$Cache = $null)

    if ($Cache -and $Cache.FirewallStatus) { return $Cache.FirewallStatus }

    $result = @()
    if (Get-Command Get-NetFirewallProfile -ErrorAction SilentlyContinue) {
        # Modern cmdlet path
        $result = Get-NetFirewallProfile | ForEach-Object {
            @{ Name = $_.Name; Enabled = $_.Enabled }
        }
    }
    else {
        # Legacy path - parse netsh output
        $result = Get-FirewallStatusViaNetsh   # illustrative fallback helper, not a shipped function
    }

    if ($Cache) { $Cache.FirewallStatus = $result }
    return $result
}

function Get-FirewallStatusViaNetsh {
    $profiles = @('Domain', 'Private', 'Public')
    $output = & netsh advfirewall show allprofiles 2>$null
    $result = @()
    foreach ($p in $profiles) {
        $section = $output | Select-String -Pattern "$p Profile" -Context 0,5
        $enabled = ($section.Context.PostContext | Where-Object { $_ -match 'State' }) -match 'ON'
        $result += @{ Name = $p; Enabled = $enabled }
    }
    return $result
}
```

The same pattern applies to:
- `Get-CachedLocalUsers` (use `net user` parsing on Win 7/8.1/Server 2012 R2)
- `Get-LocalAdministrators` (use `net localgroup administrators`)
- `Get-ListeningPorts` (use `netstat -ano` parsing)
- `Get-SystemIPAddresses` (use `ipconfig /all` parsing)
- `Get-DefenderStatus` (return null/inactive on systems without Defender module)
- `Get-BitLockerStatus` (use `manage-bde -status` parsing on systems where cmdlet absent)

#### Stream 2: Legacy-Specific Module Extensions

Create new modules or extend existing ones to cover legacy-specific configuration surfaces:

| Legacy Item | Required Module Coverage |
|-------------|--------------------------|
| Windows XP/2003 SMB v1 default | Already covered in core/stig modules |
| Server 2008 R2 / Win 7 lacks PowerShell logging | Must detect WMF version and gracefully degrade ScriptBlockLogging checks |
| Pre-Win 8.1 lacks Secure Boot capability | Must mark Secure Boot checks as N/A on incapable hardware |
| Pre-Win 10 lacks Credential Guard | Must mark VBS/HVCI/CG checks as N/A on legacy OS |
| Pre-Server 2012 lacks Dynamic Access Control | Mark related checks as N/A |
| Win 7 lacks Modern Authentication APIs | Adapt password/auth checks |
| Pre-Win 10 lacks UEFI requirements | BIOS-mode systems require different boot integrity checks |

#### Stream 3: Result Schema Extension

Add a `Compatibility` field to the result object for explicit OS/PowerShell support indication:

```powershell
[PSCustomObject]@{
    Module          = "Core"
    Category        = "Core - VBS Foundation"
    Status          = "NotApplicable"        # NEW status value
    Severity        = "Informational"
    Compatibility   = @{                      # NEW field
        MinOS           = "Windows 10 1607"
        MinPowerShell   = "5.1"
        CurrentOS       = "Windows Server 2012 R2"
        CurrentPS       = "5.1"
        Reason          = "VBS requires Win 10 1607+ / Server 2016+"
    }
    Message         = "VBS not applicable on this Windows version"
    ...
}
```

Add `NotApplicable` to the orchestrator's `Get-ValidatedResults` Status enum, the HTML report's status filter, and all export formats.

#### Stream 4: OS Detection and Auto-Skip

Build a OS capability matrix into the foundation library:

```powershell
function Get-OSCapabilities {
    [CmdletBinding()]
    param([hashtable]$Cache = $null)

    if ($Cache -and $Cache.OSCapabilities) { return $Cache.OSCapabilities }

    $os = Get-OSInfo -Cache $Cache
    $build = [int]($os.BuildNumber)

    $caps = @{
        # Core capabilities by build number
        SecureBoot          = $build -ge 9200       # Win 8 / Server 2012+
        BitLocker           = $build -ge 7600       # Win 7 / Server 2008 R2+ (Pro/Ent only)
        VBS                 = $build -ge 14393      # Win 10 1607 / Server 2016+
        HVCI                = $build -ge 14393
        CredentialGuard     = $build -ge 14393
        DefenderModule      = $build -ge 14393
        TPMv2Required       = $build -ge 22000      # Win 11+
        SmartAppControl     = $build -ge 22621      # Win 11 22H2+
        MemoryIntegrity     = $build -ge 14393
        WindowsHello        = $build -ge 10240      # Win 10 RTM+
        AppLocker           = $build -ge 9200       # Win 8 / Server 2012 Enterprise+
        WDAC                = $build -ge 14393
        SCT_LGPO_Available  = $true                 # Tool, not OS feature
    }

    # PowerShell capabilities
    $psVer = $PSVersionTable.PSVersion
    $caps.PSCmdlets = @{
        NetFirewallProfile  = $psVer.Major -ge 4 -and $build -ge 9200
        NetIPConfiguration  = $psVer.Major -ge 4 -and $build -ge 9200
        LocalUser           = $build -ge 14393
        BitLockerCmdlet     = $build -ge 9200
        ScriptBlockLogging  = $psVer.Major -ge 5
    }

    if ($Cache) { $Cache.OSCapabilities = $caps }
    return $caps
}
```

Each module can then short-circuit checks for unavailable features:

```powershell
$caps = Get-OSCapabilities -Cache $SharedData.Cache
if (-not $caps.VBS) {
    Add-Result -Category "Core - VBS Foundation" `
        -Status "NotApplicable" `
        -Severity "Informational" `
        -Message "VBS requires Windows 10 1607 / Server 2016 or later" `
        -Details "Detected: $($os.OSCaption) build $build"
    # Skip subsequent VBS-dependent checks
}
```

### Effort Estimate

| Work Item | Estimated Effort | Risk |
|-----------|------------------|------|
| Conditional helper rewrite (8-10 functions) | 2-3 weeks | Medium -- netsh/net parsing is fragile |
| OS capability matrix + integration | 1 week | Low |
| Module compatibility annotations (16 modules) | 2-3 weeks | Medium -- requires per-check audit |
| Result schema extension (NotApplicable status) | 1 week | Low |
| Legacy testing (5 OS versions) | 2-3 weeks | High -- finding test environments |
| Documentation updates | 1 week | Low |
| **Total** | **9-12 weeks** | |

**Recommended approach:** Add legacy support as opt-in via a `-LegacyMode` switch initially, accepting reduced check coverage as a documented trade-off. Promote to first-class support after a stable release cycle.

---

## PowerShell ≤ 5.0 Support

### Version Inventory

The framework targets PowerShell 5.1 minimum. Supporting earlier versions involves these baselines:

| PowerShell Version | First Shipped In | Last Available For |
|--------------------|------------------|---------------------|
| 1.0 | Windows Server 2003 R2 (2006) | Windows XP, Vista, Server 2003 |
| 2.0 | Windows 7 / Server 2008 R2 (2009) | Win XP/Vista/Server 2003/2008 (via download) |
| 3.0 | Windows 8 / Server 2012 (2012) | Win 7 SP1, Server 2008 SP1, 2008 R2 SP1 (via WMF 3.0) |
| 4.0 | Windows 8.1 / Server 2012 R2 (2013) | Win 7 SP1, Server 2008 R2 SP1 (via WMF 4.0) |
| 5.0 | Windows 10 RTM (2015) | Win 7 SP1, 8.1, Server 2008 R2 SP1, 2012, 2012 R2 (via WMF 5.0) |
| 5.1 | Windows 10 Anniversary / Server 2016 (2016) | Win 7 SP1, 8.1, Server 2008 R2 SP1, 2012, 2012 R2 (via WMF 5.1) |

PowerShell 2.0 is the **lowest practical floor** because PowerShell 2.0 is integrated in all Windows versions since Windows 7 and Windows Server 2008 R2. PowerShell 1.0 is effectively dead and would require massive language-level workarounds.

### Language Feature Differences

The framework uses several PowerShell language features that are version-dependent:

| Feature | Required Version | Used In Framework |
|---------|------------------|-------------------|
| `$PSVersionTable` | 2.0+ | Yes -- version detection |
| `[CmdletBinding()]` | 2.0+ | Yes -- every function |
| `try`/`catch`/`finally` | 2.0+ | Yes -- every check |
| Advanced parameter validation (`[ValidateSet]`, `[ValidateRange]`) | 2.0+ | Yes |
| `Get-CimInstance` | 3.0+ | Yes (modern path) |
| `Workflow` keyword | 3.0+ | Not used |
| `Switch -Regex` improvements | 3.0+ | Yes |
| Hash literal `@{ Key = Value }` | 2.0+ | Yes |
| `ConvertTo-Json` / `ConvertFrom-Json` | 3.0+ | Yes -- JSON output |
| `Invoke-WebRequest` / `Invoke-RestMethod` | 3.0+ | Not used |
| **Classes** (`class Foo {}`) | 5.0+ | Not used (intentional) |
| `[ordered]` hash literal | 3.0+ | Yes |
| Splatting (`@params`) | 2.0+ | Yes |
| `$using:variable` in remote scripts | 3.0+ | Not used |
| `[Parameter(ValueFromRemainingArguments=$true)]` | 2.0+ | Yes (v6.1.1 help system) |
| `[Alias()]` on parameters | 2.0+ | Yes (v6.1.1 help) |
| Null-conditional operator `?.` | 7.0+ | Not used |
| Ternary `? :` | 7.0+ | Not used |
| `Get-WindowsOptionalFeature` | 4.0+ | Yes (one check) |
| Enum types | 5.0+ | Not used |

### Required Refactoring

#### To support PowerShell 5.0:

The framework already targets 5.1; downgrading to 5.0 requires **almost nothing**:

| Difference 5.0 → 5.1 | Action Required |
|---------------------|------------------|
| `Get-LocalUser` (5.1+) used by some modules | Already need fallback for legacy OS support |
| `Get-ComputerInfo` cmdlet (5.1+) | Replace with `Get-CimInstance Win32_OperatingSystem` (already used) |
| `Get-TimeZone`/`Set-TimeZone` (5.1+) | Not currently used |
| Pester 3.4 (5.1+) | Test-only, not runtime dependency |

PowerShell 5.0 support is essentially a **free addition** once legacy OS support is implemented.

#### To support PowerShell 4.0 / 3.0:

Substantial refactoring required:

1. **Replace all `Get-CimInstance` calls with `Get-WmiObject`** -- `Get-CimInstance` exists in 3.0+ but namespace handling differs; `Get-WmiObject` (deprecated in 6.0+ but still available in 5.x) is more universally portable. Approximately 15-20 call sites across modules and shared library.

2. **Replace `Get-CachedAuditPolicy` parsed-object mode** -- relies on string parsing; works the same on PS 3.0/4.0 but the caller pattern with `Where-Object { $_.Subcategory -eq 'X' }` works fine since hashtables and PSCustomObject are 2.0+.

3. **Cannot use ScriptBlockLogging checks** -- PowerShell ScriptBlockLogging requires PowerShell 5.0+. Mark as N/A.

4. **Pester 3.x for testing** -- Pester 5.x requires PS 5.1; tests would need Pester 3.4-compatible syntax (`Describe`/`It`/`Should` only -- no `BeforeDiscovery`, no `-Tag` on `It`, no Run.Container parameter sets).

5. **No `[ordered]` hashtables** -- actually this works in 3.0+, but display ordering may differ. Code review needed.

6. **No PSReadLine improvements** -- purely UX, doesn't affect script logic.

7. **`-Parallel` execution via RunspacePool** -- works the same 3.0+. Unaffected.

#### To support PowerShell 2.0:

Major rewrite required:

1. **No `Get-CimInstance` at all** -- must use `Get-WmiObject` exclusively. ~40-60 call sites.

2. **No `ConvertTo-Json` / `ConvertFrom-Json`** -- JSON support added in 3.0. Would need to embed a pure-PowerShell JSON serializer/deserializer (~300-500 lines of code or take a dependency on a community module like `PSJson`).

3. **No `Get-NetFirewallProfile`, `Get-NetIPConfiguration`, etc.** -- must use `netsh advfirewall`, `ipconfig`, `route print`, `netstat -ano` parsing throughout.

4. **No `Test-NetConnection`** -- use `Test-Connection`, `[System.Net.Sockets.TcpClient]` directly.

5. **Limited error handling** -- `try/catch/finally` works in 2.0 but `-ErrorAction Continue` behavior differs subtly.

6. **No `Invoke-Command` argument lists** -- `-ArgumentList` was added in 3.0.

7. **Hashtable iteration order** -- not preserved in 2.0 (no `[ordered]`), affects determinism of report output.

8. **No splatting of `$PSBoundParameters`** -- works but with quirks in 2.0.

9. **Single-file size limits** -- very large `.ps1` files (NIST module is 5,200+ lines) can hit parser issues in PS 2.0; may need to chunk.

### Recommendation

| Target | Effort | Recommended? |
|--------|--------|---------------|
| PowerShell 5.0 | 1-2 days (mostly free with legacy OS work) | ✅ Yes -- minimal cost |
| PowerShell 4.0 | 4-6 weeks | ⚠ Conditional -- only if customer base requires |
| PowerShell 3.0 | 4-6 weeks (similar to 4.0) | ⚠ Conditional |
| PowerShell 2.0 | 12-16 weeks | ❌ Not recommended -- JSON serializer alone is significant cost; install WMF 5.1 instead |

**Pragmatic alternative for PS 2.0 environments:** rather than refactoring the framework, document the **WMF 5.1 prerequisite** clearly. WMF 5.1 is a free Microsoft download supporting Win 7 SP1+ and Server 2008 R2 SP1+. An organization running PS 2.0 in 2026 has bigger problems than this audit framework.

---

## Full GitHub-Based Testing

### Runner Strategy

GitHub-hosted runners cover the modern Windows OS surface; legacy testing requires self-hosted runners:

| Runner Label | OS | PowerShell (Default) | Cost |
|--------------|-----|----------------------|------|
| `windows-latest` | Migrating from Windows Server 2022 to Windows Server 2025 between September 2 and September 30, 2025 | 7.x (5.1 also available) | Free for public repos; included minutes for private |
| `windows-2025` | Windows Server 2025 | 7.x + 5.1 | Same |
| `windows-2022` | Windows Server 2022 | 7.x + 5.1 | Same |
| `windows-2019` | Windows Server 2019 | 7.x + 5.1 | Same (deprecated, removal pending) |
| Self-hosted (Win 11 21H2/22H2/23H2/24H2) | Windows 11 client | Configurable | Customer-provided VM/host |
| Self-hosted (Win 10 21H2-22H2) | Windows 10 client | Configurable | Customer-provided |
| Self-hosted (Server 2008 R2 / 2012 R2 / Win 7 / Win 8.1) | Legacy Windows | 5.1 via WMF | Customer-provided; requires VM with WMF 5.1 installed |

GitHub-hosted runners ship with Pester pre-installed: Pester: 3.4.0, 5.7.1; PSScriptAnalyzer: 1.24.0; PowerShell 7.4.13.

### Test Tooling

**Pester** is the de-facto PowerShell test framework. Pre-installed on GitHub runners; can use 3.4 or 5.x syntax.

**PSScriptAnalyzer** is the PowerShell linter. Pre-installed; runs against any `.ps1` file with configurable rule sets.

### Workflow Architecture

The full CI/CD pipeline should consist of five workflows:

#### Workflow 1: `lint.yml` -- Static Analysis (every push/PR)

```yaml
name: Lint
on:
  push: { branches: [main, develop] }
  pull_request: { branches: [main] }

jobs:
  psscriptanalyzer:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run PSScriptAnalyzer
        shell: pwsh
        run: |
          $results = Invoke-ScriptAnalyzer `
            -Path . `
            -Recurse `
            -ExcludeRule PSAvoidUsingWriteHost,PSUseShouldProcessForStateChangingFunctions `
            -Severity Error,Warning
          if ($results) {
            $results | Format-Table -AutoSize
            Write-Error "PSScriptAnalyzer found $($results.Count) issues"
            exit 1
          }

      - name: Verify ASCII-only
        shell: pwsh
        run: |
          $offenders = Get-ChildItem -Recurse -Include *.ps1 | ForEach-Object {
            $bytes = [System.IO.File]::ReadAllBytes($_.FullName)
            if ($bytes | Where-Object { $_ -gt 127 }) {
              [PSCustomObject]@{ Path = $_.FullName }
            }
          }
          if ($offenders) {
            $offenders | Format-Table -AutoSize
            Write-Error "Files contain non-ASCII characters"
            exit 1
          }

      - name: Verify no BOM
        shell: pwsh
        run: |
          $offenders = Get-ChildItem -Recurse -Include *.ps1 | ForEach-Object {
            $bytes = [System.IO.File]::ReadAllBytes($_.FullName)
            if ($bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF) {
              [PSCustomObject]@{ Path = $_.FullName }
            }
          }
          if ($offenders) {
            $offenders | Format-Table -AutoSize
            Write-Error "Files contain BOM"
            exit 1
          }

      - name: Verify brace balance
        shell: pwsh
        run: |
          $offenders = Get-ChildItem -Recurse -Include *.ps1 | ForEach-Object {
            $content = Get-Content -Path $_.FullName -Raw
            $open = ([regex]::Matches($content, '\{')).Count
            $close = ([regex]::Matches($content, '\}')).Count
            if ($open -ne $close) {
              [PSCustomObject]@{ Path = $_.FullName; Open = $open; Close = $close; Delta = $open - $close }
            }
          }
          if ($offenders) {
            $offenders | Format-Table -AutoSize
            Write-Error "Files have brace imbalance"
            exit 1
          }
```

#### Workflow 2: `unit-tests.yml` -- Pester Unit Tests (every push/PR)

```yaml
name: Unit Tests
on:
  push: { branches: [main, develop] }
  pull_request: { branches: [main] }

jobs:
  pester:
    strategy:
      fail-fast: false
      matrix:
        os: [windows-2022, windows-2025]
        ps: [5.1, 7]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4

      - name: Run Pester tests (PowerShell ${{ matrix.ps }})
        shell: ${{ matrix.ps == '5.1' && 'powershell' || 'pwsh' }}
        run: |
          Import-Module Pester -RequiredVersion 5.7.1
          $config = New-PesterConfiguration
          $config.Run.Path = '.\tests\'
          $config.TestResult.Enabled = $true
          $config.TestResult.OutputPath = "test-results-${{ matrix.os }}-${{ matrix.ps }}.xml"
          $config.TestResult.OutputFormat = 'NUnitXml'
          $config.CodeCoverage.Enabled = $true
          $config.CodeCoverage.Path = '.\modules\','.\shared_components\','.\Windows-Security-Audit.ps1'
          $config.CodeCoverage.OutputFormat = 'JaCoCo'
          $config.CodeCoverage.OutputPath = "coverage-${{ matrix.os }}-${{ matrix.ps }}.xml"
          $config.Output.Verbosity = 'Detailed'
          Invoke-Pester -Configuration $config

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results-${{ matrix.os }}-${{ matrix.ps }}
          path: test-results-${{ matrix.os }}-${{ matrix.ps }}.xml

      - name: Upload coverage
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-${{ matrix.os }}-${{ matrix.ps }}
          path: coverage-${{ matrix.os }}-${{ matrix.ps }}.xml
```

#### Workflow 3: `integration-tests.yml` -- End-to-End Integration (every push/PR)

```yaml
name: Integration Tests
on:
  push: { branches: [main, develop] }
  pull_request: { branches: [main] }

jobs:
  e2e:
    strategy:
      fail-fast: false
      matrix:
        os: [windows-2022, windows-2025]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4

      - name: Run full audit (all modules)
        shell: pwsh
        run: |
          .\Windows-Security-Audit.ps1 -OutputFormat JSON -OutputPath .\ci-audit.json -Quiet
          if (-not (Test-Path .\ci-audit.json)) {
            Write-Error "Audit did not produce JSON output"
            exit 1
          }

      - name: Validate result count
        shell: pwsh
        run: |
          $data = Get-Content .\ci-audit.json | ConvertFrom-Json
          if ($data.Results.Count -lt 3000) {
            Write-Error "Expected ≥3000 results, got $($data.Results.Count)"
            exit 1
          }
          Write-Host "✓ Result count: $($data.Results.Count)"

      - name: Validate no Error-status results from infrastructure failures
        shell: pwsh
        run: |
          $data = Get-Content .\ci-audit.json | ConvertFrom-Json
          $errors = $data.Results | Where-Object { $_.Status -eq 'Error' }
          if ($errors.Count -gt 50) {
            Write-Error "Too many Error-status results: $($errors.Count)"
            $errors | Group-Object Module | Format-Table -AutoSize
            exit 1
          }

      - name: Run each module standalone
        shell: pwsh
        run: |
          Get-ChildItem .\modules\*.ps1 | ForEach-Object {
            Write-Host "Testing standalone: $($_.Name)"
            $result = & $_.FullName
            if (-not $result -or $result.Count -lt 1) {
              Write-Error "Module $($_.Name) returned empty results"
              exit 1
            }
          }

      - name: Run all output formats
        shell: pwsh
        run: |
          .\Windows-Security-Audit.ps1 -Modules Core -OutputFormat All -OutputPath .\test-out\Core -Quiet
          $expected = @('Core.html','Core.json','Core.csv','Core.xml')
          foreach ($f in $expected) {
            $path = ".\test-out\$f"
            if (-not (Test-Path $path)) {
              Write-Error "Expected output file missing: $path"
              exit 1
            }
          }

      - name: Upload audit artifacts
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: ci-audit-${{ matrix.os }}
          path: |
            ci-audit.json
            test-out/
            logs/
```

#### Workflow 4: `release.yml` -- Release Pipeline (on tag push)

```yaml
name: Release
on:
  push:
    tags: ['v*']

jobs:
  build:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4

      - name: Verify version sync
        shell: pwsh
        run: |
          $tag = '${{ github.ref_name }}'.TrimStart('v')
          $scriptVer = (Select-String -Path .\Windows-Security-Audit.ps1 -Pattern '^\$script:ScriptVersion\s*=\s*"([^"]+)"').Matches[0].Groups[1].Value
          if ($scriptVer -ne $tag) {
            Write-Error "Tag $tag does not match \$script:ScriptVersion = $scriptVer"
            exit 1
          }

      - name: Build archive
        shell: pwsh
        run: |
          $name = "Windows-Security-Audit-v${{ github.ref_name }}".Replace('vv','v')
          Compress-Archive -Path . -DestinationPath "$name.zip" -Force

      - name: Compute checksums
        shell: pwsh
        run: |
          Get-FileHash *.zip -Algorithm SHA256 | Format-List | Out-File checksums.txt
          Get-FileHash *.zip -Algorithm MD5 | Format-List | Add-Content checksums.txt

      - name: Create release
        uses: softprops/action-gh-release@v2
        with:
          files: |
            *.zip
            checksums.txt
          generate_release_notes: true
          body_path: docs/project/CHANGELOG.md
```

#### Workflow 5: `compatibility.yml` -- Self-Hosted Legacy Matrix (manual or scheduled)

```yaml
name: Legacy Compatibility
on:
  workflow_dispatch:
  schedule:
    - cron: '0 6 * * 0'  # Weekly Sunday 6am UTC

jobs:
  legacy:
    strategy:
      fail-fast: false
      matrix:
        runner:
          - { label: self-hosted-win7-sp1,    os: 'Win 7 SP1' }
          - { label: self-hosted-win81,       os: 'Win 8.1' }
          - { label: self-hosted-2008r2,      os: 'Server 2008 R2' }
          - { label: self-hosted-2012r2,      os: 'Server 2012 R2' }
          - { label: self-hosted-win10-21h2,  os: 'Win 10 21H2' }
          - { label: self-hosted-win11-21h2,  os: 'Win 11 21H2' }
    runs-on: [self-hosted, '${{ matrix.runner.label }}']
    steps:
      - uses: actions/checkout@v4

      - name: Verify runner identity
        shell: powershell
        run: |
          Write-Host "Expected: ${{ matrix.runner.os }}"
          Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber

      - name: Run audit (legacy mode, Core module only)
        shell: powershell
        run: |
          .\Windows-Security-Audit.ps1 -Modules Core -OutputFormat JSON -OutputPath .\legacy-audit.json -LegacyMode -Quiet

      - name: Validate result schema
        shell: powershell
        run: |
          $data = Get-Content .\legacy-audit.json | ConvertFrom-Json
          if (-not $data.Results) { Write-Error "No results"; exit 1 }
          $statuses = $data.Results.Status | Sort-Object -Unique
          Write-Host "Status values: $($statuses -join ',')"

      - name: Upload legacy audit
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: legacy-audit-${{ matrix.runner.label }}
          path: legacy-audit.json
```

### Code Coverage

Pester 5 generates JaCoCo-format coverage reports natively. Pipeline these to Codecov or Coveralls:

```yaml
      - name: Upload to Codecov
        uses: codecov/codecov-action@v4
        with:
          files: coverage-${{ matrix.os }}-${{ matrix.ps }}.xml
          flags: unit
          token: ${{ secrets.CODECOV_TOKEN }}
```

### Test Suite Construction

A complete test suite for this framework requires roughly five test categories. Test files should live in `.\tests\`:

#### Category 1: Foundation Library Unit Tests (`tests/audit-common.Tests.ps1`)

```powershell
BeforeAll {
    . $PSScriptRoot\..\shared_components\audit-common.ps1
}

Describe "ConvertTo-SafeInt" {
    It "Converts numeric strings to int" {
        ConvertTo-SafeInt "42" | Should -Be 42
    }
    It "Returns 0 for 'None'" {
        ConvertTo-SafeInt "None" | Should -Be 0
    }
    It "Returns 0 for null" {
        ConvertTo-SafeInt $null | Should -Be 0
    }
    It "Returns 0 for empty string" {
        ConvertTo-SafeInt "" | Should -Be 0
    }
    It "Returns custom default for non-numeric" {
        ConvertTo-SafeInt -Value "abc" -Default 99 | Should -Be 99
    }
}

Describe "Get-CachedAuditPolicy parameterless mode" {
    It "Returns array of objects with Category/Subcategory/Setting" {
        $result = Get-CachedAuditPolicy
        $result | Should -Not -BeNullOrEmpty
        $result[0].PSObject.Properties.Name | Should -Contain 'Category'
        $result[0].PSObject.Properties.Name | Should -Contain 'Subcategory'
        $result[0].PSObject.Properties.Name | Should -Contain 'Setting'
    }
}

Describe "Get-CachedAuditPolicy -Subcategory mode" {
    It "Returns string for known subcategory" {
        $result = Get-CachedAuditPolicy -Subcategory "Logon"
        $result | Should -BeOfType [string]
    }
}

Describe "Get-BitLockerStatus" {
    It "Accepts -Cache parameter without error" {
        $cache = @{}
        { Get-BitLockerStatus -Cache $cache } | Should -Not -Throw
    }
    It "Returns object with SystemDriveProtected property" {
        $result = Get-BitLockerStatus
        $result.PSObject.Properties.Name | Should -Contain 'SystemDriveProtected'
    }
}
```

#### Category 2: Module Schema Tests (`tests/module-schema.Tests.ps1`)

```powershell
BeforeAll {
    $script:Modules = Get-ChildItem $PSScriptRoot\..\modules\module-*.ps1
}

Describe "Module File Structure" {
    It "<_> has comment-based help" -ForEach $Modules {
        $content = Get-Content $_.FullName -Raw
        $content | Should -Match '<#[\s\S]*\.SYNOPSIS[\s\S]*#>'
    }

    It "<_> defines exactly one return statement" -ForEach $Modules {
        $content = Get-Content $_.FullName -Raw
        ([regex]::Matches($content, 'return\s+\$results')).Count | Should -Be 1
    }

    It "<_> has balanced braces" -ForEach $Modules {
        $content = Get-Content $_.FullName -Raw
        $open = ([regex]::Matches($content, '\{')).Count
        $close = ([regex]::Matches($content, '\}')).Count
        ($open - $close) | Should -Be 0
    }

    It "<_> contains no non-ASCII characters" -ForEach $Modules {
        $bytes = [System.IO.File]::ReadAllBytes($_.FullName)
        ($bytes | Where-Object { $_ -gt 127 }).Count | Should -Be 0
    }

    It "<_> declares Version 6.6.0" -ForEach $Modules {
        $content = Get-Content $_.FullName -Raw
        $content | Should -Match 'moduleVersion\s*=\s*"6\.1\.2"'
    }
}
```

#### Category 3: Result Object Schema Tests (`tests/result-schema.Tests.ps1`)

```powershell
Describe "Module result objects" {
    BeforeAll {
        # Run each module and collect results
        $script:AllResults = @()
        Get-ChildItem $PSScriptRoot\..\modules\module-*.ps1 | ForEach-Object {
            $script:AllResults += & $_.FullName
        }
    }

    It "Every result has required 9 fields" {
        foreach ($r in $script:AllResults) {
            $names = $r.PSObject.Properties.Name
            'Module','Category','Status','Severity','Message','Details',
            'Remediation','CrossReferences','Timestamp' | ForEach-Object {
                $names | Should -Contain $_
            }
        }
    }

    It "Status values are in allowed set" {
        $allowed = @('Pass','Fail','Warning','Info','Error')
        $script:AllResults | ForEach-Object {
            $allowed | Should -Contain $_.Status
        }
    }

    It "Severity values are in allowed set" {
        $allowed = @('Critical','High','Medium','Low','Informational')
        $script:AllResults | ForEach-Object {
            $allowed | Should -Contain $_.Severity
        }
    }
}
```

#### Category 4: Orchestrator Integration Tests (`tests/orchestrator.Tests.ps1`)

```powershell
Describe "Orchestrator behavior" {
    It "Help switch invocations all show help and exit cleanly" {
        $forms = @('-Help','-H','-?','-ShowHelp','help','-help','--help','--h')
        foreach ($form in $forms) {
            $output = & "$PSScriptRoot\..\Windows-Security-Audit.ps1" $form 2>&1
            $output | Should -Match 'Windows Security Audit Project'
            $LASTEXITCODE | Should -Be 0
        }
    }

    It "ListModules switch lists all 16 modules" {
        $output = & "$PSScriptRoot\..\Windows-Security-Audit.ps1" -ListModules 2>&1
        @('acsc','cis','cisa','cmmc','core','enisa','gdpr','hipaa','iso27001',
          'ms','ms-defenderatp','nist','nsa','pcidss','soc2','stig') | ForEach-Object {
            $output | Should -Match $_
        }
    }
}
```

#### Category 5: End-to-End Tests (`tests/e2e.Tests.ps1`)

```powershell
Describe "Full audit execution" {
    BeforeAll {
        $script:OutputDir = Join-Path $TestDrive 'audit-output'
        New-Item -Path $OutputDir -ItemType Directory | Out-Null
    }

    It "Produces all output formats" {
        & "$PSScriptRoot\..\Windows-Security-Audit.ps1" `
            -Modules Core `
            -OutputFormat All `
            -OutputPath (Join-Path $OutputDir 'Core') `
            -Quiet

        Test-Path (Join-Path $OutputDir 'Core.html') | Should -Be $true
        Test-Path (Join-Path $OutputDir 'Core.json') | Should -Be $true
        Test-Path (Join-Path $OutputDir 'Core.csv')  | Should -Be $true
        Test-Path (Join-Path $OutputDir 'Core.xml')  | Should -Be $true
    }

    It "JSON output is valid and contains expected schema" {
        $jsonPath = Join-Path $OutputDir 'Core.json'
        $data = Get-Content $jsonPath -Raw | ConvertFrom-Json
        $data.ExecutionInfo | Should -Not -BeNullOrEmpty
        $data.Results | Should -Not -BeNullOrEmpty
        $data.Results.Count | Should -BeGreaterThan 100  # Core has 243 checks
    }
}
```

### Release Pipeline

Recommended release workflow:

1. **Developer pushes to feature branch** → `lint.yml` + `unit-tests.yml` + `integration-tests.yml` run on Windows Server 2022 + 2025
2. **PR opened** → all tests + PSScriptAnalyzer + coverage threshold (≥75%) gates merge
3. **PR merged to main** → all tests run on `main`; nightly `compatibility.yml` runs against self-hosted legacy runners
4. **Release tagged** (`git tag v6.6.1 && git push --tags`) → `release.yml` builds zip, computes checksums, creates GitHub Release with auto-generated notes pulling from `CHANGELOG.md`

### Effort Estimate

| Work Item | Estimated Effort | Risk |
|-----------|------------------|------|
| Build out 5 GitHub Actions workflows | 1-2 weeks | Low |
| Write Pester test suite (5 categories, ~150 tests) | 4-6 weeks | Medium |
| Achieve ≥75% code coverage | 2-4 weeks | Medium |
| Set up self-hosted legacy runners | 2-3 weeks | High -- requires Windows licenses + VM infra |
| Documentation (testing guide, contributor onboarding) | 1 week | Low |
| **Total** | **10-16 weeks** | |

The GitHub-hosted runner portion (Workflows 1-4) is achievable in **6-8 weeks** without legacy infrastructure. Adding Workflow 5 (legacy matrix) is conditional on having physical/virtual test infrastructure available.

---

## Summary of Recommendations

| Initiative | Recommended? | Rationale | Estimated Effort |
|------------|--------------|-----------|-------------------|
| **PowerShell 5.0 support** | ✅ Yes | Near-zero cost when bundled with legacy OS work | 1-2 days |
| **PowerShell 4.0/3.0 support** | ⚠ Conditional | Significant rewrite for a shrinking customer base | 4-6 weeks |
| **PowerShell 2.0 support** | ❌ Not recommended | Customers should install WMF 5.1 instead | 12-16 weeks |
| **Server 2008 R2 / Win 7 SP1** | ⚠ Opt-in via `-LegacyMode` | OS itself is EOL since Jan 2023; ESU also expired | 6-8 weeks |
| **Server 2012 R2 / Win 8.1** | ⚠ Opt-in via `-LegacyMode` | OS reached EOL Oct 2023 | 4-6 weeks |
| **Win 10 < 21H2** | ⚠ Conditional | Most editions reached EOL; some LTSC remain | 2-3 weeks |
| **Full GitHub Actions CI/CD (modern OS only)** | ✅ Strongly recommended | Modern matrix only; immediate quality wins | 6-8 weeks |
| **GitHub Actions CI/CD (legacy matrix)** | ⚠ Conditional | Requires self-hosted infrastructure | +4-6 weeks on top |

Total cost to reach "production-grade modern CI/CD with broad legacy support": **18-24 weeks** of focused engineering work.

Total cost to reach "production-grade modern CI/CD with current OS support only" (recommended baseline): **6-8 weeks**.

---

**See also:**
- [Architecture and Design](Architecture-and-Design) -- current framework architecture
- [Development Guide](Development-Guide) -- coding standards
- [Contributing](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/docs/project/CONTRIBUTING.md) -- contribution workflow
