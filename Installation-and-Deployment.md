# Installation & Deployment

> **Current stable version:** v25.14.0
> **Last updated from branch:** main

---

## Supported Platforms

| Platform | Version | TUI Support | Status |
|----------|---------|-------------|--------|
| **macOS** | 10.15+ (arm64, x86_64) | ✅ Full | Fully supported |
| **Linux** | Ubuntu 18.04+, RHEL 8+ | ✅ Full | Fully supported |
| **Windows** | 10/11 (x86_64) | ⚠️ Text-only | Supported (graceful fallback) |

---

## Installation Methods

### macOS (Homebrew) – Recommended

```bash
# Add tap
brew tap ssotoa70/vframetest https://github.com/ssotoa70/vframetest

# Install latest version
brew install vframetest

# Verify
vframetest --version
# Output: vframetest v25.14.0
```

### Linux (Pre-built Binaries)

```bash
# Download v25.14.0 (example)
wget https://github.com/ssotoa70/vframetest/releases/download/v25.14.0/vframetest-25.14.0-linux-x86_64

# Make executable
chmod +x vframetest-25.14.0-linux-x86_64

# Move to PATH
sudo mv vframetest-25.14.0-linux-x86_64 /usr/local/bin/vframetest

# Verify
vframetest --version
```

### Windows (Pre-built Binaries)

```powershell
# Download v25.14.0 from GitHub Releases
# https://github.com/ssotoa70/vframetest/releases

# Extract and add to PATH
```

### From Source

**Requirements:** GCC, Make, POSIX environment

```bash
git clone https://github.com/ssotoa70/vframetest.git
cd vframetest
make
make test              # Run tests
sudo make install      # Optional: install system-wide
```

---

## Version-Specific Installation Notes

### v25.14.0 (Current – Phase 4A)

**New in this version:**
- TUI dashboard included in all builds
- TUI gracefully disabled on Windows
- All previous features from v25.13.1 included

**Install:**
```bash
brew install ssotoa70/vframetest/vframetest@25.14
```

### v25.13.1 (DPX/EXR Profiles)

**New in this version:**
- Professional frame profiles (DPX, EXR)
- Profile filtering (`--list-profiles-filter`)
- Byte size display in `--list-profiles`

**Install:**
```bash
brew install ssotoa70/vframetest/vframetest@25.13.1
```

### v25.13.0 (Phase 3 – NFS/SMB Detection)

**New in this version:**
- Automatic filesystem detection
- I/O mode switching
- Trend analysis

### v25.12.0 (Phase 2 – Output Enhancements)

**New in this version:**
- CSV/JSON export
- Graceful I/O fallback
- Enhanced output formatting

### v25.11.23 (Phase 1 – Error Tracking)

**Baseline version with:**
- Per-frame error tracking
- Comprehensive diagnostics
- Phase-specific metrics

---

## Verification

After installation, verify the binary works:

```bash
# Check version
vframetest --version

# Expected output (v25.14.0):
# vframetest v25.14.0

# Quick test
mkdir -p /tmp/vframetest-test
vframetest -w FULLHD-24bit -n 10 /tmp/vframetest-test

# Expected output:
# Frames failed: 0
# Frames succeeded: 10
# Success rate: 100.00%
```

---

## Upgrade Path

### From v25.13.1 → v25.14.0

```bash
# macOS
brew upgrade ssotoa70/vframetest/vframetest

# Verify
vframetest --version
# Output: vframetest v25.14.0
```

**Breaking Changes:** None. v25.14.0 is fully backward-compatible.

**New Features Available:**
- TUI dashboard: `vframetest --tui ...`
- All v25.13.1 and earlier features unchanged

### From Older Versions

Upgrading from versions < v25.13.0 recommended for:
- NFS/SMB optimization detection (v25.13.0+)
- Professional frame profiles (v25.13.1+)
- Real-time TUI monitoring (v25.14.0+)

---

## Build Configuration

### macOS Native Build

```bash
# Apple Silicon (arm64)
CFLAGS="-arch arm64" make

# Intel (x86_64)
CFLAGS="-arch x86_64" make

# Universal binary
lipo -create build/vframetest-arm64 build/vframetest-x86_64 -output vframetest-universal
```

### Linux Build

```bash
gcc -std=c99 -O2 -Wall -Werror src/*.c -o vframetest -pthread
```

### Windows Build

```bash
# Requires MinGW or MSYS2
mingw32-make
```

---

## Troubleshooting Installation

### "Command not found"

**Cause:** vframetest not in PATH

**Solution:**
```bash
# macOS/Linux
which vframetest      # Check if installed
echo $PATH            # Check PATH

# Add to PATH if needed
export PATH="/usr/local/bin:$PATH"
```

### "Permission denied"

**Cause:** Binary not executable

**Solution:**
```bash
chmod +x /path/to/vframetest
```

### "TUI not working"

**Cause:** Terminal doesn't support ANSI escape codes

**Solution:**
- Upgrade your terminal emulator
- Set `TERM=xterm-256color` or `TERM=screen-256color`
- Fall back to text output: run without `--tui` flag

For Windows, TUI is not available – use text output mode instead.

### "Build fails on Linux"

**Cause:** Missing build tools

**Solution:**
```bash
# Ubuntu/Debian
sudo apt-get install gcc make

# RHEL/CentOS
sudo yum install gcc make
```

---

**Last Updated:** 2025-11-30
**Next Review:** Phase 4B/4C deployment
