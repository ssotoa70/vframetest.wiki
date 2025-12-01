# Troubleshooting

> **Current stable version:** v25.14.0
> **Last updated from branch:** main

---

## Quick Diagnostic

Run this to diagnose common issues:

```bash
# Check version
vframetest --version

# Quick test on local filesystem
mkdir -p /tmp/vframetest-diagnostic
vframetest -w FULLHD-24bit -n 50 /tmp/vframetest-diagnostic

# Check available profiles
vframetest --list-profiles | head -10
```

---

## Installation Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| `vframetest: command not found` | Not in PATH | Run `which vframetest` or add to PATH |
| `Permission denied` | Binary not executable | `chmod +x /path/to/vframetest` |
| Homebrew install fails | Tap not found | `brew tap ssotoa70/vframetest https://github.com/ssotoa70/vframetest` |
| Outdated version installed | Old Homebrew cache | `brew update && brew upgrade ssotoa70/vframetest/vframetest` |

---

## Build Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| `error: unknown option '-std=c99'` | Old GCC | Update GCC: `gcc --version` (need 4.7+) |
| `error: '-pthread' not found` | Missing pthreads | Linux: `sudo apt install libpthread-stubs0-dev` |
| `make: command not found` | Missing Make | `brew install make` (macOS) or `apt-get install make` (Linux) |
| Compiler warnings → errors | `-Werror` flag | Fix warnings before building |

**Solution for compilation flags:**
```bash
# Build with relaxed flags (not recommended for production)
CFLAGS="-std=c99 -O2 -Wall" make
```

---

## Runtime Issues

### Low Throughput

**Symptom:** Throughput < 100 MiB/s on local SSD

**Diagnostic:**
```bash
# Test with smaller profile
vframetest -w FULLHD-24bit -t 1 -n 100 test-data

# Increase threads
vframetest -w FULLHD-24bit -t 8 -n 100 test-data

# Test with 4K
vframetest -w 4K-24bit -t 4 -n 100 test-data
```

**Common causes:**
1. **Profile too large** → Use smaller profile (HD instead of 4K)
2. **Insufficient threads** → Try `-t 4`, `-t 8`, `-t 16`
3. **Slow storage** → Check disk speed (SMART status)
4. **System load** → Run `top` and check CPU usage

**Resolution:**
```bash
# If using Buffered I/O (not Direct I/O), may be slower
# Check output for "I/O mode: Buffered I/O"
# Try: vframetest -w FULLHD-24bit -t 4 -n 1000 test-data
```

### Frame Errors

**Symptom:** `Frames failed: X` > 0

**Diagnostic:**
```bash
# Run smaller test
vframetest -w FULLHD-24bit -n 50 /tmp/test

# Check filesystem
df -h /tmp/test

# Check permissions
touch /tmp/test/test.txt && rm /tmp/test/test.txt
```

**Common causes:**
1. **Disk full** → Run `df -h` to check space
2. **Permission denied** → Check directory ownership: `ls -ld /path`
3. **Filesystem mounted read-only** → `mount | grep /path`
4. **NFS mount issues** → `mount | grep nfs` or `showmount -e nfs-server`

**Resolution:**
```bash
# Free up space
rm -rf /path/to/test-data/*

# Fix permissions
chmod 755 /path/to/test-data
chown $USER:$GROUP /path/to/test-data

# Check NFS
showmount -e nfs-server
mount -t nfs nfs-server:/export /mnt/nfs-mount
```

### TUI Not Displaying (v25.14.0+)

**Symptom:** `--tui` flag produces text output instead of dashboard

**Diagnostic:**
```bash
# Check terminal support
echo $TERM

# Test terminal capability
tput colors
```

**Common causes:**
1. **Terminal doesn't support ANSI codes** → Unsupported terminal emulator
2. **SSH session** → May not support TUI over limited SSH terminal
3. **Windows** → TUI not available on Windows (intentional)
4. **TERM not set** → Terminal type not recognized

**Resolution:**
```bash
# Set terminal type
export TERM=xterm-256color
vframetest --tui -w 4K-24bit -n 100 test-data

# Update terminal emulator (macOS: use iTerm2 or similar)
# Windows: Use WSL2 or text output (no TUI)

# Test with basic terminal
screen vframetest --tui -w FULLHD-24bit -n 100 test-data
```

### Slow NFS/SMB Performance

**Symptom:** `Filesystem: NFS` or `SMB`, throughput < 50 MiB/s

**Diagnostic:**
```bash
# Check mount type
mount | grep -E "(nfs|smb|cifs)"

# Test network connectivity
ping nfs-server
iperf3 -c nfs-server  # Requires iperf3 installed

# Check NFS version
nfsstat -l  # Linux only
```

**Common causes:**
1. **NFS version too old** (NFSv3 slower than NFSv4)
2. **Network saturated** → Other heavy traffic
3. **Server overloaded** → Too many clients
4. **MTU mismatch** → Network fragmentation

**Resolution:**
```bash
# Use NFSv4 (faster than v3)
mount -t nfs4 nfs-server:/export /mnt/nfs

# Reduce thread count for NFS (network constraint)
vframetest -w FULLHD-24bit -t 2 -n 500 /mnt/nfs  # vs -t 8

# Check MTU (should be 1500 on most networks)
ip link show | grep mtu

# Monitor NFS performance
nfsiostat 1  # Linux: shows NFS statistics
```

---

## Version-Specific Issues

### v25.14.0 (Phase 4A TUI)

**Issue:** TUI freezes or becomes unresponsive

**Cause:** Terminal doesn't support rapid updates

**Solution:**
```bash
# Reduce update frequency (if supported in future versions)
# For now, use text output without --tui flag
vframetest -w 4K-24bit -n 1000 test-data  # No --tui
```

### v25.13.0 (Phase 3 NFS/SMB Detection)

**Issue:** Filesystem detected as `LOCAL` when it's actually NFS

**Cause:** Unusual mount configuration or custom filesystem

**Diagnostic:**
```bash
mount | grep test-data
stat test-data
```

**Solution:**
- May be a bind mount or overlay
- Test performance anyway; vframetest still measures correctly
- Report issue if behavior is incorrect

### v25.12.0 (Phase 2 Output)

**Issue:** JSON output doesn't parse

**Cause:** Incompatible JSON format in older version

**Solution:**
```bash
# Upgrade to v25.14.0
brew upgrade ssotoa70/vframetest/vframetest

# Or, use CSV format (more stable)
vframetest --csv result.csv -w 4K-24bit -n 100 test-data
```

---

## Reporting Issues

If you encounter a problem not listed above:

1. **Gather diagnostic information:**
   ```bash
   vframetest --version
   uname -a
   df -h test-directory
   mount | grep test-directory
   ```

2. **Run with verbose output:**
   ```bash
   vframetest -w FULLHD-24bit -n 10 test-data 2>&1 | tee debug.log
   ```

3. **Create GitHub issue:**
   - Go to: https://github.com/ssotoa70/vframetest/issues
   - Include: vframetest version, OS version, test command, full output

---

**Last Updated:** 2025-11-30
**See also:** [[Operations-Runbook]], [[Installation-and-Deployment]]
