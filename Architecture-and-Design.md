# Architecture and Design

This document describes the internal architecture, design rationale, and runtime behavior of the Windows Security Audit Project framework. It complements the user-facing [Usage Guide](Usage-Guide) and [Module Documentation](Module-Documentation) by providing the detailed mental model needed to extend, debug, or integrate with the framework.

**Version:** 6.7.0
**Audience:** Contributors, security engineers integrating the framework, anyone tracing execution behavior

---

## Table of Contents

1. [Design Goals](#design-goals)
2. [High-Level Architecture](#high-level-architecture)
3. [Component Diagram](#component-diagram)
4. [Shared Component Inventory](#shared-component-inventory)
5. [Audit Execution Lifecycle](#audit-execution-lifecycle)
6. [Module Internal Structure](#module-internal-structure)
7. [Shared Data Cache Topology](#shared-data-cache-topology)
8. [Result Object Schema](#result-object-schema)
9. [Parallel Execution Model](#parallel-execution-model)
10. [Post-Execution Pipeline](#post-execution-pipeline)
11. [Logging Subsystem](#logging-subsystem)
12. [Remediation Subsystem](#remediation-subsystem)
13. [Report Generation Pipeline](#report-generation-pipeline)
14. [Standalone Execution Path](#standalone-execution-path)
15. [Extension Points](#extension-points)
16. [Design Decisions and Trade-offs](#design-decisions-and-trade-offs)

---

## Design Goals

The framework was designed around six explicit goals:

| Goal | Implementation |
|------|----------------|
| **Zero external dependencies** | Pure PowerShell stdlib; no npm, pip, NuGet, or external HTTP calls at runtime |
| **Standalone module execution** | Each module file is fully self-contained -- runnable directly without the orchestrator |
| **Multi-framework correlation** | Every check carries a `CrossReferences` hashtable mapping it to equivalent controls in other frameworks |
| **Performance at scale** | Shared data cache eliminates redundant queries; optional parallel RunspacePool execution |
| **Safe-by-default remediation** | Audit-only by default; all remediation modes require explicit opt-in switches; auto-remediation requires `YES` confirmation |
| **Operator-friendly output** | Severity-classified results, color-coded console, interactive HTML, multi-format exports for diverse pipelines |

---

## High-Level Architecture

The framework consists of three architectural layers:

```mermaid
graph TB
    subgraph PRES["Presentation Layer"]
        CLI[Command-Line Interface]
        COMP_RPT[Composite HTML Report]
        SPLIT_RPT["Per-Framework Reports<br/>reports/&lt;host&gt;/by-framework/"]
        AS_RPT[Attack-Surface Report]
        EXPORTS["Data Exports<br/>JSON, CSV, XML, Console, .pol"]
        LOGS[Logs<br/>Console + File + JSON]
    end

    subgraph ORCH_L["Orchestration Layer -- Windows-Security-Audit.ps1"]
        ORCH[Start-SecurityAudit<br/>module dispatch]
        VAL[Get-ValidatedResults<br/>schema validation]
        SCORE[Get-ComplianceScore<br/>weighted / simple / severity-adjusted]
        PIPE[audit-pipeline.ps1<br/>composed post-execution pass]
        REMED[Invoke-Remediation<br/>gated remediation engine]
        EXPORT[Export-Results<br/>format dispatch]
    end

    subgraph MOD_L["Module Layer -- 16 compliance modules"]
        MODS["ACSC 169 | CIS 271 | CISA 291 | CMMC 150<br/>Core 242 | ENISA 251 | GDPR 182 | HIPAA 241<br/>ISO27001 285 | MS 385 | MS-DefenderATP 154 | NIST 526<br/>NSA 224 | PCI-DSS 287 | SOC2 161 | STIG 234"]
    end

    subgraph FOUND["Foundation Layer"]
        SHARED[audit-common.ps1<br/>logging, caching, registry,<br/>services, policies]
        FACTS[host-facts.ps1<br/>40 derived facts + raw objects]
        ASSESS[shared-assessments.ps1<br/>one-shot host collections]
        PROF[profiles.ps1<br/>role-based module sets]
        CACHE[(Shared Data Cache)]
    end

    subgraph REPORT_L["Reporting Layer"]
        RPT[report-templates.ps1<br/>split-report renderers + shared spine]
        ATK[attack-surface.ps1<br/>10 exposure domains]
    end

    subgraph REMED_L["Remediation Layer"]
        CANON[canonical-remediations.ps1<br/>28 topics + classifier]
        RLIB[remediation-library.ps1<br/>apply / verify / impact / capture]
        RBUN[remediation-bundles.ps1<br/>10 bundles + confirmation tiers]
        ROLL[rollback-generator.ps1<br/>state capture + restore script]
    end

    subgraph OS_L["Windows OS Surface"]
        REG[(Registry)]
        SVC[(Services)]
        POL[(Audit / Security Policy)]
        CIM[(WMI / CIM)]
        FW[(Firewall)]
        PSH[(PowerShell / Defender)]
    end

    CLI --> ORCH
    PROF -.->|resolves module set| ORCH
    ORCH --> FACTS --> ASSESS
    ORCH --> MODS
    MODS -.->|helpers| SHARED
    MODS -.->|registry-first reads| FACTS
    MODS -.->|shared collections| ASSESS
    SHARED --> CACHE
    SHARED --> REG & SVC & POL & CIM & FW & PSH

    MODS --> VAL --> SCORE --> PIPE
    PIPE --> EXPORT
    PIPE -.->|risk, correlation,<br/>compensating, drift| ORCH

    EXPORT --> COMP_RPT & EXPORTS
    EXPORT --> RPT --> SPLIT_RPT
    EXPORT --> ATK --> AS_RPT
    RPT -.->|shared spine| ATK

    ORCH --> REMED
    REMED --> CANON --> RLIB
    RLIB --> RBUN
    RLIB --> ROLL
    ROLL -.->|capture before apply| REG & SVC & POL
    ORCH --> LOGS

    style ORCH fill:#1f4e79,color:#fff
    style PIPE fill:#1f4e79,color:#fff
    style SHARED fill:#1f4e79,color:#fff
    style CACHE fill:#2e7d32,color:#fff
    style COMP_RPT fill:#7b1fa2,color:#fff
```

---

## Component Diagram

Each component's responsibilities and dependencies:

```mermaid
graph LR
    subgraph Orchestrator["Windows-Security-Audit.ps1 (2,987 lines)"]
        PARAM[Parameter Block<br/>34 named parameters]
        HELP[Show-DetailedHelp]
        START[Start-SecurityAudit<br/>main entry]
        DISCOVER[Get-AvailableModules]
        INVOKE[Invoke-SecurityModule<br/>sequential or runspace]
        VALID[Get-ValidatedResults<br/>Test-ResultObject<br/>Repair-ResultObject]
        SCORE[Get-ComplianceScore<br/>Get-ModuleStatistics]
        REMED[Invoke-Remediation]
        EXPORT[Export-Results<br/>ConvertTo-HTMLReport<br/>Export-JSONResults<br/>Export-CSVResults<br/>Export-XMLResults]
    end

    subgraph Foundation["Foundation components"]
        LIB[audit-common.ps1<br/>logging, caching, registry,<br/>services, policies, users,<br/>network, security state,<br/>v6.1 cross-cutting helpers]
        HF[host-facts.ps1<br/>New-HostFactsRegistry]
        SA[shared-assessments.ps1<br/>Initialize-SharedAssessments<br/>Get-SharedAssessment]
        PR[profiles.ps1<br/>Get-AuditProfile<br/>Get-SuggestedProfile]
    end

    subgraph Analysis["Analysis and reporting components"]
        PIPE[audit-pipeline.ps1<br/>Invoke-AuditPipeline<br/>Get-PipelineSummary]
        RT[report-templates.ps1<br/>Export-FrameworkReports<br/>New-FrameworkReportHtml]
        AS[attack-surface.ps1<br/>New-AttackSurface<br/>Export-AttackSurfaceReport]
    end

    subgraph Remediation["Remediation components"]
        CR[canonical-remediations.ps1<br/>Get-RemediationTopic<br/>Get-CanonicalRemediation]
        RL[remediation-library.ps1<br/>Get-RemediationEntry<br/>New-RemediationPlan<br/>Test-RemediationApplied]
        RB[remediation-bundles.ps1<br/>Get-BundlePlan<br/>Resolve-BundleName]
        RG[rollback-generator.ps1<br/>Invoke-RollbackCapture<br/>New-RollbackScript]
    end

    subgraph ModuleLayer["Module Layer (16 files)"]
        MODINIT[Module-scope helpers<br/>Add-Result, Get-RegValue<br/>Get-ModOSInfo<br/>Get-ModDefenderStatus<br/>Get-ModFirewallProfiles<br/>Get-ModHostFact]
        MODCHECKS[Check sections<br/>try/catch per section<br/>cross-references]
        MODSUM[Module summary counters]
    end

    PARAM --> START
    PARAM -.-> HELP
    START --> DISCOVER --> INVOKE
    START --> HF --> SA
    PR -.-> START
    INVOKE --> MODINIT --> MODCHECKS --> MODSUM
    MODCHECKS -.-> LIB
    MODINIT -.-> HF
    MODSUM --> VALID --> SCORE --> PIPE
    PIPE --> EXPORT
    EXPORT --> RT
    EXPORT --> AS
    RT -.->|CSS/JS spine| AS
    START --> REMED
    REMED --> CR --> RL
    RL --> RB
    RL --> RG

    style START fill:#1f4e79,color:#fff
    style LIB fill:#1f4e79,color:#fff
    style PIPE fill:#1f4e79,color:#fff
```

---

## Shared Component Inventory

The orchestrator loads each shared component defensively: presence is tested, the
file is dot-sourced inside a try/catch, and a `HAS_*` availability flag records the
outcome. Every consumer checks its flag before calling into a component, so the
framework degrades to earlier behavior rather than failing when a component is
absent.

| Component | Introduced | Responsibility | Availability flag |
|---|---|---|---|
| `audit-common.ps1` | v5.x | Core helper library: logging, caching, registry/service/policy access, result construction, and the v6.1 cross-cutting helpers (risk priority, correlations, compensating controls, baseline comparison, rollback derivation, impact analysis) | always required |
| `host-facts.ps1` | v6.3.0 | HostFacts registry: 40 derived facts about role, platform, exposure and protection state, computed once per run and published as `$SharedData.HostFacts` with null-vs-false semantics | `HAS_HOST_FACTS` |
| `report-templates.ps1` | v6.3.0 | Per-framework tailored split reports: framework specification table, native grouping and scoring, framework panels, and the shared interactive report spine | `HAS_REPORT_TEMPLATES` |
| `profiles.ps1` | v6.3.0 | Role-based audit profiles and the HostFacts-driven profile suggestion | `HAS_PROFILES` |
| `shared-assessments.ps1` | v6.4.0 | Expensive host-wide collections computed once and shared with all modules, with capped uniform records and error-record discipline | `HAS_SHARED_ASSESSMENTS` |
| `canonical-remediations.ps1` | v6.4.0 | Canonical remediation topic table and the finding-to-topic classifier used by bundles, rollback capture and verification | `HAS_CANONICAL_REMEDIATIONS` |
| `remediation-library.ps1` | v6.4.0 | Per-topic apply command, read-only verification, impact profile, rollback-capture specification and prerequisites; remediation plan construction | `HAS_REMEDIATION_LIBRARY` |
| `remediation-bundles.ps1` | v6.4.0 | Named remediation bundles, aggregate impact, confirmation-tier mapping, and the deprecated v6.1 bundle-name aliases | `HAS_REMEDIATION_BUNDLES` |
| `rollback-generator.ps1` | v6.4.0 | Read-only pre-change state capture and generation of a standalone reverse-order rollback script | `HAS_ROLLBACK_GENERATOR` |
| `attack-surface.ps1` | v6.4.0 | Attack-surface exposure assessment across ten Windows domains, and its report | `HAS_ATTACK_SURFACE` |
| `audit-pipeline.ps1` | v6.5.0 | Composes the post-execution phases (compliance scoring, risk priority, correlation, compensating controls, baseline drift) into one pass with per-phase timing, run metadata, and a machine-readable summary | `HAS_AUDIT_PIPELINE` |

### Component Load Order

Load order matters because later components consume earlier ones. The orchestrator
loads them in dependency order:

```
audit-common.ps1
  -> host-facts.ps1            (publishes $SharedData.HostFacts)
  -> report-templates.ps1      (report spine reused by attack-surface)
  -> profiles.ps1              (consumes HostFacts for suggestions)
  -> shared-assessments.ps1    (pre-warmed after HostFacts)
  -> canonical-remediations.ps1
  -> remediation-library.ps1   (resolves Apply text from canonical topics at load)
  -> remediation-bundles.ps1   (resolves impact through the library)
  -> rollback-generator.ps1    (consumes library capture specifications)
  -> attack-surface.ps1        (renders through the report spine)
  -> audit-pipeline.ps1        (composes the enrichment phases above)
```

Two consequences are worth noting. First, `remediation-library.ps1` resolves every
apply command from the canonical topic table at load time, so the canonical table
is the single source of truth and the library cannot drift from it. Second,
`attack-surface.ps1` renders through the report spine when it is present and falls
back to a self-contained stylesheet when it is not, so an attack-surface report is
still produced in a reduced deployment.

## Audit Execution Lifecycle

The complete lifecycle from CLI invocation to final report:

```mermaid
sequenceDiagram
    participant User
    participant CLI as PowerShell CLI
    participant Orch as Orchestrator
    participant Lib as Shared Library
    participant Cache as Data Cache
    participant Mod as Module(s)
    participant OS as Windows OS
    participant Report as Report Generator

    User->>CLI: .\Windows-Security-Audit.ps1
    CLI->>Orch: Bind parameters
    
    Note over Orch: Help detection
    alt Help requested
        Orch->>User: Show-DetailedHelp & exit
    end
    
    Orch->>Lib: Initialize-AuditLogging
    Lib->>Lib: Auto-create logs/ if needed
    Lib->>Orch: Logging ready
    
    Orch->>Orch: Test-Prerequisites
    Note over Orch: PS version, admin, modules
    
    Orch->>Orch: Get-AvailableModules
    Note over Orch: Glob modules/*.ps1
    
    Orch->>Cache: Initialize SharedDataCache
    
    par Cache Warmup (parallel queries)
        Cache->>OS: Get-Service (all)
        Cache->>OS: auditpol /get /category:*
        Cache->>OS: secedit /export
        Cache->>OS: net accounts
        Cache->>OS: Get-LocalUser
        Cache->>OS: Get-HotFix
        Cache->>OS: Get-NetIPConfiguration
        Cache->>OS: 12x registry paths
    end
    
    Cache->>Orch: Cache populated (5-7s typical)
    
    alt Parallel mode
        loop For each module (RunspacePool, N workers)
            Orch->>Mod: Invoke-SecurityModule (concurrent)
            Mod->>Lib: Get-CachedRegistryValue
            Lib->>Cache: Lookup
            Cache->>Lib: Cached value
            Lib->>Mod: Result
            Note over Mod: 100s of checks per module
            Mod->>Orch: return $results array
        end
    else Sequential mode
        loop For each module
            Orch->>Mod: Invoke-SecurityModule
            Mod->>Lib: Helper calls
            Lib->>Cache: Lookups
            Mod->>Orch: return $results
        end
    end
    
    Orch->>Orch: Aggregate results
    Orch->>Orch: Compute compliance scores
    
    opt v6.1 enrichments
        Orch->>Lib: Get-RiskPriorityScore (per result)
        Orch->>Lib: Find-CompensatingControls
        Orch->>Lib: Find-CrossFrameworkCorrelations
    end
    
    opt Baseline comparison
        Orch->>Lib: Compare-ToBaseline
        Lib->>Orch: Drift analysis
    end
    
    Orch->>Report: Export-Results
    Report->>Report: Generate HTML / JSON / CSV / XML
    Report->>User: Files in reports/
    
    opt Remediation mode
        Orch->>User: Confirmation prompt
        User->>Orch: YES
        Orch->>OS: Apply remediations
        OS->>Orch: Modified state
        Orch->>Lib: Generate rollback script (if -RollbackPath)
    end
    
    Orch->>Lib: Final logging
    Orch->>User: Complete!
```

---

## Module Internal Structure

Every module follows the same structural template, enabling consistent testing and standalone execution:

```mermaid
graph TD
    HEAD["Module header<br/>comment-based help<br/>Synopsis / Description / Notes / Version"]
    PARAM["param block<br/>[hashtable]$SharedData"]

    INIT["Module-scope initialisation<br/>$moduleVersion, results list"]
    HELPERS["Local helpers<br/>Add-Result -- result construction<br/>Get-RegValue -- guarded registry read<br/>Test-RegistryValue, Get-SecurityPolicy"]
    HFACC["HostFacts-first accessors<br/>Get-ModHostFact<br/>Get-ModOSInfo<br/>Get-ModDefenderStatus<br/>Get-ModFirewallProfiles"]

    BANNER["Module banner<br/>name + version + framework releases"]

    SECTION1["Check section 1<br/>try / catch, cross-references"]
    SECTION2["Check section 2"]
    SECTIONN["Check section N"]
    CURRENCY["Framework-currency section<br/>current release deltas"]

    SUMMARY["Module summary<br/>Pass / Fail / Warning / Info / Error<br/>category counts, severity breakdown"]
    RET["return $results"]

    STANDALONE{"Run standalone?"}
    SASETUP["Build a local SharedData<br/>and cache, then run"]

    HEAD --> PARAM --> INIT --> HELPERS --> HFACC --> BANNER
    BANNER --> SECTION1 --> SECTION2 --> SECTIONN --> CURRENCY --> SUMMARY --> RET

    PARAM --> STANDALONE
    STANDALONE -->|yes| SASETUP --> BANNER
    STANDALONE -->|no, orchestrator supplied| BANNER

    HFACC -.->|registry first,<br/>live query as fallback| SECTION1
    SECTION1 -.->|one catch per section:<br/>a failed section emits an<br/>Error result, never silence| SUMMARY

    style HFACC fill:#2e7d32,color:#fff
    style RET fill:#1f4e79,color:#fff
```

### Check Implementation Pattern

Every check follows this canonical structure:

```mermaid
graph LR
    START([Check Start])
    TRY{try block}
    QUERY[Query system state<br/>via shared lib helpers]
    EVAL{Evaluate against<br/>compliance requirement}
    PASS[Add-Result Pass]
    FAIL[Add-Result Fail]
    WARN[Add-Result Warning]
    INFO[Add-Result Info]
    CATCH[catch block]
    ERR[Add-Result Error]
    END([Next Check])

    START --> TRY
    TRY --> QUERY
    QUERY --> EVAL
    EVAL -->|meets req| PASS
    EVAL -->|violates req| FAIL
    EVAL -->|risky/unclear| WARN
    EVAL -->|reference data| INFO
    TRY -.exception.-> CATCH
    CATCH --> ERR
    PASS --> END
    FAIL --> END
    WARN --> END
    INFO --> END
    ERR --> END

    style PASS fill:#c8e6c9,color:#000
    style FAIL fill:#ffcdd2,color:#000
    style WARN fill:#fff9c4,color:#000
    style INFO fill:#bbdefb,color:#000
    style ERR fill:#f8bbd0,color:#000
```

---

## Shared Data Cache Topology

The cache eliminates redundant queries across all 16 modules by warming once and serving all subsequent requests:

```mermaid
graph TB
    ORCH["Orchestrator"]
    WARM["Warm-up phase"]

    subgraph SharedData["$SharedData passed to every module"]
        CACHE[("Cache<br/>registry / service / policy<br/>lookups, memoised")]
        FACTS[("HostFacts<br/>40 derived facts +<br/>RawOSCim, RawDefenderStatus,<br/>RawFirewallProfiles")]
        ASSESS[("Assessments<br/>LocalUsers, LocalAdministrators,<br/>InstalledHotfixes, ListeningTcpPorts")]
        META["ComputerName, OSVersion,<br/>IPAddresses, IsAdmin"]
    end

    subgraph Module["Module execution"]
        ACC["Get-ModOSInfo<br/>Get-ModDefenderStatus<br/>Get-ModFirewallProfiles"]
        MEMO[("Module-scope memo<br/>$script:HFMemo")]
        CHECKS["Check sections"]
    end

    OS[(Windows OS)]

    ORCH --> WARM
    WARM -->|New-HostFactsRegistry| FACTS
    WARM -->|Initialize-SharedAssessments| ASSESS
    WARM --> CACHE
    FACTS --> OS
    ASSESS --> OS
    CACHE --> OS

    SharedData --> Module
    META -.->|execution context| CHECKS
    ACC -->|1. registry first| FACTS
    ACC -->|2. fallback| OS
    ACC --> MEMO --> CHECKS
    CHECKS -.->|helpers| CACHE

    NOTE["With HostFacts present a module issues 0 live queries<br/>for OS, Defender and firewall state; standalone runs<br/>fall back to one query per module."]
    ACC -.-> NOTE

    style FACTS fill:#2e7d32,color:#fff
    style ASSESS fill:#2e7d32,color:#fff
    style CACHE fill:#2e7d32,color:#fff
```

### Cache Hit Performance

| Query Type | Without Cache | With Cache | Speedup |
|-----------|---------------|------------|---------|
| Service status query | ~50ms | ~0.1ms | 500x |
| Audit policy subcategory | ~150ms | ~1ms | 150x |
| Registry value | ~5ms | ~0.05ms | 100x |
| Password policy field | ~40ms | ~0.1ms | 400x |
| Full audit (4,065 checks) | ~250s estimated | ~75s typical | ~3.3x overall |

---

## Result Object Schema

Every check produces a 9-field PSCustomObject. All 4,065 checks across 16 modules conform to this schema:

```mermaid
classDiagram
    class AuditResult {
        +string Module
        +string Category
        +string Status
        +string Severity
        +string Message
        +string Details
        +string Remediation
        +hashtable CrossReferences
        +datetime Timestamp
    }
    
    class StatusValues {
        <<enumeration>>
        Pass
        Fail
        Warning
        Info
        Error
    }
    
    class SeverityValues {
        <<enumeration>>
        Critical
        High
        Medium
        Low
        Informational
    }
    
    class CrossReferences {
        +string ACSC
        +string CIS
        +string CISA
        +string CMMC
        +string CVE
        +string ENISA
        +string FedRAMP
        +string GDPR
        +string HIPAA
        +string ISO27001
        +string MS
        +string NIST
        +string NSA
        +string PCIDSS
        +string SOC2
        +string STIG
    }
    
    AuditResult --> StatusValues : Status field
    AuditResult --> SeverityValues : Severity field
    AuditResult --> CrossReferences : has many
```

### v6.1 Optional Enrichment Fields

When the corresponding switches are passed, additional fields populate:

| Switch | Field Added | Type |
|--------|-------------|------|
| `-ShowRiskPriority` | `RiskPriority` | Integer 1-100 |
| `-ShowCorrelations` | `CorrelationGroup` | String identifier |
| `-ShowCompensatingControls` | `CompensatingControl` | Object with mitigation details |
| `-Baseline <path>` | `BaselineDelta` | One of: New, Resolved, Stable, Regression |

---

## Parallel Execution Model

When `-Parallel` is enabled, modules execute concurrently via PowerShell RunspacePool:

```mermaid
graph TB
    MAIN[Main Thread<br/>Orchestrator]
    POOL[(RunspacePool<br/>N=Workers, max 16)]
    
    subgraph "Worker Runspaces (concurrent)"
        W1[Runspace 1<br/>Module A]
        W2[Runspace 2<br/>Module B]
        W3[Runspace 3<br/>Module C]
        W4[Runspace 4<br/>Module D]
        WN[Runspace N...]
    end
    
    JOBS[Jobs Array<br/>BeginInvoke handles]
    WAIT[Wait for all jobs<br/>EndInvoke each]
    AGG[Aggregate Results]
    
    MAIN --> POOL
    POOL --> W1 & W2 & W3 & W4 & WN
    W1 -.->|completes| JOBS
    W2 -.->|completes| JOBS
    W3 -.->|completes| JOBS
    W4 -.->|completes| JOBS
    WN -.->|completes| JOBS
    JOBS --> WAIT
    WAIT --> AGG
    AGG --> MAIN

    style POOL fill:#1f4e79,color:#fff
    style W1 fill:#e8f5e9,color:#000
    style W2 fill:#e8f5e9,color:#000
    style W3 fill:#e8f5e9,color:#000
    style W4 fill:#e8f5e9,color:#000
    style WN fill:#e8f5e9,color:#000
```

**Key design considerations:**
- Each runspace receives a **shallow copy** of the warmed cache (read-only access)
- Modules **cannot** mutate shared state -- they return their own results array
- Aggregation happens in the main thread after `EndInvoke` on all jobs
- Worker count is automatically clamped: `min($Workers, $modulesToRun.Count, 16)`
- If parallel execution fails, automatic fallback to sequential mode preserves run completion

---

## Post-Execution Pipeline

The seven v6.1 cross-cutting features are implemented as orchestrator-level enrichments that augment results post-collection:

```mermaid
flowchart TB
    RAW["Aggregated module results"]
    SCORE["Get-ComplianceScore<br/>per module + overall<br/>threshold from -ComplianceThreshold"]

    PIPE{{"Invoke-AuditPipeline<br/>composed post-execution pass"}}

    P1["Pipeline phase 1 -- Compliance scoring<br/>reuses upstream scores when supplied"]
    P2{"-ShowRiskPriority?"}
    P2Y["Pipeline phase 2 -- Get-RiskPriorityScore<br/>severity + exploitability + exposure<br/>+ asset criticality (-AssetCriticality)"]
    P3{"-ShowCorrelations?"}
    P3Y["Pipeline phase 3 -- Find-CrossFrameworkCorrelations"]
    P4{"-ShowCompensatingControls?"}
    P4Y["Pipeline phase 4 -- Find-CompensatingControls"]
    TS["Fix run timestamp<br/>(before drift, which embeds it)"]
    P5{"-Baseline provided?"}
    P5Y["Pipeline phase 5 -- Compare-ToBaseline<br/>new / resolved / regressions"]

    OUT["PipelineResult<br/>results + scores + enrichment<br/>+ per-phase timing + metadata"]
    SUMM["Get-PipelineSummary<br/>machine-readable payload"]

    RAW --> SCORE --> PIPE --> P1 --> P2
    P2 -->|yes| P2Y --> P3
    P2 -->|no| P3
    P3 -->|yes| P3Y --> P4
    P3 -->|no| P4
    P4 -->|yes| P4Y --> TS
    P4 -->|no| TS
    TS --> P5
    P5 -->|yes| P5Y --> OUT
    P5 -->|no| OUT
    OUT --> SUMM

    NOTE["Every phase is availability-guarded.<br/>A phase that is not requested is recorded as Skipped with a reason;<br/>a phase that throws is recorded as Error and the pipeline continues."]
    OUT -.-> NOTE

    style PIPE fill:#1f4e79,color:#fff
    style OUT fill:#2e7d32,color:#fff
```

---

## Logging Subsystem

The logging architecture provides dual-target output (console + file) with auto-creation, color coding, and level filtering:

```mermaid
graph TB
    subgraph "Initialization Phase"
        INIT[Initialize-AuditLogging]
        CHECKFILE{LogFile<br/>provided?}
        AUTOCREATE[Auto-create<br/>logs/audit-yyyyMMdd-HHmmss.log]
        EXPLICIT[Use specified path]
        DIRCREATE{Directory<br/>exists?}
        MAKEDIR[New-Item -Force]
        HEADER[Write file header]
        
        INIT --> CHECKFILE
        CHECKFILE -->|no| AUTOCREATE
        CHECKFILE -->|yes| EXPLICIT
        AUTOCREATE --> DIRCREATE
        EXPLICIT --> DIRCREATE
        DIRCREATE -->|no| MAKEDIR
        DIRCREATE -->|yes| HEADER
        MAKEDIR --> HEADER
    end
    
    subgraph "Per-Message Flow"
        CALL[Write-AuditLog<br/>-Message -Level -Module]
        FILTER{Level meets<br/>CurrentLogLevel?}
        DROP[Drop message]
        FORMAT[Format with timestamp]
        QUIET{LogConsoleEnabled?}
        CONSOLE[Color-coded<br/>Write-Host]
        FILEPRESENT{LogFilePath<br/>set?}
        FILEWRITE[Add-Content<br/>under Monitor lock]
        JSONCHECK{JsonFormat?}
        JSONOUT[ConvertTo-Json]
        TEXTOUT[Plain text format]
        
        CALL --> FILTER
        FILTER -->|below| DROP
        FILTER -->|meets| FORMAT
        FORMAT --> QUIET
        QUIET -->|enabled| CONSOLE
        QUIET -->|disabled| FILEPRESENT
        CONSOLE --> FILEPRESENT
        FILEPRESENT -->|yes| JSONCHECK
        FILEPRESENT -->|no| END([end])
        JSONCHECK -->|yes| JSONOUT
        JSONCHECK -->|no| TEXTOUT
        JSONOUT --> FILEWRITE
        TEXTOUT --> FILEWRITE
    end

    style AUTOCREATE fill:#c8e6c9,color:#000
    style FILTER fill:#fff9c4,color:#000
    style FILEWRITE fill:#bbdefb,color:#000
    style CONSOLE fill:#bbdefb,color:#000
```

### Color Mapping

| Level | Console Color | Use |
|-------|---------------|-----|
| `DEBUG` | DarkGray | Verbose diagnostic trace |
| `INFO` | Gray | Standard progress |
| `WARNING` | Yellow | Non-fatal issue |
| `ERROR` | Red | Module failure |
| `CRITICAL` | Magenta | Audit-aborting failure |

---

## Remediation Subsystem

The remediation engine balances safety and automation through layered guards. Since
v6.4.0 the flow is: resolve each finding to a canonical topic, capture the actual
pre-change system state, escalate confirmation by declared impact, apply, then verify
by reading the setting back.

**Capture before apply.** For any finding that resolves to a canonical remediation
topic, the engine captures real pre-change state (registry value and its kind,
service status and start type, security policy export, audit policy backup, and so
on) *before* the fix runs. This supersedes the earlier approach of deriving a
rollback command by parsing the forward command string, which is retained as the
fallback for findings that do not classify. When `-RollbackPath` is supplied and any
state was captured, the generated rollback script restores captured state in reverse
order rather than replaying derived commands.

**Verification after apply.** Earlier releases reported a remediation as successful
whenever its command did not throw. The engine now reads the setting back through the
remediation library's verification scriptblock and reports three distinct outcomes:
verified, did not take effect (for example, a Group Policy is overriding the local
setting), or not independently verifiable. Counts appear in the run summary.

**Impact-tiered confirmation.** Declared impact profiles drive additional
confirmation on top of the existing typed gate; tiers only ever add requirements:

| Tier | Impact profiles | Additional requirement |
|---|---|---|
| 1 Standard | None, RestartService | The existing `YES` confirmation only |
| 2 Elevated | RequireReboot, BreakSessions | Typed `ACKNOWLEDGE` naming the disruption |
| 3 Critical | BreakNetwork, BreakBoot | Typed `PREREQUISITES MET` plus `I ACCEPT THE RISK` |

An unrecognized impact profile maps to Tier 3, so an unclassified risk is treated as
the most dangerous rather than the least.

The pre-v6.4 flow is preserved end to end when the v6.4 components are unavailable:

```mermaid
graph TB
    FINDINGS["Findings selected for remediation<br/>(status filters, -RemediationFile,<br/>-RemediationBundle)"]

    BUNDLE{"-RemediationBundle?"}
    RESOLVE["Resolve-BundleName<br/>v6.4 name or deprecated v6.1 alias"]
    TOPICS["Get-ResolvedBundleTopics<br/>select findings by classified topic"]

    CLASSIFY["Get-RemediationTopic<br/>classify finding to a canonical topic"]
    PLAN["New-RemediationPlan<br/>order lowest-impact first<br/>aggregate max impact"]

    TIER{"Confirmation tier<br/>from declared impact"}
    T1["Tier 1 -- Standard<br/>typed YES"]
    T2["Tier 2 -- Elevated<br/>YES + typed ACKNOWLEDGE"]
    T3["Tier 3 -- Critical<br/>YES + PREREQUISITES MET<br/>+ I ACCEPT THE RISK"]

    CAPTURE["Invoke-RollbackCapture<br/>CAPTURE PRE-CHANGE STATE<br/>registry / service / secedit /<br/>auditpol / MpPreference / feature"]
    APPLY["Apply canonical remediation"]
    VERIFY["Test-RemediationApplied<br/>read the setting back"]

    VOK["Verified"]
    VNO["Did not take effect<br/>(policy override)"]
    VUN["Not independently verifiable"]

    ROLLBACK["New-RollbackScript<br/>standalone LIFO restore script<br/>typed ROLLBACK confirmation"]
    SUMMARY["Remediation summary<br/>applied / failed / skipped<br/>+ verification counts"]

    FINDINGS --> BUNDLE
    BUNDLE -->|yes| RESOLVE --> TOPICS --> CLASSIFY
    BUNDLE -->|no| CLASSIFY
    CLASSIFY --> PLAN --> TIER
    TIER --> T1 & T2 & T3
    T1 & T2 & T3 --> CAPTURE
    CAPTURE --> APPLY --> VERIFY
    VERIFY --> VOK & VNO & VUN
    VOK & VNO & VUN --> SUMMARY
    CAPTURE -.->|-RollbackPath| ROLLBACK

    style CAPTURE fill:#b71c1c,color:#fff
    style VERIFY fill:#1f4e79,color:#fff
    style ROLLBACK fill:#2e7d32,color:#fff
```

---

## Report Generation Pipeline

The report generator produces all output formats from a single normalized result set:

```mermaid
graph TB
    RESULTS["Aggregated results<br/>+ compliance scores<br/>+ execution info"]
    HOSTDIR["Resolve output directory<br/>reports/&lt;hostname&gt;/<br/>(hostname sanitised for filesystem)"]

    SPLITONLY{"-SplitOnly?"}
    COMPOSITE["ConvertTo-HTMLReport<br/>composite report"]
    DISPATCH{"-OutputFormat"}
    JSONOUT["Export-JSONResults"]
    CSVOUT["Export-CSVResults"]
    XMLOUT["Export-XMLResults<br/>+ XSL stylesheet"]
    CONSOLEOUT["Console table"]

    SPLITSW{"-SplitReports<br/>or -SplitOnly?"}
    SPLIT["Export-FrameworkReports<br/>one tailored report per framework<br/>native grouping and scoring"]
    SPLITFMT["Format-aware companions<br/>CSV / JSON / XML per framework"]

    ASSW{"-AttackSurfaceReport?"}
    ASBUILD["New-AttackSurface<br/>10 exposure domains"]
    ASRENDER["Export-AttackSurfaceReport"]

    OUT1["reports/&lt;host&gt;/<br/>Windows-Security-Audit-&lt;host&gt;-&lt;date&gt;.html|json|csv|xml"]
    OUT2["reports/&lt;host&gt;/<br/>Attack-Surface-Report-&lt;host&gt;-&lt;date&gt;.html"]
    OUT3["reports/&lt;host&gt;/by-framework/<br/>&lt;Module&gt;-Report-&lt;host&gt;-&lt;date&gt;.html|json|csv|xml"]

    RESULTS --> HOSTDIR --> SPLITONLY
    SPLITONLY -->|no| COMPOSITE --> OUT1
    SPLITONLY -->|yes| DISPATCH
    COMPOSITE --> DISPATCH
    DISPATCH -->|JSON| JSONOUT --> OUT1
    DISPATCH -->|CSV| CSVOUT --> OUT1
    DISPATCH -->|XML| XMLOUT --> OUT1
    DISPATCH -->|Console| CONSOLEOUT

    HOSTDIR --> SPLITSW
    SPLITSW -->|yes| SPLIT --> SPLITFMT --> OUT3
    HOSTDIR --> ASSW
    ASSW -->|yes| ASBUILD --> ASRENDER --> OUT2

    style HOSTDIR fill:#1f4e79,color:#fff
    style OUT1 fill:#7b1fa2,color:#fff
    style OUT2 fill:#7b1fa2,color:#fff
    style OUT3 fill:#7b1fa2,color:#fff
```

### HTML Report Internal Structure

The HTML report is a single self-contained file with embedded JavaScript:

```mermaid
graph LR
    subgraph Composite["Composite report"]
        C1[Header + theme toggle] --> C2["Host info cards<br/>Computer Name, OS,<br/>IP Addresses, Scan Date"]
        C2 --> C3[Table of contents] --> C4["Result Distribution<br/>+ severity cards"]
        C4 --> C5[Module Compliance] --> C6["Overall Compliance<br/>weighted / rating /<br/>simple / severity-adjusted"]
        C6 --> C7["Module Summary<br/>(At-a-Glance) tiles"] --> C8[Top Priority Findings]
        C8 --> C9[Search &amp; export controls] --> C10[Per-module findings tables]
    end

    subgraph Split["Per-framework report"]
        S1[Header + theme toggle] --> S2["Host info cards<br/>+ Module"]
        S2 --> S3["Executive Summary<br/>donut + result cards<br/>(colour-edged)"]
        S3 --> S4["Overall Compliance<br/>+ Overall Rating"] --> S5[Top Priority Findings]
        S5 --> S6[Table of contents] --> S7["Regulatory &amp; Framework Context<br/>framework-native panels"]
        S7 --> S8["Findings grouped by<br/>framework-native area"] --> S9[Remediation Index]
    end

    subgraph AS["Attack-surface report"]
        A1[Header + theme toggle] --> A2[Host info cards] --> A3[Table of contents]
        A3 --> A4["Executive Summary<br/>radial gauge + rating scale<br/>+ finding mix + domain bars"]
        A4 --> A5[Cross-domain highlights] --> A6["Exposure domains<br/>collapsible, ranked"]
    end

    SPINE["Shared spine<br/>collapsible sections, light/dark toggle,<br/>global search include/exclude,<br/>per-column filters, resizable columns,<br/>row selection, export modal,<br/>print stylesheet"]

    SPINE -.-> Composite
    SPINE -.-> Split
    SPINE -.-> AS

    style SPINE fill:#1f4e79,color:#fff
```

---

## Standalone Execution Path

Each module file can run independently -- useful for unit testing, CI/CD pipelines, or quick spot-checks:

```mermaid
sequenceDiagram
    participant User
    participant Module as module-cis.ps1
    participant Lib as Shared Library
    participant OS as Windows OS

    User->>Module: .\module-cis.ps1
    
    alt Shared library available
        Module->>Lib: dot-source detection
        Lib->>Module: Function exports
    else Shared library not loaded
        Module->>Module: Define inline fallbacks<br/>(Get-RegValue, Add-Result)
    end
    
    Module->>Module: Module-scope initialisation
    Note over Module: Create $results = @()
    
    loop For each check section
        Module->>Lib: Helper call (or inline fallback)
        Lib->>OS: Direct query
        OS->>Lib: System state
        Lib->>Module: Result
        Module->>Module: Add-Result to $results
    end
    
    Module->>User: return $results
    Note over User: Pipe to Where-Object,<br/>Group-Object, Format-Table,<br/>Export-Csv, etc.
```

**Standalone use cases:**
```powershell
# Get only failures
.\module-cis.ps1 | Where-Object { $_.Status -eq 'Fail' }

# Severity breakdown
.\module-stig.ps1 | Group-Object Severity | Format-Table

# Export single module
.\module-nist.ps1 | Export-Csv .\nist-quick.csv -NoTypeInformation

# Compare two modules' coverage of same control
$cis = .\module-cis.ps1 | Where-Object { $_.Message -like '*BitLocker*' }
$nist = .\module-nist.ps1 | Where-Object { $_.Message -like '*BitLocker*' }
Compare-Object $cis $nist -Property Message
```

---

## Extension Points

The framework provides clear extension points for adding new modules, frameworks, or capabilities:

### Adding a New Compliance Module

1. Create `modules/module-<name>.ps1`
2. Follow the canonical module structure (header, param, Module-scope initialisation, checks, summary, return)
3. Use shared library helpers wherever possible
4. Place all checks in try/catch blocks; emit Error results on exceptions
5. Populate CrossReferences hashtable to map to equivalent controls in other frameworks
6. Update `Show-DetailedHelp` framework table

The orchestrator's `Get-AvailableModules` automatically discovers any `module-*.ps1` file.

### Adding a New Helper Function

1. Add function to `shared_components/audit-common.ps1`
2. Include comment-based help with .SYNOPSIS, .DESCRIPTION, .PARAMETER, .OUTPUTS
3. Add function name to the `HelperFunctions` array in `Get-AuditCommonInfo`
4. If cache-aware, accept `-Cache $null` parameter and check `$Cache.<keyname>` before querying

### Adding a New Output Format

1. Add format value to the `-OutputFormat` ValidateSet in the orchestrator
2. Add a case to the dispatch in `Export-Results`
3. Implement the format conversion function (e.g., `ConvertTo-CustomXml`)
4. Update help in `Show-DetailedHelp` Output Formats section

### Adding a New Remediation Topic

Topics are the unit of remediation knowledge; bundles are built from them. Add the
topic first, then reference it from a bundle.

1. Add the topic to `$script:CanonicalTopics` in `shared_components/canonical-remediations.ps1`
   with its canonical command, rationale, value-independence flag, and match patterns.
   Source the command from remediation text already present in the module tree rather
   than inventing a new form; where existing variants disagree, choose the stricter
   form and record the choice in the rationale.
2. Test the classifier against at least three realistic phrasings of the finding,
   including compressed forms (for example `ScriptBlockLogging` written as one word).
   Patterns written against a single phrasing are the most common source of
   classification misses.
3. Add the matching entry to `$script:RemediationEntries` in
   `shared_components/remediation-library.ps1`: impact profile, reboot flag,
   rollback-capture specification, prerequisites, and a guarded read-only `Verify`
   scriptblock that returns `$true`, `$false`, or `$null` (unverifiable) and never
   throws. Do not restate the apply command; it is resolved from the canonical table
   at load time.
4. Confirm the capture types used are handled by `Invoke-RollbackCapture` in
   `shared_components/rollback-generator.ps1`; add a handler if not.
5. Extend `tests/canonical-remediations.Tests.ps1` and `tests/remediation-library.Tests.ps1`.
   The coverage tests assert that every topic has a library entry, that every entry is
   bundled, and that no entry is orphaned, so an incomplete addition fails the suite.
6. Document in the CHANGELOG.

### Adding a New Remediation Bundle

1. Add the bundle to `$script:RemediationBundles` in
   `shared_components/remediation-bundles.ps1` with a description and its member topic
   ids. Aggregate impact and confirmation tier are derived automatically from the
   library, so no tier is declared by hand.
2. Add the bundle name to the `-RemediationBundle` `ValidateSet` in the orchestrator.
3. If the bundle replaces an earlier name, add the old name to
   `$script:V61BundleAliases` rather than removing it, so existing command lines keep
   working and the operator receives a deprecation notice.
4. Document in the Usage Guide bundle table and in the CHANGELOG.

### Adding a New Attack-Surface Domain

1. Append the domain to `$script:AS_Domains` in `shared_components/attack-surface.ps1`
   with its keywords and description.
2. Add its index to `$script:AS_DomainPriority`, positioned by specificity: more
   specific domains must precede broader ones so the single-primary resolution picks
   the intended domain. The priority array must remain a permutation of all domain
   indices; the test suite asserts this.
3. Prefer whole-word keywords. Resolution is word-boundary matched against the
   category and then the message, never the details text, which is where
   host-specific noise lives.

---

## Design Decisions and Trade-offs

| Decision | Rationale | Trade-off |
|----------|-----------|-----------|
| **Pure stdlib, zero external deps** | Eliminates supply-chain risk, runs on air-gapped systems, no admin needed to install | Cannot use modern modules like `PSReadLine` enhancements, custom JSON parsers |
| **Standalone module execution** | Modules are testable in isolation; CI/CD can target specific frameworks | Helper functions duplicated as inline fallbacks; some code redundancy |
| **9-field result schema** | Predictable shape across all 16 modules; trivial export to any format | Schema migration (adding fields) requires touching 16 modules |
| **Shared cache (mutable hashtable)** | Massive performance gain for redundant queries | Modules must treat cache as read-only; no enforcement at language level |
| **Parallel via RunspacePool, not jobs** | RunspacePool is faster, lower overhead, better suited to short-lived workers | More complex error handling than `Start-Job` |
| **Audit-only by default** | Safe to run on production; can't accidentally cause damage | Users must opt in to remediation explicitly |
| **CrossReferences hashtable, not class** | Hashtable serializes cleanly to JSON/CSV/XML | No type safety; typos go undetected at parse time |
| **Color-coded console + file dual output** | Operator gets immediate visual feedback; SOC has file for archival | Console output requires terminal capable of color (PS host or modern Windows Terminal) |
| **NIST category consolidation 230→20** | Reports become readable; less category clutter | Loses per-control category granularity (precise IDs preserved in CrossReferences) |
| **Auto-create log file when no -LogFile** | "Just works" for new users; logs always captured | Adds disk write the user may not expect; mitigated by predictable path |

---

## Implementation Statistics

| Component | Lines | Functions | Notes |
|-----------|-------|-----------|-------|
| `Windows-Security-Audit.ps1` | 2,987 | 42 | Orchestrator: module dispatch, report generation, remediation engine |
| `shared_components/attack-surface.ps1` | 498 | 5 | Attack-surface exposure assessment and report |
| `shared_components/audit-common.ps1` | 2,027 | 39 | Foundation library: logging, caching, registry/service/policy access, cross-cutting helpers |
| `shared_components/audit-pipeline.ps1` | 370 | 5 | Composed post-execution pipeline with per-phase timing |
| `shared_components/canonical-remediations.ps1` | 313 | 6 | Canonical remediation topic table and finding classifier |
| `shared_components/host-facts.ps1` | 326 | 3 | HostFacts registry: 40 derived facts plus raw object retention |
| `shared_components/profiles.ps1` | 118 | 4 | Role-based audit profiles |
| `shared_components/remediation-bundles.ps1` | 261 | 9 | Named remediation bundles and confirmation tiers |
| `shared_components/remediation-library.ps1` | 346 | 7 | Per-topic apply, verify, impact, and rollback specification |
| `shared_components/report-templates.ps1` | 1,114 | 45 | Per-framework split-report renderers and the shared report spine |
| `shared_components/rollback-generator.ps1` | 402 | 5 | Pre-change state capture and rollback script generation |
| `shared_components/shared-assessments.ps1` | 233 | 6 | One-shot host-wide collections shared across modules |
| `modules/module-acsc.ps1` | 1,480 | 6 | 169 checks |
| `modules/module-cis.ps1` | 2,851 | 7 | 271 checks |
| `modules/module-cisa.ps1` | 2,863 | 6 | 291 checks |
| `modules/module-cmmc.ps1` | 1,537 | 6 | 150 checks |
| `modules/module-core.ps1` | 2,602 | 8 | 242 checks |
| `modules/module-enisa.ps1` | 1,983 | 6 | 251 checks |
| `modules/module-gdpr.ps1` | 1,750 | 6 | 182 checks |
| `modules/module-hipaa.ps1` | 2,240 | 6 | 241 checks |
| `modules/module-iso27001.ps1` | 2,578 | 6 | 285 checks |
| `modules/module-ms-defenderatp.ps1` | 1,797 | 6 | 154 checks |
| `modules/module-ms.ps1` | 3,891 | 6 | 385 checks |
| `modules/module-nist.ps1` | 5,348 | 10 | 526 checks |
| `modules/module-nsa.ps1` | 2,306 | 6 | 224 checks |
| `modules/module-pcidss.ps1` | 2,654 | 6 | 287 checks |
| `modules/module-soc2.ps1` | 1,563 | 6 | 161 checks |
| `modules/module-stig.ps1` | 2,411 | 6 | 234 checks |
| `tests/` (15 Pester files) | 2,763 | - | Component, schema, and integration contracts |

**Totals:** 28 PowerShell files excluding tests | 49,150 lines | 4,065 defined checks across 16 compliance modules.

The number of checks *executed* on a given host is lower and host-dependent: many
are conditional on installed roles, features, and privilege level. These figures are
regenerated from source; `tasks/sync_function.md` carries the per-file manifest.