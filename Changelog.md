# Changelog

This page mirrors the canonical project [CHANGELOG.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/docs/project/CHANGELOG.md). The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Current Version:** 6.7.0 (2026-09-14)

## Quick Navigation

- [v6.7.0](#v670---2026-09-14) -- Server 2025 baseline v2602 coverage, ten new canonical remediation topics, host queries routed through shared components
- [v6.6.1](#v661---2026-09-12) -- PowerShell 7 compatibility corrections, remediation text aligned across all modules, CMMC and baseline currency
- [v6.6.0](#v660---2026-07-25) -- Unified report layout under reports/<hostname>/, attack-surface report rebuilt, documentation reconciled to source
- [v6.5.0](#v650---2026-07-24) -- Composed post-execution pipeline, -AssetCriticality and -ComplianceThreshold, raw host objects retained
- [v6.4.0](#v640---2026-07-24) -- Canonical remediation table, remediation library with impact tiers and rollback, topic-based bundles, attack-surface report
- [v6.3.0](#v630---2026-07-22) -- HostFacts registry, framework currency across all modules, per-framework split reports, audit profiles, shared assessments
- [v6.2.0](#v620---2026-07-21) -- Audit remediation and foundation corrections
- [v6.1.2](#v612---2026-04-25) -- Cache error handling, account policy parsing, logging wiring
- [v6.1.1](#v611---2026-04-25) -- Get-CachedAuditPolicy regression and help system corrections
- [v6.1.0](#v610---2026-04-25) -- Cross-cutting capabilities: risk priority, correlation, baseline drift, rollback, GPO export, bundles; NIST consolidation
- [v6.0.5](#v605---2026-03-03) -- Eight additional compliance modules
- [v6.0.0](#v600---2025-03-03) -- Severity classification and cross-framework references on every result
- [v5.3.0](#v530---2025-02-15) -- Remediation guidance and interactive HTML reports
- [v5.0.0](#v500---2024-12-25) -- Modular rewrite

## Unreleased

> Changes to the CI pipeline and the automated test suites are recorded in the
> [CI/CD and Testing Changelog](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/docs/project/CI-CD-Testing-Changelog.md) in the repository, which keeps the product
> history here readable. It is kept in the repository rather than duplicated as a
> wiki page so there is a single source of truth.

### Fixed

- `New-AssessmentRecord` returned `Items` as a scalar for single-item
  collections, because PowerShell unrolls a one-element array when the output of
  an `if` expression is assigned. A consumer indexing `.Items[0]` therefore
  received the first character of a string rather than the item. Array semantics
  are now enforced with a type constraint, verified for empty, single, typical
  and boundary-sized collections
- Three functions used the unapproved verb `Build-` and were renamed to
  `New-AttackSurface`, `New-PipelineMetadata`, and `New-RemediationPlan`, with
  aliases retaining the former names for existing callers
- The `-Profile` parameter assigned to `$Profile`, which is a built-in automatic
  PowerShell variable. The parameter variable is now `$AuditProfile` with
  `Profile` retained as an alias, so `-Profile` continues to work unchanged
- Three assigned-but-unused variables removed

### Changed

- Development bookkeeping removed from code comments. Version markers such as
  version markers and work-tracking identifiers, recorded when an element was introduced rather than what
  it does. The changelog already carries that history, so 495 comment lines
  across the codebase were rewritten to describe purpose and function only.
  Framework and product versions named in comments (PCI DSS v4.0.1, CIS Controls
  v8.1, CSF 2.0, STIG V2R8, Windows 25H2) are subject matter and were preserved,
  as were the CMMC rollout phases
- Project name corrected throughout: the product is the **Windows Security Audit
  Project**, not the "Windows Security Audit Script". Corrected in 15 files
  including the README title, the in-script banner and help header, the HTML
  report footer, and the security policy
- Repository URL corrected: five references pointed at a repository slug ending
  `-Script`, which is not the repository. This error pre-dated the current work
  and had been carried forward
- README header rebuilt: banner image added, title centred, and status badges
  added. Each header block now carries its own alignment attribute instead of
  sitting inside one wrapping container, which was leaking centring into the body
  content from the Key Features section onward

### Documentation

- Prose-accuracy review of documented behaviour, verified by execution. The
  bare-token help forms (`help`, `--help`, `--h`, `/?`) do not work: `-Modules`
  is the first positional parameter and carries a `ValidateSet`, so an unprefixed
  token binds to it and is rejected during parameter binding. Only the prefixed
  forms are now documented, and the source comment claiming otherwise was
  corrected
- Architecture diagrams corrected against the codebase: the high-level
  architecture had nine orphaned nodes and omitted a component entirely; the
  component diagram understated the parameter count; the enrichment diagram
  showed a superseded phase order; the remediation diagram predated
  capture-before-apply, verification, and impact tiers; and the report pipeline
  referenced a step that does not exist in the codebase
- Documentation referenced functions that do not exist: `Get-HostFacts` (real
  entry point `New-HostFactsRegistry`), `Initialize-Module` (modules initialise
  inline), and `Export-HtmlReport` / `Export-JsonReport` (really
  `ConvertTo-HTMLReport` and `Export-JSONResults`)
- Version metadata across wiki and project documents was as much as four releases
  stale, including the wiki footer, sidebar, and page-currency dates. A README
  badge still advertised a check count that an audit had discredited
- The framework reference documented NIST CSF 1.1 while the NIST module
  implements CSF 2.0; the reference now describes CSF 2.0 including the Govern
  function
- Broken relative links corrected for the published repository shape: documents
  linked to wiki paths that do not resolve in the repository, and several linked
  into development working state. Wiki references now point at the GitHub wiki
- A byte-identical duplicate of the root security policy is now a pointer,
  matching the treatment already applied to the duplicated README
- Stale installation instructions referenced a superseded release archive
- The README's example console banner was aligned to the indentation the code
  actually emits

## v6.7.0 - 2026-09-14

### Added
- Five checks for settings introduced in the Windows Server 2025 security baseline v2602 (February 2026) that the module had not implemented: incoming and outgoing NTLM traffic auditing, SMB server SPN target-name validation (Extended Protection for Authentication against SMB relay, CVE-2025-55234), Mark of the Web zone-information preservation, and print-spooler RPC packet privacy. Two further v2602 items (ROCA-vulnerable WHfB key blocking, IE11 COM-automation disablement) are reported as advisory because their backing registry values were not verified against the published package. Check count 4,053 to 4,065
- Nine canonical remediation topics with matching library entries, rollback capture and verification, each assigned to a remediation bundle: NoLMHash, RestrictAnonymousSAM, virtualization-based security and FIPS algorithm policy under CredentialHardening; Defender MAPS reporting, behaviour monitoring and SmartScreen under DefenderBaseline; process-creation command-line auditing under AuditVisibility; UAC secure desktop under UacBaseline. The existing AutomaticUpdates topic gained broader match patterns rather than being duplicated. Two UAC topic patterns widened to catch messages they previously missed. Checks classified to a canonical topic rose from 339 to 406, and 40 further module remediations were aligned to canonical text
- HostFacts now retains raw `Win32_ComputerSystem` and `Win32_DeviceGuard` objects alongside the existing raw OS, Defender and firewall objects, so every property is available to consumers without re-querying

### Changed
- Repeated host queries routed through the shared components: the NIST module's six `Win32_ComputerSystem` and five `Win32_DeviceGuard` queries now consult HostFacts; the NSA module's two `Get-HotFix` calls and the Core module's three unfiltered `Get-LocalUser` calls now consume the `InstalledHotfixes` and `LocalUsers` shared assessments. Each shared record was verified to carry every property the consuming check reads. A defensive accessor with an identical record shape keeps each module executable standalone
- Parallel runspaces now load the shared-assessments component alongside the common library. Previously only the common library was loaded, so any module consuming `Get-SharedAssessment` would have failed in parallel mode
- CMMC program-status text carries the directing memorandum (USD(A&S) 26-P-1023), records that Phases 3 and 4 were frozen with Phase 2, that requiring activities may designate only self-assessment levels during the review, and that the Reform Task Force report due about 2026-09-13 had not been published as of 2026-09-14
- STIG module records Windows Server 2025 STIG V1R3 (2026-08-10; 291 rules, 31/248/12 by category) as the current server authority. Rule-level identifiers are not asserted without the published XCCDF

### Verified current (no change required)
- Microsoft Server 2025 baseline v2602 is the most recent baseline Microsoft has published; no Windows 11 26H1 baseline exists yet, so the 25H2 anchor stands
- `Get-CimInstance` replacing `Get-WmiObject` in 6.6.1 introduces no compatibility regression: the framework declares and enforces Windows Server 2016+ / PowerShell 5.1+ at runtime, and `Get-CimInstance` has existed since PowerShell 3.0 and was already used seventy times

## v6.6.1 - 2026-09-12

### Fixed
- Three checks called `Get-WmiObject`, which does not exist in PowerShell 7. Each was try/catch guarded, so on every PowerShell 7 run they silently degraded to an error result rather than failing visibly. Replaced with `Get-CimInstance` (CISA Sysmon driver check, Core and ENISA network adapter checks)
- Eight informational results carried the default `Medium` severity because no severity was assigned; they now declare `Informational`, so they no longer inflate risk-priority scoring, severity-adjusted compliance, or the attack-surface exposure figures
- An empty catch block in the HIPAA BitLocker label lookup swallowed failures silently; the label now records the failure
- Remediation text for the same setting differed across frameworks: 169 of 339 checks that classify to a canonical remediation topic carried module-source text that diverged from the canonical form shown in reports. 144 were aligned to the canonical text across all 16 modules; 25 were deliberately preserved because they carry dynamic mount-point or size interpolation that a static form cannot express. Same-setting remediation no longer conflicts between any two frameworks

### Changed
- CMMC: the program-status check stated that Phase 2 C3PAO certification takes effect from 2026-11-10. Phase 2 was suspended on 2026-07-13 by the Department of War pending a CMMC Reform Task Force review; Phase 1 self-assessment obligations, SPRS scores and DFARS 252.204-7012 remain in force. The check now states the suspension and that prime contractors may still require Level 2 certification
- Microsoft baselines: Windows 11 26H1 reached general availability on 2026-08-27. The module records that the 25H2 / Server 2025 v2602 baseline remains the current published authority until the 26H1 baseline is released, so the next currency review has an explicit trigger
- A comment described a runtime parameter source as "operator-supplied"; reworded to "caller-supplied" to avoid reading as a development-process reference

### Verified current (no change required)
- NIST SP 800-53 Release 5.2.0 (2025-08-27) remains the latest release; no 5.3 has been issued
- NIST SP 800-171: the module already distinguishes Rev 2 (still the CMMC assessment basis) from Rev 3; a FAR CUI proposed rule of 2026-06-23 would require Rev 3 government-wide and is worth tracking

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
- HostFacts raw-object retention: the per-module memoized host-state accessors now consult the run-wide HostFacts registry before querying. HostFacts retains the raw operating-system, Defender, and firewall objects it already collects, so a module satisfies every property it reads from one run-wide query instead of one query per module. On a full 16-module run this removes up to 48 redundant host queries. Raw objects are reused rather than derived scalar facts, because call sites read properties the fact list does not carry (for example `MAPSReporting`, `AntivirusSignatureAge`, `AMServiceEnabled`, `AMRunningMode`); consequently no call site required changes and no property-parity risk was introduced. Modules run standalone fall back to a live query exactly as before

## v6.4.0 - 2026-07-24

### Added
- Shared assessments component (shared_components/shared-assessments.ps1): registry of expensive host-wide collections computed once per run and shared with all modules (LocalUsers, LocalAdministrators, InstalledHotfixes with derived latest-hotfix age, ListeningTcpPorts). Assessment set grounded in measured cross-module duplication. Uniform capped records (25 items with Truncated flag and full Count), error-record discipline instead of exceptions, orchestrator pre-warm after HostFacts with standalone memoization fallback
- Canonical remediations component (shared_components/canonical-remediations.ps1): 28-topic table providing one authoritative fix form per hardening topic, with rationale, value-independence flag, and precompiled word-boundary match patterns. Every canonical command is sourced from remediation strings already present in the audited module tree; where variants disagreed the stricter form was selected and the choice recorded. Normalization never invents a fix for an unclassified finding
- Remediation library (shared_components/remediation-library.ps1): per-topic Apply (resolved from the canonical table at load, single source of truth), guarded read-only Verify with a three-state contract (applied / not applied / unverifiable), impact profile (None, RestartService, RequireReboot, BreakSessions, BreakNetwork, BreakBoot), reboot flag, typed rollback-capture specifications, and prerequisites. New-RemediationPlan orders steps lowest-impact-first and segregates unknown topics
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

## Version Comparison

Capability milestones. Check counts are taken from the release records and from
direct measurement of the source tree; releases whose count was not recorded at
the time are omitted rather than estimated.

| Version | Modules | Checks | Output | Key capability added | Architecture |
|---------|---------|--------|--------|----------------------|--------------|
| 6.7.0   | 16      | 4,065  | HTML, JSON, CSV, XML, Console; per-framework split reports; attack-surface report | Server 2025 baseline v2602 coverage; 37 canonical remediation topics; host queries routed through HostFacts and shared assessments | Modular, cache-aware, memoised host facts |
| 6.6.1   | 16      | 4,053  | as 6.6.0 | PowerShell 7 compatibility corrections; remediation text aligned to canonical form across all modules | as 6.6.0 |
| 6.6.0   | 16      | 4,053  | Unified output layout under `reports/<hostname>/`; all report filenames carry hostname and date | Attack-surface report rebuilt with host cards, contents and ranked domain chart; documentation and diagrams reconciled to source | as 6.5.0 |
| 6.5.0   | 16      | 4,053  | as 6.4.0 | Composed post-execution pipeline; `-AssetCriticality` and `-ComplianceThreshold`; raw host objects retained | Pipeline component extracted from the orchestrator |
| 6.4.0   | 16      | 4,053  | as 6.3.0 | Canonical remediation table; remediation library with impact tiers, rollback capture and post-apply verification; topic-based bundles | Remediation subsystem componentised |
| 6.3.0   | 16      | not recorded | Per-framework split reports | Audit profiles; shared assessments; HostFacts registry; report templates component | Shared components introduced |
| 6.1.0   | 16      | 3,994  | HTML, JSON, CSV, XML, Console with browser exports | Risk priority, cross-framework correlation, baseline drift, rollback scripts, GPO export, remediation bundles | Modular, cache-aware |
| 6.0.5   | 16      | 3,199  | as 6.0.0 with XSL-styled XML | Eight additional frameworks; report overhaul | Modular, cache-aware |
| 6.0.0   | 8       | 1,855  | HTML, JSON, CSV, XML, Console | `Severity` and `CrossReferences` on every result | Modular, cache-aware |
| 5.3.0   | 7       | 550+   | HTML, JSON, CSV, XML, Console | Remediation guidance; interactive HTML | Modular |
| 5.0.0   | 7       | 550+   | HTML, JSON, CSV | Multi-framework modular design | Modular |
| 4.x     | n/a     | ~200   | HTML only | Basic scan | Monolithic |

---

## Upgrade Notes

Each note names what changed for a caller and what, if anything, must be
adjusted. Where a rename kept an alias, existing invocations continue to work
without change.

### Upgrading to 6.7.0

**Non-breaking:**
- The `-Profile` parameter variable is now `-AuditProfile`; `-Profile` is retained as an alias, so existing invocations are unchanged
- `New-AssessmentRecord` now always returns `Items` as an array, including for zero and one item. Consumers that indexed `.Items[0]` on a single-item record previously received the first character of a string; they now receive the item
- Parallel runspaces load the shared-assessments component. Modules that consume `Get-SharedAssessment` work identically in sequential and parallel modes
- Check count increased from 4,053 to 4,065 with the Server 2025 baseline v2602 additions. Automation that asserts an exact total should read the total from the JSON summary rather than hard-coding it

### Upgrading to 6.6.1

**Non-breaking:**
- `Build-AttackSurface`, `Build-PipelineMetadata` and `Build-RemediationPlan` were renamed to `New-AttackSurface`, `New-PipelineMetadata` and `New-RemediationPlan`. Aliases retain the former names
- Three checks that called a cmdlet absent from PowerShell 7 now use `Get-CimInstance`. On PowerShell 7 these checks previously produced an error result; they now produce a finding. Baselines captured on PowerShell 7 before 6.6.1 will show these three as changed
- Remediation text for the same setting is now identical across frameworks. Automation that matched on a framework-specific remediation string should match on the canonical form

### Upgrading to 6.6.0

**Breaking for path-based automation:**
- Reports are written to `reports/<hostname>/` rather than `reports/`, and per-framework reports to `reports/<hostname>/by-framework/`. Every report filename now carries the hostname and date. Any script that reads reports from a fixed path must search the host subdirectory; `-OutputPath` still applies, with the host folder created beneath it

**Non-breaking:**
- The documented bare-token help forms (`help`, `--help`, `/?`) never worked, because the first positional parameter carries a validation set. Use `-Help`, `-H`, `-h` or `-ShowHelp`

### Upgrading to 6.5.0

**Non-breaking:**
- `-AssetCriticality` (1 to 10) and `-ComplianceThreshold` (0 to 100, default 70) are new optional parameters. Omitting them preserves prior behaviour
- The JSON summary gains a pipeline section with per-phase timing and run metadata

### Upgrading to 6.4.0

**Non-breaking:**
- Remediation is applied through a library with impact tiers. Tiers add confirmation requirements on top of the existing typed `YES` gate; nothing that previously required confirmation now runs without it
- `-RollbackPath` captures pre-change state before any remediation is applied
- Bundle names introduced in 6.1 remain accepted as deprecated aliases of the topic-based bundles and emit a notice

### Upgrading to 6.3.0

**Non-breaking:**
- `-Profile` (now `-AuditProfile`) selects modules and defaults by host role; `-ListProfiles` enumerates them
- `-SplitReports` and `-SplitOnly` produce per-framework reports alongside or instead of the composite report

### Migrating from 5.x to 6.0

**Non-breaking:**
- All command-line parameters remain compatible
- Output is backwards-compatible; two fields are appended
- Module names are unchanged for the original seven modules

**New:**
- Results carry `Severity` and `CrossReferences`; update any custom parser to accept the additional fields
- `MS-DefenderATP` is available for selection
- Modules can be run standalone

**Steps:**
1. Replace the module files in `modules/`
2. Update report-parsing logic to accept the additional result fields
3. Add `MS-DefenderATP` to the module selection if Defender for Endpoint assessment is wanted

### Migrating from 4.x to 5.0

**Breaking:**
- Command-line parameters, output format and module organisation all changed

**Steps:**
1. Back up any customisation made to the 4.x script
2. Replace invocations, for example:
   ```powershell
   # 4.x
   .\SecurityAudit.ps1 -Type Full

   # 5.0 and later
   .\Windows-Security-Audit.ps1 -Modules Core,STIG,NIST,CIS,NSA,CISA,MS,MS-DefenderATP
   ```
3. Update report-parsing logic for the new formats and test before production use

---

## Support Policy

### Supported Windows Versions

| Version | Support Status | Notes |
|---------|---------------|-------|
| Windows 11 | Fully supported | 21H2 through 25H2 tested; 26H1 is under evaluation pending the Microsoft security baseline for that release |
| Windows 10 | Fully supported | 21H2 and later, including IoT LTSC 2021 |
| Server 2025 | Fully supported | 24H2 |
| Server 2022 | Fully supported | 21H2 |
| Server 2019 | Fully supported | 1809 |
| Server 2016 | Fully supported | Minimum supported server release; enforced at runtime |
| Windows 10 before 21H2 | Limited | May work; not tested |
| Windows 8.1 | Not supported | End of life |
| Server 2012 R2 and earlier | Not supported | Below the enforced floor; several cmdlets the framework relies on are absent |

### PowerShell Versions

| Version | Support Status |
|---------|---------------|
| 7.x | Fully supported; tested in CI on Windows Server 2025 and `windows-latest` |
| 5.1 | Fully supported; minimum version, enforced at runtime |
| 5.0 and earlier | Not supported; the runtime check refuses to start |

---

**Full canonical changelog:** [docs/project/CHANGELOG.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/docs/project/CHANGELOG.md)