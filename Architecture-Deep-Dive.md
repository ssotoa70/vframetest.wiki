# Architecture Deep Dive

> **Current stable version:** v25.14.0 (Phase 4A: TUI Real-Time Dashboard)
> **Last updated from branch:** main  
> **Sections describe:** Stable v25.14.0 + in-development features marked clearly

---

## Overview

vframetest is built around a modular, phase-driven architecture that has evolved from a simple benchmarking tool into a comprehensive storage validation platform.

### Core Components

```
┌─────────────────────────────────────────────────┐
│  CLI Interface (frametest.c)                    │
│  - Argument parsing, option handling            │
│  - User interaction (TUI since v25.14.0)        │
└──────────────┬──────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────┐
│  Measurement Engine (frame.c, tester.c)         │
│  - Frame generation and I/O operations          │
│  - Thread management and coordination           │
│  - Metric collection (atomic operations)        │
└──────────────┬──────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────┐
│  Profile & Filesystem Detection                 │
│  - Profile definitions (profile.c, v25.13.1+)   │
│  - Filesystem detection (Phase 1+)              │
│  - I/O mode tracking (Phase 3+)                 │
└──────────────┬──────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────┐
│  Output & Reporting                             │
│  - Text output (standard)                       │
│  - JSON/CSV export (Phase 2+)                   │
│  - TUI dashboard (Phase 4A v25.14.0+)           │
│  - HTML reports (Phase 4C - branch only)        │
└─────────────────────────────────────────────────┘
```

---

## Phase Evolution

### Phase 1: Error Tracking & Diagnostics (v25.11.23)

**Introduced in v25.11.23**

- Per-frame error detection and logging
- Filesystem identification (LOCAL, NFS, SMB)
- Phase-specific metrics
- Error export functionality
- Comprehensive diagnostics

**Key Files:**
- `src/frame.c` – Core frame I/O and error handling
- `src/histogram.c` – Error statistics
- `src/tester.c` – Thread-safe frame execution

**Architecture Decision (ADR-001):**
- Per-frame tracking for granular diagnostics
- Atomic operations for thread-safe counters
- No external dependencies

### Phase 2: Output Enhancements (v25.12.0)

**Introduced in v25.12.0**

- Graceful I/O fallback (Direct I/O → Buffered I/O)
- Enhanced text output
- CSV and JSON export formats
- Error data structured for analysis
- Extended performance metrics

**Key Additions:**
- `src/report.c` – Report generation
- Export functionality in frametest.c
- Phase-aware output formatting

**Architecture Impact:**
- Layered output system for flexibility
- Versioned output formats for backward compatibility

### Phase 3: NFS/SMB Optimization Detection (v25.13.0)

**Introduced in v25.13.0**

- Automatic NFS/SMB detection and tracking
- I/O mode switching (Direct vs Buffered)
- Performance trend analysis
- Optimization metric collection
- Phase-aware behavior tuning

**Key Additions:**
- `src/frametest.c` – Enhanced option handling
- Filesystem-specific branching logic
- Trend calculation in metrics

**Architecture Decision (ADR-002):**
- Filesystem detection at startup
- Adaptive I/O strategy per filesystem
- Minimal performance overhead

### Phase 4A: TUI Real-Time Dashboard (v25.14.0)

**Introduced in v25.14.0**

- Terminal User Interface for real-time monitoring
- Live metrics display (throughput, IOPS, latency)
- Interactive keyboard controls
- State management and rendering engine
- Cross-platform terminal support (macOS, Linux, Windows)

**New Modules:**
- `src/tui.c/h` – Core TUI implementation
- `src/tui_state.c/h` – Application state machine
- `src/tui_render.c/h` – Rendering engine
- `src/tui_input.c/h` – Keyboard input handling
- `src/tty.c/h` – Terminal abstraction
- `src/screen.c/h` – Platform-specific screen control

**Architecture Decision (ADR-003):**
- Modular TUI design with clear separation
- Callback-based metrics push (no polling)
- Thread-safe atomic operations for real-time updates
- ANSI escape codes (no external deps)

**Performance:**
- <1% overhead for TUI operations
- Optimized rendering cycle (100ms)
- Circular buffers for history (bounded memory)

### Phase 4B/4C: In Development

**Available only on feature branches**, not yet in stable release:

- **Phase 4B** (`feat/phase4b-cross-platform`): REST API, data export, platform refinements
- **Phase 4C** (`feat/phase4c-testing-refinements`): Enhanced testing infrastructure, HTML reports

---

## Profile System

**Introduced in v25.13.1**, enhanced with DPX/EXR profiles

### Standard Profiles (SD, HD, 4K, 8K)

```c
typedef struct {
    const char *name;           // Profile identifier
    int prof;                   // Profile type
    size_t width, height;       // Frame dimensions
    size_t bytes_per_pixel;     // Color depth
    size_t header_size;         // Frame header (bytes)
} profile_t;
```

### Professional Profiles (v25.13.1+)

**DPX Profiles:**
- DPX-2K-10bit, DPX-FULLHD-10bit, DPX-4K-10bit, DPX-8K-10bit
- 4 bytes/pixel, 8KB header, 4K-aligned

**EXR Profiles:**
- Half-precision: 6 bytes/pixel, no header
- Float-precision: 12 bytes/pixel, no header

### Profile Filtering (v25.13.1+)

```bash
vframetest --list-profiles-filter DPX
vframetest --list-profiles-filter EXR
```

**Architecture:**
- Compile-time profile table in `src/profile.c`
- Runtime filtering logic in `src/frametest.c`
- Output includes raw and aligned sizes (for capacity planning)

---

## Metric Collection & Threading

### Thread-Safe Metrics (Atomic Operations)

**Since v25.14.0**, all metric updates use atomic operations:

```c
__sync_fetch_and_add(&progress->frames_completed, 1);
__sync_fetch_and_add(&progress->bytes_written, bytes);
```

**Benefits:**
- No mutex contention
- Real-time visibility in TUI
- Minimal performance impact

### Percentile Calculation (v25.14.0+)

Deferred to 100ms render cycle (not per-frame):
- Circular buffer (default: 1000 samples)
- Efficient O(n log n) sorting
- P50, P95, P99 percentiles
- Sparkline visualization

**Architecture:**
- Ring buffer prevents unbounded memory growth
- Percentiles calculated on demand for TUI
- Historical data available for trend analysis

---

## Filesystem Detection Flow

**Introduced in Phase 1, enhanced in Phase 3**

```
┌─────────────────────────────┐
│ Test directory path         │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│ Stat filesystem             │
│ (statfs syscall)            │
└──────────────┬──────────────┘
               │
        ┌──────┴──────┬────────┬─────────┐
        ▼             ▼        ▼         ▼
    LOCAL           NFS      SMB      OTHER
   (ext4,         (NFSV3,  (SMBv2,
    APFS,          NFSv4)   SMBv3)
    NTFS)
        │             │        │         │
        └──────┬──────┴────────┴─────────┘
               │
               ▼
    ┌──────────────────────────┐
    │ Set I/O strategy         │
    │ (Direct/Buffered)        │
    │ (Phase 3+)               │
    └──────────────────────────┘
```

---

## Error Handling & Recovery

### Per-Frame Error Tracking

- Success/failure recorded per frame
- Error details logged for analysis
- Graceful continuation on single-frame failures
- Success rate calculation

### I/O Fallback (Phase 2+)

When Direct I/O fails:
1. Attempt Direct I/O (faster, preferred)
2. Fall back to Buffered I/O (compatible)
3. Continue test with alternate strategy
4. Report mode used in output

**Architecture:**
- Runtime detection, no compile-time flags needed
- Automatic fallback preserves test validity
- Both modes produce comparable results

---

## Cross-Platform Support

### Platform-Specific Code

**Windows** (`src/screen.c` - Windows implementation)
- TUI gracefully disabled
- Text-only output mode
- No ANSI escape code support

**macOS & Linux** (`src/screen.c` - POSIX implementation)
- Full TUI support
- ANSI escape codes
- Terminal detection via TERM environment variable

### Build System

**Makefile:** Conditional compilation
```make
ifdef NO_TUI
    # Windows build: exclude TUI sources
else
    # Unix build: include TUI sources
endif
```

---

## Version-Aware Behavior

| Feature | v25.11.23 | v25.12.0 | v25.13.0 | v25.13.1 | v25.14.0 |
|---------|-----------|----------|----------|----------|----------|
| Basic I/O | ✅ | ✅ | ✅ | ✅ | ✅ |
| Error tracking | ✅ | ✅ | ✅ | ✅ | ✅ |
| CSV/JSON | ❌ | ✅ | ✅ | ✅ | ✅ |
| Filesystem detection | ✅ | ✅ | ✅ | ✅ | ✅ |
| I/O mode tracking | ❌ | ❌ | ✅ | ✅ | ✅ |
| Trend analysis | ❌ | ❌ | ✅ | ✅ | ✅ |
| DPX/EXR profiles | ❌ | ❌ | ❌ | ✅ | ✅ |
| Profile filtering | ❌ | ❌ | ❌ | ✅ | ✅ |
| TUI dashboard | ❌ | ❌ | ❌ | ❌ | ✅ |

---

## Performance Considerations

### Memory Usage

- Frame buffers: Configurable per test
- Metric history: Circular buffers (bounded)
- TUI state: Fixed-size structures
- **Total:** < 50 MB typical, < 1% of test data

### CPU Overhead

- Atomic operations: Lock-free, minimal overhead
- Metric calculations: Deferred to 100ms cycles (not per-frame)
- TUI rendering: Throttled to terminal refresh rate
- **Total:** < 1% CPU overhead reported by benchmarks

### I/O Impact

- No I/O overhead added to test workload
- Frame generation and I/O atomic and sequential
- Error tracking: Post-test aggregation

---

## Design Decisions & ADRs

- **ADR-001:** Per-frame error tracking for diagnostic granularity
- **ADR-002:** Filesystem detection and adaptive I/O strategy
- **ADR-003:** Modular TUI architecture with callback-based metrics

See [[Design-Decisions-ADR-Log]] for full ADR documentation.

---

**Last Updated:** 2025-11-30
**Next Review:** Phase 4B/4C release
