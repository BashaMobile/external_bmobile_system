# Installation Guide

This guide covers the installation and integration of the B-Mobile System into your Android build.

## Prerequisites

### System Requirements
- Android build environment (AOSP/LineageOS)
- Android SDK and NDK
- Python 3.x for build scripts
- Git for source control

### Build Environment Setup
Ensure your build environment is properly configured:

```bash
# Set up Android build environment
source build/envsetup.sh
lunch lineage_device-userdebug  # Replace with your device configuration
```

## Installation Steps

### 1. Clone Repository
```bash
cd external/
git clone https://github.com/your-repo/external_bmobile_system.git bmobile_system
```

### 2. Verify APK Files
Ensure all required APK files are present:
```bash
ls -la external/bmobile_system/
# Should show:
# clock/chrono-v0.6.0-arm64-v8a.apk
# email/net.thunderbird.android_15.apk
# locklock/nethical.locklock_2.apk
# music/com.mardous.booming_1040300.apk
```

### 3. Build Integration
The B-Mobile System is automatically included when you build your Android image:

```bash
# Full system build
make -j$(nproc) systemimage

# Or build specific modules
mmm external/bmobile_system/
```

### 4. Verify Installation
After building, verify the apps are included:

```bash
# Check if APKs are in system image
find $OUT/system/app/ -name "*Chrono*" -o -name "*Thunderbird*" -o -name "*LockLock*" -o -name "*Booming*"
```

## Manual Installation (Alternative)

If you need to install manually on a running device:

### ADB Installation
```bash
# Push APKs to device
adb push clock/chrono-v0.6.0-arm64-v8a.apk /sdcard/
adb push email/net.thunderbird.android_15.apk /sdcard/
adb push locklock/nethical.locklock_2.apk /sdcard/
adb push music/com.mardous.booming_1040300.apk /sdcard/

# Install APKs
adb shell pm install /sdcard/chrono-v0.6.0-arm64-v8a.apk
adb shell pm install /sdcard/net.thunderbird.android_15.apk
adb shell pm install /sdcard/nethical.locklock_2.apk
adb shell pm install /sdcard/com.mardous.booming_1040300.apk
```

### System Integration
For system-level integration, add to your device makefile:

```makefile
# In device.mk
PRODUCT_PACKAGES += \
    Chrono \
    Thunderbird \
    LockLock \
    Booming
```

## Post-Installation

### App Permissions
Grant necessary permissions after installation:

```bash
# Example permission grants (device-specific)
adb shell pm grant com.mardous.booming android.permission.READ_EXTERNAL_STORAGE
adb shell pm grant net.thunderbird.android android.permission.READ_CONTACTS
```

### Configuration
Each app may require initial setup:
- **Chrono**: Configure time zones and alarms
- **Thunderbird**: Set up email accounts
- **LockLock**: Configure app locking rules
- **Booming**: Grant storage permissions and scan music library

## Troubleshooting

### Common Issues

#### Build Failures
```bash
# Check build logs
tail -f $OUT/verbose.log

# Verify APK integrity
file clock/chrono-v0.6.0-arm64-v8a.apk
```

#### Installation Failures
```bash
# Check device storage
adb shell df /data

# Clear package cache
adb shell pm clear com.package.name
```

#### Permission Issues
```bash
# Check app permissions
adb shell dumpsys package com.package.name | grep permission

# Grant permissions manually
adb shell pm grant com.package.name android.permission.PERMISSION_NAME
```

## Verification

### Build Verification
```bash
# Check if modules are built
find $OUT -name "*Chrono*" -o -name "*Thunderbird*"

# Verify APK signatures
jarsigner -verify clock/chrono-v0.6.0-arm64-v8a.apk
```

### Runtime Verification
```bash
# Check installed packages
adb shell pm list packages | grep -E "(chrono|thunderbird|locklock|booming)"

# Check app launch
adb shell am start -n com.package.name/.MainActivity
```

## Updating

### APK Updates
To update APKs:

1. Replace APK files in respective directories
2. Update version numbers in Android.bp if needed
3. Rebuild the system image
4. Flash updated image to device

### Documentation Updates
```bash
# Update wiki documentation
cd wiki/
git pull origin main
# Make necessary changes
git commit -m "Update documentation"
git push origin main
```