# Mappedin Android Samples - Project Documentation

## Project Synopsis

**Mappedin Android Samples** is an official collection of demonstration applications and tutorials that showcase how to integrate with the **Mappedin SDK for Android**. This repository serves as a comprehensive reference implementation for developers building indoor mapping experiences on Android using Mappedin's platform.

The repository contains 8+ sample modules ranging from basic "Hello World" examples to complex integrations with third-party Indoor Positioning Systems (IPS). It demonstrates progressive modernization from legacy Gradle builds through to modern Kotlin DSL configurations.

**Repository**: `sphilius/android`
**License**: MIT (Copyright 2023 Mappedin Inc.)
**Maintained by**: Mappedin/Integrations team
**Current SDK Version**: 5.9.0

---

## Project Purpose

1. **Educational Reference**: Provide developers with working code examples for every major Mappedin SDK feature
2. **Integration Guide**: Demonstrate how to integrate with third-party services (Indoor Atlas, Oriient IPS systems)
3. **Best Practices**: Show modern Android development patterns using Kotlin and AndroidX
4. **Version Migration**: Maintain examples across multiple SDK versions (v1 through v5) for backwards compatibility
5. **Quick Start**: Enable rapid prototyping with pre-configured sample projects

---

## What's Been Done

### Core Infrastructure
- ✅ **8 SDK version modules** created (SDKv1-v5 Examples + Web Integration + IPS Integrations)
- ✅ **20+ Kotlin example activities** in SDKv5 PlaygroundSamples covering all major SDK features:
  - Map rendering, wayfinding, directions, camera controls
  - Label styling (flat & floating), markers, tooltips
  - Interactivity, search, location enumeration
  - Blue dot (user location), level/building selection
  - Turn-by-turn navigation
- ✅ **Progressive Gradle modernization**: Evolved from legacy buildscript to modern plugins DSL and Kotlin DSL
- ✅ **Third-party IPS integration examples**: Indoor Atlas and Oriient positioning systems
- ✅ **Web integration example**: Demonstrates Mappedin Web v2 in AndroidView
- ✅ **Comprehensive README**: Documents all 12+ samples with links to developer guides

### Version Management
- ✅ **Regular SDK updates**: Repository maintained with every Mappedin SDK release
- ✅ **Latest version**: Updated to v5.9.0 (commit 3258d17)
- ✅ **API level upgrades**: Targets have been updated to Android 12+ (minSdk 30, targetSdk 35)
- ✅ **Kotlin modernization**: Upgraded from Java/Kotlin 1.5 to Kotlin 1.8.10

### Documentation
- ✅ **Root README.md**: Clear overview with structured sample table
- ✅ **Multiple README files**: Additional docs for IPS integrations and playground samples
- ✅ **Inline code comments**: Examples are annotated for clarity

---

## What's Worked Well

### ✅ Successful Approaches

1. **Multi-Version Strategy**: Maintaining separate example modules for each SDK version allows:
   - Developers to reference examples matching their SDK version
   - Backward compatibility for legacy projects
   - Clear evolution path for upgrades

2. **Modular Sample Design**: Each feature is isolated in its own Activity/Example:
   - Easy to copy-paste into production code
   - Reduced cognitive load for developers
   - Clear learning progression

3. **Active Maintenance**: Regular updates with each SDK release:
   - Repository stays relevant and trustworthy
   - Developers can rely on examples working with latest SDK
   - Shows commitment to developer experience

4. **Third-party Integrations**: The IPS samples (Indoor Atlas, Oriient) provide:
   - Production-ready patterns for complex integrations
   - Clear demonstration of location provider patterns
   - Blog post references for additional context

5. **Modern Android Practices**: Latest examples use:
   - Kotlin 100%
   - AndroidX libraries
   - Proper manifest exports for Android 12+
   - Kotlin DSL for build configuration

### ✅ Technical Achievements

- Successfully evolved build system without breaking legacy examples
- Gradle wrapper maintains consistency across environments
- Proper configuration of RTL support and hardware acceleration
- API documentation links well-organized and accessible

---

## What Hasn't Worked or Needs Improvement

### ⚠️ Gaps & Limitations

1. **No Automated CI/CD Pipeline**
   - Missing GitHub Actions workflows
   - No automated build/test verification
   - Pull request template absent
   - Manual verification required for PRs

2. **Minimal Test Coverage**
   - Only stub test files present (ExampleUnitTest.kt)
   - No meaningful unit or instrumented tests
   - No test examples for developers to reference
   - Difficult to catch breaking changes early

3. **Documentation Gaps**
   - No CHANGELOG.md for tracking version changes
   - No CONTRIBUTING.md guide for contributors
   - No development setup instructions
   - Limited inline documentation in IPS integration examples

4. **Code Quality Tooling Absent**
   - No lint configuration
   - No code style standards (ktlint, detekt)
   - No static analysis in CI
   - Inconsistent formatting possible across modules

5. **Incomplete Project Documentation**
   - No CLAUDE.md file (created in this session)
   - Limited architectural overview
   - Missing guidance on adding new samples
   - No troubleshooting guide

6. **Gradle Build Fragmentation**
   - Different Gradle versions and plugins across modules (7.x, 8.1.4)
   - Inconsistent dependency management patterns
   - Some modules use legacy buildscript, others use plugins DSL
   - Could benefit from unified Gradle build conventions

7. **Outdated Legacy Examples**
   - SDKv1-v3 examples may not reflect current best practices
   - Maintenance burden for older SDK versions
   - Could consider deprecation path

---

## What's Next to Do

### Priority 1: Foundation & Quality (Critical)

- [ ] **Create CHANGELOG.md**
  - Document all version updates and changes
  - Reference commit hashes
  - List breaking changes and migrations

- [ ] **Add GitHub Actions CI/CD Pipeline**
  - Build all samples on PR
  - Run lint/static analysis (detekt, ktlint)
  - Automated testing on Android emulator
  - Fail PRs on build/test failures
  - Generate build status badge for README

- [ ] **Create CONTRIBUTING.md**
  - Guidelines for adding new samples
  - Local development setup instructions
  - Testing requirements before PR
  - Code style guidelines (link to Android guidelines)
  - PR submission process

- [ ] **Establish Gradle Build Standards**
  - Unify Gradle wrapper version across all modules
  - Create shared build-conventions plugin
  - Move common configuration to gradle/libs.versions.toml
  - Standardize plugin DSL usage (remove legacy buildscript)

### Priority 2: Testing & Code Quality

- [ ] **Implement Automated Testing**
  - Add meaningful unit tests to each sample
  - Add instrumented tests for UI components
  - Create test utilities/helpers for SDK interactions
  - Document testing approach in examples

- [ ] **Add Static Analysis & Linting**
  - Configure detekt for Kotlin code analysis
  - Add ktlint for code style enforcement
  - Set up lint configuration for Android-specific checks
  - Create pre-commit hooks

- [ ] **Code Consistency Review**
  - Audit all 20+ examples for consistent patterns
  - Ensure naming conventions are uniform
  - Standardize error handling approaches
  - Document common patterns in architecture guide

### Priority 3: Developer Experience

- [ ] **Create Architecture Guide**
  - Document overall repository structure
  - Explain module organization
  - Provide flowcharts for sample relationships
  - Include decision rationale for design patterns

- [ ] **Add Development Setup Instructions**
  - Android Studio setup and plugin requirements
  - SDK requirements and compatibility matrix
  - Running and debugging individual samples
  - Common issues and solutions

- [ ] **Enhance Sample Documentation**
  - Add purpose statement to each Activity
  - Document expected output/behavior
  - Include screenshots or GIFs for visual samples
  - Create video walkthrough guide

- [ ] **Create Troubleshooting Guide**
  - Common Mappedin SDK integration issues
  - Android version compatibility problems
  - Build system issues and solutions
  - Performance optimization tips

### Priority 4: Optimization & Deprecation

- [ ] **Legacy Version Assessment**
  - Evaluate usage of SDKv1-v3 examples
  - Create deprecation path for old examples
  - Document migration guides from v1→v5
  - Consider archiving/removing obsolete samples

- [ ] **Performance Optimization**
  - Profile sample apps for memory/battery usage
  - Document optimization patterns
  - Add performance best practices guide
  - Include lazy loading and caching examples

- [ ] **Security Audit**
  - Review client ID/secret handling in samples
  - Document secure credential management
  - Add warnings about hardcoded secrets
  - Create security best practices guide

### Priority 5: Long-term Maintenance

- [ ] **Establish Release Process**
  - Create versioning strategy (semantic versioning)
  - Document release workflow
  - Automate version bumping
  - Create release notes template

- [ ] **Expand Third-Party Integrations**
  - Add examples for other IPS providers
  - Create integration template for new providers
  - Maintain compatibility with latest IPS SDK versions

- [ ] **Monitoring & Analytics**
  - Track repository usage/forks
  - Monitor GitHub issues and questions
  - Gather developer feedback
  - Use data to prioritize improvements

---

## Current Branch Status

**Branch**: `claude/add-project-documentation-011kk4KWZfJJeG12r6bq59X6`
**Purpose**: Add comprehensive project documentation
**Task**: Create CLAUDE.md file with project synopsis, history, and roadmap
**Status**: In Progress - Creating documentation for project context and next steps

---

## Quick Reference

### File Structure
```
/home/user/android/
├── SDKv5_Examples/PlaygroundSamples/     # Latest SDK samples (20+ examples)
├── SDKv4_Examples/                       # v4 SDK reference
├── SDKv3_Examples/                       # v3 SDK reference
├── SDKv2 Examples/                       # v2 SDK reference
├── SDKv1 Examples/                       # v1 SDK reference
├── MappedinWithIndoorAtlas/              # Indoor Atlas IPS integration
├── MappedinWithOriient/                  # Oriient IPS integration
├── Web_Examples/                         # Mappedin Web v2 integration
├── readme.md                             # Main documentation
├── CODEOWNERS                            # @MappedIn/Integrations
└── LICENSE                               # MIT License
```

### Key Dependencies
- **Mappedin SDK**: v5.9.0 (latest)
- **Kotlin**: 1.8.10
- **Android Gradle Plugin**: 8.1.4
- **Min SDK**: 30 (Android 11)
- **Target SDK**: 35 (Android 15)
- **Compile SDK**: 35

### Important Links
- [Mappedin Developer Docs](https://developer.mappedin.com/)
- [Android SDK API Docs](https://docs.mappedin.com/android-sdk-api/v5/latest/)
- [Developer Blog](https://www.mappedin.com/blog/developers/)

---

## Document History

- **2025-11-16**: Initial CLAUDE.md created with comprehensive project overview and roadmap
