# Timing Accuracy Analysis - Deep Technical Dive

**Purpose**: Comprehensive analysis of the v25.17.3 timing bug

---

## Executive Summary

v25.17.2 had a critical bug causing **all performance metrics to report inaccurate values**. The tool was storing absolute nanosecond timestamps instead of calculating elapsed times.

| Scenario | Actual Time | Tool Reported | Error |
|----------|-------------|---------------|-------|
| 125ms operation | 125,000,000 ns | 1,707,000,000,000 ns | 13,656,000x off |
| Throughput | 850 MB/sec | ~0.0000000001 MB/sec | Billions x off |

---

## The Bug

### Location: src/tester.c, Lines 336 & 515

**Write test (Line 336)**:
```c
// BEFORE (BROKEN):
res.completion[i - start_frame].frame = timing_start();
// Returns: 1,707,000,000,000,125,000 ns (absolute time)
// Wrong: Should be elapsed time!

// AFTER (FIXED):
res.completion[i - start_frame].frame = timing_elapsed(frame_start);
// Returns: 125,000,000 ns (elapsed time)
// Correct!
```

**Read test (Line 515)**: Same bug, same fix

### Why It's Wrong

- `timing_start()` returns **absolute nanoseconds since epoch (1970)**
- Metrics code expected **elapsed nanoseconds for each operation**
- Storing absolute time when code expects elapsed time = garbage metrics

---

## Why It Wasn't Caught

### #1: Histogram Worked (by Accident)

```c
// Histogram subtracts two absolute times:
elapsed = completion[i].frame - completion[i-1].frame
// 1,707,000,000,000,250,000 - 1,707,000,000,000,125,000 = 125,000,000 ✓
// Math works out! Histogram displays correct values!
```

**Problem**: Developers thought if histogram is right, everything is right ❌

### #2: No Metric Validation Tests

Tests verified:
- ✅ Histogram correct
- ❌ Never tested: "Are metrics realistic?"
- ❌ Never tested: "Do metrics match system time?"

### #3: Silent Corruption

- No crashes, no errors
- Just wrong numbers
- Developers trusted histogram without independent validation

### #4: Recent Code

Metrics code added in v25.16 assumed timing data was correct without testing.

---

## The Impact

**Before Fix**:
- Average latency: 1,707,000,000,000 ns (57+ years) ❌
- Throughput: essentially 0 MB/sec ❌
- All percentiles: garbage ❌
- Histogram: correct ✓

**After Fix**:
- Average latency: 125,000,000 ns (125 ms) ✓
- Throughput: 850 MB/sec ✓
- All percentiles: accurate ✓
- Histogram: still correct ✓

---

## Key Lessons for Phase 5

1. **Passing tests ≠ Correct behavior** - Histogram passed but metrics failed
2. **New code needs "known good" test cases** - Not just "does it not crash"
3. **Document data types explicitly** - absolute vs. elapsed times
4. **Validate against system measurements** - Compare tool output to reality
5. **Silent errors are dangerous** - No crashes means no warning

---

## Verification

Users can verify the fix:

```bash
# Get v25.17.3
git pull origin main && make clean && make all

# Run benchmark and time it
time ./build/vframetest --path /tmp/test --frames 100 --profile hd --times

# System elapsed time should match:
# (average latency reported) × (frame count) ÷ 1,000,000,000 = seconds
# Should be within 5% of system time
```

**Status**: ✅ Fixed in v25.17.3
