# Contributing Guide

Welcome to the B-Mobile System project! This guide explains how to contribute to the development and improvement of this Android external application package.

## Ways to Contribute

### Code Contributions
- **Bug Fixes**: Report and fix issues in the build system
- **New Features**: Add new applications or enhance existing ones
- **Documentation**: Improve documentation and guides
- **Testing**: Write and maintain test cases

### Non-Code Contributions
- **Bug Reports**: Report issues with clear reproduction steps
- **Feature Requests**: Suggest new applications or improvements
- **Documentation**: Improve wiki pages and guides
- **Testing**: Test builds on different devices and report results

## Development Setup

### Prerequisites
- **Android Build Environment**: AOSP or LineageOS setup
- **Git**: Version control system
- **Python 3.8+**: For build scripts and tooling
- **Android SDK/NDK**: Latest stable versions

### Clone and Setup
```bash
# Fork the repository on GitHub
# Clone your fork
git clone https://github.com/your-username/external_bmobile_system.git
cd external_bmobile_system

# Set up git remotes
git remote add upstream https://github.com/original-repo/external_bmobile_system.git

# Install development dependencies (if any)
pip install -r requirements-dev.txt
```

## Development Workflow

### 1. Choose an Issue
- Check [GitHub Issues](../../issues) for open tasks
- Look for issues labeled `good first issue` or `help wanted`
- Comment on the issue to indicate you're working on it

### 2. Create a Branch
```bash
# Create feature branch
git checkout -b feature/add-new-app

# Or for bug fixes
git checkout -b fix/app-installation-issue

# Or for documentation
git checkout -b docs/update-troubleshooting-guide
```

### 3. Make Changes
Follow the coding standards and make your changes:

```bash
# Make your changes to Android.bp, config.mk, or documentation
# Test your changes
# Update documentation if needed
```

### 4. Test Your Changes
```bash
# Build test
mmm external/bmobile_system/ -j$(nproc)

# Install test on device/emulator
adb install -r clock/chrono-v0.6.0-arm64-v8a.apk

# Functional test
adb shell am start -n com.example.chrono/.MainActivity
```

### 5. Commit Your Changes
```bash
# Stage your changes
git add .

# Commit with clear message
git commit -m "Add new app: ExampleApp

- Add ExampleApp APK to apps/ directory
- Update Android.bp with prebuilt_apk module
- Add app to BMOBILE_SYSTEM_APPS list in config.mk
- Update documentation in wiki/Apps.md

Fixes #123"

# Push to your fork
git push origin feature/add-new-app
```

### 6. Create Pull Request
- Go to GitHub and create a pull request
- Fill out the pull request template
- Reference any related issues
- Wait for review and address feedback

## Coding Standards

### Android.bp Guidelines
```javascript
// Correct format
prebuilt_apk {
    name: "AppName",
    apk: "directory/app.apk",
    certificate: "platform",
    dex_preopt: {
        enabled: false,
    },
    privileged: false,
    product_specific: true,
}

// Incorrect - missing required fields
prebuilt_apk {
    name: "AppName",
    apk: "directory/app.apk",
}
```

### Config.mk Guidelines
```makefile
# Correct format - consistent indentation
BMOBILE_SYSTEM_APPS := \
    Chrono \
    Thunderbird \
    LockLock \
    Booming

# Incorrect - inconsistent spacing
BMOBILE_SYSTEM_APPS := \
    Chrono \
            Thunderbird \
    LockLock \
            Booming
```

### Documentation Standards
- Use Markdown format for all documentation
- Follow existing structure and formatting
- Include code examples where relevant
- Keep language clear and concise
- Update table of contents when adding sections

## Adding New Applications

### Application Requirements
Before submitting a new app, ensure it meets these criteria:

#### Technical Requirements
- **APK Format**: Valid Android APK file
- **Signing**: Properly signed with valid certificate
- **Architecture**: Supports target device architecture (arm64-v8a recommended)
- **Android Version**: Compatible with Android 11+ (API level 30+)
- **Size**: Reasonable size (< 100MB preferred)

#### Quality Requirements
- **Stability**: No frequent crashes or ANRs
- **Permissions**: Only requests necessary permissions
- **Privacy**: Respects user privacy, no unnecessary data collection
- **Open Source**: Preferably open source or reputable developer
- **Updates**: Regular updates and active maintenance

#### Legal Requirements
- **License**: Compatible license (Apache 2.0, GPL, MIT, etc.)
- **Distribution**: Allowed to be distributed in custom ROMs
- **No Malware**: Clean security scan results

### Submission Process
```bash
# 1. Create app directory
mkdir -p newapp/

# 2. Add APK
cp NewApp-v1.0.apk newapp/

# 3. Update Android.bp
# Add new prebuilt_apk module with proper configuration

# 4. Update config.mk
# Add app to BMOBILE_SYSTEM_APPS list

# 5. Update documentation
# Add app details to wiki/Apps.md
# Update wiki/Home.md if needed

# 6. Test thoroughly
# Build, install, and test on multiple devices
```

### Application Documentation Template
```markdown
## NewApp - Brief Description

### Overview
Detailed description of what the app does and its main features.

### Features
- Feature 1
- Feature 2
- Feature 3

### Technical Details
- **Package Name**: com.example.newapp
- **Version**: 1.0.0
- **Architecture**: Universal
- **Size**: ~XXMB
- **Permissions Required**:
  - android.permission.PERMISSION_1
  - android.permission.PERMISSION_2

### Configuration
```xml
<!-- Default settings -->
<bool name="setting1">true</bool>
<string name="setting2">default_value</string>
```
```

## Reporting Issues

### Bug Reports
When reporting bugs, include:

1. **Clear Title**: Summarize the issue concisely
2. **Detailed Description**: Explain what happens and what should happen
3. **Reproduction Steps**: Step-by-step instructions to reproduce
4. **Environment**: Device, Android version, build info
5. **Logs**: Relevant logcat output or error messages
6. **Screenshots**: If applicable, include screenshots

**Example Bug Report:**
```
Title: Chrono alarms not firing after device reboot

Description:
After rebooting the device, Chrono alarms stop working until the app is manually opened.

Steps to reproduce:
1. Set an alarm in Chrono for 5 minutes from now
2. Reboot device
3. Wait for alarm time
4. Alarm does not fire

Expected behavior:
Alarm should fire even after reboot

Environment:
- Device: Pixel 6
- Android Version: 13
- Build: lineage-20.0-20240101
- Chrono Version: v0.6.0

Logs:
[logcat output showing alarm scheduling]
```

### Feature Requests
When requesting features, include:

1. **Clear Title**: What feature you want
2. **Use Case**: Why this feature would be useful
3. **Implementation Ideas**: How it could be implemented
4. **Alternatives**: Other ways to achieve the same goal

## Testing

### Testing Requirements
- **Build Testing**: Changes must build successfully
- **Install Testing**: Apps must install without errors
- **Functional Testing**: Basic app functionality works
- **Compatibility Testing**: Test on multiple devices/Android versions

### Automated Testing
```bash
# Run build tests
make test

# Validate Android.bp
python build/make/tools/check_android_bp.py Android.bp

# APK validation
apksigner verify --verbose clock/chrono-v0.6.0-arm64-v8a.apk
```

### Manual Testing Checklist
- [ ] Builds without errors
- [ ] Installs on target device
- [ ] Launches without crashing
- [ ] Basic functionality works
- [ ] Permissions granted correctly
- [ ] No conflicts with existing apps
- [ ] Documentation updated

## Review Process

### Pull Request Reviews
All contributions go through review. Reviewers will check:

- **Code Quality**: Follows coding standards
- **Functionality**: Changes work as intended
- **Documentation**: Documentation is updated
- **Testing**: Adequate testing performed
- **Security**: No security issues introduced

### Review Guidelines for Reviewers
- Be constructive and respectful
- Explain reasoning for requested changes
- Suggest improvements, don't just criticize
- Acknowledge good work
- Approve when requirements are met

### Addressing Feedback
```bash
# Make requested changes
git add .
git commit -m "Address review feedback: fix APK path in Android.bp"

# Push updated changes
git push origin feature/add-new-app

# Re-request review on GitHub
```

## Commit Guidelines

### Commit Message Format
```
Type: Brief description of changes

Detailed explanation of what was changed and why.

- Bullet point for specific changes
- Another bullet point
- Reference to issues: Fixes #123
```

### Commit Types
- **feat**: New features
- **fix**: Bug fixes
- **docs**: Documentation changes
- **style**: Code style changes
- **refactor**: Code refactoring
- **test**: Testing related changes
- **chore**: Maintenance tasks

### Examples
```
feat: Add Booming music player

- Add com.mardous.booming_1040300.apk
- Configure as non-privileged app
- Update documentation

Fixes #45

fix: Resolve Thunderbird sync issues

- Fix permission configuration in Android.bp
- Update certificate to 'shared'
- Test on multiple devices

Closes #67

docs: Update installation guide

- Add troubleshooting section
- Include manual installation steps
- Update screenshots
```

## Release Process

### Version Numbering
Follow [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes
- **MINOR**: New features, backward compatible
- **PATCH**: Bug fixes, backward compatible

### Release Checklist
- [ ] All tests pass
- [ ] Documentation updated
- [ ] Changelog updated
- [ ] Version numbers updated
- [ ] Tag created and pushed
- [ ] Release notes published

## Code of Conduct

### Expected Behavior
- Be respectful and inclusive
- Focus on constructive feedback
- Help newcomers learn
- Maintain professional communication

### Unacceptable Behavior
- Harassment or discriminatory language
- Personal attacks
- Spamming or off-topic posts
- Sharing inappropriate content

### Reporting Violations
If you witness unacceptable behavior, please report it to the maintainers through GitHub issues or email.

## Getting Help

### Resources
- **Documentation**: Check the wiki first
- **Issues**: Search existing issues before creating new ones
- **Discussions**: Use GitHub discussions for questions
- **Community**: Join relevant forums or chat groups

### Asking Questions
When asking for help:

1. **Search First**: Check if the question has been asked before
2. **Be Specific**: Include relevant details and context
3. **Show Effort**: Explain what you've tried
4. **Use Proper Channels**: Use issues for bugs, discussions for questions

### Mentorship
Experienced contributors are encouraged to mentor newcomers:

- Answer questions patiently
- Provide constructive feedback
- Help with first contributions
- Share knowledge and best practices

## Recognition

### Contributors
All contributors are recognized in:
- **Contributors file**: List of all contributors
- **Changelog**: Credit for significant contributions
- **Release notes**: Mention of major contributors

### Recognition Levels
- **Contributor**: First accepted pull request
- **Regular Contributor**: Multiple accepted contributions
- **Maintainer**: Core team member with merge rights

Thank you for contributing to the B-Mobile System project! Your contributions help make Android more feature-rich and user-friendly.