# Development Guide

This guide provides information for developers working with the B-Mobile System codebase and build integration.

## Development Environment

### Prerequisites
- **Android Build Environment**: AOSP or LineageOS build setup
- **Java Development Kit**: JDK 11 or later
- **Python**: Version 3.8 or later for build scripts
- **Git**: Version control system
- **Android SDK/NDK**: Latest stable versions

### Environment Setup
```bash
# Clone AOSP/LineageOS source
repo init -u https://github.com/LineageOS/android.git -b lineage-20.0
repo sync

# Set up build environment
source build/envsetup.sh
lunch lineage_device-userdebug

# Clone external_bmobile_system
cd external/
git clone https://github.com/your-repo/external_bmobile_system.git bmobile_system
```

## Project Structure

### Directory Layout
```
external_bmobile_system/
├── wiki/                    # Documentation
├── Android.bp              # Build configuration
├── config.mk               # Make configuration
├── README.md               # Basic readme
├── clock/                  # Chrono app directory
│   └── chrono-v0.6.0-arm64-v8a.apk
├── email/                  # Thunderbird app directory
│   └── net.thunderbird.android_15.apk
├── locklock/               # LockLock app directory
│   └── nethical.locklock_2.apk
└── music/                  # Booming app directory
    └── com.mardous.booming_1040300.apk
```

### Build System Integration

#### Android.bp Structure
The Android.bp file defines prebuilt APK modules:

```javascript
prebuilt_apk {
    name: "AppName",
    apk: "path/to/app.apk",
    certificate: "platform",
    dex_preopt: {
        enabled: false,
    },
    privileged: false,
    product_specific: true,
}
```

#### Configuration Variables
Key variables in config.mk:

```makefile
# App list
BMOBILE_SYSTEM_APPS := Chrono Thunderbird LockLock Booming

# Build settings
BMOBILE_CERTIFICATE := platform
BMOBILE_DEX_PREOPT_ENABLED := false
BMOBILE_PRIVILEGED_APPS := false
BMOBILE_PRODUCT_SPECIFIC := true
```

## Development Workflow

### 1. Code Changes
```bash
# Create feature branch
git checkout -b feature/new-app-integration

# Make changes to Android.bp or config.mk
# Update documentation in wiki/

# Commit changes
git add .
git commit -m "Add new app integration"
```

### 2. Build Testing
```bash
# Clean build
make clean

# Build specific module
mmm external/bmobile_system/

# Full system build
make -j$(nproc) systemimage
```

### 3. Testing
```bash
# Flash to device/emulator
fastboot flash system $OUT/system.img

# Test app installation
adb shell pm list packages | grep -E "(chrono|thunderbird|locklock|booming)"
```

## Adding New Applications

### Step-by-Step Process

#### 1. Prepare APK
```bash
# Verify APK structure
aapt dump badging your-app.apk

# Check signing certificate
jarsigner -verify -verbose your-app.apk

# Analyze permissions
aapt dump permissions your-app.apk
```

#### 2. Create Directory Structure
```bash
# Create app directory
mkdir -p app_name/

# Copy APK
cp your-app.apk app_name/

# Verify placement
ls -la app_name/
```

#### 3. Update Android.bp
Add new prebuilt_apk module:

```javascript
// Your New App
prebuilt_apk {
    name: "YourApp",
    apk: "app_name/your-app.apk",
    certificate: "platform",  // or "shared" based on requirements
    dex_preopt: {
        enabled: false,
    },
    privileged: false,  // true if system app needed
    product_specific: true,
}
```

#### 4. Update config.mk
Add to app list:

```makefile
BMOBILE_SYSTEM_APPS := \
    Chrono \
    Thunderbird \
    LockLock \
    Booming \
    YourApp
```

#### 5. Update Documentation
```bash
# Update wiki/Apps.md with new app information
# Update wiki/Home.md if needed
# Update version numbers and changelogs
```

### APK Requirements

#### Signing Requirements
- **Platform Certificate**: For system apps requiring special permissions
- **Shared Certificate**: For apps sharing data with system components
- **Media Certificate**: For media-related applications

#### Permission Analysis
```bash
# Check dangerous permissions
aapt dump permissions your-app.apk | grep "permission:"

# Verify signature scheme
apksigner verify --verbose your-app.apk
```

#### Size Optimization
```bash
# Check APK size
ls -lh your-app.apk

# Analyze APK contents
apkanalyzer manifest print your-app.apk
```

## Modifying Existing Applications

### Version Updates
```bash
# Backup current APK
cp clock/chrono-current.apk clock/chrono-current.apk.backup

# Replace with new version
cp chrono-v0.7.0-arm64-v8a.apk clock/

# Update Android.bp if needed
# APK path remains the same, no changes required
```

### Configuration Changes
```javascript
// Example: Enable DEX preoptimization for performance
prebuilt_apk {
    name: "Booming",
    apk: "music/com.mardous.booming_1040300.apk",
    certificate: "platform",
    dex_preopt: {
        enabled: true,  // Changed from false
    },
    privileged: false,
    product_specific: true,
}
```

## Build System Integration

### Device-Specific Configuration
```makefile
# In device makefile
PRODUCT_PACKAGES += \
    $(BMOBILE_SYSTEM_APPS)

# Device-specific overrides
BMOBILE_CERTIFICATE := shared
BMOBILE_PRIVILEGED_APPS := true
```

### Multi-Device Support
```makefile
# Conditional inclusion
ifeq ($(TARGET_DEVICE), device1)
    BMOBILE_SYSTEM_APPS += Device1SpecificApp
endif

# Architecture-specific builds
ifeq ($(TARGET_ARCH), arm64)
    BMOBILE_SYSTEM_APPS += Arm64OnlyApp
endif
```

### Build Variants
```makefile
# Debug build additions
ifneq ($(TARGET_BUILD_VARIANT), user)
    PRODUCT_PACKAGES_DEBUG += \
        $(BMOBILE_SYSTEM_APPS)
endif

# Engineering build features
ifeq ($(TARGET_BUILD_VARIANT), eng)
    BMOBILE_DEBUG_ENABLED := true
endif
```

## Testing and Validation

### Unit Testing
```bash
# Run build system tests
make test

# Validate Android.bp syntax
python build/make/tools/check_android_bp.py external/bmobile_system/Android.bp
```

### Integration Testing
```bash
# Build test
mmm external/bmobile_system/ -j$(nproc)

# Install test
adb install -r clock/chrono-v0.6.0-arm64-v8a.apk

# Permission test
adb shell pm grant com.example.chrono android.permission.WAKE_LOCK
```

### Compatibility Testing
```bash
# Multi-device testing
for device in device1 device2 device3; do
    lunch lineage_${device}-userdebug
    make -j$(nproc) systemimage
done
```

## Debugging

### Build Issues
```bash
# Enable verbose logging
export BUILD_VERBOSE=1

# Check build logs
tail -f $OUT/build.log | grep -i bmobile

# Debug specific module
make showcommands external/bmobile_system/Chrono
```

### Runtime Issues
```bash
# Check app installation
adb shell pm list packages | grep bmobile

# View app logs
adb logcat | grep -i chrono

# Check permissions
adb shell dumpsys package com.example.chrono
```

### Performance Profiling
```bash
# APK analysis
apkanalyzer dex packages external/bmobile_system/clock/chrono-v0.6.0-arm64-v8a.apk

# Memory analysis
adb shell dumpsys meminfo com.example.chrono
```

## Code Quality

### Linting
```bash
# Check Android.bp syntax
python build/make/tools/check_android_bp.py Android.bp

# Validate makefiles
make validate_config
```

### Documentation Standards
- Update wiki documentation for all changes
- Include code comments for complex configurations
- Maintain changelog for version updates
- Document breaking changes clearly

### Security Considerations
- Verify APK signatures before integration
- Review permissions for security implications
- Ensure proper certificate selection
- Validate no malicious code in APKs

## Contributing

### Pull Request Process
1. Fork the repository
2. Create feature branch
3. Make changes with proper documentation
4. Test changes thoroughly
5. Submit pull request with detailed description
6. Address review feedback

### Code Review Checklist
- [ ] Android.bp syntax is valid
- [ ] APK signatures verified
- [ ] Permissions reviewed and justified
- [ ] Documentation updated
- [ ] Build tested successfully
- [ ] No breaking changes introduced

### Commit Standards
```bash
# Good commit messages
git commit -m "Add LockLock app integration

- Add nethical.locklock_2.apk
- Configure as non-privileged app
- Update documentation"

# Avoid generic messages
git commit -m "Update files"
```

## Release Process

### Version Management
```bash
# Tag releases
git tag v1.0.0
git push origin v1.0.0

# Update version in documentation
echo "Version: 1.0.0" > VERSION
```

### Changelog Maintenance
```markdown
# Changelog

## [1.0.0] - 2024-01-12
### Added
- Initial release of B-Mobile System
- Chrono v0.6.0 integration
- Thunderbird v15 integration
- LockLock v2 integration
- Booming v1040300 integration

### Changed
- Updated build configuration for Android 13 compatibility

### Fixed
- Resolved certificate configuration issues
```

## Support and Resources

### Documentation Resources
- [Android.bp Reference](https://source.android.com/setup/build/build-system)
- [AOSP Build System](https://source.android.com/)
- [LineageOS Wiki](https://wiki.lineageos.org/)

### Community Support
- [LineageOS Forums](https://forum.xda-developers.com/)
- [Android Building Chat](https://t.me/androidbuilding)
- [GitHub Issues](../../issues)

### Development Tools
- [Android Studio](https://developer.android.com/studio)
- [apkanalyzer](https://developer.android.com/studio/command-line/apkanalyzer)
- [apksigner](https://developer.android.com/studio/command-line/apksigner)

---

*This development guide is maintained by the B-Mobile System development team. For questions or contributions, please refer to the Contributing guide.*