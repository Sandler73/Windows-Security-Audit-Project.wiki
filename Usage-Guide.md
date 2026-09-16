<h1 align="center">Usage Guide</h1>

A guide to using the Windows Security Audit Project for security assessment, compliance validation, and remediation across the 16 supported frameworks.

**Version:** 6.7.0
**Last Updated:** 2026-09-15

## Table of Contents

1. [Quick Reference](#quick-reference)
2. [Command-Line Parameters](#command-line-parameters)
3. [Module Selection](#module-selection)
4. [Output Configuration](#output-configuration)
5. [Performance and Caching](#performance-and-caching)
6. [Logging](#logging)
7. [Help System](#help-system)
8. [Remediation Features](#remediation-features)
9. [Baseline Drift Comparison](#baseline-drift-comparison)
10. [Group Policy Export](#group-policy-export)
11. [v6.1 Cross-Cutting Capabilities](#v61-cross-cutting-capabilities)
12. [Common Use Cases](#common-use-cases)
13. [Standalone Module Execution](#standalone-module-execution)
14. [Automation and Scheduling](#automation-and-scheduling)
15. [Best Practices](#best-practices)

---

## Quick Reference

```powershell
# Default: run all 16 modules, generate HTML + JSON
.\Windows-Security-Audit.ps1

# Targeted modules with parallel execution
.\Windows-Security-Audit.ps1 -Modules CIS,STIG,NIST -Parallel -Workers 8

# Multi-format output to specific location
.\Windows-Security-Audit.ps1 -OutputFormat All -OutputPath .\audits\Q2-2026

# Audit with all v6.1 enrichments
.\Windows-Security-Audit.ps1 -ShowRiskPriority -ShowCorrelations -ShowCompensatingControls

# Apply remediation bundle
.\Windows-Security-Audit.ps1 -RemediationBundle EssentialEightLevel1 -AutoRemediate -RollbackPath .\rollback.ps1

# Show help
.\Windows-Security-Audit.ps1 -Help
```

---

## Command-Line Parameters

### Full Parameter Reference

The orchestrator accepts 34 named parameters, plus an internal catch-all that implements the free-form help invocation forms.

#### Core Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-Modules` | String[] | `All` | Modules to execute. Valid: `acsc`, `cis`, `cisa`, `cmmc`, `core`, `enisa`, `gdpr`, `hipaa`, `iso27001`, `ms`, `ms-defenderatp`, `nist`, `nsa`, `pcidss`, `soc2`, `stig`, `All`. Case-insensitive. |
| `-OutputPath` | String | `.\reports\audit-yyyyMMdd-HHmmss` | Path/base name for output files (extension auto-appended). |
| `-OutputFormat` | String | `HTML` | One of: `HTML`, `JSON`, `CSV`, `XML`, `Console`, `All`. |
| `-ListModules` | Switch | `False` | Print list of available modules and exit. |
| `-AuditProfile` (alias `-Profile`) | String | (none) | Run a role profile's module set: `Workstation`, `MemberServer`, `DomainController`, `ServerCore`, `Minimal`, `Full`. An explicit `-Modules` value always wins over `-Profile`. |
| `-ListProfiles` | Switch | `False` | Print the audit profile catalog (module sets) and exit. |
| `-AssetCriticality` | Int | (role-derived) | Business criticality of this host, 1 (lowest) to 10 (highest). Feeds the risk-priority score so that findings on a high-value asset rank above identical findings on a low-value one. When omitted, criticality is derived from the host role: 10 for a domain controller, 5 otherwise. Requires `-ShowRiskPriority` to affect output. |
| `-ComplianceThreshold` | Double | `70` | Weighted compliance percentage at or above which a module, and the overall posture, is reported as PASS. The resulting verdict appears in the console summary and in the HTML, JSON, and XML reports. Changing it does not alter the computed percentages, only the PASS/FAIL verdict drawn from them. |

#### Reporting Parameters (v6.3.0+)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-SplitReports` | Switch | `False` | Additionally emit one tailored report per framework under `reports\by-framework\`, each using that framework's native grouping and scoring. Companion CSV/JSON/XML are produced according to `-OutputFormat`. |
| `-SplitOnly` | Switch | `False` | Emit only the per-framework reports and skip the combined report. Implies `-SplitReports`. |
| `-AttackSurfaceReport` | Switch | `False` | Additionally emit the attack-surface assessment report (`reports\attack-surface-*.html`): ten exposure domains scored from the audit findings, with cross-domain highlights. |

#### Help Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `-Help` | Switch | Display 10-section help screen. |
| `-H` | Switch | Alias for `-Help`. |
| `-?` | Switch | Alias for `-Help`. |
| `-ShowHelp` | Switch | Alias for `-Help`. |

Help is invoked as `-Help`, `-H`, `-help`, `-h`, `-ShowHelp`, or `-?` (`Help` and `H` are declared aliases of
`-ShowHelp`; PowerShell resolves `-help`/`-h` to them case-insensitively, and
handles `-?` itself).

> **Note:** bare-token forms such as `help`, `--help`, `--h`, `/?` and `/help`
> are **not** accepted. `-Modules` is the first positional parameter and carries
> a `ValidateSet`, so an unprefixed token binds to it and is rejected before the
> remaining-arguments catch-all is reached. Use one of the prefixed forms above.

#### Performance Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-Parallel` | Switch | `False` | Execute modules concurrently via RunspacePool. |
| `-Workers` | Int | `4` | Number of parallel workers (1-16). Auto-clamped to module count. |
| `-NoCache` | Switch | `False` | Disable shared data cache (debugging only; ~3-5× slower). |
| `-ShowProfile` | Switch | `False` | Print per-module execution timing summary. |

#### Logging Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-LogFile` | String | auto-generated | Path to log file. Auto-creates `.\logs\audit-yyyyMMdd-HHmmss.log` if omitted. |
| `-LogLevel` | String | `INFO` | One of: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`. |
| `-JsonLog` | Switch | `False` | Emit log entries as JSON (for SIEM ingestion). |
| `-Quiet` | Switch | `False` | Suppress console output (file logging continues). |
| `-Verbose` | Switch | `False` | Standard PowerShell verbose output (also bumps log level). |

#### Remediation Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-RemediateIssues` | Switch | `False` | Interactively remediate ALL findings (Fail + Warning + Info). |
| `-RemediateIssues_Fail` | Switch | `False` | Remediate only `Fail`-status findings. |
| `-RemediateIssues_Warning` | Switch | `False` | Remediate only `Warning`-status findings. |
| `-RemediateIssues_Info` | Switch | `False` | Remediate only `Info`-status findings. |
| `-AutoRemediate` | Switch | `False` | Apply remediations without per-item prompting (still requires `YES` confirmation). |
| `-RemediationFile` | String | (none) | JSON file containing specific issues to remediate (typically exported from HTML report). |
| `-RemediationBundle` | String | (none) | Apply a named bundle. Current bundles: `CredentialHardening`, `SmbHardening`, `DefenderBaseline`, `AuditVisibility`, `AccountPolicy`, `UacBaseline`, `RemoteAccessHardening`, `PatchAndTime`, `MediaAndAutorun`, `EncryptionAtRest`. The v6.1 names (`DisableLegacyProtocols`, `HardenAuthentication`, `EnableAuditLogging`, `LockDownRDP`, `EssentialEightLevel1`) remain accepted as deprecated aliases. |
| `-ListBundles` | Switch | `False` | Print the remediation bundle catalog with aggregate impact, confirmation tier, and the deprecated alias mapping, then exit. |
| `-RollbackPath` | String | (none) | Path to write the rollback script. When findings resolve to canonical topics, the script restores captured pre-change state in reverse order; otherwise it falls back to inverse-operation commands derived from the forward command. |
| `-ExportGPO` | String | (none) | Path to write Group Policy `.pol` file from registry remediations. |

#### v6.1 Enrichment Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-Baseline` | String | (none) | Path to previous JSON audit for drift comparison. |
| `-ShowRiskPriority` | Switch | `False` | Add 1-100 risk priority score to each finding. |
| `-ShowCorrelations` | Switch | `False` | Group findings testing the same underlying control across modules. |
| `-ShowCompensatingControls` | Switch | `False` | Flag failed checks where a passing related control mitigates risk. |

### Full Syntax

```powershell
.\Windows-Security-Audit.ps1
    [-Modules <String[]>]
    [-OutputPath <String>]
    [-OutputFormat <String>]
    [-ListModules]
    [-Help] [-H] [-?] [-ShowHelp]
    [-Parallel] [-Workers <Int>]
    [-NoCache] [-ShowProfile]
    [-LogFile <String>]
    [-LogLevel <String>]
    [-JsonLog] [-Quiet]
    [-RemediateIssues]
    [-RemediateIssues_Fail]
    [-RemediateIssues_Warning]
    [-RemediateIssues_Info]
    [-AutoRemediate]
    [-RemediationFile <String>]
    [-RemediationBundle <String>]
    [-RollbackPath <String>]
    [-ExportGPO <String>]
    [-Baseline <String>]
    [-ShowRiskPriority]
    [-ShowCorrelations]
    [-ShowCompensatingControls]
    [-Verbose]
```

---

## Module Selection

### All 16 Available Modules

| Module | Framework Focus | Checks |
|--------|-----------------|--------|
| `acsc` | ACSC Essential Eight + ISM/PSPF | 170 |
| `cis` | CIS Controls v8 + IG2/IG3 + Companion Guides | 260 |
| `cisa` | CISA Best Practices + KEV + ZTMM + CPGs | 289 |
| `cmmc` | CMMC 2.0 L1/L2/L3 + DFARS + 800-172 | 145 |
| `core` | Foundational Windows Security Baseline | 243 |
| `enisa` | ENISA + NIS2 + DORA + CRA | 248 |
| `gdpr` | GDPR + ePrivacy + Schrems II | 183 |
| `hipaa` | HIPAA + 405(d) HICP + HITECH + 800-66 R2 | 237 |
| `iso27001` | ISO 27001:2022 + 27002/27017/27018/27701 | 286 |
| `ms` | Microsoft Security Baseline (Win11 24H2 / Server 2025) | 367 |
| `ms-defenderatp` | Microsoft Defender for Endpoint | 155 |
| `nist` | NIST SP 800-53 R5 + CSF 2.0 + 800-171 + 800-207 | 520 |
| `nsa` | NSA Cybersecurity + AD hardening + Top 10 | 225 |
| `pcidss` | PCI DSS v4.0/v4.0.1 + PIN Security + 3DS | 279 |
| `soc2` | SOC 2 Trust Service Criteria | 162 |
| `stig` | DISA STIGs + SRG cross-mapping | 225 |
| **TOTAL** | **16 frameworks** | **4,065** |

### Module Selection Examples

**Run all modules (default):**
```powershell
.\Windows-Security-Audit.ps1
.\Windows-Security-Audit.ps1 -Modules All
```

**Single module:**
```powershell
.\Windows-Security-Audit.ps1 -Modules core
```

**Multiple modules:**
```powershell
.\Windows-Security-Audit.ps1 -Modules cis,stig,nist
```

**Government / Federal compliance:**
```powershell
.\Windows-Security-Audit.ps1 -Modules stig,nist,cisa,cmmc
```

**Healthcare:**
```powershell
.\Windows-Security-Audit.ps1 -Modules hipaa,nist,iso27001
```

**Financial services / payment processing:**
```powershell
.\Windows-Security-Audit.ps1 -Modules pcidss,nist,iso27001,soc2
```

**Privacy compliance:**
```powershell
.\Windows-Security-Audit.ps1 -Modules gdpr,iso27001,soc2
```

**Australian government / defence:**
```powershell
.\Windows-Security-Audit.ps1 -Modules acsc,iso27001
```

**EU / NIS2 alignment:**
```powershell
.\Windows-Security-Audit.ps1 -Modules enisa,iso27001,gdpr
```

**Microsoft / endpoint protection:**
```powershell
.\Windows-Security-Audit.ps1 -Modules ms,ms-defenderatp,core
```

**List available modules and exit:**
```powershell
.\Windows-Security-Audit.ps1 -ListModules
```

---

## Output Configuration

### Native Output Formats

| Format | Switch | Use Case |
|--------|--------|----------|
| **HTML** (default) | `-OutputFormat HTML` | Interactive review with filters, sortable tables, export modal |
| **JSON** | `-OutputFormat JSON` | Programmatic access, automation, SIEM ingestion |
| **CSV** | `-OutputFormat CSV` | Spreadsheet analysis, ticket creation |
| **XML** | `-OutputFormat XML` | XSL-styled workbook (renders in browser); SIEM systems expecting XML |
| **Console** | `-OutputFormat Console` | Terminal-only; no file output |
| **All** | `-OutputFormat All` | Generate HTML + JSON + CSV + XML simultaneously |

### Output Examples

```powershell
# Default HTML output (a JSON companion is always generated alongside HTML)
.\Windows-Security-Audit.ps1

# JSON only with custom path
.\Windows-Security-Audit.ps1 -OutputFormat JSON -OutputPath .\audits\Q2-baseline.json

# All four file formats with shared base name
.\Windows-Security-Audit.ps1 -OutputFormat All -OutputPath .\audits\Q2-2026

# Console-only (good for piping or quick review)
.\Windows-Security-Audit.ps1 -Modules core -OutputFormat Console
```

### Browser-Based Exports (from HTML report)

The HTML report's **Export** toolbar offers six additional formats:

1. **CSV** -- flat tabular export
2. **Excel (.xls)** -- opens directly in Microsoft Excel
3. **JSON** -- same shape as native JSON
4. **XML Workbook** -- XSL-styled XML
5. **SIEM XML** -- SIEM-compatible structured XML
6. **Plain Text (.txt)** -- human-readable text dump

Selective export by checking individual rows or filtering by module/category before clicking Export.

---

## Performance and Caching

### Default: Sequential Execution with Cache

```powershell
.\Windows-Security-Audit.ps1
```

Modules run one at a time; the shared data cache pre-populates registry, services, audit policy, and password policy queries during warmup, eliminating redundant queries (~3.3× speedup over uncached execution).

### Parallel Execution

```powershell
# Default 4 workers
.\Windows-Security-Audit.ps1 -Parallel

# Specify worker count (1-16)
.\Windows-Security-Audit.ps1 -Parallel -Workers 8

# Combined with profiling
.\Windows-Security-Audit.ps1 -Parallel -Workers 8 -ShowProfile
```

The orchestrator uses RunspacePool concurrency. Worker count is automatically clamped to `min($Workers, $modulesToRun.Count, 16)`.

### Post-Execution Pipeline (v6.5.0)

The enrichment phases run as a single composed pipeline that records how long
each phase took. Combining `-ShowProfile` with any enrichment switch prints a
per-phase timing table, so a slow phase is attributable rather than hidden
inside total runtime:

```powershell
.\Windows-Security-Audit.ps1 -ShowRiskPriority -ShowCorrelations -ShowProfile
```

Phases that were not requested are reported as skipped with a reason rather
than silently omitted, and a phase that fails is recorded as an error without
aborting the remaining phases or the report generation.

### Performance Profiling

```powershell
.\Windows-Security-Audit.ps1 -ShowProfile
```

Sample output:
```
=== Module Performance Profile ===
  acsc            5.32s (170 checks)
  cis             6.46s (260 checks)
  cisa            8.71s (289 checks)
  ...
  Total wall time: 77.94s
```

### Cache Control

```powershell
# Disable cache (debugging only)
.\Windows-Security-Audit.ps1 -NoCache
```

---

## Logging

### Default Behavior

Without specifying `-LogFile`, the script automatically generates a timestamped log file:
```
.\logs\audit-yyyyMMdd-HHmmss.log
```

Console output is mirrored to this file with color-coded format.

### Log Levels

| Level | Use |
|-------|-----|
| `DEBUG` | Deep diagnostic trace (invocation, module timings, parameter values) |
| `INFO` (default) | Standard progress messages |
| `WARNING` | Non-fatal issues |
| `ERROR` | Module failures or critical errors |
| `CRITICAL` | Audit-aborting failures |

### Logging Examples

```powershell
# Default INFO level
.\Windows-Security-Audit.ps1

# Deep debugging
.\Windows-Security-Audit.ps1 -LogLevel Debug -Verbose

# Custom log file path
.\Windows-Security-Audit.ps1 -LogFile .\diagnostic-2026-04-25.log

# JSON-formatted log for SIEM
.\Windows-Security-Audit.ps1 -JsonLog -LogFile .\siem-audit.json

# Suppress console output (file logging only)
.\Windows-Security-Audit.ps1 -Quiet
```

---

## Help System

### Help

```powershell
# Multiple equivalent invocations
.\Windows-Security-Audit.ps1 -Help
.\Windows-Security-Audit.ps1 -H
.\Windows-Security-Audit.ps1 -?
.\Windows-Security-Audit.ps1 -ShowHelp
.\Windows-Security-Audit.ps1 help
.\Windows-Security-Audit.ps1 -help
.\Windows-Security-Audit.ps1 -help
.\Windows-Security-Audit.ps1 --h
.\Windows-Security-Audit.ps1 /?
.\Windows-Security-Audit.ps1 /help
.\Windows-Security-Audit.ps1 /h
```

The help screen has 10 sections: Banner, Synopsis, Description, Frameworks, Parameters by Group, Examples, Bundles, Quick Reference, Requirements, More Information.

### Get-Help Integration

```powershell
# Standard PowerShell comment-based help
Get-Help .\Windows-Security-Audit.ps1
Get-Help .\Windows-Security-Audit.ps1 -Detailed
Get-Help .\Windows-Security-Audit.ps1 -Examples
Get-Help .\Windows-Security-Audit.ps1 -Full
```

---

## Remediation Features

### Audit-Only Mode (Default)

Without any remediation switches, the script performs only read-only checks. Safe to run on production:

```powershell
.\Windows-Security-Audit.ps1
# No system changes
```

### Interactive Remediation

```powershell
# Interactive prompt for every Fail/Warning/Info finding
.\Windows-Security-Audit.ps1 -RemediateIssues

# Filter by status
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail
.\Windows-Security-Audit.ps1 -RemediateIssues_Warning
.\Windows-Security-Audit.ps1 -RemediateIssues_Info

# Combine
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail -RemediateIssues_Warning
```

For each finding, you'll see:
```
[Issue 1 of 31]
  Module:     CIS
  Category:   CIS - Account Policy
  Severity:   High
  Status:     Fail
  Message:    Maximum password age exceeds policy (current: 0 days)
  Remediation: net accounts /maxpwage:90

  Apply this remediation? (Y/N/A=All/S=Skip Remaining/Q=Quit):
```

### Automated Remediation

```powershell
# Apply all qualifying remediations after summary confirmation
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail -AutoRemediate
```

Pre-confirmation summary:
```
=== Remediation Plan ===
  Total remediations:      31
  Critical:                4
  High:                    18
  Medium:                  9
  Reboot required:         3
  Logoff required:         2
  Service restart:         5
  Network impact:          1
  Destructive:             0

Type YES to proceed, or anything else to cancel:
```

### Remediation Bundles (v6.4.0)

Bundles group related remediation topics into a single hardening unit. Each bundle
carries an aggregate impact derived from its member topics, which in turn determines
the confirmation tier required before anything is applied. Run `-ListBundles` to print
the catalog with live impact and tier values.

| Bundle | Coverage | Typical tier |
|--------|----------|--------------|
| **CredentialHardening** | LSA Protection, WDigest plaintext caching, NTLM levels, NTLMv1-derived SSO, anonymous enumeration | 2 Elevated |
| **SmbHardening** | SMBv1 removal, mandatory SMB server signing | 2 Elevated |
| **DefenderBaseline** | Real-time protection, signature currency, network protection, controlled folder access | 2 Elevated |
| **AuditVisibility** | Script block logging, logon auditing, audit policy change auditing, security log sizing, event log service | 1 Standard |
| **AccountPolicy** | Password length and history, lockout threshold, Guest account, inactivity lock | 1 Standard |
| **UacBaseline** | UAC enablement, secure-desktop admin consent prompting | 2 Elevated |
| **RemoteAccessHardening** | RDP Network Level Authentication | 2 Elevated |
| **PatchAndTime** | Automatic updates, time service health | 1 Standard |
| **MediaAndAutorun** | AutoRun/AutoPlay disablement across drive types | 1 Standard |
| **EncryptionAtRest** | BitLocker system-drive encryption | 3 Critical |

**Deprecated v6.1 bundle names.** The original five names remain accepted and map onto
the bundles above, emitting a deprecation notice. Existing command lines continue to
work unchanged:

| v6.1 name | Maps to |
|-----------|---------|
| `DisableLegacyProtocols` | `SmbHardening` |
| `HardenAuthentication` | `CredentialHardening` + `UacBaseline` |
| `EnableAuditLogging` | `AuditVisibility` |
| `LockDownRDP` | `RemoteAccessHardening` |
| `EssentialEightLevel1` | `PatchAndTime` + `EncryptionAtRest` + `DefenderBaseline` + `MediaAndAutorun` |

```powershell
# Print the bundle catalog with impact and confirmation tier
.\Windows-Security-Audit.ps1 -ListBundles

# SMB hardening with state-capture rollback
.\Windows-Security-Audit.ps1 -RemediationBundle SmbHardening -AutoRemediate -RollbackPath .\smb-rollback.ps1

# Deprecated name still works (maps to SmbHardening, prints a deprecation notice)
.\Windows-Security-Audit.ps1 -RemediationBundle DisableLegacyProtocols -AutoRemediate
```

**Confirmation tiers.** Tier requirements are additive on top of the existing `YES`
gate; they never replace it.

| Tier | Impact | Additional confirmation |
|------|--------|-------------------------|
| 1 Standard | None, RestartService | `YES` only |
| 2 Elevated | RequireReboot, BreakSessions | Typed `ACKNOWLEDGE` |
| 3 Critical | BreakNetwork, BreakBoot | Typed `PREREQUISITES MET` and `I ACCEPT THE RISK` |

A bundle whose impact cannot be determined is treated as Tier 3.

### Targeted Remediation from HTML Report

```powershell
# Step 1: Run audit, open HTML report, check boxes for issues to fix
.\Windows-Security-Audit.ps1

# Step 2: In HTML report, click "Export Selected (JSON)" → save as .\selected.json

# Step 3: Apply only the selected items
.\Windows-Security-Audit.ps1 -RemediationFile .\selected.json -AutoRemediate
```

### Rollback Script Generation

```powershell
# Apply remediations and capture rollback
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail -AutoRemediate -RollbackPath .\rollback.ps1

# Later: reverse the changes
.\rollback.ps1
```

The generated rollback script contains:
- Original registry values (read before modification)
- Original service states (Running/Stopped, StartupType)
- Inverse `auditpol` commands
- Comments documenting what each line reverses

---

## Baseline Drift Comparison

### Step 1: Capture Baseline

```powershell
.\Windows-Security-Audit.ps1 -OutputFormat JSON -OutputPath .\baselines\golden-2026-04-25.json
```

### Step 2: Compare Against Baseline

```powershell
.\Windows-Security-Audit.ps1 -Baseline .\baselines\golden-2026-04-25.json
```

The HTML report's Drift Analysis panel shows:
```
=== Baseline Drift ===
  New failures (regressions):       7
  Resolved findings (improvements): 12
  Stable findings:                  3,892
  Newly introduced:                 83
  Removed:                          0
```

### Use Cases

- **Quarterly audits** -- capture Q1 baseline, compare Q2/Q3/Q4
- **Pre/post change validation** -- capture before patch deployment, compare after
- **Compliance evidence** -- show regulators "we maintained X% compliance from Date A to Date B"

---

## Group Policy Export

```powershell
# Generate GPO from failing checks
.\Windows-Security-Audit.ps1 -RemediateIssues_Fail -ExportGPO .\Hardening-Q2-2026.pol
```

Import the `.pol` file into a Group Policy Object:
1. Open **Group Policy Management Console** (gpmc.msc)
2. Edit the target GPO
3. Navigate to **Computer Configuration → Preferences → Windows Settings → Registry**
4. Right-click → **Import** → select the generated `.pol` file

Note: only registry-modifying remediations are exported.

---

## v6.1 Cross-Cutting Capabilities

### Risk Priority Scoring

```powershell
.\Windows-Security-Audit.ps1 -ShowRiskPriority
```

Adds 1-100 score to each finding:
- **80-100** -- Critical priority (Critical/High severity + high exploitability + internet-facing)
- **60-79** -- High priority
- **40-59** -- Medium priority
- **20-39** -- Low priority
- **1-19** -- Informational

### Cross-Framework Correlations

```powershell
.\Windows-Security-Audit.ps1 -ShowCorrelations
```

Groups findings testing the same underlying control:
```
[Correlation: SMBv1 Disabled]
  Tested by 7 modules -- all PASS
  Modules: core, stig, ms, nsa, cisa, hipaa, enisa

[Correlation: BitLocker Active on System Drive]
  Tested by 10 modules -- 8 PASS, 2 FAIL
  PASS: core, stig, ms, nist, hipaa, gdpr, iso27001, pcidss
  FAIL: cmmc, acsc
```

### Compensating Controls

```powershell
.\Windows-Security-Audit.ps1 -ShowCompensatingControls
```

Flags Fail findings where related controls compensate:
```
[Compensating Control Detected]
  Failed check:    LSA Protection (RunAsPPL) -- Fail
  Compensated by:  Credential Guard active (passes)
  Mitigation:     Credential Guard provides VBS-isolated credential storage
```

### Combined Enrichment

```powershell
.\Windows-Security-Audit.ps1 -ShowRiskPriority -ShowCorrelations -ShowCompensatingControls
```

---

## Common Use Cases

### Quick Security Posture Check

```powershell
.\Windows-Security-Audit.ps1 -Modules core -OutputFormat HTML
```

### Compliance Audit

```powershell
.\Windows-Security-Audit.ps1 -Parallel -Workers 8 -OutputFormat All -ShowRiskPriority -ShowCorrelations
```

### CI/CD Pipeline Audit (Compliance Gate)

```powershell
.\Windows-Security-Audit.ps1 -OutputFormat JSON -OutputPath .\ci-audit.json -Quiet
$results = Get-Content .\ci-audit.json | ConvertFrom-Json
if ($results.ExecutionInfo.ComplianceScore -lt 85) {
    Write-Error "Compliance below threshold"
    exit 1
}
```

### Pre-Patch Validation

```powershell
# Before patch
.\Windows-Security-Audit.ps1 -OutputFormat JSON -OutputPath .\baselines\pre-patch.json

# Apply patch...

# After patch
.\Windows-Security-Audit.ps1 -Baseline .\baselines\pre-patch.json
```

### Defense Industrial Base (DIB) Compliance

```powershell
.\Windows-Security-Audit.ps1 -Modules cmmc,nist,stig,cisa -OutputFormat All
```

### European Privacy / NIS2 Compliance

```powershell
.\Windows-Security-Audit.ps1 -Modules gdpr,enisa,iso27001 -OutputFormat HTML
```

---

## Standalone Module Execution

Any module can run directly without the orchestrator:

```powershell
# Run CIS module standalone
.\modules\module-cis.ps1

# Filter results inline
.\modules\module-stig.ps1 | Where-Object { $_.Status -eq 'Fail' -and $_.Severity -in 'Critical','High' }

# Group by category
.\modules\module-nist.ps1 | Group-Object Category | Format-Table Name,Count

# Export single-module results
.\modules\module-acsc.ps1 | Export-Csv .\acsc-quick.csv -NoTypeInformation
```

Useful for:
- Quick targeted testing during module development
- CI/CD pipelines testing specific compliance requirements
- Embedding individual checks in larger automation

---

## Automation and Scheduling

### Task Scheduler (Daily Audit)

```powershell
$action = New-ScheduledTaskAction `
    -Execute 'powershell.exe' `
    -Argument '-NoProfile -ExecutionPolicy Bypass -File "C:\WinSecAudit\Windows-Security-Audit.ps1" -OutputFormat All -OutputPath "C:\WinSecAudit\reports\daily" -Quiet'

$trigger = New-ScheduledTaskTrigger -Daily -At 3am

Register-ScheduledTask `
    -TaskName "Windows Security Audit Daily" `
    -Action $action `
    -Trigger $trigger `
    -RunLevel Highest `
    -User "SYSTEM"
```

### Multi-Environment Comparison

```powershell
# On each system
.\Windows-Security-Audit.ps1 -OutputFormat JSON -OutputPath ".\$env:COMPUTERNAME-baseline.json"

# Centrally aggregate
$results = @{}
Get-ChildItem .\baselines\*.json | ForEach-Object {
    $results[$_.BaseName] = Get-Content $_.FullName | ConvertFrom-Json
}
```

### SIEM Integration (Splunk Example)

```powershell
.\Windows-Security-Audit.ps1 -JsonLog -LogFile C:\Splunk\inputs\winsec-audit.json
```

Splunk forwarder config (`inputs.conf`):
```ini
[monitor://C:\Splunk\inputs\winsec-audit.json]
disabled = false
sourcetype = winsec_audit_json
index = security
```

---

## Best Practices

### For Initial Audits

1. Start with `core` module for baseline assessment
2. Run as Administrator for full results
3. Review HTML report carefully before remediation
4. Capture a baseline JSON for future comparison

### For Production Systems

1. Always test in non-production first
2. Use `-Parallel -Workers 8` for faster execution on multi-core systems
3. Schedule regular audits (daily/weekly)
4. Preserve baselines for trend analysis
5. Use `-RollbackPath` whenever applying remediations
6. Monitor for compliance drift via `-Baseline` comparisons

### For Compliance Evidence

1. Generate both HTML (human review) and JSON (automation) outputs
2. Archive reports with timestamps in version control
3. Use cross-framework correlations to demonstrate single-system multi-standard compliance
4. Capture system info (hostname, OS version, patch level) alongside reports

### For Remediation

1. Always start with interactive mode (`-RemediateIssues_Fail`) to understand changes
2. Use `-RollbackPath` for every auto-remediation run
3. Test rollback scripts before relying on them
4. Apply bundles only after reviewing their full impact
5. Document remediations in change management systems

### For Performance

1. Enable parallel execution: `-Parallel -Workers 8`
2. Keep cache enabled (default; never use `-NoCache` in production)
3. For repeated audits, the cache warming dominates total time -- use `-ShowProfile` to identify slow modules
4. Use `-Modules` to scope audits when full coverage isn't needed

---

**See also:**
- [USAGE_GUIDE.md (top-level)](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/USAGE_GUIDE.md) -- extended usage walkthrough
- [Quick Start Guide](Quick-Start-Guide) -- 5-minute setup
- [Module Documentation](Module-Documentation) -- per-module details
- [Output Reference](Output-Reference) -- full output schema
- [Architecture and Design](Architecture-and-Design) -- internal architecture
- [Troubleshooting Guide](Troubleshooting-Guide) -- problem resolution