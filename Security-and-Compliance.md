# Security & Compliance

> **Current stable version:** v25.14.0
> **Last updated from branch:** main

---

## Data Handling

### Input Data

vframetest generates synthetic frame data for I/O testing. **No production data is required or used.**

### Output Data

Test results contain:
- Frame count and success metrics
- Throughput measurements (MiB/s)
- Filesystem type (LOCAL, NFS, SMB)
- Latency percentiles
- I/O mode used (Direct vs Buffered)

**No sensitive data is collected or stored.**

---

## Filesystem Security

### Direct I/O Behavior

When Direct I/O is used (preferred mode):
- Data bypasses kernel page cache
- Improves performance on storage arrays
- More accurate measurement of storage performance
- Works with local, NFS, and SMB filesystems

### Permissions

vframetest requires write access to the test directory:

```bash
# Create test directory with proper permissions
mkdir -p /var/lib/vframetest-tests
chmod 755 /var/lib/vframetest-tests

# Run test with appropriate user
vframetest -w 4K-24bit -n 100 /var/lib/vframetest-tests
```

### File Cleanup

By default, test files are **not automatically deleted** after completion.

```bash
# Manual cleanup
rm -rf /var/lib/vframetest-tests/*

# Or use find
find /var/lib/vframetest-tests -type f -delete
```

---

## Network Security (Phase 3+)

When testing NFS or SMB filesystems:

### NFS Considerations

- Ensure NFSv4 with Kerberos authentication if available
- Keep NFS server and clients updated
- Use NFS with TLS/encryption for sensitive environments
- vframetest does not access sensitive data, only performance metrics

### SMB Considerations

- Use SMBv3 (more secure than v2)
- Enable encryption: SMB signing and encryption
- Authenticate with appropriate credentials
- vframetest does not transmit credentials; use existing mount

---

## Code Security

### Dependencies

vframetest has **minimal external dependencies:**
- **C runtime library** (standard)
- **POSIX threads** (pthreads, standard on Unix-like systems)
- **No third-party libraries**

This minimizes attack surface and makes security auditing straightforward.

### Compiler Flags

```makefile
CFLAGS = -std=c99 -O2 -Wall -Werror -Wpedantic -pedantic-errors
```

- `-Wall -Werror`: All warnings enabled, treated as errors
- `-Wpedantic`: Strict POSIX compliance
- **Result:** Code is strict and secure by design

### Buffer Safety

- All string operations use `strncpy`, `snprintf` (bounded)
- No unbounded `strcpy` or `sprintf`
- Frame buffers are fixed-size
- Array access is bounds-checked

---

## Compliance

### License

vframetest is distributed under **GNU General Public License v2 (GPLv2)**.

- **Origin**: Extended from Tuxera Inc. / SGI implementation
- **Rights**: Open source, freely usable and modifiable
- **Obligations**: Must include license with distributions

See [COPYING](https://github.com/ssotoa70/vframetest/blob/main/COPYING) for full text.

### Enterprise Compliance

vframetest is suitable for:
- ✅ **Internal benchmarking** – No data exfiltration
- ✅ **Performance testing** – Non-destructive workload
- ✅ **CI/CD integration** – Automated infrastructure validation
- ✅ **Compliance testing** – Verify storage SLAs

### Audit Trail

To maintain audit trail for compliance:

```bash
# Log test execution
vframetest --json result.json -w 4K-24bit -n 1000 test-data
vframetest --csv result.csv -w 4K-24bit -n 1000 test-data

# Archive results with date
mkdir -p /var/log/vframetest/$(date +%Y-%m-%d)
cp result.json result.csv /var/log/vframetest/$(date +%Y-%m-%d)/
```

---

## Security Recommendations

### Best Practices

1. **Run with appropriate user privileges**
   ```bash
   # Don't run as root unless necessary
   sudo -u storage-user vframetest -w 4K-24bit -n 1000 /mnt/test
   ```

2. **Use dedicated test directories**
   ```bash
   mkdir -p /var/lib/vframetest-tests
   chown vframetest:vframetest /var/lib/vframetest-tests
   chmod 750 /var/lib/vframetest-tests
   ```

3. **Verify binary integrity**
   ```bash
   # Check SHA256 from GitHub release
   sha256sum vframetest
   # Compare with release page
   ```

4. **Keep software updated**
   ```bash
   brew update && brew upgrade ssotoa70/vframetest/vframetest
   ```

---

## Reporting Security Issues

If you discover a security vulnerability:

1. **Do not create a public GitHub issue**
2. **Email**: [Create issue with `security` label](https://github.com/ssotoa70/vframetest/security/advisories)
3. **Include**: Description, impact assessment, suggested mitigation
4. **Allow**: 7-30 days for response before public disclosure

---

**Last Updated:** 2025-11-30
**See also:** [[Operations-Runbook]]
