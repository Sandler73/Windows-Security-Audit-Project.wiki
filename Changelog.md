# Changelog

This page mirrors the canonical project [CHANGELOG.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/docs/project/CHANGELOG.md). The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Current Version:** 6.1.2 (2026-04-25)

## Quick Navigation

- [v6.4.0](#v640---2026-07-24) -- Linux parity wave 2: remediation library and bundles, rollback generator, shared assessments, attack surface
- [v6.3.0](#v630---2026-07-22) -- Linux parity wave 1: HostFacts, framework currency, tailored split reports, profiles
- [v6.2.0](#v620---2026-07-21) -- Audit remediation and foundation
- [v6.1.2](#v612---2026-04-25) -- Patch: test feedback, cache errors, account policy parsing, logging wiring
- [v6.1.1](#v611---2026-04-25) -- Patch: Get-CachedAuditPolicy regression help system
- [v6.1.0](#v610---2026-04-25) -- Major: cross-cutting capabilities, +795 checks, NIST consolidation
- [v6.0.5](#v605---2026-03-03) -- 8 new compliance modules
- [v6.0.0](#v600---2025-03-03) -- Severity classification, cross-framework correlation
- [v5.3.0](#v530---2025-02-15) -- Remediation system, HTML reports
- [v5.0.0](#v500---2024-12-25) -- Modular rewrite

## Unreleased

### Documentation
- Prose-accuracy review: documented help invocation forms were verified by execution. The bare-token forms (`help`, `--help`, `--h`, `/?`, `/help`, `/h`) do not work: `-Modules` is the first positional parameter and carries a `ValidateSet`, so an unprefixed token binds to it and is rejected during parameter binding, before the remaining-arguments catch-all is reached. The README, usage guide, and quick start now document only the forms that work (`-Help`, `-H`, `-help`, `-h`, `-ShowHelp`, `-?`), and the misleading source comment claiming the catch-all handled them was corrected
- Architecture diagrams corrected against the codebase: the high-level architecture had nine orphaned nodes (every component added since v6.3 declared but never connected) and omitted `audit-pipeline.ps1`; the component diagram claimed 25 parameters against an actual 34; the cross-cutting diagram showed a superseded phase order with baseline drift running first when the pipeline runs it last; the remediation diagram predated capture-before-apply, verification, and impact tiers; the report pipeline referenced a `present_files` step absent from the codebase and omitted the split reports, attack-surface report, and `reports\<hostname>\` layout
- Wiki footer, sidebar, and page-currency dates were still advertising v6.1.2 and an April 2026 date. A second, broader audit was written after the first one missed them: the original only matched labelled version forms (`Version:`, `Current Version`), so versions in footers, sidebars, parenthetical claims, download instructions, banner output, and code examples were never checked
- Documentation referenced functions that do not exist: `Get-HostFacts` (real entry point `New-HostFactsRegistry`), `Initialize-Module` (modules initialise inline), and `Export-HtmlReport` / `Export-JsonReport` (real names `ConvertTo-HTMLReport` and `Export-JSONResults`)
- `docs/project/SECURITY.md` was a byte-identical duplicate of the root policy and is now a pointer, matching the treatment already applied to the duplicated README
- Broken relative links corrected: the README pointed at a root `CHANGELOG.md` that lives in `docs/project/`, the development guide pointed at a root `CONTRIBUTING.md` that does not exist, and the project usage guide used repository-root paths from inside `docs/project/`
- Stale installation instructions in the project usage guide referenced a v6.1.2 archive

## v6.6.0 - 2026-07-25

### Added
- Module Summary table in the module documentation: every module with its framework, defined check count, and governing authority, generated from source
- `audit-common.ps1` gained the `.EXAMPLE` block its header was missing

### Changed
- Reports are written to a unified `reports\<hostname>\` tree: the composite report, composite JSON, and attack-surface report sit in the host directory, with per-framework reports in `by-framework\` beneath it, so a host directory can be copied as a self-contained unit
- All report filenames carry the hostname and run timestamp, including the attack-surface report and the per-framework reports
- Report headers no longer restate host detail, which duplicated the host information cards; the composite Duration card was removed (duration remains in the logs and JSON export)
- Attack-surface report: host identification cards, a table of contents, and a visual executive summary (radial gauge, rating-scale position, contributing-finding mix, ranked per-domain bar chart) placed ahead of the tables
- Split reports: host identification as composite-style info cards rather than a separate section; result cards beside the status donut; an Overall Rating card added to Overall Compliance with colour banding; Status and Severity columns sized to their vocabularies; every table column resizable
- Documentation synchronised against the codebase throughout, verified by an audit that compares every documented figure to its source

### Fixed
- Documentation carried figures and versions stale by as much as four releases: version metadata claiming 6.1.2 across eight wiki and project documents, a README badge still advertising the discredited 3,994 check count, per-module check counts drifted from source in the architecture diagram and statistics table, a component inventory listing 4 of the 11 shared components, and a test-file listing missing 10 of the 15 suites
- The framework reference documented NIST CSF 1.1 while the NIST module implements CSF 2.0; the reference now describes CSF 2.0 including the Govern function
- Stale report filename patterns in the README, FAQ, quick start, and output reference
- `module-nist.ps1` carried a v6.1.2 header version

## v6.5.0 - 2026-07-24

### Added
- Composed post-execution pipeline (`shared_components/audit-pipeline.ps1`): the enrichment phases (compliance scoring, risk priority, cross-framework correlation, compensating controls, baseline drift) previously ran as separate gated blocks that stashed output into script-scope variables. They now run as one composed pass returning a single result object with per-phase timing, run metadata, and a machine-readable summary suitable for CI gating or log shipping. The component composes the existing functions rather than reimplementing them, and the prior path is retained as a fallback
- `-AssetCriticality` (1-10): business criticality of the audited host, feeding the risk-priority score so findings on a high-value asset rank above identical findings on a low-value one. Criticality was previously hardcoded at 5, or 10 for a domain controller; the derived value remains the default
- `-ComplianceThreshold` (0-100, default 70): the weighted compliance percentage at or above which a module and the overall posture report PASS. The threshold was previously fixed inside the scoring function despite its verdict appearing in the console summary and in the HTML, JSON, and XML reports

### Changed
- HostFacts migration phase 2: the per-module memoized host-state accessors now consult the run-wide HostFacts registry before querying. HostFacts retains the raw operating-system, Defender, and firewall objects it already collects, so a module satisfies every property it reads from one run-wide query instead of one query per module. On a full 16-module run this removes up to 48 redundant host queries. Raw objects are reused rather than derived scalar facts, because call sites read properties the fact list does not carry (for example `MAPSReporting`, `AntivirusSignatureAge`, `AMServiceEnabled`, `AMRunningMode`); consequently no call site required changes and no property-parity risk was introduced. Modules run standalone fall back to a live query exactly as before

## v6.4.0 - 2026-07-24

### Added
- Shared assessments component (shared_components/shared-assessments.ps1): registry of expensive host-wide collections computed once per run and shared with all modules (LocalUsers, LocalAdministrators, InstalledHotfixes with derived latest-hotfix age, ListeningTcpPorts). Assessment set grounded in measured cross-module duplication. Uniform capped records (25 items with Truncated flag and full Count), error-record discipline instead of exceptions, orchestrator pre-warm after HostFacts with standalone memoization fallback
- Canonical remediations component (shared_components/canonical-remediations.ps1): 28-topic table providing one authoritative fix form per hardening topic, with rationale, value-independence flag, and precompiled word-boundary match patterns. Every canonical command is sourced from remediation strings already present in the audited module tree; where variants disagreed the stricter form was selected and the choice recorded. Normalization never invents a fix for an unclassified finding
- Remediation library (shared_components/remediation-library.ps1): per-topic Apply (resolved from the canonical table at load, single source of truth), guarded read-only Verify with a three-state contract (applied / not applied / unverifiable), impact profile (None, RestartService, RequireReboot, BreakSessions, BreakNetwork, BreakBoot), reboot flag, typed rollback-capture specifications, and prerequisites. Build-RemediationPlan orders steps lowest-impact-first and segregates unknown topics
- Remediation bundles (shared_components/remediation-bundles.ps1): 10 named bundles covering all 28 topics, with aggregate impact and confirmation-tier mapping (Tier 1 Standard, Tier 2 Elevated, Tier 3 Critical); unknown impacts map conservatively to Tier 3
- Rollback generator (shared_components/rollback-generator.ps1): read-only pre-change state capture across 12 capture types (registry value, service state, security policy via secedit export, audit policy via auditpol backup, MpPreference, SMB server configuration, Windows feature, local user enablement, event log size, firewall profile, file content, manual note) with a 1 MB payload cap, safe-path validation, and Base64 payload embedding. New-RollbackScript emits a standalone restore script that runs in reverse capture order behind its own typed confirmation, with per-record guards, absent-value removal semantics, and failure aggregation
- Attack-surface assessment (shared_components/attack-surface.ps1): synthesizes 10 Windows exposure domains from audit findings with deterministic single-primary domain resolution (word-boundary regex against category then message, never details; priority tie-break), severity-by-status exposure scoring, and a five-tier rating scale. Rendered through the shared report spine with collapsible domains, overall gauge, and cross-domain highlights
- New parameters: -AttackSurfaceReport (attack-surface assessment report), -ListBundles (remediation bundle catalog with impact and tier)

### Changed
- Remediation flow now captures actual pre-change system state before applying a fix for findings that resolve to a canonical topic, superseding command-string-derived rollback; the v6.1 derivation is preserved as the fallback for unclassified findings
- Remediation results are now verified by reading the setting back after application. Previously a remediation was reported as successful whenever its command did not throw; outcomes are now reported distinctly as verified, did not take effect, or not independently verifiable, with counts in the run summary
- Remediation confirmation now escalates by declared impact. Tier 2 requires a typed ACKNOWLEDGE and Tier 3 additionally requires PREREQUISITES MET and I ACCEPT THE RISK. These requirements are added on top of the existing confirmation gate and never relax it
- -RemediationBundle now resolves bundle names to canonical topics and selects findings by classified topic rather than by regular-expression patterns over message text. The ValidateSet accepts the 10 topic-based bundle names; the five v6.1 bundle names remain accepted as deprecated aliases that emit a deprecation notice and map onto the new bundles, so existing command lines continue to work
- Documentation: architecture and development documentation now inventories all nine shared components (previously only audit-common.ps1 was documented)

### Fixed
- Canonical topic classifier missed two realistic finding phrasings ("ScriptBlockLogging" written as a single word, and natural "Audit Policy logon" / "Logon auditing" wording), which would have caused affected findings to miss canonicalization and bundle selection
- Test baselines pinned to stale values: `module-schema.Tests.ps1` asserted version `6.1.2` and a check count of 3,994, and `audit-common.Tests.ps1` asserted `COMMON_LIB_VERSION` and the library metadata version as `6.1.2`. All four assertions would have failed from v6.2.0 onward. Expected version is now derived from the orchestrator's `ScriptVersion`, which the project treats as the single source of truth, so a version bump cannot leave them stale
- The aggregate check-count test counted raw `Add-Result` token occurrences, which includes one function definition per module, while its baseline expressed call sites. The measurement now subtracts definitions so it matches its baseline exactly, restoring the full variance tolerance for genuine refactors

## v6.3.0 - 2026-07-22

### Added
- HostFacts registry (shared_components/host-facts.ps1): 40 derived facts (role, exposure, platform, protection state) computed once per run, exposed as $SharedData.HostFacts with null-vs-false semantics
- Tailored per-framework split reports (shared_components/report-templates.ps1): spec-driven engine with 16 framework specs; native scoring (STIG Open/Not-a-Finding + CAT distribution + V-ID column, CMMC SPRS panel, PCI mandatory-since-2025 panel, HIPAA current-vs-proposed separation excluded from the compliance denominator, CIS v8.1 Governance panel) nested under the collapsible 'Regulatory & Framework Context' sub-section; interactive spine at parity with the Linux report engine (SVG status donut with clickable dashboard filter, global search include/exclude, per-column filters, sortable/resizable/hideable columns, row selection with select-all, export modal CSV/JSON/XML/TXT/Excel at global/section/selected scope, category statistics with live visible counts, collapsible sections, centered header, light/dark toggle with dark default, print stylesheet); Host & Scope cards, Result Distribution six-card panel, Overall Compliance (Weighted/Simple/Severity-Adjusted with orchestrator score passthrough), Top Priority Findings; renderer build-provenance stamp; -SplitReports / -SplitOnly parameters with format-aware per-framework CSV/JSON/XML companions
- Composite report: Module Summary (At-a-Glance) rollup tiles (per-module weighted score, worst-severity chip, P/F/W/I/E counts, health color, scroll anchors)
- Role-based audit profiles (shared_components/profiles.ps1): six profiles with -Profile / -ListProfiles, explicit -Modules override, and informational HostFacts-based suggestion
- Module memoized host-state accessors (Get-ModOSInfo / Get-ModDefenderStatus / Get-ModFirewallProfiles) in all 16 modules
- New Pester suites: report-templates.Tests.ps1, profiles.Tests.ps1; module-schema baselines regenerated

### Changed
- Framework currency PRs 1-16 (all 16 modules re-verified against current authorities): CMMC 48 CFR binding acquisition rule (Nov 2025) with Conditional/Final POA&M and SPRS obligations; PCI DSS v4.0.1 formerly-future-dated requirements assessed as mandatory (since 2025-03-31); NIST SP 800-53 Release 5.2.0 additions (SA-15(13), SA-24, SI-2(7), SI-7(12)); Microsoft baseline deltas for Windows 11 25H2 and Server 2025 v2602 (BlockNtlmv1SSO, expanded NTLM auditing, sudo lockdown, ROCA WHfB guidance, IE11 COM disable, MotW preservation, ASR D1E49AAC); Windows 11 STIG V2R8 (behavioral one-week security-log retention check, NoConnectedUser tri-state) with corrected rule-label provenance; CIS Controls v8.1 (Governance-by-policy signal, Documentation asset class, CSF 2.0 realignment); HIPAA Jan 2025 NPRM as labeled Status=Info forward-looking indicators only (current Security Rule remains sole scored basis); ENISA references and checks for CRA Art. 14 (applies 2026-09-11) and DORA (applies since 2025-01-17); ACSC November 2023 model reference; SOC 2 2017 TSC with 2022 Revised Points of Focus framing; ISO 27001 Amd 1:2024 and 800-53 5.2.0 crosswalk note
- CISA BOD 22-01 detail text corrected from an inaccurate fixed '14/25 day' deadline claim to per-entry KEV catalog due dates, plus a living-catalog reconciliation check
- 'Full' phrasing removed tree-wide (reports, banners, help, docs)
- Composite 'Status Distribution' panel renamed 'Result Distribution'

### Fixed
- Two STIG cross-reference labels (V-253xxx rules tagged as Windows 10) corrected to Windows 11 STIG provenance

## v6.2.0 - 2026-07-21

Principal-level audit remediation: unified Add-Result validation contract across all modules; 16 silent catch blocks now emit explicit Error/Info results; Generic List accumulation (modules + validation path); single-pass statistics; direct call-operator module invocation; parallel-mode logging via named mutex with per-runspace initialization; parallel fallback double-execution guard; accurate in-job timings; docs relocated to canonical paths; sync_function.md regenerated by script; em-dash purge (542 occurrences); host-dependent check-count phrasing.

## v6.1.2 - 2026-04-25

**Patch -- Test Feedback: Cache Errors, Account Policy Parsing, and Logging Wiring**

This patch resolves 30 errors observed during real-world testing of v6.1.1 plus three logging deficiencies that prevented effective debugging.

### Fixed

- **`Get-BitLockerStatus -Cache` parameter mismatch (24 errors)** -- Function now accepts `-Cache`, serves cached results, populates the cache on first call, and returns both `IsEncrypted` and `SystemDriveProtected` properties.
- **`Get-OSInfo -Cache` parameter mismatch (3 errors)** -- Function now accepts `-Cache` and serves pre-populated `$Cache.OSInfo`.
- **`[int]` cast failures on uninitialized `net accounts` fields (3 errors)** -- 27 cast sites across CIS, NIST, STIG modules now use `ConvertTo-SafeInt` helper.
- **No log file generated when `-LogFile` is omitted** -- Shared library now auto-generates `<ScriptRoot>\logs\audit-yyyyMMdd-HHmmss.log` (or `.json` when `-JsonLog` is set).
- **Logging silent on console** -- `Write-AuditLog` now emits color-coded console output (DarkGray DEBUG, Gray INFO, Yellow WARNING, Red ERROR, Magenta CRITICAL); suppressible via `-Quiet`.
- **Empty cache stats display** -- Property names corrected to match `Get-CacheSummary` return shape (`ServicesCached`/`RegistryCached`/`HotFixesCached`/`LocalUsersCached`).

### Added

- **15 DEBUG-level statements** at major flow points: invocation context (PS version, OS, user, admin), prerequisites, module discovery and selection, parallel/sequential execution mode, per-module start/complete with timing, export start/complete with file paths, per-module timing summary at audit completion.
- **`-Quiet` and `-ScriptRoot` parameters** on `Initialize-AuditLogging`.

---

## v6.1.1 - 2026-04-25

**Patch -- Post-Release Usability Fixes**

### Fixed

- **`Get-CachedAuditPolicy` automation regression (CRITICAL)** -- Function had `Mandatory=$true` Subcategory parameter, prompting user input on every call. Now optional with dual return mode: text or parsed PSCustomObject[].

### Added

- **Multiple help invocation forms** -- `-Help`, `-H`, `-?`, `-ShowHelp` (bound aliases) plus `help`, `-help`, `--help`, `--h`, `/?`, `/help`, `/h` via `[Parameter(ValueFromRemainingArguments=$true)]`.
- **`Show-DetailedHelp` function** -- 10-section help screen: Banner, Synopsis, Description, Frameworks, Parameters by Group, Examples, Bundles, Quick Reference, Requirements, More Information.

### Changed

- Comment-based help (`Get-Help` integration) now documents `-ShowHelp` parameter, all alias forms, and includes a help-invocation example.

---

## v6.1.0 - 2026-04-25

**Major -- Cross-Cutting Capability Release**

This release adds 795 new compliance checks across all 16 modules, introduces seven cross-cutting orchestrator capabilities, and consolidates the NIST module's 230 control-specific categories into 20 framework-aligned groupings while preserving precise control IDs in CrossReferences.

### Added

#### Cross-Cutting Capabilities (Orchestrator)

- **Risk Priority Scoring** (`-ShowRiskPriority`) -- 1-100 score combining severity, exploitability heuristics, exposure, and asset criticality.
- **Cross-Framework Correlations** (`-ShowCorrelations`) -- group findings that test the same underlying control across modules.
- **Compensating Control Detection** (`-ShowCompensatingControls`) -- flag failed checks where a passing related control mitigates risk.
- **Baseline Drift Comparison** (`-Baseline <path>`) -- diff against previous audit JSON for new failures, resolved findings, regressions.
- **Rollback Script Generation** (`-RollbackPath <path>`) -- auto-generate inverse-script from applied remediations.
- **Group Policy Export** (`-ExportGPO <path>`) -- generate `.pol` file from registry-modifying remediations.
- **Remediation Bundles** (`-RemediationBundle`) -- `DisableLegacyProtocols`, `HardenAuthentication`, `EnableAuditLogging`, `LockDownRDP`, `EssentialEightLevel1`.

#### Foundation Library (audit-common.ps1)

10 new helper functions added on top of the existing 29:

- `ConvertTo-RegistryRollback` -- capture pre-state for registry remediations
- `ConvertTo-ServiceRollback` -- capture pre-state for service remediations
- `Get-RemediationImpact` -- classify reboot/logoff/service/network/destructive impact
- `Get-RiskPriorityScore` -- compute 1-100 priority
- `Find-CompensatingControls` -- match failed checks to passing related controls
- `Find-CrossFrameworkCorrelations` -- group same-control findings
- `Compare-ToBaseline` -- drift analysis
- `Export-RegistryPolicyFile` -- generate Group Policy `.pol` files
- `Test-InternetFacingHost` -- heuristic detection for exposure context
- `Test-DomainControllerHost` -- DC role detection for context-sensitive checks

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
| **TOTAL** | **3,199** | **4,053** | **+795** |

### Changed

- **NIST module category consolidation** -- 230 control-specific categories consolidated into 20 framework-aligned groupings (8 control families + 12 framework extensions). Precise control IDs preserved in CrossReferences for STIG Viewer / GRC platform import.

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

### Major -- Architecture and Quality Overhaul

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
- remediation logging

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
