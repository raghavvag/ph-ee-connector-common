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
- **Result:** BUILD SUCCESSFUL
- **Warnings:** 9 (pre-existing: deprecation, unchecked, redundant cast)
- **Conclusion:** Original project builds cleanly. Baseline confirmed.

### Phase 2 — Gradle Wrapper Upgrade (7.3 → 8.12.1)

- **Date:** pending
- **JDK:** 21 (Temurin 21.0.10+7)
- **Gradle:** 8.12.1
- **Result:** pending
- **Notes:** Gradle 7.3 Groovy runtime incompatible with JDK 21

### Phase 3 — Lombok Compatibility Fix

- **Date:** pending
- **Change:** Lombok 1.18.24 → 1.18.34
- **Result:** pending
- **Notes:** Lombok 1.18.24 crashes on JDK 21 (NoSuchFieldError: JCTree.JCImport.qualid)

### Phase 4 — JDK 21 Toolchain Configuration

- **Date:** pending
- **Change:** Add java.toolchain.languageVersion = 21
- **Result:** pending

### Phase 5 — Gradle 9 Forward Compatibility

- **Date:** pending
- **Gradle:** 9.0.0
- **Result:** pending

### Phase 6 — Final Validation (Revert to Stable 8.12.1)

- **Date:** pending
- **Result:** pending

---

## Research Repository

Detailed analysis, dependency graphs, and migration strategy documentation:
https://github.com/raghavvag/paymenthub-modernization-research

## Important Note

This branch contains **build tooling experimentation only**.
Framework upgrades (Spring Boot 3, Jakarta, Camel 4, Zeebe 8.5) will be implemented during the GSoC coding period.

