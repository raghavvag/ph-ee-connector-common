# Payment Hub EE — PoC Modernization Experiments

> **Branch:** `poc/platform-modernization-spike`
> **Repository:** `ph-ee-connector-common`
> **Author:** Raghav
> **Purpose:** Pre-proposal validation experiments for GSoC 2025

## Objective

Validate the feasibility of modernizing the Payment Hub EE dependency stack by performing controlled upgrade experiments on the shared connector-common library.

## Target Stack

| Component | Current | Target |
|---|---|---|
| Java | 8/17 | 21 (LTS) |
| Gradle | 7.3 | 8.12.1 (stable) / 9.0 (verified) |
| Lombok | 1.18.24 | 1.18.34 |
| Spring Boot | 2.6.2 | 3.2.x (future) |
| Apache Camel | 3.4.0 | 4.x (future) |
| Zeebe | 8.1.1 | 8.5.x (future) |

## Experiment Log

### Phase 1 — Baseline Build Verification

- **Date:** 2025-03-12
- **JDK:** 17 (Temurin 17.0.18+8)
- **Gradle:** 7.3 (original)
- **Result:** ✅ BUILD SUCCESSFUL
- **Warnings:** 9 (pre-existing: deprecation, unchecked, redundant cast)
- **Conclusion:** Original project builds cleanly. Baseline confirmed.

### Phase 2 — Gradle Wrapper Upgrade (7.3 → 8.12.1)

- **Date:** 2025-03-12
- **JDK:** 21 (Temurin 21.0.10+7)
- **Gradle:** 8.12.1
- **Result:** ✅ WRAPPER UPGRADED SUCCESSFULLY
- **Build test:** ❌ BUILD FAILED — Lombok 1.18.24 incompatible with JDK 21
- **Error:** `NoSuchFieldError: Class com.sun.tools.javac.tree.JCTree$JCImport does not have member field 'com.sun.tools.javac.tree.JCTree qualid'`
- **Conclusion:** Gradle 8.12.1 runs correctly on JDK 21. Build failure is annotation processor (Lombok), not build system.

### Phase 3 — Lombok Compatibility Fix

- **Date:** 2025-03-12
- **Change:** Lombok 1.18.24 → 1.18.34
- **Result:** ✅ BUILD SUCCESSFUL
- **Warnings:** 9 (same pre-existing warnings, no new issues)
- **Conclusion:** Lombok was the only JDK 21 compile-time blocker. Upgrade resolves annotation processing failures.

### Phase 4 — JDK 21 Toolchain Configuration

- **Date:** 2025-03-12
- **Change:** Added `java.toolchain.languageVersion = 21`, removed `sourceCompatibility`
- **Result:** ✅ BUILD SUCCESSFUL (compileJava + compileTestJava)
- **Conclusion:** JDK 21 toolchain configuration works correctly with Gradle 8.12.1.

### Phase 5 — Gradle 9 Forward Compatibility

- **Date:** 2025-03-12
- **Gradle:** 9.0.0
- **Wrapper upgrade:** ✅ SUCCESSFUL
- **Build test:** ❌ BUILD FAILED
- **Error:** `com.jfrog.artifactory` plugin 4.24.23 uses removed `convention` API
- **Conclusion:** Gradle 9 is not yet compatible due to plugin-level breakpoint. The project code itself has no Gradle 9 issues — only the Artifactory plugin needs upgrading.

### Phase 6 — Final Validation (Revert to Stable 8.12.1)

- **Date:** 2025-03-12
- **Gradle:** 8.12.1 (reverted from 9.0)
- **Result:** ✅ BUILD SUCCESSFUL
- **Stack:** Gradle 8.12.1 + JDK 21 + Lombok 1.18.34
- **Conclusion:** Stable modernized baseline established.

## Summary of Findings

| Finding | Status |
|---|---|
| JDK 21 compilation | ✅ Works after Lombok upgrade |
| Gradle 8.12.1 | ✅ Fully compatible |
| Gradle 9.0 | ⚠️ Blocked by Artifactory plugin only |
| Lombok 1.18.34 | ✅ Resolves JDK 21 annotation processing |
| Java toolchain | ✅ Correctly configured |
| Spring Boot upgrade | 🔜 Planned for GSoC |
| Jakarta migration | 🔜 Planned for GSoC |

---

## Research Repository

Detailed analysis, dependency graphs, and migration strategy documentation:
https://github.com/raghavvag/paymenthub-modernization-research

## Important Note

This branch contains **build tooling experimentation only**.
Framework upgrades (Spring Boot 3, Jakarta, Camel 4, Zeebe 8.5) will be implemented during the GSoC coding period.

