# Configuration Guide

This guide explains how to configure the B-Mobile System build settings and customize the included applications.

## Build Configuration Files

### Android.bp

The primary build configuration file that defines how each APK is integrated:

```javascript
// Chrono - Advanced Clock App
prebuilt_apk {
    name: "Chrono",
    apk: "clock/chrono-v0.6.0-arm64-v8a.apk",
    certificate: "platform",
    dex_preopt: {
        enabled: false,
    },
    privileged: false,
    product_specific: true,
}
```

#### Configuration Options

| Property | Description | Values | Default |
|----------|-------------|--------|---------|
| `name` | Module name in build system | String | Required |
| `apk` | Path to APK file | String | Required |
| `certificate` | Signing certificate | "platform", "shared", "media" | "platform" |
| `dex_preopt.enabled` | Enable DEX preoptimization | true/false | false |
| `privileged` | Install as privileged app | true/false | false |
| `product_specific` | Product-specific inclusion | true/false | true |

### config.mk

Make-based configuration variables:

```makefile
# List of apps to include in the build
BMOBILE_SYSTEM_APPS := \
    Chrono \
    Thunderbird \
    LockLock \
    Booming

# Default certificate for signing prebuilt APKs
BMOBILE_CERTIFICATE := platform

# Product-specific apps flag
BMOBILE_PRODUCT_SPECIFIC := true

# Disable dex preoptimization for external APKs
BMOBILE_DEX_PREOPT_ENABLED := false

# Privileged app flag
BMOBILE_PRIVILEGED_APPS := false
```

## Customization Options

### App Selection

To include/exclude specific apps, modify the `BMOBILE_SYSTEM_APPS` list in `config.mk`:

```makefile
# Include only specific apps
BMOBILE_SYSTEM_APPS := \
    Chrono \
    Booming

# Exclude Thunderbird and LockLock
```

### Certificate Configuration

Choose appropriate signing certificates based on app requirements:

```javascript
// For system apps requiring special permissions
certificate: "platform"

// For shared user apps
certificate: "shared"

// For media-related apps
certificate: "media"
```

### Privilege Levels

Configure app privilege levels:

```javascript
// Regular user app
privileged: false,

// System app with elevated permissions
privileged: true,
```

## Advanced Configuration

### DEX Preoptimization

Control DEX preoptimization for performance:

```javascript
// Disable for faster builds (recommended for external APKs)
dex_preopt: {
    enabled: false,
},

// Enable for better runtime performance
dex_preopt: {
    enabled: true,
},
```

### Product-Specific Inclusion

Control whether apps are included in specific product variants:

```javascript
// Include in all products
product_specific: false,

// Include only in specific products
product_specific: true,
```

## Device-Specific Configuration

### Custom Device Integration

Add to your device makefile:

```makefile
# device/manufacturer/device/device.mk
PRODUCT_PACKAGES += \
    $(BMOBILE_SYSTEM_APPS)

# Optional: Override default settings
BMOBILE_CERTIFICATE := shared
BMOBILE_PRIVILEGED_APPS := true
```

### Overlay Configuration

Create device overlays for app customization:

```xml
<!-- device/manufacturer/device/overlay/packages/apps/Chrono/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.chrono">

    <!-- Device-specific permissions -->
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />

    <!-- Device-specific features -->
    <uses-feature android:name="android.hardware.camera" />

</manifest>
```

## Build Variants

### Debug Builds

For development builds, enable additional debugging features:

```makefile
# Enable debug features
BMOBILE_DEBUG_ENABLED := true

# Include debug APKs
PRODUCT_PACKAGES_DEBUG += \
    ChronoDebug \
    ThunderbirdDebug
```

### Release Builds

For production builds, optimize for performance:

```makefile
# Production optimizations
BMOBILE_DEX_PREOPT_ENABLED := true
BMOBILE_PRODUCT_SPECIFIC := false
```

## Integration with Build System

### Multi-Device Support

Configure for multiple device targets:

```makefile
# device-specific.mk
ifeq ($(TARGET_DEVICE), device1)
    BMOBILE_SYSTEM_APPS += Device1App
endif

ifeq ($(TARGET_DEVICE), device2)
    BMOBILE_CERTIFICATE := shared
endif
```

### Conditional Compilation

Use build variables for conditional inclusion:

```makefile
# Include apps based on build flags
ifneq ($(TARGET_BUILD_VARIANT), user)
    BMOBILE_SYSTEM_APPS += DebugTools
endif

# Exclude apps for specific products
ifneq ($(TARGET_PRODUCT), full)
    BMOBILE_SYSTEM_APPS := $(filter-out Thunderbird, $(BMOBILE_SYSTEM_APPS))
endif
```

## App-Specific Configuration

### Chrono Configuration

Time zone and locale settings:

```makefile
# Default time zone
BMOBILE_CHRONO_TIMEZONE := America/New_York

# Supported locales
BMOBILE_CHRONO_LOCALES := en_US es_ES fr_FR
```

### Thunderbird Configuration

Email client settings:

```makefile
# Default account type
BMOBILE_THUNDERBIRD_ACCOUNT_TYPE := imap

# Security settings
BMOBILE_THUNDERBIRD_TLS_REQUIRED := true
```

### LockLock Configuration

Privacy settings:

```makefile
# Default lock timeout
BMOBILE_LOCKLOCK_TIMEOUT := 30000  # 30 seconds

# Biometric authentication
BMOBILE_LOCKLOCK_BIOMETRIC_ENABLED := true
```

### Booming Configuration

Audio settings:

```makefile
# Audio quality settings
BMOBILE_BOOMING_SAMPLE_RATE := 44100
BMOBILE_BOOMING_BIT_DEPTH := 16

# Equalizer presets
BMOBILE_BOOMING_EQUALIZER_PRESETS := rock pop jazz classical
```

## Validation

### Configuration Validation

Validate your configuration:

```bash
# Check Android.bp syntax
python build/make/tools/check_android_bp.py external/bmobile_system/Android.bp

# Validate config.mk variables
make validate_config CONFIG_FILE=external/bmobile_system/config.mk
```

### Build Testing

Test your configuration with a clean build:

```bash
# Clean previous build
make clean

# Test build with new configuration
make -j$(nproc) systemimage BUILD_CONFIG=external/bmobile_system/config.mk
```

## Troubleshooting Configuration Issues

### Common Problems

#### Certificate Mismatch
```
Error: APK signature verification failed
Solution: Check certificate configuration matches APK signing certificate
```

#### Missing Dependencies
```
Error: Module not found
Solution: Ensure all required build dependencies are included
```

#### Permission Conflicts
```
Error: Permission denied
Solution: Adjust privileged settings or certificate configuration
```

### Debugging Configuration

Enable verbose logging for configuration issues:

```bash
# Enable build verbose mode
export BUILD_VERBOSE=1

# Check build logs
tail -f $OUT/build.log | grep -i bmobile
```

### Configuration Backup

Always backup your working configuration:

```bash
# Create configuration backup
cp Android.bp Android.bp.backup
cp config.mk config.mk.backup

# Restore if needed
cp Android.bp.backup Android.bp
cp config.mk.backup config.mk
```