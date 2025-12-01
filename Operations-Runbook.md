# Operations Runbook

> **Current stable version:** v25.14.0 (Phase 4A: TUI Real-Time Dashboard)
> **Last updated from branch:** main
> **For system operators and storage engineers**

---

## Quick Start

### Basic Test

```bash
mkdir -p test-data
vframetest -w FULLHD-24bit -n 100 test-data
```

**Output:**
```
Frames failed: 0
Frames succeeded: 100
Success rate: 100.00%
Filesystem: LOCAL
Test completed: 1.234 seconds
Throughput: 2345.67 MiB/s
```

### Multi-Threaded Test (Recommended)

```bash
vframetest -w 4K-24bit -t 4 -n 1000 test-data
```

- `-w 4K-24bit`: 4K resolution, 24-bit color
- `-t 4`: Use 4 threads
- `-n 1000`: Write 1000 frames

---

## Real-Time Monitoring & Additional Features

### TUI Dashboard (Planned for Phase 4A - In Development)

> **Status**: TUI Dashboard is planned for Phase 4A but not yet available in v25.14.0
>
> When implemented, it will support:
> ```bash
> vframetest --tui -w 4K-24bit -t 4 -n 10000 test-data
> ```
>
> **Planned Features:**
> - Real-time throughput (MiB/s) display
> - Live IOPS (I/O operations per second) tracking
> - Latency percentiles (P50, P95, P99) with sparklines
> - Trend indication (improving/stable/degrading)
> - Frame counter and progress bar
> - I/O mode tracking (Direct vs Buffered)
>
> **Planned Keyboard Controls:**
> - `Space`: Pause/resume test
> - `q`: Quit
> - `?`: Show help
> - Arrow keys: Navigate options
>
> **Track development**: See [[Version-Comparison-Matrix]] for timeline of Phase 4A/4B/4C

---

## Filesystem-Specific Runbooks

### Local Filesystem (ext4, APFS, NTFS)

**Typical test:**
```bash
vframetest -w 4K-24bit -t 4 -n 10000 /mnt/local-storage
```

**Expected behavior:**
- Direct I/O typically succeeds (fastest)
- Throughput: 500+ MiB/s typical for modern SSDs
- Latency: < 5ms P95

**Optimization:**
- Use multiple threads to saturate storage
- Monitor with TUI for sustained performance

### NFS (Network Filesystem)

**Detected automatically since Phase 3 (v25.13.0)**

```bash
vframetest -w FULLHD-24bit -t 2 -n 1000 /mnt/nfs-mount
```

**Behavior:**
- Detects NFS filesystem type
- May fall back to Buffered I/O if Direct I/O fails
- Throughput varies based on network/NFS version
- Useful for validating media storage infrastructure

**Optimization:**
- Use NFSv4 (v25.13.0+ detects this)
- Reduce thread count if network becomes saturated
- Monitor trend analysis in output

### SMB (Samba/Windows Shares)

**Detected automatically since Phase 3 (v25.13.0)**

```bash
vframetest -w HD-24bit -t 1 -n 500 /mnt/smb-share
```

**Behavior:**
- Detects SMB filesystem type
- SMBv3 preferred (fastest)
- May use Buffered I/O depending on server capability
- Good for validating shared storage infrastructure

**Optimization:**
- Single-threaded usually sufficient for SMB
- Use HD (1920x1080) instead of 4K for faster test iteration

---

## Profile Selection

### Standard Profiles

| Profile | Resolution | Size | Use Case |
|---------|------------|------|----------|
| **SD-24bit** | 720x480 | ~0.8 MB | Legacy systems |
| **HD-24bit** | 1920x1080 | ~6.3 MB | HD content |
| **FULLHD-24bit** | 1920x1080 | ~6.3 MB | Full HD (alias for HD) |
| **4K-24bit** | 3840x2160 | ~25.3 MB | 4K content |
| **8K-24bit** | 7680x4320 | ~101.2 MB | 8K content |

### Professional Profiles (v25.13.1+)

```bash
# List all profiles
vframetest --list-profiles

# List DPX profiles
vframetest --list-profiles-filter DPX

# List EXR profiles
vframetest --list-profiles-filter EXR
```

**DPX Profiles** (Cinematography):
- DPX-2K-10bit, DPX-FULLHD-10bit, DPX-4K-10bit, DPX-8K-10bit
- 10/12-bit uncompressed, 4 bytes/pixel

**EXR Profiles** (VFX/HDR):
- EXR-FULLHD-half, EXR-4K-half, EXR-8K-half (6 bytes/pixel)
- EXR-FULLHD-float, EXR-4K-float, EXR-8K-float (12 bytes/pixel)

---

## Output Formats

### Text Output (Default)

```bash
vframetest -w 4K-24bit -n 100 test-data
```

### CSV Export (Phase 2+)

```bash
vframetest --csv result.csv -w 4K-24bit -n 100 test-data
```

**Output file format:**
```
timestamp,frames_total,frames_succeeded,frames_failed,success_rate,throughput_mibps,filesystem,io_mode,trend
2025-11-30T12:34:56Z,100,100,0,100.00,1234.56,LOCAL,Direct I/O,stable
```

### JSON Export (Phase 2+)

```bash
vframetest --json result.json -w 4K-24bit -n 100 test-data
```

**Output structure:**
```json
{
  "version": "v25.14.0",
  "timestamp": "2025-11-30T12:34:56Z",
  "test": {
    "profile": "4K-24bit",
    "frames_total": 100,
    "frames_succeeded": 100,
    "frames_failed": 0,
    "success_rate": 100.00
  },
  "performance": {
    "throughput_mibps": 1234.56,
    "iops": 48.91,
    "latency_percentiles": {
      "p50_ms": 2.1,
      "p95_ms": 4.5,
      "p99_ms": 6.2
    }
  },
  "filesystem": "LOCAL",
  "io_mode": "Direct I/O",
  "optimization_metrics": {
    "trend": "stable",
    "io_mode_switches": 0
  }
}
```

---

## Performance Analysis

### Interpreting Results

**Success Rate:**
- 100% = Normal
- < 99% = Investigate filesystem/hardware issues
- 0% = Critical failure, check error logs

**Throughput Trend (v25.13.0+):**
- `improving` = Performance getting better (warmup phase)
- `stable` = Consistent performance (normal)
- `degrading` = Performance declining (thermal throttling, saturation)

**I/O Mode (v25.13.0+):**
- `Direct I/O` = Optimal, bypasses OS buffers
- `Buffered I/O` = Fallback, may be slower
- `Switched` = Started with Direct, fell back to Buffered (check logs)

---

## Troubleshooting

### Low Throughput

**Check:**
1. Profile size: Test with HD first, then 4K
2. Thread count: Try `-t 8` or `-t 16`
3. Filesystem type: Remote (NFS/SMB) slower than local
4. I/O mode: Check if using Buffered instead of Direct

**Example debug run:**
```bash
vframetest -w HD-24bit -t 8 -n 100 test-data
vframetest -w FULLHD-24bit -t 8 -n 100 test-data
vframetest -w 4K-24bit -t 8 -n 100 test-data
# Compare results to identify bottleneck
```

### Errors or Failures

**Check error output:**
```bash
vframetest -w 4K-24bit -n 100 test-data 2>&1 | grep -i error
```

**Common causes:**
- Insufficient disk space
- Permission issues (`mkdir`, write access)
- Network unavailable (NFS/SMB)
- Hardware failure

### Current Supported Output Modes (v25.14.0)

**Available output formats:**
- **Text output** (default) - Human-readable terminal output
- **CSV output** (`--csv result.csv`) - Spreadsheet-friendly format
- **JSON output** (`--json result.json`) - Machine-readable format

**Examples:**
```bash
# Default text output
vframetest -w 4K-24bit -n 100 test-data

# CSV export
vframetest --csv results.csv -w 4K-24bit -n 100 test-data

# JSON export
vframetest --json results.json -w 4K-24bit -n 100 test-data
```

**Note**: Interactive TUI dashboard (--tui flag) is planned for a future Phase 4A release and is not yet available in v25.14.0.

**Note:** TUI is not available on Windows; use text output instead.

---

## Monitoring Over Time

### Weekly Baseline Test

```bash
#!/bin/bash
DATE=$(date +%Y-%m-%d)
RESULT_FILE="results-$DATE.json"

vframetest --json "$RESULT_FILE" \
  -w 4K-24bit -t 4 -n 5000 /mnt/production-storage

echo "Result saved to $RESULT_FILE"
```

### Trend Analysis

Compare results across weeks using JSON output:
```bash
# Parse JSON and extract throughput
jq '.performance.throughput_mibps' results-*.json
```

### Detecting Performance Degradation

```bash
# Extract trend from JSON
jq '.optimization_metrics.trend' results-*.json

# If trend is "degrading", investigate:
# 1. Hardware health (SMART status, thermal)
# 2. Network conditions (ping, packet loss for NFS/SMB)
# 3. System load (other processes)
```

---

**Last Updated:** 2025-11-30
**See also:** [[Troubleshooting]], [[API-CLI-Reference]]
