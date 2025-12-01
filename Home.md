# vframetest Wiki – Home

> **Current stable version:** v25.14.0 (Phase 4A: TUI Real-Time Dashboard)
> **Last updated from branch:** main
> **Release date:** 2025-11-30

Welcome to the vframetest Wiki—a comprehensive knowledge base for storage performance professionals, developers, and operators.

---

## What is vframetest?

**vframetest** is an enterprise-grade, frame-based storage I/O benchmarking tool designed to accurately measure performance for video workloads, media production environments, and data center infrastructure.

### Who is this for?

- **Storage Engineers**: Validate storage performance under real video workload patterns
- **System Operators**: Monitor and diagnose I/O performance issues
- **Data Center Managers**: Benchmark infrastructure before deployment
- **CI/CD Automation**: Integrate storage tests into automation pipelines
- **Developers**: Extend and customize the tool for specialized workloads

### Key Differentiators

- **Video-Centric**: Tests actual frame-based I/O patterns, not generic block I/O
- **Real-Time Monitoring**: Phase 4A introduces live TUI dashboard for test visualization
- **Multi-Platform**: Native support for macOS, Linux, and Windows
- **Production-Ready**: Comprehensive error tracking, filesystem detection, and diagnostics
- **Open Source**: GPLv2, transparent development, community-driven

---

## Quick Navigation

### For New Users
- **[[Installation-and-Deployment]]** – Get vframetest up and running
- **[[Operations-Runbook]]** – Run your first tests with examples
- **[[Glossary]]** – Understand key terms and concepts

### For Developers
- **[[Developer-Guide]]** – Build, test, and extend vframetest
- **[[Architecture-Deep-Dive]]** – Understand the system design
- **[[Design-Decisions-ADR-Log]]** – Learn architectural decisions

### For Operations
- **[[Operations-Runbook]]** – Operational procedures and best practices
- **[[Troubleshooting]]** – Common issues and solutions
- **[[API-CLI-Reference]]** – Complete command-line documentation

### For Reference & History
- **[[Version-Comparison-Matrix]]** – Complete feature evolution: Original tframetest → v25.14.0
- **[[Security-and-Compliance]]** – Data handling and compliance
- **[[Glossary]]** – Terms, acronyms, and definitions

---

## Project Status & Phases

vframetest evolves through phases that add new capabilities and improve stability:

| Phase | Status | Version | Highlights |
|-------|--------|---------|-----------|
| **Phase 1** | ✅ Complete | v25.11.23 | Error tracking, filesystem detection, phase metrics |
| **Phase 2** | ✅ Complete | v25.12.0 | Graceful I/O fallback, enhanced output (CSV/JSON), error export |
| **Phase 3** | ✅ Complete | v25.13.0 | NFS/SMB optimization detection, performance trend analysis |
| **v25.13.1** | ✅ Complete | v25.13.1 | DPX/EXR professional frame profiles, profile filtering |
| **Phase 4A** | ✅ Complete | v25.14.0 | **TUI Real-Time Dashboard, interactive monitoring** |
| **Phase 4B** | 🚀 In Dev | `feat/phase4b-cross-platform` | REST API, data export, platform refinements |
| **Phase 4C** | 🚀 In Dev | `feat/phase4c-testing-refinements` | Enhanced testing infrastructure, HTML reports |

---

## Latest Release: v25.14.0 – Phase 4A TUI Dashboard

**What's New:**

✅ **Terminal User Interface (TUI)** for real-time test monitoring
- Live throughput and IOPS display
- Latency percentiles (P50, P95, P99) with sparkline visualization
- I/O mode tracking (Direct vs Buffered)
- Keyboard navigation and controls

✅ **Architecture Evolution**
- Modular TUI system (core, state management, rendering, input)
- Thread-safe atomic operations (<1% performance overhead)
- Professional, cross-platform rendering

✅ **Professional Frame Formats** (v25.13.1)
- DPX 10/12-bit uncompressed profiles
- EXR half/float-precision profiles
- Profile filtering for quick selection

---

## Recent Release History

| Version | Release Date | Highlights |
|---------|--------------|-----------|
| [v25.14.0](https://github.com/ssotoa70/vframetest/releases/tag/v25.14.0) | 2025-11-30 | Phase 4A TUI Dashboard, real-time monitoring |
| [v25.13.1](https://github.com/ssotoa70/vframetest/releases/tag/v25.13.1) | 2025-11-30 | DPX/EXR profiles, profile filtering |
| [v25.13.0](https://github.com/ssotoa70/vframetest/releases/tag/v25.13.0) | 2025-11-28 | Phase 3: NFS/SMB detection, trend analysis |
| [v25.12.0](https://github.com/ssotoa70/vframetest/releases/tag/v25.12.0) | 2025-11-28 | Phase 2: I/O fallback, enhanced output |
| [v25.11.23](https://github.com/ssotoa70/vframetest/releases/tag/v25.11.23) | 2025-11-28 | Phase 1: Error tracking, metrics, filesystem detection |

**→ See [GitHub Releases](https://github.com/ssotoa70/vframetest/releases) for complete history**

---

## Key Concepts

### Frame-Based Testing
Unlike traditional I/O benchmarks that measure raw throughput, vframetest simulates real video frame writes/reads to accurately model production workloads.

### Profile System
Predefined frame configurations (SD, HD, FULLHD, 4K, 8K, DPX, EXR) with adjustable bit depths and headers. See **[[Glossary]]** for profile definitions.

### Filesystem Detection
Automatic identification of underlying filesystem (local, NFS, SMB) with phase-specific optimizations. Introduced in Phase 1, enhanced in Phase 3.

### Direct I/O vs Buffered I/O
Phase 3+ tracking of I/O modes with filesystem-specific behavior. See **[[Operations-Runbook]]** for details.

### Performance Metrics
Real-time tracking of throughput (MiB/s), IOPS, latency percentiles, and trend analysis. Visualized in Phase 4A TUI.

---

## Getting Started

### 1. Install vframetest
- **macOS**: `brew install ssotoa70/vframetest/vframetest`
- **Linux/Windows**: Download from [GitHub Releases](https://github.com/ssotoa70/vframetest/releases)
- See **[[Installation-and-Deployment]]** for detailed instructions

### 2. Verify Installation
```bash
vframetest --version
# Output: vframetest v25.14.0
```

### 3. Run Your First Test
```bash
mkdir -p test-data
vframetest -w FULLHD-24bit -n 100 test-data
```

For complete examples, see **[[Operations-Runbook]]**.

### 4. Explore the TUI (v25.14.0+)
```bash
vframetest --tui -w 4K-24bit -n 1000 test-data
```

Real-time dashboard with live metrics—see Phase 4A features above.

---

## Contributing

We welcome contributions from the community! See:
- **[[Developer-Guide]]** – Development setup and testing
- **[CONTRIBUTING.md](https://github.com/ssotoa70/vframetest/blob/main/CONTRIBUTING.md)** – Contribution guidelines
- **[[Design-Decisions-ADR-Log]]** – Architectural philosophy

---

## Support & Community

- **Issues**: [GitHub Issues](https://github.com/ssotoa70/vframetest/issues)
- **Discussions**: [GitHub Discussions](https://github.com/ssotoa70/vframetest/discussions)
- **Code of Conduct**: [CODE_OF_CONDUCT.md](https://github.com/ssotoa70/vframetest/blob/main/docs/CODE_OF_CONDUCT.md)

---

## License

vframetest is distributed under the **GNU General Public License v2**.

- **Origin**: Extended from Tuxera Inc. / SGI frame-based testing approach
- **Modern Implementation**: Multi-platform, comprehensive error tracking, professional infrastructure
- See [COPYING](https://github.com/ssotoa70/vframetest/blob/main/COPYING) for full license text

---

**Last Updated:** 2025-11-30
**Wiki Maintainer**: vframetest project team
**Next Review**: After Phase 4B/4C releases
