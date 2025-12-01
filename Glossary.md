# Glossary

> **Current stable version:** v25.14.0
> **Last updated from branch:** main
> **Definitions of terms, acronyms, and vframetest-specific concepts**

---

## General Terms

### Benchmark / Benchmarking
Performance testing that measures throughput, latency, IOPS, and other metrics under controlled conditions.

### Direct I/O
Operating system mode that bypasses the kernel page cache, sending I/O directly to storage. Provides more accurate performance measurements but requires block-aligned buffers.

**Since:** v25.12.0 (explicit tracking in v25.13.0)

### Buffered I/O
Operating system mode that buffers I/O operations in kernel memory before writing to storage. Slower than Direct I/O but more compatible.

**Since:** v25.12.0

### Frame
A single video frame (or unit of data) in vframetest's workload. Frames are generated according to profile specifications and written to test directory.

### Profile
A predefined frame configuration specifying resolution, color depth, and header size. Examples: FULLHD-24bit, 4K-24bit, DPX-4K-10bit.

---

## Filesystem Terms

### LOCAL
Local filesystem (ext4, APFS, NTFS, etc.). Detected and reported in v25.13.0+.

### NFS
Network File System (versions 3 and 4). Used for network-attached storage and remote mounts.

**Detected since:** v25.13.0

### SMB
Server Message Block protocol (SMBv2, SMBv3). Used for Windows file sharing and Samba shares.

**Detected since:** v25.13.0

### Filesystem Detection
Automatic identification of the underlying filesystem type at test start, using `statfs` system call.

**Introduced in:** v25.13.0 (Phase 3)

---

## Performance Terms

### Throughput
Amount of data written per unit time, measured in MiB/s (mebibytes per second). Primary metric for storage performance.

### IOPS
Input/Output Operations Per Second. Number of I/O requests completed per second.

### Latency
Time elapsed between I/O request and completion, measured in milliseconds. Key metric for perceived performance.

### Percentile (P50, P95, P99)
Statistical measure of distribution.
- **P50**: 50th percentile (median) – half of requests complete faster, half slower
- **P95**: 95th percentile – 95% of requests complete this fast or faster
- **P99**: 99th percentile – 99% of requests complete this fast or faster

**Visualized in TUI since:** v25.14.0 (Phase 4A)

### Trend Analysis
Classification of performance behavior.
- **improving**: Performance getting better (warmup phase)
- **stable**: Consistent performance
- **degrading**: Performance declining (thermal throttling, saturation)

**Introduced in:** v25.13.0 (Phase 3)

---

## Frame Profile Terms

### Standard Profiles
Predefined video frame configurations.

| Profile | Resolution | Color Depth | Frame Size |
|---------|-----------|-------------|-----------|
| SD-24bit | 720x480 | 24-bit | ~0.8 MB |
| HD-24bit | 1920x1080 | 24-bit | ~6.3 MB |
| FULLHD-24bit | 1920x1080 | 24-bit | ~6.3 MB |
| 4K-24bit | 3840x2160 | 24-bit | ~25.3 MB |
| 8K-24bit | 7680x4320 | 24-bit | ~101.2 MB |

### DPX Profiles
Professional cinematography formats (10/12-bit uncompressed).

**Introduced in:** v25.13.1

- **DPX-2K-10bit**: 2048×1556 pixels
- **DPX-FULLHD-10bit**: 1920×1080 pixels
- **DPX-4K-10bit**: 3840×2160 pixels
- **DPX-8K-10bit**: 7680×4320 pixels

All with 4 bytes/pixel and 8 KB header.

### EXR Profiles
Professional HDR/VFX formats (half and float-precision).

**Introduced in:** v25.13.1

**Half-precision (6 bytes/pixel):**
- EXR-FULLHD-half
- EXR-4K-half
- EXR-8K-half

**Float-precision (12 bytes/pixel):**
- EXR-FULLHD-float
- EXR-4K-float
- EXR-8K-float

### Header Size
Optional metadata at start of each frame. Helps with frame boundary detection in streaming scenarios.

### Alignment
Frame size rounded to nearest 4096-byte boundary for optimal Direct I/O performance.

---

## Testing Terms

### Frame Count
Total number of frames in a test run. Specified with `-n` flag. Example: 1000 frames.

### Thread Count
Number of parallel worker threads. Specified with `-t` flag. Increases parallelism and throughput.

### Frame Rate (FPS)
Target frames per second. Specified with `-f` flag. Limits test speed if needed.

### Success Rate
Percentage of frames successfully written.
- 100% = All frames completed
- < 99% = Investigate filesystem or storage issues

---

## Phase Terms

### Phase 1: Error Tracking & Diagnostics
Foundation phase introducing per-frame error tracking and comprehensive diagnostics.

**Released:** v25.11.23

### Phase 2: Output Enhancements
Added graceful I/O fallback and structured output formats (CSV, JSON).

**Released:** v25.12.0

### Phase 3: NFS/SMB Optimization Detection
Added automatic filesystem detection and performance trend analysis.

**Released:** v25.13.0

### Phase 4A: TUI Real-Time Dashboard
Added interactive terminal UI for real-time monitoring and live metrics display.

**Released:** v25.14.0

### Phase 4B/4C: In Development
Cross-platform refinements, REST API, and enhanced testing infrastructure.

**Status:** Feature branches (not yet stable)

---

## Output Format Terms

### JSON
Structured data format (JavaScript Object Notation) for machine-readable test results.

**Since:** v25.12.0

```json
{
  "version": "v25.14.0",
  "test": { "frames_total": 100, ... },
  "performance": { "throughput_mibps": 1234.56, ... }
}
```

### CSV
Comma-separated values format for spreadsheet-friendly test results.

**Since:** v25.12.0

```
timestamp,frames_total,success_rate,throughput_mibps
2025-11-30T12:34:56Z,100,100.00,1234.56
```

---

## Error Terms

### Frame Error
Failure to successfully write or complete a single frame. Tracked since Phase 1.

### Error Log
File containing detailed error information for failed frames.

**Since:** v25.11.23

### Error Rate
Percentage of frames that failed. Calculated as `(frames_failed / frames_total) × 100`.

---

## TUI Terms

### TUI (Terminal User Interface)
Real-time interactive dashboard displayed in terminal for live metrics monitoring.

**Introduced in:** v25.14.0 (Phase 4A)

### Sparkline
Tiny inline chart showing trend of metric over time. Used in TUI for latency trends.

**Example:** `▁▂▂▃▃▃▂▂▁` shows latency trend

### ANSI Escape Codes
Standard character sequences for terminal control (colors, cursor positioning, etc.).

**Example:** `\033[31m` sets text color to red

---

## Architectural Terms

### Atomic Operation
CPU operation that completes without interruption. Used for thread-safe metric updates without locks.

**Example:** `__sync_fetch_and_add(&counter, 1)`

### Callback
Function invoked by worker thread when metric is updated, allowing main thread to capture real-time data.

**Since:** v25.14.0

### Circular Buffer
Fixed-size ring buffer that overwrites oldest data when full. Used for bounded memory in metric history.

**Since:** v25.14.0

### Modular Architecture
Design pattern separating concerns into independent modules (TUI core, state, render, input).

**Introduced in:** v25.14.0

---

## Version Terms

### Semantic Versioning
Format: `MAJOR.MINOR.PATCH`
- **MAJOR**: Significant architecture changes
- **MINOR**: New features
- **PATCH**: Bug fixes

**Example:** v25.14.0 = Major:25, Minor:14, Patch:0

---

**Last Updated:** 2025-11-30
**See also:** [[Glossary]]  (self-reference for quick lookup)
