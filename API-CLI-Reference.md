# API/CLI Reference

> **Current stable version:** v25.14.0
> **Last updated from branch:** main
> **Features annotated with version introduced**

---

## Usage

```bash
vframetest [OPTIONS] <test-directory>
```

---

## Core Options

### `-w, --write <PROFILE>`

Write frames using specified profile.

**Since:** v25.11.23

**Example:**
```bash
vframetest -w FULLHD-24bit test-data
vframetest -w 4K-24bit test-data
vframetest -w DPX-4K-10bit test-data  # Since v25.13.1
```

**Available profiles:**
- SD, HD, FULLHD, 4K, 8K (standard, various bit depths)
- DPX-2K-10bit, DPX-FULLHD-10bit, DPX-4K-10bit, DPX-8K-10bit (since v25.13.1)
- EXR-FULLHD-half, EXR-4K-half, EXR-8K-half, EXR-FULLHD-float, EXR-4K-float, EXR-8K-float (since v25.13.1)

### `-t, --threads <NUM>`

Number of threads for parallel I/O (default: 1).

**Since:** v25.11.23

**Example:**
```bash
vframetest -w 4K-24bit -t 4 test-data
vframetest -w 4K-24bit -t 16 test-data  # For high-performance storage
```

### `-n, --num-frames <NUM>`

Number of frames to write (default: 1800).

**Since:** v25.11.23

**Example:**
```bash
vframetest -w FULLHD-24bit -n 100 test-data  # Quick test
vframetest -w FULLHD-24bit -n 10000 test-data  # Long test
```

### `-f, --fps <FPS>`

Frame rate limit in frames/second.

**Since:** v25.11.23

**Example:**
```bash
vframetest -w 4K-24bit -f 30 test-data  # 30 fps
vframetest -w 4K-24bit -f 60 test-data  # 60 fps
```

---

## Output Options

### `--csv <FILE>`

Export results to CSV format.

**Since:** v25.12.0

**Example:**
```bash
vframetest --csv results.csv -w 4K-24bit -n 100 test-data
```

**Output format:**
```
timestamp,frames_total,frames_succeeded,frames_failed,success_rate,throughput_mibps,filesystem,io_mode
```

### `--json <FILE>`

Export results to JSON format.

**Since:** v25.12.0

**Example:**
```bash
vframetest --json results.json -w 4K-24bit -n 100 test-data
```

**Output structure:**
```json
{
  "version": "v25.14.0",
  "timestamp": "2025-11-30T12:34:56Z",
  "test": { ... },
  "performance": { ... },
  "filesystem": "LOCAL",
  "io_mode": "Direct I/O"
}
```

---

## Profile Options

### `--list-profiles`

List all available profiles with specifications.

**Since:** v25.11.23

**Example:**
```bash
vframetest --list-profiles
```

**Output (v25.14.0+):**
```
Profiles:
  FULLHD-24bit
     1920x1080, 24 bits, 0B header
     Raw size: 6220800 bytes, Aligned size: 6220800 bytes
  4K-24bit
     3840x2160, 24 bits, 0B header
     Raw size: 24883200 bytes, Aligned size: 24883200 bytes
  DPX-4K-10bit
     3840x2160, 32 bits, 8192B header
     Raw size: 33185792 bytes, Aligned size: 33185792 bytes
```

### `--list-profiles-filter <PREFIX>`

Filter profiles by name prefix.

**Since:** v25.13.1

**Example:**
```bash
vframetest --list-profiles-filter DPX
vframetest --list-profiles-filter EXR
vframetest --list-profiles-filter 4K
```

---

## Planned Features (In Development)

### TUI Dashboard (--tui flag) – Planned for Phase 4A

> **Status**: The `--tui` flag for Terminal User Interface (real-time dashboard) is planned for a future Phase 4A release and is **NOT YET AVAILABLE** in v25.14.0.
>
> When implemented, it will provide:
> - Real-time throughput (MiB/s) display
> - Live IOPS and latency percentiles
> - Interactive keyboard controls
> - Pause/resume capability
>
> **Planned usage:**
> ```bash
> vframetest --tui -w 4K-24bit -n 10000 test-data
> ```
>
> **Track development**: See [[Version-Comparison-Matrix]] for Phase 4A/4B/4C timeline

---

## Other Options

### `-h, --help`

Display help message.

**Example:**
```bash
vframetest --help
```

### `-V, --version`

Display version information.

**Example:**
```bash
vframetest --version
# Output: vframetest v25.14.0
```

### `-e, --error-log <FILE>`

Log errors to file.

**Since:** v25.11.23

**Example:**
```bash
vframetest -e errors.log -w 4K-24bit -n 100 test-data
```

---

## Command Examples

### Quick Validation

```bash
vframetest -w FULLHD-24bit -n 100 /tmp/test-data
```

### Production Benchmark

```bash
vframetest --json benchmark.json \
  -w 4K-24bit -t 8 -n 10000 \
  /mnt/production-storage
```

### Real-Time Monitoring (with JSON Export)

```bash
vframetest --json results.json \
  -w 4K-24bit -t 4 -n 5000 \
  /mnt/nfs-storage
```

> **Note**: Interactive TUI dashboard (`--tui` flag) is planned for Phase 4A and not yet available. Use JSON export and external tools for analysis.

### Professional Archive Testing

```bash
vframetest --json dpx-test.json \
  -w DPX-4K-10bit -t 2 -n 100 \
  /mnt/archive-storage
```

### Extended Trend Analysis (Phase 3+)

```bash
for i in {1..7}; do
  vframetest --json results-day$i.json \
    -w 4K-24bit -t 4 -n 1000 \
    /mnt/test-storage
  sleep 86400  # Daily
done
```

---

## Return Codes

| Code | Meaning |
|------|---------|
| 0 | Success (all frames completed) |
| 1 | Failure (errors during test) |
| 2 | Invalid arguments |

**Example:**
```bash
vframetest -w FULLHD-24bit -n 100 test-data
echo $?  # Check return code
```

---

**Last Updated:** 2025-11-30
**See also:** [[Operations-Runbook]], [[API-CLI-Reference]]
