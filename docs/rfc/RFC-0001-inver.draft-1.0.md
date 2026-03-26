# RFC-0001: InVer — Intentional Versioning Framework

| Field | Value |
|-------|-------|
| **RFC** | 0001 |
| **Title** | InVer — Intentional Versioning Framework |
| **Author** | Miquel Brazil |
| **Status** | Draft |
| **Created** | 2026-03-25 |
| **Updated** | 2026-03-25 |
| **License** | CC BY 4.0 |

---

## Abstract

This document defines **InVer (Intentional Versioning)**, a versioning framework for evolving software systems in which version numbers are derived from intentionally classified changes, applied within explicit scopes, and coordinated with release management conventions. InVer operates as a two-layer system: an internal weighted derivation layer that expresses the composition of a release, and an external canonical layer based on Semantic Versioning (SemVer) that communicates compatibility to consumers. The goal of InVer is to ensure that version numbers reflect *why* and *where* change occurred — not merely *that* change occurred.

---

## Status of This Memo

This document is an InVer Specification Draft. It defines a versioning framework intended for adoption by software projects and implementation as a standalone library. Distribution of this memo is unlimited.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119) when, and only when, they appear in all capitals.

---

## Table of Contents

1. [Motivation](#1-motivation)
2. [Terminology](#2-terminology)
3. [Core Principles](#3-core-principles)
4. [Architecture](#4-architecture)
5. [Change Classification](#5-change-classification)
6. [Scope and Consumer Model](#6-scope-and-consumer-model)
7. [Layer 1 — InVer Component Version](#7-layer-1--inver-component-version)
8. [Layer 2 — Canonical SemVer](#8-layer-2--canonical-semver)
9. [State Storage](#9-state-storage)
10. [Changelog Integration](#10-changelog-integration)
11. [Implementation Guidance](#11-implementation-guidance)
12. [Security Considerations](#12-security-considerations)
13. [References](#13-references)
14. [Author](#14-author)
15. [License and Citation](#15-license-and-citation)
16. [Changelog](#16-changelog)

---

## 1. Motivation

Existing versioning conventions each address a subset of the problem:

**Semantic Versioning (SemVer)** defines what a version number communicates about compatibility, but does not define how to compute the next version number from the content of a release. The decision of whether to bump MAJOR, MINOR, or PATCH remains human judgment. In practice, many teams apply SemVer inconsistently or arbitrarily.

**Calendar Versioning (CalVer)** encodes when a release was made, which is useful for time-oriented release trains but provides no signal about what changed or how much.

**Increment-by-convention** schemes — "bump the patch number when you release" — are explicit about their arbitrariness. They provide unique release identifiers but no descriptive value.

None of these approaches answer the question a development team most needs answered at release time: *given what we have built and how we have classified it, what version number should this release carry, and why?*

InVer addresses this by making version derivation a calculated output of a structured classification process, while preserving SemVer compatibility for external communication. Version numbers become explainable, consistent, and deterministic — derived from the work, not assigned to it.

---

## 2. Terminology

**Change** — a single discrete modification to a system, classified by its primary intent.

**Release** — a collection of changes shipped together as a deployed unit.

**Classification** — the assignment of a primary type to a change based on its intent.

**Component** — a versioned subsystem within a larger product (e.g., application layer, API, platform).

**Scope** — a declared boundary defining which consumers a version applies to.

**Consumer** — any person or system that depends on the behavior of a scoped component.

**Contract** — the expected behavior or interface that a scope's consumers depend on.

**Contract-relevance** — a property of a change: it is contract-relevant to a scope if it alters the expected behavior or interface that the scope's consumers depend on.

**Feature credit** — the count of features from prior releases that did not reach the threshold required to increment MINOR, carried forward to the next release.

**Release score** — a weighted numeric measure of the composition of a release, used as internal metadata and not exposed in the public version number.

**Phase** — the current state of a component's versioning lifecycle: `pre-1.0` or `post-1.0`.

**Canonical version** — the single public-facing version number used to identify a deployed release across all systems.

---

## 3. Core Principles

1. **Classify by intent, not outcome.** Every change MUST be categorized by its purpose before it affects a version number. Classification precedes derivation.

2. **Version numbers are derived, not guessed.** Version progression MUST be calculated from classified change data according to the rules in this specification. Ad hoc assignment is not InVer-compliant.

3. **Scopes are explicit.** Different components of a system MAY carry independent version histories. A change's effect on a version MUST be evaluated relative to the declared scope of that version.

4. **Compatibility is communicated intentionally.** SemVer MUST be used as the canonical public version where compatibility signaling is required. InVer's weighted derivation layer MUST NOT be used as a substitute for SemVer compatibility semantics.

5. **Every release is uniquely identifiable.** The canonical version MUST increment on every deployed release, regardless of the nature of changes included. No two deployed releases of the same component MAY carry the same canonical version.

6. **Two layers serve two purposes.** The InVer component version explains what a release contains. The canonical SemVer communicates how consumers should treat it. Both MUST be derived from the same classified change data.

---

## 4. Architecture

InVer operates in two complementary layers that serve distinct purposes and audiences.

```
Classified changes
       │
       ▼
Layer 1: InVer Component Version
  (weighted derivation — internal, expressive)
       │
       ▼
Layer 2: Canonical SemVer
  (highest-impact-wins — public, compatibility-facing)
```

**Layer 1 (InVer Component Version)** applies a weighted derivation algorithm to classified changes, producing a `MAJOR.MINOR.PATCH` component version that reflects the pace and composition of development. This layer is active throughout both the pre-1.0 and post-1.0 phases, though its role as the primary public signal diminishes after the 1.0 milestone.

**Layer 2 (Canonical SemVer)** applies a highest-impact-wins classification to produce the public release identifier, which MUST be used as the canonical version across all external systems including observability tools, package registries, and release announcements.

The two layers are complementary, not competing. An implementing system MUST maintain both.

---

## 5. Change Classification

Every change included in a release MUST be assigned exactly one primary type from the following taxonomy.

### 5.1 Primary Types

| Type | Definition |
|------|-----------|
| `feature` | Adds new user-facing or system-facing capability |
| `fix` | Corrects behavior that was already intended or promised |
| `refactor` | Reworks implementation or structure without adding capability or correcting bugs |
| `maintenance` | Non-functional changes — documentation, style, copy, assets, configuration |
| `platform` | Changes to the underlying foundation: runtime, dependencies, deployment infrastructure, architecture |

### 5.2 Classification Rules

A change MUST be assigned the type that best represents its primary intent. When a change serves multiple purposes, it SHOULD be split into multiple changes, each with its own classification. If splitting is not practical, the highest-impact type MUST be assigned.

**Refactor boundary:** A `refactor` that is deep enough to alter the system's foundation — such as replacing a dependency injection structure, changing a persistence strategy, or reorganizing architectural boundaries — MUST be reclassified as `platform`.

**Platform counting:** The platform flag is binary per release. One or more `platform`-classified changes in a release counts as `1`, regardless of the total number of platform changes. Implementers MUST NOT count individual platform changes cumulatively.

**Pre-1.0 breaking changes:** Before version `1.0.0`, changes that break existing behavior do not constitute a separate classification type. They MUST be classified under the appropriate primary type (`feature`, `fix`, etc.) and tagged with `breaking`. See Section 5.3.

### 5.3 Tags (Modifiers)

Changes MAY carry one or more modifier tags in addition to their primary type. Tags affect release interpretation and changelog presentation but do not independently affect version derivation mathematics.

| Tag | Meaning |
|-----|---------|
| `breaking` | The change may break compatibility for consumers of its scope |
| `deprecated` | The behavior is marked for future removal |
| `removed` | The behavior has been removed |

A change tagged `breaking` MUST trigger a MAJOR bump in Layer 2 (canonical SemVer) after the `1.0.0` milestone. Before `1.0.0`, the `breaking` tag is informational only.

---

## 6. Scope and Consumer Model

### 6.1 Scope Declaration

An implementing project MUST declare one or more named scopes. Each scope identifies a versioned boundary and its consumers. The following scopes are RECOMMENDED as a baseline:

| Scope | Consumers |
|-------|----------|
| `product` | End users, customers, supported API clients, integrations, external systems |
| `api` | UI layer, dashboard, external API clients, automations, webhooks |
| `platform` | Internal developers, deployment operators, components depending on the foundation |
| `developer` | Contributors, CI/CD systems, local development environments |

Projects MAY define additional scopes appropriate to their architecture.

### 6.2 Contract-Relevance

A change is **contract-relevant** to a scope if it alters the expected behavior or interface that the scope's consumers depend on. Contract-relevance is the determining criterion for whether a change affects the version of a given scope.

The correct boundary for evaluating contract-relevance is:

> *Is this change contract-relevant to the scope whose version is being calculated?*

Not: *Is this change external to the team?* — this boundary is ambiguous and inconsistently applied.

### 6.3 Cross-Scope Effects

The same change MAY be contract-relevant to one scope and irrelevant to another. When computing a version for a given scope, an implementing system MUST evaluate only changes that are contract-relevant to that scope.

Example: a change to the CI/CD pipeline is contract-relevant to the `developer` scope but not to the `product` scope. It MUST NOT trigger a MINOR or MAJOR bump in the product canonical version.

---

## 7. Layer 1 — InVer Component Version

The InVer component version uses `MAJOR.MINOR.PATCH` structure. Derivation rules differ before and after the `1.0.0` milestone.

### 7.1 Pre-1.0 Derivation

Before `1.0.0`, the component version reflects the pace and composition of development activity. The primary public compatibility guarantees of SemVer do not apply in this phase; instead, the component version expresses how much has changed and of what kind.

#### 7.1.1 MINOR Increment

```
feature_pool    = feature_credit + feature_count
minor_increment = platform_flag + floor(feature_pool / 5)
new_credit      = feature_pool mod 5
```

Where:
- `platform_flag` = `1` if any `platform`-classified change exists in the release, otherwise `0`
- `feature_count` = count of `feature`-classified changes in this release
- `feature_credit` = remainder carried forward from the previous release (see Section 7.1.2)

The feature threshold of `5` is the default. Implementations MAY make this configurable. See Section 9.

#### 7.1.2 Feature Carry-Forward

Features that do not reach the threshold within a single release MUST NOT be discarded. The remainder (`new_credit`) MUST be stored in state and added to `feature_count` in the next release calculation. This ensures that delivered features accumulate and eventually move the version forward across multiple releases.

#### 7.1.3 PATCH Value

PATCH derivation depends on the nature of the MINOR increment in the same release:

```
if minor_increment > 0 AND feature threshold was crossed:
    patch = fix_count
    // Reset: a new capability baseline has begun

if minor_increment > 0 AND minor was driven by platform flag only:
    patch = old_patch + fix_count
    // Carry: the foundation changed, not the capability line

if minor_increment == 0:
    patch = old_patch + fix_count
    // Carry: no new baseline
```

The distinction between a feature-driven MINOR bump and a platform-only MINOR bump is intentional and MUST be preserved by implementations. A platform-only bump changes the technical foundation but not the visible capability baseline; patch history is therefore continuous. A feature-driven bump begins a new capability baseline; patch resets to reflect only fixes within that baseline.

`refactor` and `maintenance` changes MUST NOT contribute to the PATCH value in the public component version.

#### 7.1.4 Pre-1.0 Example

```
Starting state:
  component version: 0.18.12
  feature_credit: 2

Release contents:
  platform changes: 1
  features: 6
  fixes: 4
  refactors: 2

Derivation:
  feature_pool    = 2 + 6 = 8
  minor_increment = 1 + floor(8 / 5) = 2
  new_credit      = 8 mod 5 = 3
  patch           = 4  (reset: feature threshold crossed)

Result: 0.20.4
Carried state: feature_credit = 3
```

#### 7.1.5 Breaking Changes Pre-1.0

Before `1.0.0`, changes tagged `breaking` are recorded in the changelog and release notes but do not independently trigger a version increment. In active pre-release development, the concept of "breaking" is often ambiguous across developer-facing, internal, and user-facing contexts. Implementations SHOULD document breaking changes clearly but MUST NOT assign them a dedicated version bump pre-1.0.

### 7.2 The 1.0.0 Milestone

`1.0.0` MUST be a deliberate declaration by the project author or maintainer that the product's external contract is stable enough to support formal compatibility promises. It MUST NOT be computed by the InVer algorithm. No formula threshold triggers `1.0.0`; it is an intentional act.

After `1.0.0` is declared, Layer 2 (canonical SemVer) becomes the primary public signal. The InVer component version continues to be maintained internally.

### 7.3 Release Score

The release score is an internal weighted measure of the composition of a release. It MUST NOT appear in the public component version or the canonical SemVer. It is RECOMMENDED for use in changelog depth, QA scope decisions, and release communication.

```
release_score = (feature_remainder × 10)
              + (refactor_count × 5)
              + (fix_count × 2)
              + (maintenance_count × 1)
```

Where `feature_remainder` is the `new_credit` value computed in Section 7.1.2.

Implementations MAY make the weights configurable. See Section 9.

---

## 8. Layer 2 — Canonical SemVer

### 8.1 Purpose

The canonical SemVer serves as:

- The primary public release identifier, used consistently across all external systems (observability tools, package registries, release announcements, deployment records)
- The compatibility signal for consumers of the product

### 8.2 Always Increment

The canonical version MUST increment on every deployed release. This is a hard requirement, not a recommendation. A release that produces no new canonical version is indistinguishable from no release at all to observability and debugging tools. PATCH is always available as the safe default increment and MUST be used when neither MAJOR nor MINOR criteria are met.

### 8.3 Decision Algorithm

For each release, the following algorithm MUST be applied in order:

```
1. If any change is contract-relevant to the product or API scope
   AND is tagged `breaking` or removes previously supported behavior:
       → bump MAJOR, reset MINOR and PATCH to 0

2. Else if any change is contract-relevant to the product scope
   AND introduces backward-compatible new capability,
   OR any change alters a declared, supported contract for engineering consumers:
       → bump MINOR, reset PATCH to 0

3. Else (any release is shipped):
       → bump PATCH
```

### 8.4 Decision Table

| Condition | Scope | Consumer Impact | SemVer Bump |
|-----------|-------|----------------|-------------|
| Backward-incompatible change to product or API contract | Product / API | Breaks consumers | **MAJOR** |
| Backward-compatible new capability added to product | Product | New capability available | **MINOR** |
| Declared internal contract changed for supported engineering consumers | Engineering | Requires internal adaptation | **MINOR** |
| Bug fixes only | Any | Behavior corrected, no contract change | **PATCH** |
| Maintenance only (docs, style, copy, assets) | Any | No behavioral change | **PATCH** |
| Internal refactors with no declared contract change | Any | No contract change | **PATCH** |
| Deployment, CI/CD, runtime, or configuration changes | Engineering | Operational only | **PATCH** |
| Release shipped with no contract-crossing changes | Any | Observability boundary | **PATCH** |

### 8.5 Key Rules

**Highest impact wins.** Only the highest applicable effect determines the bump. Changes are not cumulative in the canonical SemVer. An implementation MUST apply one bump per release, at the level of the highest qualifying change.

**PATCH is the default.** When no MAJOR or MINOR criteria are met, PATCH MUST be incremented. PATCH represents "a release occurred." This ensures every release is uniquely identifiable.

**Internal changes do not automatically raise MINOR.** Only changes to declared, supported internal contracts trigger MINOR. CI configuration, internal refactors, undeclared internal behavioral changes, and developer tooling updates that do not alter a supported contract MUST be treated as PATCH.

**PATCH is not cumulative.** Twelve fixes produce one PATCH increment, not twelve. The count of fixes belongs in InVer release score and changelog metadata, not in the canonical version number.

### 8.6 Canonical Version Examples

```
Example 1 — Fix-only release
  3 fixes, 2 refactors → 1.4.7 → 1.4.8

Example 2 — Feature release
  1 new product capability, 5 fixes → 1.4.8 → 1.5.0

Example 3 — Internal contract change
  Modified internal API used by dashboard (no user-facing change)
  → 1.5.0 → 1.6.0

Example 4 — Breaking API change
  Removed API endpoint used by supported clients → 1.6.0 → 2.0.0

Example 5 — Developer tooling changes only
  Updated deployment pipeline, improved local dev setup
  → 2.0.0 → 2.0.1

Example 6 — Platform-only release
  Runtime upgrade, no contract change → 2.0.1 → 2.0.2
```

---

## 9. State Storage

An implementing project MUST maintain persistent state between releases. The minimum required state is:

- Current component version (`MAJOR.MINOR.PATCH`)
- Current canonical version (`MAJOR.MINOR.PATCH`)
- Feature credit (integer, carried forward between releases)
- Current phase (`pre-1.0` or `post-1.0`)

Implementations SHOULD store this state in a structured, machine-readable format within the project repository. The RECOMMENDED directory is `.inver/` at the repository root.

### 9.1 Recommended State Files

**`config.json`** — InVer configuration for the project:

```json
{
  "schemaVersion": "1.0",
  "scopes": ["product", "api", "platform", "developer"],
  "featureThreshold": 5,
  "platformFlag": "binary",
  "patchResetOnFeatureBump": true,
  "patchCarryOnPlatformBump": true,
  "releaseScore": {
    "featureRemainder": 10,
    "refactor": 5,
    "fix": 2,
    "maintenance": 1
  }
}
```

**`version.json`** — current version state:

```json
{
  "schemaVersion": "1.0",
  "componentVersion": "0.20.4",
  "canonicalVersion": "0.20.4",
  "featureCredit": 3,
  "phase": "pre-1.0"
}
```

**`release_score.json`** — metadata for the most recent release:

```json
{
  "schemaVersion": "1.0",
  "releaseId": "2026-W12.001",
  "releaseScore": 48,
  "components": {
    "platformFlag": 1,
    "featureCount": 6,
    "featureRemainder": 3,
    "fixCount": 4,
    "refactorCount": 2,
    "maintenanceCount": 0
  },
  "semverEffect": "minor",
  "causedBy": ["platform", "feature_threshold"]
}
```

---

## 10. Changelog Integration

InVer derivation SHOULD be driven by changelog data. Each changelog entry MUST carry a primary classification type. Entries MAY carry one or more modifier tags.

Implementations SHOULD support machine-readable type annotations embedded in or alongside human-readable changelog entries. The specific format of these annotations is left to the implementation.

The following principle MUST be preserved: classification determines version derivation. Therefore changelog entries MUST be classified before version derivation occurs for a release.

---

## 11. Implementation Guidance

### 11.1 Reference Implementation

The reference implementation of InVer is written in PHP and maintained as part of the nCompass project. It SHOULD be consulted when resolving ambiguities in this specification.

### 11.2 Independent Implementations

InVer is designed to be implementable independently in any language. Conforming implementations MUST:

- Implement all five primary change classification types
- Implement feature carry-forward
- Implement the patch reset/carry distinction for feature-driven vs. platform-only MINOR bumps
- Implement the Layer 2 canonical SemVer decision algorithm
- Ensure every release produces a new canonical version
- Maintain persistent feature credit state between releases

Conforming implementations SHOULD:

- Support configurable feature threshold
- Support configurable release score weights
- Implement the `.inver/` directory structure or a compatible equivalent
- Support the `phase` field to distinguish pre-1.0 and post-1.0 behavior

Conforming implementations MAY:

- Extend the classification taxonomy with additional types provided they do not conflict with the five primary types
- Support additional scopes beyond the four recommended in Section 6.1
- Implement changelog format integrations appropriate to their ecosystem

### 11.3 Workflow Independence

InVer MUST be workflow-aware but MUST NOT be workflow-dependent. Implementations MUST NOT require a specific branching strategy, release tooling, or project management convention. The framework SHOULD be integratable alongside any development workflow, including but not limited to GitFlow, trunk-based development, and calendar-oriented release trains.

---

## 12. Security Considerations

InVer does not involve cryptographic operations, network communication, or authentication. The primary security consideration for implementations is the integrity of the classification and state storage:

- Feature credit and version state MUST be stored in a tamper-evident location (such as a version-controlled repository) to prevent unauthorized version manipulation.
- Classification SHOULD be performed by a trusted actor or verified tooling to prevent misclassification that inflates or deflates version numbers.
- Implementations that read changelog or commit data from external sources SHOULD validate the source before using it to drive version derivation.

---

## 13. References

**Normative:**

- [RFC 2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997. https://datatracker.ietf.org/doc/html/rfc2119
- [SEMVER] Preston-Werner, T., "Semantic Versioning 2.0.0". https://semver.org

**Informative:**

- [CALVER] "Calendar Versioning". https://calver.org
- [KEEPACHANGELOG] "Keep a Changelog". https://keepachangelog.com
- [CONVCOMMITS] "Conventional Commits 1.0.0". https://www.conventionalcommits.org

---

## 14. Author

**Miquel Brazil**
Creator of InVer and lead maintainer of the nCompass project.

Correspondence regarding this specification may be directed to the author via the project repository.

---

## 15. License and Citation

This document is licensed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**.

You are free to share and adapt this material for any purpose, including commercially, provided that appropriate credit is given, a link to the license is provided, and any changes are indicated.

Full license text: https://creativecommons.org/licenses/by/4.0/

© 2026 Miquel Brazil.

**Canonical citation:**

```
Brazil, M. "InVer: Intentional Versioning Framework." RFC-0001, 2026.
https://github.com/outtaknoware/nCompass/docs/rfc/RFC-0001-inver.md
```

---

## 16. Changelog

| Version | Date | Description |
|---------|------|-------------|
| Draft 1.0 | 2026-03-25 | Initial draft. Full pre-1.0 derivation algorithm, Layer 2 canonical SemVer, scope model, and state storage specification. |
