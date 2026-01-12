# Troubleshooting Guide

This guide helps you resolve common issues with the B-Mobile System installation, configuration, and usage.

## Build Issues

### Build Fails with Module Not Found

**Symptoms:**
```
error: external/bmobile_system/Chrono (prebuilt_apk) missing dependencies
```

**Solutions:**

1. **Check APK File Location**
   ```bash
   # Verify APK exists
   ls -la clock/chrono-v0.6.0-arm64-v8a.apk

   # Check file permissions
   stat clock/chrono-v0.6.0-arm64-v8a.apk
   ```

2. **Validate Android.bp Syntax**
   ```bash
   # Check syntax
   python build/make/tools/check_android_bp.py external/bmobile_system/Android.bp
   ```

3. **Verify Module Dependencies**
   ```javascript
   // Ensure apk path is correct in Android.bp
   apk: "clock/chrono-v0.6.0-arm64-v8a.apk",
   ```

### DEX Preoptimization Errors

**Symptoms:**
```
dex2oat error: Failed to compile APK
```

**Solutions:**

1. **Disable DEX Preoptimization**
   ```javascript
   dex_preopt: {
       enabled: false,  // Set to false for external APKs
   },
   ```

2. **Check APK Architecture**
   ```bash
   # Verify APK architecture matches target
   aapt dump config clock/chrono-v0.6.0-arm64-v8a.apk
   ```

3. **Clean Build Cache**
   ```bash
   # Clear build cache
   make clean
   rm -rf $OUT/dex/
   ```

### Certificate Signing Issues

**Symptoms:**
```
APK signature verification failed
```

**Solutions:**

1. **Check Certificate Configuration**
   ```javascript
   // Use platform certificate for system apps
   certificate: "platform",
   ```

2. **Verify APK Signing**
   ```bash
   # Check APK signature
   apksigner verify --verbose clock/chrono-v0.6.0-arm64-v8a.apk
   ```

3. **Re-sign APK if Needed**
   ```bash
   # Re-sign with platform certificate
   java -jar signapk.jar platform.x509.pem platform.pk8 input.apk output.apk
   ```

## Installation Issues

### App Won't Install

**Symptoms:**
```
adb: failed to install: Failure [INSTALL_FAILED_INVALID_APK]
```

**Solutions:**

1. **Check APK Integrity**
   ```bash
   # Verify APK is not corrupted
   zip -T clock/chrono-v0.6.0-arm64-v8a.apk
   ```

2. **Check Device Architecture**
   ```bash
   # Verify device architecture
   adb shell getprop ro.product.cpu.abi

   # Check APK supported architectures
   aapt dump config clock/chrono-v0.6.0-arm64-v8a.apk
   ```

3. **Clear Package Cache**
   ```bash
   # Clear package manager cache
   adb shell pm clear com.example.chrono
   ```

4. **Check Storage Space**
   ```bash
   # Verify sufficient storage
   adb shell df /data
   ```

### App Crashes on Launch

**Symptoms:**
```
App crashes immediately after opening
```

**Solutions:**

1. **Check Android Version Compatibility**
   ```bash
   # Check device Android version
   adb shell getprop ro.build.version.release

   # Check APK target SDK
   aapt dump badging clock/chrono-v0.6.0-arm64-v8a.apk | grep sdkVersion
   ```

2. **Review App Permissions**
   ```bash
   # Check required permissions
   aapt dump permissions clock/chrono-v0.6.0-arm64-v8a.apk

   # Grant permissions
   adb shell pm grant com.example.chrono android.permission.WAKE_LOCK
   ```

3. **Check App Logs**
   ```bash
   # View crash logs
   adb logcat | grep -i chrono

   # Get detailed crash info
   adb shell dumpsys package com.example.chrono
   ```

## Runtime Issues

### App Permissions Not Working

**Symptoms:**
```
App requests permissions but they don't work
```

**Solutions:**

1. **Grant Runtime Permissions**
   ```bash
   # Grant storage permission
   adb shell pm grant com.mardous.booming android.permission.READ_EXTERNAL_STORAGE

   # Grant contacts permission
   adb shell pm grant net.thunderbird.android android.permission.READ_CONTACTS
   ```

2. **Check Permission Declaration**
   ```bash
   # Verify permissions in manifest
   aapt dump permissions email/net.thunderbird.android_15.apk
   ```

3. **Reset App Permissions**
   ```bash
   # Reset all permissions
   adb shell pm reset-permissions com.example.app

   # Reinstall app
   adb shell pm install -r -g clock/chrono-v0.6.0-arm64-v8a.apk
   ```

### Battery Drain Issues

**Symptoms:**
```
Excessive battery usage by B-Mobile apps
```

**Solutions:**

1. **Check Battery Optimization**
   ```bash
   # Disable battery optimization
   adb shell dumpsys deviceidle whitelist +com.example.chrono

   # Or through settings UI
   adb shell am start -a android.settings.IGNORE_BATTERY_OPTIMIZATION_SETTINGS
   ```

2. **Review Wake Locks**
   ```bash
   # Check active wake locks
   adb shell dumpsys power | grep wake

   # Release wake locks if needed
   adb shell pm clear com.example.chrono
   ```

3. **Monitor App Usage**
   ```bash
   # Check battery usage
   adb shell dumpsys batterystats | grep chrono
   ```

### Storage Issues

**Symptoms:**
```
App cannot access files or runs out of space
```

**Solutions:**

1. **Check Storage Permissions**
   ```bash
   # Grant storage permissions
   adb shell pm grant com.mardous.booming android.permission.READ_EXTERNAL_STORAGE
   adb shell pm grant com.mardous.booming android.permission.WRITE_EXTERNAL_STORAGE
   ```

2. **Clear App Cache**
   ```bash
   # Clear app cache
   adb shell pm clear com.mardous.booming

   # Or clear data
   adb shell pm clear --user 0 com.mardous.booming
   ```

3. **Check Storage Space**
   ```bash
   # Check available storage
   adb shell df /data /storage/emulated/0

   # Clear system cache
   adb shell rm -rf /data/system/package_cache/*
   ```

## App-Specific Issues

### Chrono - Alarm Issues

**Problem:** Alarms not firing
```bash
# Check alarm settings
adb shell dumpsys alarm | grep chrono

# Verify Doze whitelist
adb shell dumpsys deviceidle whitelist

# Grant wake lock permission
adb shell pm grant com.example.chrono android.permission.WAKE_LOCK
```

**Problem:** Time zone incorrect
```bash
# Check location permissions
adb shell pm grant com.example.chrono android.permission.ACCESS_COARSE_LOCATION

# Reset app data
adb shell pm clear com.example.chrono
```

### Thunderbird - Email Sync Issues

**Problem:** Cannot sync emails
```bash
# Check internet connectivity
adb shell ping -c 4 8.8.8.8

# Verify account settings in app
adb shell am start -n net.thunderbird.android/.MainActivity

# Check app permissions
adb shell pm grant net.thunderbird.android android.permission.GET_ACCOUNTS
```

**Problem:** Push notifications not working
```bash
# Check notification permissions
adb shell pm grant net.thunderbird.android android.permission.POST_NOTIFICATIONS

# Verify account sync settings
adb shell dumpsys account | grep thunderbird
```

### LockLock - Authentication Issues

**Problem:** Biometric authentication fails
```bash
# Check biometric hardware
adb shell dumpsys fingerprint

# Reset biometric data
adb shell am start -a android.settings.BIOMETRIC_ENROLL

# Grant biometric permission
adb shell pm grant nethical.locklock android.permission.USE_BIOMETRIC
```

**Problem:** False authentication triggers
```bash
# Adjust sensitivity in app settings
adb shell am start -n nethical.locklock/.SettingsActivity

# Check accessibility permissions
adb shell pm grant nethical.locklock android.permission.BIND_ACCESSIBILITY_SERVICE
```

### Booming - Audio Issues

**Problem:** No audio playback
```bash
# Check audio output
adb shell dumpsys audio

# Grant audio permissions
adb shell pm grant com.mardous.booming android.permission.MODIFY_AUDIO_SETTINGS

# Check audio focus
adb shell dumpsys media.audio
```

**Problem:** Audio glitches or distortion
```bash
# Check audio quality settings in app
adb shell am start -n com.mardous.booming/.SettingsActivity

# Verify Bluetooth audio if applicable
adb shell dumpsys bluetooth_manager
```

## System Integration Issues

### Apps Not Appearing in Launcher

**Symptoms:**
```
Apps installed but not visible in launcher
```

**Solutions:**

1. **Check Launcher Database**
   ```bash
   # Clear launcher cache
   adb shell pm clear com.android.launcher3

   # Reboot device
   adb reboot
   ```

2. **Verify App Manifest**
   ```bash
   # Check if app has launcher intent
   aapt dump badging clock/chrono-v0.6.0-arm64-v8a.apk | grep launchable-activity
   ```

3. **Reinstall App**
   ```bash
   # Force reinstall
   adb shell pm install -r -d clock/chrono-v0.6.0-arm64-v8a.apk
   ```

### System App Permissions

**Symptoms:**
```
System permissions not granted automatically
```

**Solutions:**

1. **Check Privileged Status**
   ```javascript
   // In Android.bp, ensure privileged: true for system apps
   privileged: true,
   ```

2. **Verify Certificate**
   ```javascript
   // Use platform certificate for system permissions
   certificate: "platform",
   ```

3. **Manual Permission Grant**
   ```bash
   # Grant system permissions
   adb shell pm grant com.example.chrono android.permission.INSTALL_PACKAGES
   ```

## Debugging Tools

### Log Analysis
```bash
# General app logs
adb logcat | grep -i bmobile

# System logs
adb logcat -b system | grep -i package

# Event logs
adb logcat -b events | grep -i app
```

### Performance Monitoring
```bash
# Memory usage
adb shell dumpsys meminfo com.example.chrono

# CPU usage
adb shell dumpsys cpuinfo | grep chrono

# Network usage
adb shell dumpsys netstats | grep chrono
```

### System Diagnostics
```bash
# Package manager state
adb shell dumpsys package packages | grep -A 10 bmobile

# Device state
adb shell getprop | grep -E "(version|sdk|device)"

# Storage analysis
adb shell du -h /data/data/com.example.chrono
```

## Advanced Troubleshooting

### Clean Installation
```bash
# Complete app removal
adb shell pm uninstall com.example.chrono
adb shell pm clear com.example.chrono

# Clear system caches
adb shell rm -rf /data/system/package_cache/*
adb shell rm -rf /cache/*

# Reboot and reinstall
adb reboot
adb wait-for-device
adb shell pm install clock/chrono-v0.6.0-arm64-v8a.apk
```

### Factory Reset (Last Resort)
```bash
# Backup important data first
adb backup -all -f backup.ab

# Factory reset
adb shell recovery --wipe_data

# Restore after setup
adb restore backup.ab
```

## Getting Help

### Diagnostic Information
When reporting issues, include:

```bash
# System information
adb shell getprop ro.build.fingerprint
adb shell getprop ro.build.version.release

# App information
adb shell dumpsys package com.example.chrono | head -20

# Build information
cat $OUT/build_fingerprint.txt
```

### Log Collection
```bash
# Collect comprehensive logs
adb logcat -d > bmobile_logs.txt
adb shell dumpsys > dumpsys_output.txt

# Compress for sharing
tar -czf bmobile_debug.tar.gz bmobile_logs.txt dumpsys_output.txt
```

### Support Channels
- **GitHub Issues**: For bug reports and feature requests
- **XDA Forums**: Community support and discussions
- **LineageOS IRC**: Real-time help from developers

## Prevention

### Best Practices
- Always test builds on multiple devices
- Keep APKs updated with latest versions
- Monitor device logs during testing
- Document custom configurations
- Use version control for all changes

### Maintenance
```bash
# Regular maintenance
adb shell pm trim-caches 512M
adb shell sm fstrim
adb reboot
```

---

*This troubleshooting guide is continuously updated based on community feedback and reported issues. If you encounter an issue not covered here, please check the GitHub issues or create a new issue with detailed diagnostic information.*