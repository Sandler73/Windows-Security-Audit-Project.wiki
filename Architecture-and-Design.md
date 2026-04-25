# Architecture and Design

This document describes the internal architecture, design rationale, and runtime behavior of the Windows Security Audit Project framework. It complements the user-facing [Usage Guide](Usage-Guide) and [Module Documentation](Module-Documentation) by providing the detailed mental model needed to extend, debug, or integrate with the framework.

**Version:** 6.1.2
**Audience:** Contributors, security engineers integrating the framework, anyone tracing execution behavior

---

## Table of Contents

1. [Design Goals](#design-goals)
2. [High-Level Architecture](#high-level-architecture)
3. [Component Diagram](#component-diagram)
4. [Audit Execution Lifecycle](#audit-execution-lifecycle)
5. [Module Internal Structure](#module-internal-structure)
6. [Shared Data Cache Topology](#shared-data-cache-topology)
7. [Result Object Schema](#result-object-schema)
8. [Parallel Execution Model](#parallel-execution-model)
9. [Cross-Cutting v6.1 Capabilities](#cross-cutting-v61-capabilities)
10. [Logging Subsystem](#logging-subsystem)
11. [Remediation Subsystem](#remediation-subsystem)
12. [Report Generation Pipeline](#report-generation-pipeline)
13. [Standalone Execution Path](#standalone-execution-path)
14. [Extension Points](#extension-points)
15. [Design Decisions and Trade-offs](#design-decisions-and-trade-offs)

---

## Design Goals

The framework was designed around six explicit goals:

| Goal | Implementation |
|------|----------------|
| **Zero external dependencies** | Pure PowerShell stdlib; no npm, pip, NuGet, or external HTTP calls at runtime |
| **Standalone module execution** | Each module file is fully self-contained — runnable directly without the orchestrator |
| **Multi-framework correlation** | Every check carries a `CrossReferences` hashtable mapping it to equivalent controls in other frameworks |
| **Performance at scale** | Shared data cache eliminates redundant queries; optional parallel RunspacePool execution |
| **Safe-by-default remediation** | Audit-only by default; all remediation modes require explicit opt-in switches; auto-remediation requires `YES` confirmation |
| **Operator-friendly output** | Severity-classified results, color-coded console, interactive HTML, multi-format exports for diverse pipelines |

---

## High-Level Architecture

The framework consists of three architectural layers:

```mermaid
graph TB
    subgraph "Presentation Layer"
        CLI[Command-Line Interface]
        HTML[Interactive HTML Report]
        EXPORTS["Multi-Format Exports<br/>(JSON, CSV, XML, Console, .pol)"]
        LOGS[Logs<br/>Console + File]
    end

    subgraph "Orchestration Layer"
        ORCH[Windows-Security-Audit.ps1<br/>Main Orchestrator<br/>~2,400 lines]
        REPORT[Report Generator]
        REMED[Remediation Engine]
        VAL[Result Validator]
    end

    subgraph "Module Layer"
        M1[acsc 170 checks]
        M2[cis 260 checks]
        M3[cisa 289 checks]
        M4[cmmc 145 checks]
        M5[core 243 checks]
        M6[enisa 248 checks]
        M7[gdpr 183 checks]
        M8[hipaa 237 checks]
        M9[iso27001 286 checks]
        M10[ms 367 checks]
        M11[ms-defenderatp 155 checks]
        M12[nist 520 checks]
        M13[nsa 225 checks]
        M14[pcidss 279 checks]
        M15[soc2 162 checks]
        M16[stig 225 checks]
    end

    subgraph "Foundation Layer"
        SHARED[shared_components/audit-common.ps1<br/>39 helper functions<br/>~1,800 lines]
        CACHE[(Shared Data Cache)]
    end

    subgraph "Windows OS Surface"
        REG[(Registry)]
        SVC[(Services)]
        AUDITPOL[(Audit Policy)]
        SECPOL[(Security Policy)]
        CIM[(WMI/CIM)]
        FW[(Firewall)]
        PS[(PowerShell)]
    end

    CLI --> ORCH
    ORCH --> M1 & M2 & M3 & M4 & M5 & M6 & M7 & M8
    ORCH --> M9 & M10 & M11 & M12 & M13 & M14 & M15 & M16
    M1 & M2 & M3 & M4 & M5 & M6 & M7 & M8 -.-> SHARED
    M9 & M10 & M11 & M12 & M13 & M14 & M15 & M16 -.-> SHARED
    SHARED --> CACHE
    SHARED --> REG & SVC & AUDITPOL & SECPOL & CIM & FW & PS
    ORCH --> VAL --> REPORT
    REPORT --> HTML & EXPORTS
    ORCH --> REMED
    ORCH --> LOGS

    style ORCH fill:#1f4e79,color:#fff
    style SHARED fill:#1f4e79,color:#fff
    style CACHE fill:#2e7d32,color:#fff
    style HTML fill:#7b1fa2,color:#fff
```

---

## Component Diagram

Each component's responsibilities and dependencies:

```mermaid
graph LR
    subgraph Orchestrator["Windows-Security-Audit.ps1"]
        PARAM[Parameter Block<br/>25 params + RemainingArgs]
        HELP[Show-DetailedHelp<br/>10-section help]
        START[Start-SecurityAudit<br/>Main entry]
        DISCOVER[Get-AvailableModules<br/>Module discovery]
        INVOKE[Invoke-SecurityModule<br/>Per-module execution]
        EXPORT[Export-Results<br/>Format dispatch]
        BAN[Show-Banner<br/>Visual identity]
    end

    subgraph SharedLib["shared_components/audit-common.ps1"]
        LOG[Logging<br/>Initialize-AuditLogging<br/>Write-AuditLog]
        OS[OS Info<br/>Get-OSInfo]
        REG[Registry<br/>Get-CachedRegistryValue<br/>Test-RegistryValue]
        SVC[Services<br/>Get-CachedService<br/>Test-ServiceEnabled<br/>Test-ServiceRunning]
        POL[Policies<br/>Get-CachedAuditPolicy<br/>Get-SecurityPolicyValue<br/>Get-CachedPasswordPolicy]
        FW[Firewall<br/>Get-CachedFirewallStatus]
        USR[Users<br/>Get-CachedLocalUsers<br/>Get-LocalAdministrators]
        NET[Network<br/>Get-ListeningPorts<br/>Get-SystemIPAddresses]
        SEC[Security State<br/>Get-DefenderStatus<br/>Test-CredentialGuardEnabled<br/>Test-SecureBootEnabled<br/>Get-BitLockerStatus]
        SW[Software<br/>Get-InstalledSoftware<br/>Test-WindowsFeatureEnabled]
        UTIL[Utilities<br/>ConvertTo-SafeInt<br/>New-CheckId<br/>New-AuditResult]
        V61[v6.1 Cross-Cutting<br/>ConvertTo-RegistryRollback<br/>ConvertTo-ServiceRollback<br/>Get-RemediationImpact<br/>Get-RiskPriorityScore<br/>Find-CompensatingControls<br/>Find-CrossFrameworkCorrelations<br/>Compare-ToBaseline<br/>Export-RegistryPolicyFile<br/>Test-InternetFacingHost<br/>Test-DomainControllerHost]
    end

    subgraph ModuleLayer["Module Layer (16 files)"]
        MODHEAD[Module Header<br/>Synopsis/Description/Notes]
        MODINIT[Initialize-Module<br/>Define Add-Result, Get-RegValue]
        MODCHECKS[Check Sections<br/>Try/Catch blocks<br/>Cross-references]
        MODSUM[Module Summary<br/>Statistics counters]
        MODRET[return $results]
    end

    PARAM --> HELP
    PARAM --> START
    START --> DISCOVER
    DISCOVER --> INVOKE
    INVOKE --> ModuleLayer
    ModuleLayer -.-> SharedLib
    INVOKE --> EXPORT
    START --> BAN

    MODHEAD --> MODINIT
    MODINIT --> MODCHECKS
    MODCHECKS --> MODSUM
    MODSUM --> MODRET

    style Orchestrator fill:#e3f2fd,stroke:#1976d2,color:#000
    style SharedLib fill:#f3e5f5,stroke:#7b1fa2,color:#000
    style ModuleLayer fill:#e8f5e9,stroke:#388e3c,color:#000
```

---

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
    HEAD[Module Header<br/>Comment-based help<br/>Version/Synopsis/Notes]
    
    PARAM[param block<br/>SharedData hashtable]
    
    INIT[Initialize-Module function<br/>Create local results array<br/>Define Add-Result helper<br/>Define Get-RegValue helper<br/>Set $moduleVersion]
    
    DISCOVER[Module banner output<br/>Write-Host module name + version]
    
    SECTION1[Check Section 1<br/>e.g., Account Policy]
    SECTION2[Check Section 2<br/>e.g., Audit Policy]
    SECTION3[Check Section 3<br/>e.g., User Rights]
    SECTIONN[Check Section N]
    
    V61SECTION[v6.1 Sections<br/>e.g., KEV catalog<br/>Zero Trust Maturity<br/>Customized Approach]
    
    SUMMARY[Module Summary<br/>Pass/Fail/Warning/Info/Error counts<br/>Compliance percentage<br/>Severity breakdown]
    
    RETURN[return $results]

    HEAD --> PARAM
    PARAM --> INIT
    INIT --> DISCOVER
    DISCOVER --> SECTION1
    SECTION1 --> SECTION2
    SECTION2 --> SECTION3
    SECTION3 --> SECTIONN
    SECTIONN --> V61SECTION
    V61SECTION --> SUMMARY
    SUMMARY --> RETURN

    SECTION1 -.-> CHECK1[Individual Check<br/>try/catch block<br/>Add-Result with severity<br/>CrossReferences hashtable]
    SECTION2 -.-> CHECK2[Individual Check]
    
    style HEAD fill:#fff3e0,color:#000
    style INIT fill:#e8f5e9,color:#000
    style RETURN fill:#fce4ec,color:#000
    style CHECK1 fill:#e3f2fd,color:#000
    style CHECK2 fill:#e3f2fd,color:#000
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
    subgraph "Cache Initialization (5-7s typical)"
        WARMUP[Invoke-CacheWarmUp]
        WARMUP --> Q1[Get-Service all]
        WARMUP --> Q2[auditpol /get /category:*]
        WARMUP --> Q3[secedit /export]
        WARMUP --> Q4[net accounts]
        WARMUP --> Q5[Get-LocalUser]
        WARMUP --> Q6[Get-HotFix]
        WARMUP --> Q7[Get-NetIPConfiguration]
        WARMUP --> Q8[12x Registry paths]
    end

    subgraph "SharedDataCache Hashtable"
        ROOT[("$Cache root")]
        ROOT --> SVCS[Services<br/>278 entries typical]
        ROOT --> AP[AuditPolicy<br/>String array]
        ROOT --> SP[SecurityPolicy<br/>secedit INI]
        ROOT --> PP[PasswordPolicy<br/>Hashtable]
        ROOT --> LU[LocalUsers<br/>5 entries typical]
        ROOT --> HF[Hotfixes<br/>5 entries typical]
        ROOT --> NC[NetworkConfig<br/>2 entries typical]
        ROOT --> RC[RegistryCache<br/>7-12 path entries]
        ROOT --> OSI[OSInfo<br/>v6.1.2: cached]
        ROOT --> BL[BitLocker<br/>v6.1.2: per-drive cache]
        ROOT --> DEF[DefenderStatus<br/>Cached on first call]
        ROOT --> CG[CredentialGuard]
        ROOT --> SB[SecureBoot]
        ROOT --> FW[FirewallStatus]
    end

    subgraph "Module Consumption (zero-cost lookups)"
        M1[Module 1<br/>e.g., CIS]
        M2[Module 2<br/>e.g., NIST]
        M3[Module N<br/>...]
        M1 -.-> ROOT
        M2 -.-> ROOT
        M3 -.-> ROOT
    end

    style WARMUP fill:#fff3e0,color:#000
    style ROOT fill:#1f4e79,color:#fff
```

### Cache Hit Performance

| Query Type | Without Cache | With Cache | Speedup |
|-----------|---------------|------------|---------|
| Service status query | ~50ms | ~0.1ms | 500x |
| Audit policy subcategory | ~150ms | ~1ms | 150x |
| Registry value | ~5ms | ~0.05ms | 100x |
| Password policy field | ~40ms | ~0.1ms | 400x |
| Full audit (3,994 checks) | ~250s estimated | ~75s typical | ~3.3x overall |

---

## Result Object Schema

Every check produces a 9-field PSCustomObject. All 3,994 checks across 16 modules conform to this schema:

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
- Modules **cannot** mutate shared state — they return their own results array
- Aggregation happens in the main thread after `EndInvoke` on all jobs
- Worker count is automatically clamped: `min($Workers, $modulesToRun.Count, 16)`
- If parallel execution fails, automatic fallback to sequential mode preserves run completion

---

## Cross-Cutting v6.1 Capabilities

The seven v6.1 cross-cutting features are implemented as orchestrator-level enrichments that augment results post-collection:

```mermaid
flowchart TB
    RAW[Raw Module Results<br/>3,994 checks]
    
    BASE{-Baseline<br/>provided?}
    BASEDIFF[Compare-ToBaseline<br/>Tag each result with<br/>BaselineDelta]
    
    PRIORITY{-ShowRiskPriority?}
    PRSCORE[Get-RiskPriorityScore<br/>Compute 1-100 score<br/>per result]
    
    CORR{-ShowCorrelations?}
    CORRGRP[Find-CrossFrameworkCorrelations<br/>Group by underlying control]
    
    COMP{-ShowCompensatingControls?}
    COMPDET[Find-CompensatingControls<br/>Match Fail to passing related]
    
    GPO{-ExportGPO<br/>provided?}
    GPOGEN[Export-RegistryPolicyFile<br/>Generate .pol from<br/>registry remediations]
    
    BUNDLE{-RemediationBundle<br/>provided?}
    BUNDLEFILTER[Filter results by<br/>bundle definition]
    
    ROLLBACK{-RollbackPath<br/>provided?}
    ROLLGEN[ConvertTo-RegistryRollback<br/>ConvertTo-ServiceRollback<br/>Generate inverse script]
    
    IMPACT{Auto-remediation?}
    IMPACTSUM[Get-RemediationImpact<br/>Pre-confirmation summary]
    
    ENRICHED[Enriched Results]
    
    RAW --> BASE
    BASE -->|yes| BASEDIFF --> PRIORITY
    BASE -->|no| PRIORITY
    
    PRIORITY -->|yes| PRSCORE --> CORR
    PRIORITY -->|no| CORR
    
    CORR -->|yes| CORRGRP --> COMP
    CORR -->|no| COMP
    
    COMP -->|yes| COMPDET --> ENRICHED
    COMP -->|no| ENRICHED
    
    ENRICHED --> GPO
    GPO -->|yes| GPOGEN
    
    ENRICHED --> BUNDLE
    BUNDLE -->|yes| BUNDLEFILTER
    
    ENRICHED --> ROLLBACK
    ROLLBACK -->|yes| ROLLGEN
    
    ENRICHED --> IMPACT
    IMPACT -->|yes| IMPACTSUM

    style RAW fill:#fff3e0,color:#000
    style ENRICHED fill:#c8e6c9,color:#000
```

---

## Logging Subsystem

The v6.1.2 logging architecture provides dual-target output (console + file) with auto-creation, color coding, and level filtering:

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

The remediation engine balances safety and automation through layered guards:

```mermaid
graph TB
    AUDIT[Audit Complete<br/>3,994 results]
    
    REMEDFLAG{Any remediation<br/>switch set?}
    EXIT([Exit cleanly])
    
    FILTER[Filter results by<br/>RemediateIssues_Fail/Warning/Info]
    
    BUNDLE{-RemediationBundle?}
    BUNDLECOLLECT[Collect remediations<br/>matching bundle definition]
    
    PARSE[Parse Remediation<br/>strings into commands]
    
    IMPACTANALYSIS[Get-RemediationImpact<br/>Classify each remediation]
    
    SHOWIMPACT[Display impact summary<br/>reboot/logoff/service/<br/>network/destructive counts]
    
    AUTO{-AutoRemediate?}
    
    CONFIRM[Type YES to proceed<br/>prompt]
    CONFIRMED{User typed YES?}
    
    INTERACTIVE[Per-item interactive<br/>Y/N/A/S/Q prompt]
    
    ROLLBACK{-RollbackPath?}
    GENROLL[ConvertTo-*Rollback<br/>Capture pre-state]
    
    APPLY[Execute remediation<br/>Set-ItemProperty<br/>Set-Service<br/>auditpol]
    
    LOG[Write-AuditLog<br/>per remediation]
    
    GPOEXPORT{-ExportGPO?}
    GPOGEN[Export-RegistryPolicyFile<br/>Build .pol binary]
    
    COMPLETE([Remediation complete])
    
    AUDIT --> REMEDFLAG
    REMEDFLAG -->|no| EXIT
    REMEDFLAG -->|yes| FILTER
    FILTER --> BUNDLE
    BUNDLE -->|yes| BUNDLECOLLECT
    BUNDLE -->|no| PARSE
    BUNDLECOLLECT --> PARSE
    PARSE --> IMPACTANALYSIS
    IMPACTANALYSIS --> SHOWIMPACT
    SHOWIMPACT --> AUTO
    AUTO -->|yes| CONFIRM
    AUTO -->|no| INTERACTIVE
    CONFIRM --> CONFIRMED
    CONFIRMED -->|no| EXIT
    CONFIRMED -->|yes| ROLLBACK
    INTERACTIVE --> ROLLBACK
    ROLLBACK -->|yes| GENROLL
    ROLLBACK -->|no| APPLY
    GENROLL --> APPLY
    APPLY --> LOG
    LOG --> GPOEXPORT
    GPOEXPORT -->|yes| GPOGEN
    GPOEXPORT -->|no| COMPLETE
    GPOGEN --> COMPLETE

    style CONFIRM fill:#fff9c4,color:#000
    style APPLY fill:#ffcdd2,color:#000
    style EXIT fill:#c8e6c9,color:#000
    style COMPLETE fill:#c8e6c9,color:#000
```

---

## Report Generation Pipeline

The report generator produces all output formats from a single normalized result set:

```mermaid
graph TB
    RESULTS[Aggregated Results<br/>+ Compliance Scores<br/>+ Execution Info]
    
    DISPATCH{OutputFormat}
    
    HTML[Build HTML]
    HTMLINJECT[Inject JSON data<br/>Embedded charts<br/>Filter UI<br/>Export modal]
    HTMLOUT[Write .html file]
    
    JSON[Build JSON tree]
    JSONOUT[ConvertTo-Json -Depth 10]
    
    CSV[Flatten to rows]
    CSVOUT[Export-Csv]
    
    XML[Build XML tree]
    XSL[Inject XSL stylesheet]
    XMLOUT[Save with XSL ref]
    
    CONSOLE[Format-Table]
    CONSOLEOUT[Write-Host]
    
    ALL{Format=All?}
    
    JSONCOMPANION[Always emit JSON<br/>companion alongside HTML]
    
    PRESENT[present_files<br/>final paths to user]
    
    RESULTS --> DISPATCH
    DISPATCH -->|HTML| HTML
    DISPATCH -->|JSON| JSON
    DISPATCH -->|CSV| CSV
    DISPATCH -->|XML| XML
    DISPATCH -->|Console| CONSOLE
    DISPATCH -->|All| ALL
    
    HTML --> HTMLINJECT --> HTMLOUT
    JSON --> JSONOUT
    CSV --> CSVOUT
    XML --> XSL --> XMLOUT
    CONSOLE --> CONSOLEOUT
    
    ALL --> HTML & JSON & CSV & XML
    
    HTMLOUT --> JSONCOMPANION
    JSONCOMPANION --> JSONOUT
    
    HTMLOUT --> PRESENT
    JSONOUT --> PRESENT
    CSVOUT --> PRESENT
    XMLOUT --> PRESENT

    style RESULTS fill:#fff3e0,color:#000
    style PRESENT fill:#c8e6c9,color:#000
```

### HTML Report Internal Structure

The HTML report is a single self-contained file with embedded JavaScript:

```mermaid
graph LR
    HTML[HTML Document]
    HEAD[<head><br/>CSS theming<br/>Chart.js inline<br/>Embedded fonts]
    BODY[<body>]
    BANNER[Banner<br/>Theme toggle<br/>Version]
    SUMMARY[Executive Summary<br/>Status distribution chart<br/>Module compliance chart<br/>Severity distribution chart]
    FILTERS[Filter Bar<br/>Module/Status/Severity/Search]
    TABLE[Results Table<br/>Sortable columns<br/>Per-row checkboxes<br/>Expand/collapse for details]
    EXPORT[Export Modal<br/>6 format options<br/>Selected vs All]
    DATA[Embedded JSON<br/>Full result set]
    
    HTML --> HEAD
    HTML --> BODY
    BODY --> BANNER
    BODY --> SUMMARY
    BODY --> FILTERS
    BODY --> TABLE
    BODY --> EXPORT
    BODY --> DATA

    style HTML fill:#f3e5f5,color:#000
    style DATA fill:#bbdefb,color:#000
```

---

## Standalone Execution Path

Each module file can run independently — useful for unit testing, CI/CD pipelines, or quick spot-checks:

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
    
    Module->>Module: Initialize-Module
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
2. Follow the canonical module structure (header, param, Initialize-Module, checks, summary, return)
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

### Adding a New Remediation Bundle

1. Define bundle name in `Get-RemediationBundle` function in orchestrator
2. List qualifying check Categories or Messages that match bundle scope
3. Update help in `Show-DetailedHelp` REMEDIATION BUNDLES section
4. Document in CHANGELOG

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
| `Windows-Security-Audit.ps1` | ~2,400 | ~25 | Orchestrator + report generator + remediation engine |
| `shared_components/audit-common.ps1` | ~1,800 | 39 | Foundation library (29 v6.0 + 10 v6.1) |
| `modules/module-acsc.ps1` | ~1,420 | 1 | 170 checks |
| `modules/module-cis.ps1` | ~2,710 | 1 | 260 checks |
| `modules/module-cisa.ps1` | ~2,790 | 1 | 289 checks |
| `modules/module-cmmc.ps1` | ~1,420 | 1 | 145 checks |
| `modules/module-core.ps1` | ~2,545 | 1 | 243 checks |
| `modules/module-enisa.ps1` | ~1,875 | 1 | 248 checks |
| `modules/module-gdpr.ps1` | ~1,690 | 1 | 183 checks |
| `modules/module-hipaa.ps1` | ~2,125 | 1 | 237 checks |
| `modules/module-iso27001.ps1` | ~2,520 | 1 | 286 checks |
| `modules/module-ms-defenderatp.ps1` | ~1,740 | 1 | 155 checks |
| `modules/module-ms.ps1` | ~3,650 | 1 | 367 checks |
| `modules/module-nist.ps1` | ~5,220 | 1 | 520 checks |
| `modules/module-nsa.ps1` | ~2,250 | 1 | 225 checks |
| `modules/module-pcidss.ps1` | ~2,495 | 1 | 279 checks |
| `modules/module-soc2.ps1` | ~1,505 | 1 | 162 checks |
| `modules/module-stig.ps1` | ~2,265 | 1 | 225 checks |
| **Total** | **~38,000** | **~80** | **3,994 checks** |

---

**See also:**
- [Development Guide](Development-Guide) — coding standards, testing, contributing patterns
- [Module Documentation](Module-Documentation) — per-module details
- [Output Reference](Output-Reference) — complete schema documentation
- [Framework Reference](Framework-Reference) — compliance framework details
