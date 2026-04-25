# Changelog

This page mirrors the canonical project [CHANGELOG.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/docs/project/CHANGELOG.md). The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Current Version:** 6.1.2 (2026-04-25)

## Quick Navigation

- [v6.1.2](#v612---2026-04-25) — Patch: test feedback, cache errors, account policy parsing, logging wiring
- [v6.1.1](#v611---2026-04-25) — Patch: Get-CachedAuditPolicy regression, comprehensive help system
- [v6.1.0](#v610---2026-04-25) — Major: cross-cutting capabilities, +795 checks, NIST consolidation
- [v6.0.5](#v605---2026-03-03) — 8 new compliance modules
- [v6.0.0](#v600---2025-03-03) — Severity classification, cross-framework correlation
- [v5.3.0](#v530---2025-02-15) — Remediation system, HTML reports
- [v5.0.0](#v500---2024-12-25) — Modular rewrite

---

## [Unreleased]

### Planned
- GUI interface option
- Remote system auditing
- Historical trending and metrics dashboard
- PowerBI dashboard template
- Full GitHub Actions CI/CD test suite
- Optional legacy Windows support (Server 2008 R2, 2012 R2, Win 7, 8.1, Win 10 < 21H2) via `-LegacyMode`

---

## v6.1.2 - 2026-04-25

**Patch — Test Feedback: Cache Errors, Account Policy Parsing, and Logging Wiring**

This patch resolves 30 errors observed during real-world testing of v6.1.1 plus three logging deficiencies that prevented effective debugging.

### Fixed

- **`Get-BitLockerStatus -Cache` parameter mismatch (24 errors)** — Function now accepts `-Cache`, serves cached results, populates the cache on first call, and returns both `IsEncrypted` and `SystemDriveProtected` properties.
- **`Get-OSInfo -Cache` parameter mismatch (3 errors)** — Function now accepts `-Cache` and serves pre-populated `$Cache.OSInfo`.
- **`[int]` cast failures on uninitialized `net accounts` fields (3 errors)** — 27 cast sites across CIS, NIST, STIG modules now use `ConvertTo-SafeInt` helper.
- **No log file generated when `-LogFile` is omitted** — Shared library now auto-generates `<ScriptRoot>\logs\audit-yyyyMMdd-HHmmss.log` (or `.json` when `-JsonLog` is set).
- **Logging silent on console** — `Write-AuditLog` now emits color-coded console output (DarkGray DEBUG, Gray INFO, Yellow WARNING, Red ERROR, Magenta CRITICAL); suppressible via `-Quiet`.
- **Empty cache stats display** — Property names corrected to match `Get-CacheSummary` return shape (`ServicesCached`/`RegistryCached`/`HotFixesCached`/`LocalUsersCached`).

### Added

- **15 DEBUG-level statements** at major flow points: invocation context (PS version, OS, user, admin), prerequisites, module discovery and selection, parallel/sequential execution mode, per-module start/complete with timing, export start/complete with file paths, per-module timing summary at audit completion.
- **`-Quiet` and `-ScriptRoot` parameters** on `Initialize-AuditLogging`.

---

## v6.1.1 - 2026-04-25

**Patch — Post-Release Usability Fixes**

### Fixed

- **`Get-CachedAuditPolicy` automation regression (CRITICAL)** — Function had `Mandatory=$true` Subcategory parameter, prompting user input on every call. Now optional with dual return mode: text or parsed PSCustomObject[].

### Added

- **Multiple help invocation forms** — `-Help`, `-H`, `-?`, `-ShowHelp` (bound aliases) plus `help`, `-help`, `--help`, `--h`, `/?`, `/help`, `/h` via `[Parameter(ValueFromRemainingArguments=$true)]`.
- **Comprehensive `Show-DetailedHelp` function** — 10-section help screen: Banner, Synopsis, Description, Frameworks, Parameters by Group, Examples, Bundles, Quick Reference, Requirements, More Information.

### Changed

- Comment-based help (`Get-Help` integration) now documents `-ShowHelp` parameter, all alias forms, and includes a help-invocation example.

---

## v6.1.0 - 2026-04-25

**Major — Cross-Cutting Capability Release**

This release adds 795 new compliance checks across all 16 modules, introduces seven cross-cutting orchestrator capabilities, and consolidates the NIST module's 230 control-specific categories into 20 framework-aligned groupings while preserving precise control IDs in CrossReferences.

### Added

#### Cross-Cutting Capabilities (Orchestrator)

- **Risk Priority Scoring** (`-ShowRiskPriority`) — 1-100 score combining severity, exploitability heuristics, exposure, and asset criticality.
- **Cross-Framework Correlations** (`-ShowCorrelations`) — group findings that test the same underlying control across modules.
- **Compensating Control Detection** (`-ShowCompensatingControls`) — flag failed checks where a passing related control mitigates risk.
- **Baseline Drift Comparison** (`-Baseline <path>`) — diff against previous audit JSON for new failures, resolved findings, regressions.
- **Rollback Script Generation** (`-RollbackPath <path>`) — auto-generate inverse-script from applied remediations.
- **Group Policy Export** (`-ExportGPO <path>`) — generate `.pol` file from registry-modifying remediations.
- **Remediation Bundles** (`-RemediationBundle`) — `DisableLegacyProtocols`, `HardenAuthentication`, `EnableAuditLogging`, `LockDownRDP`, `EssentialEightLevel1`.

#### Foundation Library (audit-common.ps1)

10 new helper functions added on top of the existing 29:

- `ConvertTo-RegistryRollback` — capture pre-state for registry remediations
- `ConvertTo-ServiceRollback` — capture pre-state for service remediations
- `Get-RemediationImpact` — classify reboot/logoff/service/network/destructive impact
- `Get-RiskPriorityScore` — compute 1-100 priority
- `Find-CompensatingControls` — match failed checks to passing related controls
- `Find-CrossFrameworkCorrelations` — group same-control findings
- `Compare-ToBaseline` — drift analysis
- `Export-RegistryPolicyFile` — generate Group Policy `.pol` files
- `Test-InternetFacingHost` — heuristic detection for exposure context
- `Test-DomainControllerHost` — DC role detection for context-sensitive checks

#### Module Expansions (+795 checks across 16 modules)

| Module | Before | After | Delta |
|--------|--------|-------|-------|
| acsc | 123 | 170 | +47 |
| cis | 223 | 260 | +37 |
| cisa | 231 | 289 | +58 |
| cmmc | 103 | 145 | +42 |
| core | 177 | 243 | +66 |
| enisa | 198 | 248 | +50 |
| gdpr | 133 | 183 | +50 |
| hipaa | 184 | 237 | +53 |
| iso27001 | 244 | 286 | +42 |
| ms-defenderatp | 86 | 155 | +69 |
| ms | 314 | 367 | +53 |
| nist | 474 | 520 | +46 |
| nsa | 173 | 225 | +52 |
| pcidss | 227 | 279 | +52 |
| soc2 | 124 | 162 | +38 |
| stig | 185 | 225 | +40 |
| **TOTAL** | **3,199** | **3,994** | **+795** |

### Changed

- **NIST module category consolidation** — 230 control-specific categories consolidated into 20 framework-aligned groupings (8 control families + 12 framework extensions). Precise control IDs preserved in CrossReferences for STIG Viewer / GRC platform import.

---

## v6.0.5 - 2026-03-03

### Added
- 8 new compliance modules (ACSC, CMMC, ENISA, GDPR, HIPAA, ISO27001, PCI-DSS, SOC2)
- XSL-styled XML output, report overhaul
- 6 browser-based export formats (CSV, Excel, JSON, XML Workbook, SIEM XML, Plain Text)
- STIG module dedicated CAT I/II/III breakdown

### Changed
- Removed HTML auto-open behavior
- Removed Print button from report banner (browser native print sufficient)
- Status Distribution panel narrowed with vertical legend
- Banner simplified: centered text, theme toggle top-right corner

### Enhanced
- All 8 original modules expanded with additional checks, cross-references, severity coverage
- Total checks increased from 1,855 to 3,199 across 16 modules
- Total module code increased from ~8,000 to ~31,500 lines

---

## v6.0.0 - 2025-03-03

### Major — Architecture and Quality Overhaul

### Added
- Severity classification on every check (Critical/High/Medium/Low/Informational)
- Cross-framework correlation infrastructure (NIST, CIS, STIG, NSA, CISA mappings)
- Microsoft Defender for Endpoint module (86 checks)
- Standalone module execution support
- Cache-aware registry/service/policy helpers via `shared_components/audit-common.ps1`
- 9-field result objects (added `Severity` and `CrossReferences` to existing 7)
- Interactive HTML dashboard with severity cards, category detail tables, export modal

### Fixed
- STIG `$anonSid` unused variable
- NIST `$Priority`/`$Severity` mismatch
- MS `$profile` reserved variable shadowing

---

## v5.3.0 - 2025-02-15

### Added
- Interactive and automated remediation system
- Targeted remediation from HTML report selections
- SIEM-compatible XML output format
- Enhanced HTML reports with theme toggle
- Multi-format export from HTML (CSV, Excel, JSON, XML, TXT)
- Result validation and normalization system
- Comprehensive remediation logging

### Improved
- Safety mechanisms for automated remediation
- Module statistics and execution tracking

### Fixed
- Status value consistency across modules
- Result object validation and repair

---

## v5.0.0 - 2024-12-25

### Initial Modular Architecture
- Complete rewrite with modular architecture (7 frameworks initially)
- 550+ security checks
- Multiple output formats (HTML, JSON, CSV)
- Improved error handling and logging

---

## v4.0.0 - 2024-XX-XX (Previous Version)

Legacy monolithic implementation. See git history for details.

---

**Full canonical changelog:** [docs/project/CHANGELOG.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/docs/project/CHANGELOG.md)
