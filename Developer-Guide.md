# Developer Guide

> **Current stable version:** v25.14.0 (Phase 4A)
> **Last updated from branch:** main
> **For developers extending or contributing to vframetest**

---

## Project Layout

```
vframetest/
├── src/                          # Source code
│   ├── frametest.c              # Main CLI entry point
│   ├── frame.c/h                # Core frame I/O operations
│   ├── profile.c/h              # Profile definitions (DPX, EXR, etc.)
│   ├── histogram.c/h            # Error statistics & histograms
│   ├── tester.c/h               # Test execution & threading
│   ├── tui*.c/h                 # TUI modules (v25.14.0+)
│   │   ├── tui.c/h              # Core TUI implementation
│   │   ├── tui_state.c/h        # State management
│   │   ├── tui_render.c/h       # Rendering engine
│   │   └── tui_input.c/h        # Keyboard input
│   ├── tty.c/h                  # TTY abstraction layer
│   └── screen.c/h               # Platform-specific screen control
├── tests/                        # Test suite
│   ├── test_*.c                 # Unit tests
│   ├── Makefile                 # Test build rules
│   └── test_tui.c               # TUI unit tests (v25.14.0+)
├── docs/                         # Documentation
│   ├── CHANGELOG.md             # Version history
│   ├── ARCHITECTURE.md          # System design
│   ├── ROADMAP.md               # Planned features
│   └── *.md                      # Other guides
├── Makefile                      # Build system
├── CONTRIBUTORS.md              # Contributor recognition
├── README.md                     # Project overview
└── COPYING                       # GPL v2 license
```

---

## Build & Test

### Build for Current Platform

```bash
cd vframetest
make clean
make              # Build binary to build/vframetest
```

### Build for Specific Platform

```bash
# macOS arm64 (Apple Silicon)
CFLAGS="-arch arm64" make

# macOS x86_64 (Intel)
CFLAGS="-arch x86_64" make

# Linux
gcc -std=c99 -O2 -Wall -Werror src/*.c -o vframetest -pthread

# Windows (MinGW)
mingw32-make
```

### Run Tests

```bash
# All tests
make test

# Specific test
./tests/test_frame

# With coverage report
make coverage
```

### Clean Build Artifacts

```bash
make clean
make -C tests clean
```

---

## Working with Feature Branches

### Phase 4B – Cross-Platform Build Support

Available on branch: `feat/phase4b-cross-platform`

```bash
git checkout feat/phase4b-cross-platform
make clean && make
make test
```

**Features in this branch:**
- REST API stubs
- Platform-specific build improvements
- Cross-platform CI/CD enhancements

**Note:** Not in v25.14.0 stable release yet.

### Phase 4C – Testing & Refinements

Available on branch: `feat/phase4c-testing-refinements`

```bash
git checkout feat/phase4c-testing-refinements
make clean && make
make test
```

**Features in this branch:**
- HTML report generation
- Enhanced test infrastructure
- Input handling improvements

**Note:** Not in v25.14.0 stable release yet.

---

## Code Style & Standards

### Formatting

**Use clang-format for consistency:**

```bash
clang-format -style="{IndentWidth: 4, UseTab: Never}" src/frame.c
```

### Compilation Standards

- **C Standard:** C99 (`-std=c99`)
- **Warnings:** All warnings enabled, treated as errors (`-Wall -Werror`)
- **Portability:** POSIX-compliant (macOS, Linux, Windows with MinGW)

### Compiler Flags (from Makefile)

```
CFLAGS += -std=c99 -O2 -Wall -Werror -Wpedantic -pedantic-errors
LDFLAGS += -pthread
```

---

## Adding a New Feature

### Step 1: Create Feature Branch

```bash
git checkout main
git pull origin main
git checkout -b feat/my-feature
```

### Step 2: Implement Feature

```bash
# Edit src files, add tests
vim src/frame.c
vim tests/test_frame.c
```

### Step 3: Test Locally

```bash
make clean && make && make test
```

**Must pass:**
- Zero compiler warnings
- All unit tests
- Platform compatibility (macOS, Linux, Windows if applicable)

### Step 4: Commit with Clear Message

```bash
git commit -m "feat: add descriptive title

- Explain what was added
- Why it was needed
- Any breaking changes (if applicable)

See [[Design-Decisions-ADR-Log]] for architectural rationale."
```

### Step 5: Create Pull Request

Push branch to GitHub and create PR with:
- Description of changes
- Link to any related issues
- Testing checklist
- For major features, reference ADR

---

## Key Modules & Extension Points

### Frame Generation (src/frame.c)

Where frame data is created and I/O operations performed.

**To add a new frame format:**
1. Add profile definition to `src/profile.c`
2. Implement frame generation in `src/frame.c`
3. Add unit tests in `tests/test_frame.c`

**Example (DPX profile added in v25.13.1):**
```c
// src/profile.c
{ "DPX-4K-10bit", PROF_DPX, 3840, 2160, 4, 8192 },

// src/frame.c
if (prof.prof == PROF_DPX) {
    // DPX-specific generation
}
```

### Error Tracking (src/histogram.c)

Where per-frame errors are collected and analyzed.

**To add new error types:**
1. Define error codes in `src/frametest.h`
2. Track in `src/frame.c` error handling
3. Aggregate in `src/histogram.c`
4. Export in output format (JSON, CSV, etc.)

### TUI Rendering (src/tui_render.c – v25.14.0+)

Where TUI dashboard is rendered every 100ms.

**To modify TUI display:**
1. Update metric fields in `src/tui_state.h`
2. Add rendering logic in `src/tui_render.c`
3. Add tests in `tests/test_tui.c`

**Architecture:**
- State is updated by worker threads (atomic operations)
- Rendering is single-threaded (reads state)
- No locks needed due to atomic semantics

---

## Testing Strategy

### Unit Tests

Located in `tests/test_*.c`

**Example (tests/test_profile.c):**
```c
int test_profile_dpx_4k_10bit(void) {
    profile_t prof = profile_get_by_name("DPX-4K-10bit");
    
    TEST_ASSERT_EQ(prof.bytes_per_pixel, 4);
    TEST_ASSERT_EQ(prof.header_size, 8192);
    TEST_ASSERT_EQ(prof.width, 3840);
    
    return 0;
}
```

### Integration Tests

Full-system tests in `tests/test_integration.c` (Phase 4C branch)

**Example:**
```bash
vframetest -w FULLHD-24bit -n 100 /tmp/test-data
# Verify success rate, frame count, output format
```

### Cross-Platform Testing

**GitHub Actions CI/CD** automatically tests:
- macOS (arm64, x86_64)
- Linux (GCC)
- Windows (MinGW)

All must pass before merge.

---

## Performance Considerations

### Benchmarking Your Changes

```bash
# Baseline
make clean && make
time vframetest -w 4K-24bit -n 10000 test-data

# After changes
git checkout your-feature-branch
make clean && make
time vframetest -w 4K-24bit -n 10000 test-data

# Compare real, user, sys times
```

### TUI Performance (v25.14.0+)

Target: < 1% CPU overhead for TUI operations

**Profiling:**
```bash
vframetest --tui -w 4K-24bit -n 10000 test-data
# Monitor with 'top', 'Activity Monitor' (macOS), or 'Task Manager' (Windows)
```

---

## Debugging

### Enable Debug Output

Edit `src/frametest.c` and add:
```c
#define DEBUG 1
```

### Valgrind (Memory Leaks on Linux)

```bash
valgrind --leak-check=full ./build/vframetest -w FULLHD-24bit -n 10 /tmp/test
```

### GDB (Debugger)

```bash
gdb ./build/vframetest
(gdb) run -w FULLHD-24bit -n 10 /tmp/test
(gdb) bt              # backtrace
(gdb) print variable  # inspect value
```

---

## Common Contribution Patterns

### Adding a New CLI Flag

1. **Define in `src/frametest.h`:**
   ```c
   typedef struct {
       // ... existing fields ...
       int my_new_flag;  // Add here
   } opts_t;
   ```

2. **Parse in `src/frametest.c`:**
   ```c
   { "my-flag", no_argument, 0, 'M' },
   ```

3. **Document in help:**
   ```c
   { "my-flag", "Description of flag" },
   ```

### Adding a New Output Format

1. **Create output function in `src/report.c`:**
   ```c
   void report_myformat(opts_t *opts, bench_result_t *result) { ... }
   ```

2. **Call from main loop in `src/frametest.c`:**
   ```c
   if (opts->myformat) report_myformat(opts, &result);
   ```

3. **Add test coverage in `tests/test_report.c`**

---

## Version Management

### Updating Version

```bash
# Edit Makefile
MAJOR=25
MINOR=14
PATCH=1  # Increment PATCH for bug fixes, MINOR for features, MAJOR for major changes

make      # Rebuild with new version
make test
```

### Creating Release

```bash
git tag v25.14.1 -m "Release message"
git push origin v25.14.1
```

---

**Last Updated:** 2025-11-30
**See also:** [[Architecture-Deep-Dive]], [[Design-Decisions-ADR-Log]]
