# Build System Guide

This guide explains the Android build system integration for the B-Mobile System and how the Blueprint (Android.bp) and Make (config.mk) files work together.

## Android Build System Overview

### Blueprint vs Make
Android uses two build systems:

- **Blueprint (Android.bp)**: Modern, declarative build system
- **Make (Android.mk)**: Legacy build system, still used for some components

The B-Mobile System uses Blueprint for its main configuration.

### Build Process
```
Source Code → Blueprint Parser → Ninja → Build Output
     ↓
Android.bp → Soong → *.ninja → make/ninja
     ↓
config.mk → Make → Integration
```

## Android.bp Configuration

### Module Types

#### prebuilt_apk
Defines prebuilt APK packages:

```javascript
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

**Properties:**
- `name`: Module name used by build system
- `apk`: Path to APK file (relative to Android.bp location)
- `certificate`: Signing certificate type
- `dex_preopt`: DEX optimization settings
- `privileged`: Whether app runs as system user
- `product_specific`: Product-specific inclusion

### Certificate Types

#### Platform Certificate
```javascript
certificate: "platform",
```
- Used for system apps needing special permissions
- Signs with platform key (system privilege)
- Required for apps using `signature` or `signatureOrSystem` permissions

#### Shared Certificate
```javascript
certificate: "shared",
```
- Used for apps sharing data with system components
- Signs with shared user ID
- Common for suite of apps from same developer

#### Media Certificate
```javascript
certificate: "media",
```
- Used for media-related applications
- Provides access to media frameworks
- Limited permission scope

### DEX Preoptimization

#### Enabled
```javascript
dex_preopt: {
    enabled: true,
},
```
- Pre-compiles DEX code for faster startup
- Increases build time and storage usage
- Recommended for frequently used apps

#### Disabled
```javascript
dex_preopt: {
    enabled: false,
},
```
- Faster builds, slower first launch
- Recommended for external APKs
- Default for development builds

### Privilege Levels

#### Privileged Apps
```javascript
privileged: true,
```
- Runs as system user (UID 1000)
- Can access system-only APIs
- Requires platform certificate
- Examples: system settings, package installer

#### Regular Apps
```javascript
privileged: false,
```
- Runs as regular user app
- Standard Android permissions
- Cannot access system-only APIs
- Examples: user-installed applications

### Product-Specific Inclusion

#### Product-Specific
```javascript
product_specific: true,
```
- Included only in specific product builds
- Allows different app sets per device/SKU
- Controlled by PRODUCT_PACKAGES

#### Global Inclusion
```javascript
product_specific: false,
```
- Included in all builds
- Always present regardless of product
- Uses more storage space

## Config.mk Configuration

### Variable Definitions

#### App List
```makefile
BMOBILE_SYSTEM_APPS := \
    Chrono \
    Thunderbird \
    LockLock \
    Booming
```
Lists all apps included in the system.

#### Certificate Configuration
```makefile
BMOBILE_CERTIFICATE := platform
```
Default certificate for all apps.

#### DEX Optimization
```makefile
BMOBILE_DEX_PREOPT_ENABLED := false
```
Global DEX preoptimization setting.

#### Privilege Setting
```makefile
BMOBILE_PRIVILEGED_APPS := false
```
Global privilege level for apps.

#### Product Specificity
```makefile
BMOBILE_PRODUCT_SPECIFIC := true
```
Global product-specific inclusion setting.

### Conditional Compilation

#### Build Variant Conditions
```makefile
# Include debug apps only in eng/userdebug builds
ifneq ($(TARGET_BUILD_VARIANT), user)
    PRODUCT_PACKAGES += DebugTools
endif
```

#### Device-Specific Configuration
```makefile
# Device-specific app inclusion
ifeq ($(TARGET_DEVICE), device1)
    BMOBILE_SYSTEM_APPS += Device1App
endif
```

#### Architecture-Specific Settings
```makefile
# Architecture-specific optimizations
ifeq ($(TARGET_ARCH), arm64)
    BMOBILE_DEX_PREOPT_ENABLED := true
endif
```

## Integration with Device Makefiles

### Device-Specific Overrides

#### device.mk Integration
```makefile
# device/manufacturer/device/device.mk

# Include B-Mobile System apps
PRODUCT_PACKAGES += \
    $(BMOBILE_SYSTEM_APPS)

# Override default settings for this device
BMOBILE_CERTIFICATE := shared
BMOBILE_PRIVILEGED_APPS := true
```

#### Board Configuration
```makefile
# device/manufacturer/device/BoardConfig.mk

# Enable specific features
BOARD_USES_BMOBILE_SYSTEM := true

# Custom certificate path
BMOBILE_CERTIFICATE_PATH := device/manufacturer/device/security/platform.x509.pem
```

### Product Make Configuration

#### Product Definition
```makefile
# device/manufacturer/device/product.mk

# Product-specific B-Mobile configuration
PRODUCT_BMOBILE_CERTIFICATE := platform
PRODUCT_BMOBILE_PRIVILEGED := false

# Include apps in product
PRODUCT_PACKAGES += \
    $(BMOBILE_SYSTEM_APPS)
```

## Build Targets

### Module-Specific Builds

#### Single Module Build
```bash
# Build specific app
mmm external/bmobile_system/ -j$(nproc)

# Build with dependencies
make Chrono -j$(nproc)
```

#### Clean Builds
```bash
# Clean specific module
make clean-Chrono

# Clean all B-Mobile modules
make clean-external_bmobile_system
```

### Full System Builds

#### Complete Build
```bash
# Full system image
make -j$(nproc) systemimage

# With B-Mobile System
make -j$(nproc) systemimage BMOBILE_SYSTEM=true
```

#### Incremental Builds
```bash
# Build only changed modules
make -j$(nproc) systemimage incremental
```

## Build Optimization

### Parallel Builds
```bash
# Use all available cores
make -j$(nproc) systemimage

# Limit parallel jobs
make -j8 systemimage
```

### Build Caching
```bash
# Enable build caching
export USE_CCACHE=1
ccache -M 50G

# Check cache statistics
ccache -s
```

### DEX Optimization Control
```bash
# Skip DEX optimization for faster builds
export DISABLE_DEXPREOPT=true

# Force DEX optimization
export FORCE_DEXPREOPT=true
```

## Troubleshooting Build Issues

### Common Build Errors

#### Module Not Found
```
error: external/bmobile_system/Chrono (prebuilt_apk) missing dependencies
```
**Solutions:**
- Verify APK file exists at specified path
- Check file permissions
- Validate Android.bp syntax

#### Certificate Errors
```
certificate: platform not found
```
**Solutions:**
- Ensure platform certificate keys exist
- Check certificate path configuration
- Verify certificate file permissions

#### DEX Optimization Failures
```
dex2oat failed: Cannot compile APK
```
**Solutions:**
- Disable DEX preoptimization: `dex_preopt.enabled: false`
- Check APK architecture compatibility
- Verify APK is not corrupted

### Debug Build Issues

#### Verbose Logging
```bash
# Enable verbose build output
export BUILD_VERBOSE=1

# Check specific module build
make showcommands external/bmobile_system/Chrono
```

#### Build Log Analysis
```bash
# Monitor build progress
tail -f $OUT/build.log

# Search for B-Mobile specific errors
grep -i bmobile $OUT/build.log
```

#### Clean Build Environment
```bash
# Clean build artifacts
make clean

# Clean intermediate files
rm -rf $OUT/obj/external/bmobile_system

# Reset build state
rm -rf $OUT/.module_paths
```

## Advanced Configuration

### Custom Build Hooks

#### Pre-Build Hooks
```makefile
# Custom pre-build validation
define bmobile-pre-build-hook
    @echo "Validating B-Mobile System configuration..."
    @python external/bmobile_system/validate_config.py
endef

# Register hook
$(call add-pre-build-hook,bmobile-pre-build-hook)
```

#### Post-Build Hooks
```makefile
# Custom post-build processing
define bmobile-post-build-hook
    @echo "B-Mobile System build completed"
    @python external/bmobile_system/post_build.py
endef

# Register hook
$(call add-post-build-hook,bmobile-post-build-hook)
```

### Custom Module Types

#### Extended Prebuilt APK
```javascript
// Custom prebuilt with additional properties
prebuilt_apk {
    name: "CustomChrono",
    apk: "clock/chrono-v0.6.0-arm64-v8a.apk",
    certificate: "platform",
    dex_preopt: {
        enabled: false,
    },
    privileged: false,
    product_specific: true,

    // Custom properties
    custom_category: "productivity",
    custom_priority: 10,
}
```

### Build Variant Overrides

#### Debug Builds
```makefile
# Debug-specific configuration
ifneq ($(TARGET_BUILD_VARIANT), user)
    BMOBILE_DEBUG_ENABLED := true
    BMOBILE_DEX_PREOPT_ENABLED := false
    BMOBILE_SYSTEM_APPS += DebugTools
endif
```

#### Release Builds
```makefile
# Release optimizations
ifeq ($(TARGET_BUILD_VARIANT), user)
    BMOBILE_DEX_PREOPT_ENABLED := true
    BMOBILE_PRODUCT_SPECIFIC := false
endif
```

## Performance Considerations

### Build Time Optimization

#### Module Dependencies
- Minimize inter-module dependencies
- Use parallel builds effectively
- Cache build artifacts

#### DEX Optimization Strategy
- Disable for development builds
- Enable for release builds
- Profile impact on build time

### Storage Optimization

#### APK Size Management
- Monitor APK sizes regularly
- Compress resources where possible
- Remove unnecessary assets

#### Build Artifact Management
- Clean old build artifacts
- Use incremental builds
- Implement build caching

## Testing Build Configuration

### Validation Scripts

#### Android.bp Validation
```bash
# Validate syntax
python build/make/tools/check_android_bp.py external/bmobile_system/Android.bp

# Check dependencies
python build/make/tools/check_dependencies.py external/bmobile_system/
```

#### Config Validation
```bash
# Validate config.mk
make validate_config CONFIG_FILE=external/bmobile_system/config.mk

# Check variable consistency
python external/bmobile_system/validate_config.py
```

### Integration Testing

#### Build Testing
```bash
# Test build integration
mmm external/bmobile_system/ BUILD_TEST=true

# Verify output
ls -la $OUT/system/app/ | grep -E "(Chrono|Thunderbird|LockLock|Booming)"
```

#### Runtime Testing
```bash
# Install and test apps
adb install -r $OUT/system/app/Chrono/Chrono.apk
adb shell am start -n com.example.chrono/.MainActivity
```

## Migration Guide

### From Android.mk to Android.bp

#### Legacy Android.mk
```makefile
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)
LOCAL_MODULE := Chrono
LOCAL_SRC_FILES := clock/chrono-v0.6.0-arm64-v8a.apk
LOCAL_MODULE_CLASS := APPS
LOCAL_MODULE_TAGS := optional
LOCAL_CERTIFICATE := platform
LOCAL_DEX_PREOPT := false
LOCAL_PRIVILEGED_MODULE := false
LOCAL_PRODUCT_MODULE := true
include $(BUILD_PREBUILT)
```

#### Modern Android.bp
```javascript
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

### Migration Steps
1. Convert Android.mk to Android.bp syntax
2. Update variable names and structure
3. Test build compatibility
4. Update documentation
5. Remove legacy Android.mk files

## Best Practices

### Code Organization
- Keep Android.bp files focused and readable
- Use consistent formatting and naming
- Document complex configurations
- Separate concerns across multiple files

### Performance
- Enable DEX preoptimization for release builds
- Use build caching for faster incremental builds
- Minimize build dependencies
- Profile and optimize build times

### Maintainability
- Use variables for common settings
- Document configuration decisions
- Version control all build files
- Test builds on multiple configurations

### Security
- Use appropriate certificate types
- Validate APK signatures before build
- Audit permissions and capabilities
- Keep build environment secure

---

*This build system guide covers the integration of B-Mobile System into Android builds. For specific device or product configuration, consult the device manufacturer's documentation.*