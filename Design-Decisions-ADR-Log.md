# Design Decisions (ADR Log)

> **Current stable version:** v25.14.0
> **Last updated from branch:** main
> **Architecture Decision Records documenting major technical choices**

---

## Overview

This page documents key architectural decisions that shaped vframetest's evolution. Each ADR includes context, decision rationale, and consequences.

---

## ADR-001: Per-Frame Error Tracking

**Status:** ✅ Implemented (v25.11.23)

**Context:**

Early benchmark tools tracked only aggregate success/failure. For storage validation, engineers need granular error information to diagnose issues at specific frame boundaries.

**Decision:**

Implement per-frame error tracking:
- Record success/failure for each individual frame
- Log error details (timestamp, frame number, error code)
- Aggregate statistics in post-test phase
- Export errors in structured format (JSON, CSV)

**Rationale:**

- **Granularity**: Pinpoint which frames failed
- **Root cause analysis**: Different errors at different stages
- **Pattern detection**: Identify systematic failures
- **Minimal overhead**: Error logging deferred to post-test

**Consequences:**

- ✅ Enables detailed diagnostics
- ✅ Supports compliance testing
- ⚠️ Slightly larger memory footprint for error history
- ⚠️ More complex error reporting

**Introduced in:** v25.11.23 (Phase 1)

---

## ADR-002: Filesystem Detection & Adaptive I/O Strategy

**Status:** ✅ Implemented (v25.13.0)

**Context:**

Storage performance varies dramatically by filesystem:
- Local (ext4, APFS): Direct I/O, ~1000+ MiB/s
- NFS: Network bottleneck, fallback to Buffered I/O
- SMB: Server-dependent, limited performance

Single I/O strategy produces inaccurate results across filesystem types.

**Decision:**

Implement runtime filesystem detection:
1. Detect filesystem type at test start (statfs syscall)
2. Choose I/O strategy based on filesystem:
   - LOCAL: Try Direct I/O, fallback to Buffered
   - NFS/SMB: Use appropriate mode per filesystem capability
3. Track I/O mode switches in output
4. Report filesystem type in results

**Rationale:**

- **Accuracy**: Measure what filesystem actually supports
- **Transparency**: Clear reporting of filesystem type and I/O mode
- **Robustness**: Automatic fallback if Direct I/O fails
- **Optimization**: Phase 3+ trend analysis leverages this data

**Consequences:**

- ✅ More accurate cross-filesystem benchmarking
- ✅ Helps identify filesystem bottlenecks
- ✅ Enables filesystem-specific optimizations
- ⚠️ Added complexity (filesystem-specific code paths)
- ⚠️ Requires statfs availability on all platforms

**Introduced in:** v25.13.0 (Phase 3)

**Enhanced in:** v25.14.0 (Phase 4A) with TUI trend visualization

---

## ADR-003: Modular TUI Architecture with Callback-Based Metrics

**Status:** ✅ Implemented (v25.14.0)

**Context:**

Phase 4A requires real-time metrics display in terminal UI. Two approaches:
1. **Polling-based**: Main thread polls worker threads every 100ms
2. **Callback-based**: Worker threads push metrics via callbacks

Polling adds synchronization overhead; callbacks avoid locks.

**Decision:**

Implement callback-based architecture:
- Worker threads call metrics callback (atomic operation)
- Main thread updates TUI state from metrics structure
- No locks needed (atomic semantics sufficient)
- Rendering cycle decoupled from I/O (100ms throttle)

**Architecture:**

```
┌─────────────────────────────────────────┐
│ Worker Threads (I/O)                    │
│  - __sync_fetch_and_add(metrics.frames) │
│  - No blocking calls                    │
└────────────────┬────────────────────────┘
                 │ (atomic push)
                 ▼
┌─────────────────────────────────────────┐
│ Metrics State (Thread-Safe Atomics)     │
│  - frames_completed                     │
│  - bytes_written                        │
│  - latency_percentiles                  │
└────────────────┬────────────────────────┘
                 │ (read, no locks)
                 ▼
┌─────────────────────────────────────────┐
│ TUI Render Loop (100ms)                 │
│  - Update display from metrics          │
│  - Keyboard input handling              │
│  - ANSI escape code output              │
└─────────────────────────────────────────┘
```

**Rationale:**

- **Performance**: Atomic operations faster than mutex locks
- **Simplicity**: No complex synchronization logic
- **Scalability**: Works with any number of threads
- **Accuracy**: Real-time visibility into ongoing work

**Consequences:**

- ✅ Zero lock contention
- ✅ Real-time metrics visibility
- ✅ <1% performance overhead
- ✅ Code is simpler and more maintainable
- ⚠️ Requires GCC atomic builtins (widely supported)
- ⚠️ Percentiles calculated on-demand (O(n log n) per render)

**Introduced in:** v25.14.0 (Phase 4A)

**Performance implications:**
- Atomic operations: ~1ns each
- Percentile calculation: ~1ms for 1000-sample buffer
- Render cycle: 100ms (throttled, not per-frame)

---

## ADR-004: ANSI Escape Codes Only (No External Dependencies)

**Status:** ✅ Implemented (v25.14.0)

**Context:**

Terminal UI requires display capabilities. Options:
1. **ncurses**: Standard terminal library, external dependency
2. **ANSI escape codes**: Built into all modern terminals, no deps

ANSI approach aligns with project philosophy (minimal dependencies).

**Decision:**

Use ANSI escape codes for TUI rendering:
- Cursor positioning: `\033[<row>;<col>H`
- Text colors: `\033[31m` (red), etc.
- Box drawing: UTF-8 characters (┌ ┐ └ ┘ │ ─)
- Clear screen: `\033[2J`

**Rationale:**

- **No external dependencies**: Reduces build complexity
- **Universal support**: Works on all terminals since ~1980s
- **SSH compatible**: Works over limited SSH connections
- **Cross-platform**: Same code on macOS, Linux, Windows

**Consequences:**

- ✅ Zero external dependencies
- ✅ Easy to debug (human-readable codes)
- ✅ SSH-compatible
- ✅ Easy to port to new terminals
- ⚠️ Limited to ANSI capabilities (no advanced cursor features)
- ⚠️ Must handle terminal auto-detection

**Introduced in:** v25.14.0 (Phase 4A)

**Compatibility:**
- macOS 10.15+: ✅
- Linux (all distributions): ✅
- Windows 10+: ✅ (with WSL2 or modern PowerShell)
- SSH: ✅ (if terminal supports ANSI)

---

## ADR-005: Circular Buffers for Bounded Memory Usage

**Status:** ✅ Implemented (v25.14.0)

**Context:**

TUI displays latency percentiles (P50, P95, P99). Two approaches:
1. **Unbounded buffer**: Store all latencies, risk OOM on long tests
2. **Circular buffer**: Fixed-size ring buffer, discard old samples

Circular buffers provide bounded memory while maintaining percentile accuracy.

**Decision:**

Use circular buffers for metric history:
- Frame latency buffer: Ring buffer of 1000 samples
- Percentile calculation: Sort buffer every 100ms render cycle
- Discarded old samples replace on buffer wraparound

**Rationale:**

- **Memory bounded**: Fixed size regardless of test duration
- **Recent accuracy**: Percentiles reflect recent performance
- **Efficiency**: O(n log n) sort only in render thread (100ms cycle)
- **Simple implementation**: Ring buffer is straightforward

**Consequences:**

- ✅ Bounded memory (< 100 KB for metric buffers)
- ✅ Percentiles reflect recent performance (last 100 frames)
- ✅ No memory leaks on long tests
- ⚠️ Historical data beyond buffer size is lost
- ⚠️ Percentiles may fluctuate as buffer fills

**Introduced in:** v25.14.0 (Phase 4A)

**Buffer sizes:**
- Latency samples: 1000 entries (tunable)
- Memory overhead: ~8 KB per 1000 u64 samples
- Sparkline history: 60 chars (last 60 seconds at 1 sample/sec)

---

## ADR-006: Cross-Platform TUI with Graceful Degradation

**Status:** ✅ Implemented (v25.14.0)

**Context:**

Phase 4A TUI uses ANSI escape codes, which Windows doesn't support natively (until Windows 10 21H2+). How to support Windows?

Options:
1. **ncurses**: External dependency (violates ADR-004)
2. **Condition out TUI on Windows**: Build flag
3. **Graceful degradation**: TUI checks terminal capability, falls back to text

**Decision:**

Implement conditional compilation:
- **Unix (macOS, Linux)**: Full TUI support
- **Windows**: TUI gracefully disabled, text output only
- **macOS/Linux without ANSI support**: Fallback to text output
- No feature loss, just different UX

**Rationale:**

- **Platform flexibility**: Supports all platforms without compromise
- **No dependencies**: No ncurses or curses needed
- **User control**: Environment variables (TERM, etc.) enable users to opt-in
- **Fails safe**: Text output always works

**Consequences:**

- ✅ Supports all platforms
- ✅ No external dependencies
- ✅ Fails safe to text output
- ✅ Future improvements can add Windows support
- ⚠️ Windows users don't get TUI dashboard
- ⚠️ Must maintain two code paths

**Introduced in:** v25.14.0 (Phase 4A)

**Build configuration:**
```makefile
ifdef NO_TUI
  # Windows build: exclude TUI sources
else
  # Unix: include TUI sources
endif
```

---

## Future ADRs

- **ADR-007 (Planned)**: REST API for remote result querying (Phase 4B)
- **ADR-008 (Planned)**: HTML report generation (Phase 4C)
- **ADR-009 (Planned)**: Cloud integration and distributed testing (Phase 5)

---

**Last Updated:** 2025-11-30
**See also:** [[Architecture-Deep-Dive]], [[Developer-Guide]]
