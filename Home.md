<p align="center">
  <img src="https://raw.githubusercontent.com/Sandler73/Windows-Security-Audit-Project/main/assets/header-wsap.png" 
       alt="Windows Security Audit Project" 
       width="50%" />
</p>

<p align="center">
<strong># Windows Security Audit Script - Wiki</strong>
</p>

Welcome to the documentation for the Windows Security Audit Script! This wiki provides everything you need to install, configure, use, and extend this security compliance auditing tool.

## 🚀 Quick Links

| Getting Started | Reference | Development |
|----------------|-----------|-------------|
| [Quick Start Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Quick-Start-Guide) | [Framework Reference](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Framework-Reference) | [Development Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Development-Guide) |
| [Usage Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide) | [Module Documentation](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Module-Documentation) | [Contributing](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CONTRIBUTING.md) |
| [Installation](#installation) | [Output Reference](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Output-Reference) | [Security Policy](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/SECURITY.md) |

---

## 📘 What Is This Tool?

The Windows Security Audit Script is an expansive PowerShell-based security compliance auditing tool that:

- ✅ Performs **3,994 automated security checks** across **16 compliance frameworks**
- ✅ Generates reports in **multiple formats** (HTML, JSON, CSV, XML, Console) plus 6 browser-based exports
- ✅ Provides **detailed remediation guidance** with PowerShell commands and severity ratings
- ✅ Operates **audit-only by default** — opt-in remediation modes (`-RemediateIssues_Fail`, `-AutoRemediate`, `-RemediationBundle`) require explicit user confirmation
- ✅ **Cross-framework correlation** — every check carries `CrossReferences` mapping it to equivalent controls in other frameworks
- ✅ **Zero external dependencies** — pure PowerShell stdlib; no npm, pip, NuGet, or external HTTP at runtime
- ✅ **Standalone module execution** — any module is fully runnable on its own
- ✅ **Cache-aware architecture** — shared data cache delivers ~3.3× audit speedup
- ✅ **Parallel execution** — RunspacePool-based parallel module execution (1-16 workers)
- ✅ **Open source** under MIT license

### Supported Frameworks

| Module | Framework | Checks |
|--------|-----------|--------|
| **acsc** | Australian Cyber Security Centre Essential Eight + ISM/PSPF | 170 |
| **cis** | CIS Controls v8 + IG2/IG3 + Cloud/Mobile/ICS-OT Companion Guides | 260 |
| **cisa** | CISA Best Practices, KEV catalog, Zero Trust Maturity, CPGs | 289 |
| **cmmc** | CMMC 2.0 L1/L2/L3 + DFARS 252.204-7012 + NIST 800-172 | 145 |
| **core** | Foundational Windows Security Baseline + Win11 modern features | 243 |
| **enisa** | ENISA + NIS2 Directive + Cyber Resilience Act + DORA | 248 |
| **gdpr** | GDPR Articles 5/15-21/28/32/35 + ePrivacy + Schrems II | 183 |
| **hipaa** | HIPAA Security Rule + 405(d) HICP + HITECH + 800-66 R2 | 237 |
| **iso27001** | ISO 27001:2022 + 27002/27017/27018 + 27701 | 286 |
| **ms** | Microsoft Security Baseline (Win11 24H2 / Server 2025) + Edge + M365 | 367 |
| **ms-defenderatp** | Microsoft Defender for Endpoint (ATP/EDR) | 155 |
| **nist** | NIST 800-53 R5 + CSF 2.0 + 800-171 R3 + 800-207 + 800-161 + FedRAMP | 520 |
| **nsa** | NSA Cybersecurity (CSI + AD hardening + Top 10 Mitigations) | 225 |
| **pcidss** | PCI DSS v4.0/v4.0.1 + PIN Security + 3DS Core + SSF | 279 |
| **soc2** | SOC 2 Trust Service Criteria + AICPA TSP Section 100 | 162 |
| **stig** | DISA STIGs + SRG cross-mapping + Microsoft Defender STIG | 225 |
| **TOTAL** | **16 frameworks** | **3,994** |

---

## 📖 Documentation Sections

### Getting Started

#### [Quick Start Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Quick-Start-Guide)
**Get running in under 5 minutes**

Perfect for first-time users. Covers:
- Prerequisites verification
- Installation (Git and manual)
- Running your first audit
- Understanding output
- Common first-run scenarios
- Next steps

#### [Installation](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Quick-Start-Guide#installation)
Detailed installation instructions including:
- System requirements
- PowerShell execution policy setup
- Downloading the script
- Verifying installation

---

### Using the Tool

#### [Usage Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide)
**Comprehensive usage instructions for all scenarios**

Learn how to:
- Use command-line parameters
- Select specific modules
- Configure output formats
- Implement common use cases (compliance validation, pre-deployment, continuous monitoring)
- Interpret results
- Follow remediation workflow
- Automate and schedule audits
- Integrate with other tools

**Featured Sections:**
- [Command-Line Parameters](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide#command-line-parameters)
- [Module Selection](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide#module-selection)
- [Output Configuration](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide#output-configuration)
- [Common Use Cases](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide#common-use-cases)
- [Remediation Workflow](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide#remediation-workflow)
- [Automation and Scheduling](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide#automation-and-scheduling)

#### [Output Reference](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Output-Reference)
**Understanding and using audit reports**

Detailed guide to:
- HTML reports (interactive, human-readable)
- JSON reports (machine-readable, automation-friendly)
- CSV reports (spreadsheet-compatible, tracking)
- Console output (real-time progress)
- Report locations and naming
- Parsing and integration examples
- Report retention best practices

---

### Framework Information

#### [Framework Reference](Framework-Reference)
**Detailed information about each security framework**

Comprehensive documentation on:
- **DISA STIG**: CAT I/II/III severity ratings, V-IDs, DoD requirements
- **NIST**: 800-53 control families, Cybersecurity Framework, 800-171
- **CIS**: Benchmark levels, scored recommendations, sections
- **NSA**: Cybersecurity Information Sheets, guidance documents
- **CISA**: Cybersecurity Performance Goals, KEV Catalog
- **Microsoft**: Security Baselines, Security Compliance Toolkit
- **Core**: Essential Windows security baseline

Each section includes:
- Framework overview and purpose
- Organization background
- Specific standards referenced
- Check categories and mappings
- Resources and official documentation
- Applicability guidance
- When to use each framework

#### [Module Documentation](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Module-Documentation)
**Deep dive into each security module**

For each of the 16 modules:
- Module overview and purpose
- Check categories and count
- Execution time expectations
- Key checks performed
- Control/requirement mappings
- Usage examples
- When to use the module
- Framework-specific details

**Plus:**
- Module comparison matrix
- Multi-module combination strategies
- Best practices for module selection

---

### Troubleshooting & Support

#### [Troubleshooting Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Troubleshooting-Guide)
**Solve common issues quickly**

Comprehensive troubleshooting for:
- **Execution Issues**: Script won't run, module not found, etc.
- **Permission Errors**: Access denied, admin privileges
- **Module Errors**: Individual module failures
- **Output Issues**: Reports not generating, format problems
- **Performance Problems**: Slow execution, hangs
- **Results Interpretation**: Understanding findings
- **Known Limitations**: What the tool can and cannot do

Each issue includes:
- Symptoms and causes
- Step-by-step solutions
- PowerShell commands to diagnose
- Prevention tips

#### [Frequently Asked Questions (FAQ)](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Frequently-Asked-Questions-(FAQ))
**Quick answers to common questions**

Organized by topic:
- **General Questions**: What is it, costs, safety
- **Installation and Setup**: Requirements, dependencies
- **Running the Script**: Execution, scheduling, remote systems
- **Understanding Results**: Status levels, CAT ratings, compliance
- **Remediation**: Fixing issues, safety, tracking progress
- **Integration**: SIEM, ticketing, CI/CD
- **Troubleshooting**: Quick solutions to common problems
- **Security and Privacy**: Data handling, report security
- **Compliance**: Framework selection, official audits

---

### Development & Contributing

#### [Development Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Development-Guide)
**For developers and contributors**

Complete guide covering:
- **Getting Started**: Development environment setup
- **Project Architecture**: Code structure, data flow
- **Creating New Modules**: Step-by-step process
- **Adding New Checks**: Implementation patterns
- **Testing**: Manual and automated testing
- **Code Style**: PowerShell conventions, standards
- **Debugging**: Techniques and tools
- **Performance**: Optimization best practices
- **Documentation**: Requirements and templates
- **Submission**: Pull request checklist

#### [Contributing](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CONTRIBUTING.md)
**How to contribute to the project**

Learn about:
- Code of Conduct
- Ways to contribute (bugs, features, documentation)
- Development setup
- Coding standards
- Testing guidelines
- Pull request process
- Module development standards

#### [Security Policy](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/SECURITY.md)
**Responsible disclosure and security practices**

Important information on:
- Supported versions
- Security considerations for users
- Reporting vulnerabilities
- Response timeline
- Security best practices for contributors
- Known security considerations
- Security updates

---

## 🎯 Common Tasks

### First-Time Users

1. **[Quick Start Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Quick-Start-Guide)** - Get up and running
2. **[Usage Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide)** - Learn basic usage
3. **[FAQ](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Frequently-Asked-Questions-(FAQ))** - Find answers to common questions

### Regular Users

1. **[Module Documentation](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Module-Documentation)** - Understand what each module checks
2. **[Output Reference](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Output-Reference)** - Master report analysis
3. **[Troubleshooting](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Troubleshooting-Guide)** - Solve issues

### Compliance & Audit

1. **[Framework Reference](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Framework-Reference)** - Understand compliance frameworks
2. **[Usage Guide - Common Use Cases](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide#common-use-cases)** - Compliance scenarios
3. **[Module Documentation](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Module-Documentation)** - Framework-specific checks

### Developers & Contributors

1. **[Development Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Development-Guide)** - Set up dev environment
2. **[Contributing](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CONTRIBUTING.md)** - Contribution process
3. **[Security Policy](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/SECURITY.md)** - Security practices

---

## 📚 Additional Resources

### Project Files

- **[README.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/README.md)** - Project overview and quick start
- **[CHANGELOG.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CHANGELOG.md)** - Version history and release notes
- **[LICENSE](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/LICENSE)** - MIT License details
- **[CONTRIBUTING.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CONTRIBUTING.md)** - Contribution guidelines
- **[SECURITY.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/SECURITY.md)** - Security policy

### External Resources

**Framework Documentation:**
- [DISA STIGs](https://public.cyber.mil/stigs/)
- [NIST 800-53](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/)
- [NSA Cybersecurity](https://www.nsa.gov/Press-Room/Cybersecurity-Advisories-Guidance/)
- [CISA Resources](https://www.cisa.gov/cpg)
- [Microsoft Security Baselines](https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-security-configuration-framework/windows-security-baselines)

**PowerShell Resources:**
- [PowerShell Documentation](https://docs.microsoft.com/en-us/powershell/)
- [PSScriptAnalyzer](https://github.com/PowerShell/PSScriptAnalyzer)
- [Pester Testing Framework](https://pester.dev/)

---

## 🤝 Community & Support

### Get Help

- **💬 [GitHub Discussions](https://github.com/Sandler73/Windows-Security-Audit-Project/discussions)** - Ask questions, share tips
- **🐛 [GitHub Issues](https://github.com/Sandler73/Windows-Security-Audit-Project/issues)** - Report bugs, request features
- **📖 [Wiki](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki)** - Complete documentation (you are here!)

### Stay Updated

- **⭐ Star the repository** - Show support and get notifications
- **👀 Watch releases** - Get notified of new versions
- **🔄 Follow the project** - Stay informed of updates

### Contribute

We welcome contributions! Ways to help:
- 🐛 Report bugs
- 💡 Suggest features
- 📝 Improve documentation
- 🔧 Submit bug fixes
- ✨ Add new modules or checks
- 🧪 Test on different Windows versions

See [Contributing Guidelines](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CONTRIBUTING.md) or the [Development Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Development-Guide) to get started.

---

## 📊 Quick Reference

### Command Examples

```powershell
# Run all checks with all output formats
.\Windows-Security-Audit.ps1

# Run specific modules
.\Windows-Security-Audit.ps1 -Modules STIG,NIST,CIS

# Generate JSON only for automation
.\Windows-Security-Audit.ps1 -OutputFormats JSON -NoConsoleOutput

# Custom output directory
.\Windows-Security-Audit.ps1 -OutputPath "C:\SecurityAudits"

# Verbose mode for troubleshooting
.\Windows-Security-Audit.ps1 -Verbose
```

### Module Selection Guide

| Use Case | Recommended Modules |
|----------|-------------------|
| **Federal/DoD Systems** | STIG, NIST, CISA |
| **Enterprise Best Practices** | CIS, MS |
| **Critical Infrastructure** | CISA, NSA |
| **Quick Assessment** | Core |
| **Comprehensive Audit** | All modules |

### Status Level Quick Reference

| Status | Symbol | Meaning | Action |
|--------|--------|---------|--------|
| **Pass** | ✅ | Compliant | None |
| **Fail** | ❌ | Security issue | Fix immediately |
| **Warning** | ⚠️ | Potential issue | Review |
| **Info** | ℹ️ | Informational | Note |
| **Error** | 🔴 | Check failed | Investigate |

---

## 🔄 Recent Updates

See [CHANGELOG.md](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CHANGELOG.md) for complete version history.

**Current Version: 6.1.2**
- Complete modular rewrite
- 3,994 security checks across 16 frameworks
- Multiple output formats (HTML, JSON, CSV)
- Improved error handling
- Comprehensive documentation

---

## 📝 Documentation Index

### Core Documentation
- [Home](Home) _(you are here)_
- [Quick Start Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Quick-Start-Guide)
- [Usage Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Usage-Guide)
- [FAQ](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Frequently-Asked-Questions-(FAQ))

### Reference Documentation
- [Framework Reference](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Framework-Reference)
- [Module Documentation](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Module-Documentation)
- [Output Reference](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Output-Reference)
- [Troubleshooting](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Troubleshooting)

### Development Documentation
- [Development Guide](https://github.com/Sandler73/Windows-Security-Audit-Project/wiki/Development-Guide)
- [Contributing Guidelines](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CONTRIBUTING.md)
- [Security Policy](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/SECURITY.md)
- [Changelog](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CHANGELOG.md)

---

## 💡 Tips for Using This Wiki

- **Use the search** (top right) to find specific topics
- **Navigation bar** (right side) provides quick access to sections
- **Links are color-coded**: Blue for internal wiki pages, purple for external resources
- **Code blocks** have copy button for easy use
- **Most pages have a Table of Contents** at the top for quick navigation

---

## 🎉 Thank You!

Thank you for using the Windows Security Audit Script! This tool is maintained by volunteers and supported by the security community.

**Questions? Issues? Ideas?** We'd love to hear from you:
- [Open a Discussion](https://github.com/Sandler73/Windows-Security-Audit-Project/discussions)
- [Report an Issue](https://github.com/Sandler73/Windows-Security-Audit-Project/issues)
- [Contribute](https://github.com/Sandler73/Windows-Security-Audit-Project/blob/main/CONTRIBUTING.md)

**If this tool helps you**, please:
- ⭐ Star the repository
- 📢 Share with colleagues
- 🤝 Contribute back

---

**Made with ❤️ for the cybersecurity community**

**[Back to GitHub Repository](https://github.com/Sandler73/Windows-Security-Audit-Project)**