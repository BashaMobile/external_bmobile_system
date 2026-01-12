# Testing Guide

This guide covers testing strategies, procedures, and best practices for the B-Mobile System to ensure quality, stability, and compatibility.

## Testing Overview

### Testing Types

#### Build Testing
- **Unit Tests**: Individual component testing
- **Integration Tests**: Build system integration
- **System Tests**: Full Android system testing

#### Runtime Testing
- **Functional Tests**: App functionality verification
- **Compatibility Tests**: Device and Android version compatibility
- **Performance Tests**: Speed, memory, and battery usage

#### Manual Testing
- **User Experience Tests**: Usability and interface testing
- **Edge Case Tests**: Unusual scenarios and error conditions

## Build Testing

### Automated Build Tests

#### Android.bp Validation
```bash
# Validate Blueprint syntax
python build/make/tools/check_android_bp.py external/bmobile_system/Android.bp

# Check for common errors
python build/make/tools/validate_build_config.py external/bmobile_system/
```

#### Config.mk Validation
```bash
# Validate Make configuration
make validate_config CONFIG_FILE=external/bmobile_system/config.mk

# Check variable consistency
bash external/bmobile_system/validate_config.sh
```

#### APK Validation
```bash
# Verify APK integrity
for apk in clock/*.apk email/*.apk locklock/*.apk music/*.apk; do
    echo "Validating $apk..."
    apksigner verify --verbose "$apk" || echo "FAILED: $apk"
done
```

### Build Integration Tests

#### Module Build Test
```bash
# Test individual module builds
mmm external/bmobile_system/ -j$(nproc)

# Verify build output
ls -la $OUT/system/app/ | grep -E "(Chrono|Thunderbird|LockLock|Booming)"
```

#### Full System Build Test
```bash
# Complete system build with B-Mobile System
make clean
make -j$(nproc) systemimage BMOBILE_SYSTEM=true

# Verify system image contents
find $OUT/system/app/ -name "*Chrono*" -o -name "*Thunderbird*" -o -name "*LockLock*" -o -name "*Booming*"
```

#### Incremental Build Test
```bash
# Test incremental builds
touch external/bmobile_system/Android.bp
make -j$(nproc) systemimage

# Verify only affected modules rebuilt
grep "Chrono\|Thunderbird\|LockLock\|Booming" $OUT/build.log
```

## Runtime Testing

### Device Testing Setup

#### Test Device Preparation
```bash
# Enable developer options
adb shell settings put global development_settings_enabled 1

# Enable USB debugging
adb shell settings put global adb_enabled 1

# Disable animations for faster testing
adb shell settings put global window_animation_scale 0
adb shell settings put global transition_animation_scale 0
adb shell settings put global animator_duration_scale 0
```

#### Test Environment Setup
```bash
# Install test APKs
adb install -r $OUT/system/app/Chrono/Chrono.apk
adb install -r $OUT/system/app/Thunderbird/Thunderbird.apk
adb install -r $OUT/system/app/LockLock/LockLock.apk
adb install -r $OUT/system/app/Booming/Booming.apk

# Grant necessary permissions
adb shell pm grant com.example.chrono android.permission.WAKE_LOCK
adb shell pm grant com.mardous.booming android.permission.READ_EXTERNAL_STORAGE
```

### Functional Testing

#### App Launch Tests
```bash
# Test app launches
adb shell am start -n com.example.chrono/.MainActivity
sleep 2
adb shell am force-stop com.example.chrono

adb shell am start -n net.thunderbird.android/.MainActivity
sleep 2
adb shell am force-stop net.thunderbird.android

adb shell am start -n nethical.locklock/.MainActivity
sleep 2
adb shell am force-stop nethical.locklock

adb shell am start -n com.mardous.booming/.MainActivity
sleep 2
adb shell am force-stop com.mardous.booming
```

#### Permission Tests
```bash
# Verify permissions granted
adb shell dumpsys package com.example.chrono | grep permission

# Test permission-dependent features
adb shell pm grant com.mardous.booming android.permission.WRITE_EXTERNAL_STORAGE
adb shell am start -n com.mardous.booming/.SettingsActivity
```

#### Basic Functionality Tests
```bash
# Test Chrono alarm scheduling
adb shell am broadcast -a com.example.chrono.ALARM_SCHEDULE --es time "10:00"

# Test Thunderbird account setup
adb shell am start -a android.intent.action.MAIN -c android.intent.category.LAUNCHER -n net.thunderbird.android/.AccountSetupActivity

# Test LockLock app locking
adb shell am broadcast -a nethical.locklock.LOCK_APP --es package "com.example.testapp"

# Test Booming music scanning
adb shell am broadcast -a com.mardous.booming.SCAN_MUSIC
```

## Compatibility Testing

### Android Version Testing

#### Multi-Version Testing Matrix
```bash
# Test on different Android versions
ANDROID_VERSIONS=("11" "12" "12L" "13" "14")

for version in "${ANDROID_VERSIONS[@]}"; do
    echo "Testing on Android $version..."
    # Flash appropriate system image
    fastboot flash system system-$version.img
    fastboot reboot
    adb wait-for-device

    # Run compatibility tests
    bash run_compatibility_tests.sh $version
done
```

#### API Level Compatibility
```bash
# Check target SDK versions
for apk in clock/*.apk email/*.apk locklock/*.apk music/*.apk; do
    echo "APK: $apk"
    aapt dump badging "$apk" | grep -E "(targetSdkVersion|minSdkVersion)"
done
```

### Device Compatibility Testing

#### Architecture Testing
```bash
# Test on different architectures
ARCHITECTURES=("arm64-v8a" "armeabi-v7a" "x86" "x86_64")

for arch in "${ARCHITECTURES[@]}"; do
    echo "Testing on $arch..."
    # Configure for specific architecture
    lunch lineage_device-${arch}-userdebug
    make -j$(nproc) systemimage

    # Test on appropriate device/emulator
    run_device_tests.sh $arch
done
```

#### Screen Density Testing
```bash
# Test on different screen densities
DENSITIES=("ldpi" "mdpi" "hdpi" "xhdpi" "xxhdpi" "xxxhdpi")

for density in "${DENSITIES[@]}"; do
    echo "Testing on $density..."
    # Set device density
    adb shell wm density $density

    # Run UI tests
    run_ui_tests.sh $density

    # Reset density
    adb shell wm density reset
done
```

## Performance Testing

### Memory Usage Testing
```bash
# Monitor memory usage
adb shell dumpsys meminfo com.example.chrono | grep -E "(TOTAL|Native Heap|Dalvik Heap)"

# Memory leak testing
for i in {1..100}; do
    adb shell am start -n com.example.chrono/.MainActivity
    sleep 1
    adb shell am force-stop com.example.chrono
done

# Check for memory leaks
adb shell dumpsys meminfo com.example.chrono | grep "leak"
```

### Battery Usage Testing
```bash
# Monitor battery usage
adb shell dumpsys batterystats | grep -A 10 -B 10 chrono

# Battery drain test
adb shell am start -n com.example.chrono/.MainActivity
sleep 300  # 5 minutes
adb shell dumpsys battery

# Background battery usage
adb shell am force-stop com.example.chrono
adb shell dumpsys batterystats | grep chrono
```

### CPU Usage Testing
```bash
# Monitor CPU usage
adb shell top -m 10 | grep -E "(chrono|thunderbird|locklock|booming)"

# CPU profiling
adb shell am profile start com.example.chrono
sleep 30
adb shell am profile stop com.example.chrono
adb pull /data/local/tmp/chrono.trace /tmp/
```

### Startup Time Testing
```bash
# Measure app startup time
START_TIME=$(date +%s%3N)
adb shell am start -n com.example.chrono/.MainActivity
sleep 2
adb shell pidof com.example.chrono
END_TIME=$(date +%s%3N)
echo "Startup time: $((END_TIME - START_TIME)) ms"
```

## Automated Testing

### Test Script Templates

#### Basic Test Runner
```bash
#!/bin/bash
# run_tests.sh

set -e

echo "Running B-Mobile System Tests..."

# Build tests
echo "1. Running build tests..."
mmm external/bmobile_system/
python build/make/tools/check_android_bp.py external/bmobile_system/Android.bp

# APK validation
echo "2. Validating APKs..."
for apk in clock/*.apk email/*.apk locklock/*.apk music/*.apk; do
    apksigner verify "$apk" || exit 1
done

# Runtime tests
echo "3. Running runtime tests..."
adb install -r $OUT/system/app/Chrono/Chrono.apk
adb shell am start -n com.example.chrono/.MainActivity
sleep 3
adb shell am force-stop com.example.chrono

echo "All tests passed!"
```

#### CI/CD Integration
```yaml
# .github/workflows/test.yml
name: B-Mobile System Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python
      uses: actions/setup-python@v2
      with:
        python-version: '3.8'
    - name: Install dependencies
      run: pip install -r requirements-test.txt
    - name: Run build tests
      run: python build/make/tools/check_android_bp.py external/bmobile_system/Android.bp
    - name: Run APK validation
      run: |
        for apk in external/bmobile_system/clock/*.apk; do
          apksigner verify "$apk" || exit 1
        done
    - name: Run configuration tests
      run: make validate_config CONFIG_FILE=external/bmobile_system/config.mk
```

## Manual Testing Checklists

### Pre-Release Checklist
- [ ] All automated tests pass
- [ ] Build succeeds on all target architectures
- [ ] Apps install without errors on test devices
- [ ] Basic functionality works on all apps
- [ ] No crashes or ANRs during testing
- [ ] Permissions requested appropriately
- [ ] Battery usage within acceptable limits
- [ ] Memory usage stable over time
- [ ] UI renders correctly on different screen sizes
- [ ] Apps work in both portrait and landscape
- [ ] Accessibility features functional
- [ ] Multi-user mode support (if applicable)

### App-Specific Test Cases

#### Chrono Testing Checklist
- [ ] App launches without crash
- [ ] Time displays correctly
- [ ] Alarm can be set and scheduled
- [ ] Timer functions work
- [ ] Stopwatch accurate
- [ ] World clock displays multiple time zones
- [ ] Settings persist across reboots
- [ ] Battery optimization doesn't break alarms

#### Thunderbird Testing Checklist
- [ ] App launches and shows setup wizard
- [ ] Email account can be configured
- [ ] Emails can be sent and received
- [ ] Multiple accounts supported
- [ ] Attachments work
- [ ] Search functionality works
- [ ] Settings sync across devices
- [ ] Push notifications functional

#### LockLock Testing Checklist
- [ ] App launches and requests accessibility permission
- [ ] Apps can be locked/unlocked
- [ ] PIN/pattern authentication works
- [ ] Biometric authentication functional
- [ ] Intruder detection captures attempts
- [ ] Fake cover disguises locked apps
- [ ] Emergency override functions

#### Booming Testing Checklist
- [ ] App launches and requests storage permission
- [ ] Music library scans correctly
- [ ] Playback controls work
- [ ] Equalizer adjustments apply
- [ ] Playlist creation/management works
- [ ] Audio quality settings apply
- [ ] Sleep timer functions
- [ ] Lyrics display (if available)

## Test Result Documentation

### Test Report Template
```markdown
# B-Mobile System Test Report

## Test Information
- **Date**: YYYY-MM-DD
- **Tester**: [Name]
- **Device**: [Device Model]
- **Android Version**: [Version]
- **Build**: [Build Number]

## Test Results Summary
- **Total Tests**: X
- **Passed**: X
- **Failed**: X
- **Blocked**: X

## Detailed Results

### Chrono
| Test Case | Status | Notes |
|-----------|--------|-------|
| App Launch | ✅ PASS | Launches in <2 seconds |
| Alarm Setting | ✅ PASS | Alarm scheduled correctly |
| Time Display | ✅ PASS | Accurate time display |

### Thunderbird
| Test Case | Status | Notes |
|-----------|--------|-------|
| Account Setup | ✅ PASS | IMAP account configured |
| Email Sync | ✅ PASS | Emails sync within 30 seconds |
| Send Email | ✅ PASS | Email sent successfully |

### Issues Found
1. **Issue #1**: Description and reproduction steps
2. **Issue #2**: Description and reproduction steps

## Recommendations
- [ ] Fix identified issues
- [ ] Improve test coverage
- [ ] Add performance benchmarks
- [ ] Document known limitations
```

## Performance Benchmarks

### Baseline Measurements
```bash
# Establish performance baselines
echo "Establishing performance baselines..."

# App startup times
for app in com.example.chrono net.thunderbird.android nethical.locklock com.mardous.booming; do
    START=$(date +%s%3N)
    adb shell am start -n $app/.MainActivity
    sleep 2
    END=$(date +%s%3N)
    echo "$app startup: $((END-START))ms"
    adb shell am force-stop $app
done

# Memory usage baselines
for app in com.example.chrono net.thunderbird.android nethical.locklock com.mardous.booming; do
    adb shell am start -n $app/.MainActivity
    sleep 5
    MEM=$(adb shell dumpsys meminfo $app | grep TOTAL | awk '{print $2}')
    echo "$app memory: ${MEM}KB"
    adb shell am force-stop $app
done
```

### Regression Testing
```bash
# Compare against baselines
bash run_performance_tests.sh > performance_results.txt
python compare_baselines.py performance_results.txt baselines.json
```

## Security Testing

### Permission Audit
```bash
# Audit app permissions
for apk in clock/*.apk email/*.apk locklock/*.apk music/*.apk; do
    echo "Permissions for $apk:"
    aapt dump permissions "$apk"
    echo "---"
done
```

### Security Vulnerability Scanning
```bash
# Run security scans
for apk in clock/*.apk email/*.apk locklock/*.apk music/*.apk; do
    echo "Scanning $apk for vulnerabilities..."
    # Use appropriate security scanning tool
    mobsfscan "$apk" || echo "Security scan failed for $apk"
done
```

## Continuous Integration

### Automated Test Pipeline
```yaml
# Jenkins/GitLab CI configuration
stages:
  - build
  - test
  - validate
  - deploy

build_job:
  stage: build
  script:
    - make -j$(nproc) systemimage
  artifacts:
    paths:
      - $OUT/system.img

test_job:
  stage: test
  script:
    - bash run_tests.sh
  dependencies:
    - build_job

validate_job:
  stage: validate
  script:
    - python validate_config.py
    - apksigner verify *.apk
  dependencies:
    - build_job

deploy_job:
  stage: deploy
  script:
    - # Deploy to test devices or release
  dependencies:
    - test_job
    - validate_job
```

## Best Practices

### Test Organization
- Keep tests modular and reusable
- Use descriptive test names
- Document test prerequisites and setup
- Maintain test data separately from code

### Test Maintenance
- Update tests when code changes
- Remove obsolete tests
- Keep test environments consistent
- Document test failures and fixes

### Quality Assurance
- Test on real devices, not just emulators
- Include edge cases in test scenarios
- Monitor test execution time
- Review test coverage regularly

### Reporting and Tracking
- Document all test results
- Track test failures over time
- Report trends and patterns
- Use test results to improve code quality

---

*This testing guide ensures the B-Mobile System meets quality standards and provides reliable functionality across different Android devices and versions. Regular testing helps maintain stability and catch issues early in the development process.*