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

This document defines **InVer (Intentional Versioning)**, a framework for deriving and coordinating versioning across multiple strategies and scopes. InVer operates as a three-layer system: a **Lineage layer** that signals product era and long-term compatibility expectations, a **Compatibility Layer** that communicates compatibility to consumers using a pluggable external versioning strategy, and a **Composition Layer** that computes version progression from intentionally classified changes and captures change density as an internal signal.

The name InVer carries a deliberate double meaning. It stands for both **Intentional Versioning** — because version numbers are derived from classified decisions rather than assigned arbitrarily — and **Internal Versioning** — because the richest version signal is maintained internally, separate from the simplified external presentation. This dual role is architectural, not cosmetic.

The goal of InVer is to ensure that version numbers reflect *why* and *where* change occurred — not merely *that* change occurred.

---

## Status of This Memo

This document is an InVer Specification Draft. It defines a versioning framework intended for adoption by software projects and implementation as a standalone library. Distribution of this memo is unlimited.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119) when, and only when, they appear in all capitals.

---

## Table of Contents

1. [Motivation](#1-motivation)
2. [Terminology](#2-terminology)
3. [Core Principles](#3-core-principles)
4. [Architecture Overview](#4-architecture-overview)
5. [Change Classification](#5-change-classification)
6. [Change Density](#6-change-density)
7. [Scope and Consumer Model](#7-scope-and-consumer-model)
8. [Layer 1 — Lineage](#8-layer-1--lineage)
9. [Layer 2 — Compatibility Layer](#9-layer-2--compatibility-layer)
10. [Layer 3 — Composition Layer](#10-layer-3--composition-layer)
11. [Lineage Stability Modes and Canonical Version Selection](#11-lineage-stability-modes-and-canonical-version-selection)
12. [External Versioning Strategies](#12-external-versioning-strategies)
13. [State Storage](#13-state-storage)
14. [Changelog Integration](#14-changelog-integration)
15. [Implementation Guidance](#15-implementation-guidance)
16. [Related Work](#16-related-work)
17. [Security Considerations](#17-security-considerations)
18. [References](#18-references)
19. [Author](#19-author)
20. [License and Citation](#20-license-and-citation)
21. [Changelog](#21-changelog)

---

## 1. Motivation

Existing versioning conventions each address a subset of the problem:

**Semantic Versioning (SemVer)** defines what a version number communicates about compatibility, but does not define how to compute the next version from the content of a release. The decision of whether to bump MAJOR, MINOR, or PATCH remains human judgment. In practice, many teams apply SemVer inconsistently or arbitrarily. More fundamentally, SemVer compresses a release into a small number of compatibility signals, discarding information about the scale and composition of change.

**Calendar Versioning (CalVer)** encodes when a release was made, which is useful for time-oriented release trains but provides no signal about what changed or how much.

**Increment-by-convention** schemes — "bump the patch number when you release" — are explicit about their arbitrariness. They provide unique release identifiers but no descriptive value.

None of these approaches answer the question a development team most needs answered at release time: *given what we have built and how we have classified it, what version number should this release carry, and why?*

InVer addresses this by introducing a structured derivation layer — change density — that preserves the composition and magnitude of change as a first-class signal, while coordinating with existing versioning strategies for external communication. InVer does not replace SemVer or CalVer. It provides the derivation engine that feeds them.

---

## 2. Terminology

**Change** — a single discrete modification to a system, classified by its primary intent.

**Release** — a collection of changes shipped together as a deployed unit.

**Classification** — the assignment of a primary type to a change based on its intent.

**Change density** — a measure of the amount and type of change introduced in a release, expressed through weighted contributions of different change classifications. Change density captures the composition and magnitude of work within a release; it is the primary internal signal InVer preserves that external versioning schemes discard.

**Component** — a versioned subsystem within a larger product (e.g., application layer, API, platform).

**Scope** — a declared boundary defining which consumers a version applies to.

**Consumer** — any person or system that depends on the behavior of a scoped component.

**Contract** — the expected behavior or interface that a scope's consumers depend on.

**Contract-relevance** — a property of a change: it is contract-relevant to a scope if it alters the expected behavior or interface that the scope's consumers depend on.

**Lineage** — a long-lived development stream or product generation, representing a compatibility universe within which releases are versioned.

**Stability mode** — the current state of a lineage: pre-stable or stable. Stability mode determines which layer governs canonical version selection.

**Feature credit** — the count of features from prior releases that did not reach the threshold required to increment the minor version, carried forward to the next release.

**Release score** — the numeric expression of change density for a release. Computed from weighted contributions of classified changes. Used as internal metadata; not exposed in the public version.

**External versioning strategy** — the versioning scheme used to produce the canonical public release version. SemVer is the default. Other strategies (CalVer, 0Ver, custom) MAY be substituted.

**Canonical version** — the single public-facing version number used to identify a deployed release across all systems.

---

## 3. Core Principles

1. **Classify by intent, not outcome.** Every change MUST be categorized by its purpose before it affects a version number. Classification precedes derivation.

2. **Version numbers are derived, not guessed.** Version progression MUST be calculated from classified change data according to the rules in this specification.

3. **Lineage defines the universe.** The version of a release is always evaluated within the context of its lineage. Versions are not comparable across lineages.

4. **Scopes are explicit.** Different components of a system MAY carry independent version histories. A change's effect on a version MUST be evaluated relative to the declared scope.

5. **Change density is a first-class signal.** The composition and magnitude of change MUST be computed and retained as internal metadata, even when simplified for external presentation.

6. **External versioning is pluggable.** InVer provides the derivation engine. The external versioning strategy — SemVer by default — is a presentation layer that MAY be substituted without altering the internal derivation logic.

7. **Every release is uniquely identifiable.** The canonical version MUST increment on every deployed release. No two deployed releases of the same component within the same lineage MAY carry the same canonical version.

8. **Three layers serve three purposes.** Lineage signals product era. The canonical release version communicates compatibility. Change density (InVer derivation) explains what changed and how much. All three MUST be maintained.

---

## 4. Architecture Overview

InVer operates in three complementary layers. Each layer serves a distinct audience and purpose.

```
Product Reality
      |
      v
Layer 1: Lineage
  (product era, compatibility universe, marketing identity)
      |
      v
Layer 3: Composition Layer
  (change density, weighted derivation, internal signal)
      |
      v
Layer 2: Compatibility Layer
  (public-facing, pluggable external strategy, compatibility signal)
```

The arrow order reflects logical dependency — lineage frames everything, the Composition Layer processes classified changes, and the Compatibility Layer produces the external canonical version. All three layers are always maintained. Lineage stability mode determines whether the Compatibility Layer or Composition Layer serves as the canonical public-facing version.

**Layer 1 — Lineage** answers: *what product era or release family does this work belong to?* It is expressed through branch structure and product naming. It defines the compatibility universe within which a release exists.

**Layer 2 — Compatibility Layer** answers: *how should consumers of this product treat this release?* It applies a pluggable external versioning strategy (SemVer by default) to produce the public release identifier. This layer is canonical in stable lineages.

**Layer 3 — Composition Layer** answers: *what changed, how much, and of what kind?* It applies the weighted derivation algorithm to classified changes, computing both the internal component version and the release score (change density). This layer is canonical in pre-stable lineages and continues as internal metadata in stable lineages.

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

A change MUST be assigned the type that best represents its primary intent. When a change serves multiple purposes, it SHOULD be split into separate classified changes. If splitting is not practical, the highest-impact type MUST be assigned.

**Refactor boundary:** A `refactor` deep enough to alter the system's foundation — such as replacing a dependency injection structure, changing a persistence strategy, or reorganizing architectural boundaries — MUST be reclassified as `platform`.

**Platform counting:** The platform flag is binary per release. One or more `platform`-classified changes counts as `1`, regardless of total count. Implementations MUST NOT count platform changes cumulatively.

**Breaking changes:** Before a lineage reaches stable mode, changes that break existing behavior do not constitute a separate classification type. They MUST be classified under the appropriate primary type and tagged `breaking`. In stable lineages, the `breaking` tag triggers a MAJOR bump per Section 9.3.

### 5.3 Tags (Modifiers)

Changes MAY carry one or more modifier tags in addition to their primary type. Tags affect release interpretation and changelog presentation but do not independently affect version derivation mathematics in pre-stable lineages.

| Tag | Meaning |
|-----|---------|
| `breaking` | The change breaks compatibility for consumers of its scope |
| `deprecated` | The behavior is marked for future removal |
| `removed` | The behavior has been removed |
| `alternative` | Simultaneously marks an existing behavior as deprecated and identifies a preferred replacement |

The `breaking` tag MAY be applied to any primary type — not only `feature`. A `fix` that refactors an entire subsystem, a `platform` change that alters a consumed interface, or a `maintenance` change that removes a documented behavior may all legitimately carry `breaking`. The tag reflects consumer impact, not the author's intent.

The `alternative` tag represents the concurrent deprecation of one contract and the introduction of a preferred replacement. It SHOULD be used when a new approach supersedes an existing one with a defined migration path. It is distinct from `deprecated` alone, which marks removal without providing a replacement.

---

## 6. Change Density

Change density is one of InVer's most significant contributions to the versioning landscape.

> **SemVer communicates compatibility boundaries. InVer communicates change density.**

Traditional versioning systems compress a release into a small number of compatibility signals, discarding information about the scale and composition of change. A release with one fix and a release with forty fixes are indistinguishable at the SemVer level if both produce a PATCH increment. Change density restores that signal.

### 6.1 Definition

**Change density** is a measure of the amount and type of change introduced in a release, expressed through weighted contributions of different change classifications.

Change density allows teams to:
- Compare releases quantitatively, independent of compatibility classification
- Understand the distribution of effort across change types
- Reason about release risk beyond compatibility boundaries
- Calibrate QA depth, changelog detail, and release communication to the actual weight of change

### 6.2 Weights

| Change Type | Weight | Rationale |
|-------------|--------|-----------|
| Platform (flag) | ×10 | A platform change is a foundational shift; the minimum density signal should be non-zero for platform-only releases |
| Feature pool (`feature_credit + feature_count`) | ×10 | Full pool reflects all accumulated feature momentum driving this release |
| Refactor | ×5 | Structural changes carry meaningful engineering risk |
| Fix | ×2 | Behavioral corrections are significant but bounded |
| Maintenance | ×1 | Non-functional changes carry minimal signal |

These weights are the default configuration. Implementations MAY make them configurable per project via `configVersion`-tracked configuration. See Section 13.

### 6.3 Release Score and PATCH Distinction

Two formulas are derived from the same classified change data. They serve different purposes and MUST NOT be conflated.

**Release Score** — the total density of the release. Uses the full feature pool (credit + count) because it measures everything that happened in this release:

```
release_score = (platform_flag     × 10)
              + (feature_pool      × 10)
              + (refactor_count    ×  5)
              + (fix_count         ×  2)
              + (maintenance_count ×  1)

where: feature_pool = feature_credit + feature_count
```

**PATCH increment** — the residual density within the current minor baseline. Uses only `feature_remainder` (not the full pool) because features that cleared the MINOR threshold have already been expressed in the MINOR increment:

```
patch_increment = (feature_remainder × 10)
                + (refactor_count    ×  5)
                + (fix_count         ×  2)
                + (maintenance_count ×  1)

where: feature_remainder = feature_pool mod 5
```

The difference between the two is `(feature_pool - feature_remainder) × 10` — the density "expressed" through MINOR increments. This is an intentional and meaningful distinction.

The release score MUST NOT appear in the public canonical version. It is internal metadata for changelog depth, QA scope, and release communication calibration.

### 6.4 Examples

**Example: Two PATCH-equivalent releases under SemVer**

```
Release A: 0 platform, 1 feature (no credit), 0 refactors, 1 fix, 0 maintenance
  feature_pool      = 0 + 1 = 1
  feature_remainder = 1 mod 5 = 1
  release_score     = (0 × 10) + (1 × 10) + (0 × 5) + (1 × 2) + (0 × 1) = 12
  patch_increment   = (1 × 10) + (0 × 5) + (1 × 2) + (0 × 1) = 12

Release B: 0 platform, 0 features, 3 refactors, 4 fixes, 2 maintenance
  feature_pool      = 0
  feature_remainder = 0
  release_score     = (0 × 10) + (0 × 10) + (3 × 5) + (4 × 2) + (2 × 1) = 25
  patch_increment   = (0 × 10) + (3 × 5) + (4 × 2) + (2 × 1) = 25

Both are PATCH releases under SemVer. InVer shows Release B has over twice the change density.
```

**Example: Platform-only release**

```
Release C: 1 platform, 0 features, 0 refactors, 2 fixes, 0 maintenance
  feature_pool      = 0
  feature_remainder = 0
  release_score     = (1 × 10) + (0 × 10) + (0 × 5) + (2 × 2) + (0 × 1) = 14
  patch_increment   = (0 × 10) + (0 × 5) + (2 × 2) + (0 × 1) = 4

Minimum release_score for any platform change = 10 (platform flag alone).
Without the platform weight, a platform-only release with no other changes would score 0, misrepresenting its significance.
```

---

## 7. Scope and Consumer Model

### 7.1 Scope Declaration

An implementing project MUST declare one or more named scopes. The following scopes are RECOMMENDED as a baseline:

| Scope | Consumers |
|-------|----------|
| `product` | End users, customers, supported API clients, integrations, external systems |
| `api` | UI layer, dashboard, external API clients, automations, webhooks |
| `platform` | Internal developers, deployment operators, components depending on the foundation |
| `developer` | Contributors, CI/CD systems, local development environments |

Projects MAY define additional scopes appropriate to their architecture.

### 7.2 Contract-Relevance

A change is **contract-relevant** to a scope if it alters the expected behavior or interface that the scope's consumers depend on. This is the determining criterion for whether a change affects the version of a given scope.

> The correct boundary is: *Is this change contract-relevant to the scope whose version is being calculated?*
> Not: *Is this change external to the team?*

The same change MAY be contract-relevant to one scope and irrelevant to another. When computing a version for a given scope, an implementing system MUST evaluate only changes that are contract-relevant to that scope.

### 7.3 Contract-Relevance Examples

| Change | Scope | Contract-Relevant? |
|--------|-------|-------------------|
| Changed API payload format | `api` | Yes |
| Changed local dev setup scripts | `developer` | Yes to contributors; No to `product` |
| Refactored internal service internals | `platform` | No (unless other components depend on that structure) |
| New user-facing dashboard feature | `product` | Yes |
| Updated CI/CD pipeline | `developer` | No to `product` consumers |
| Changed internal API used by dashboard | `api` | Yes — dashboard (internal consumer) depends on this |

---

## 8. Layer 1 — Lineage

### 8.1 Purpose

Lineage represents a long-lived development stream or product generation. It is the outermost frame of InVer — the compatibility universe within which releases are versioned.

Lineage communicates:
- Product era and generation
- Architectural identity
- Long-term compatibility expectations
- Marketing and public-facing product identity

### 8.2 Lineage Naming Convention

The RECOMMENDED lineage naming convention uses branch structure:

| Branch Pattern | Lineage Meaning |
|---------------|----------------|
| `beta.x` / `0.x` | Pre-stable global or foundational line |
| `N.next` | Pre-stable lineage for upcoming product generation N |
| `N.x` (where N >= 1) | Stable lineage for product generation N |

Implementations MAY use alternative naming conventions, provided they define the mapping between branch names and stability modes explicitly.

### 8.3 Lineage and Product Identity

Lineage is the natural home of product marketing identity. A product in the `1.x` stable lineage may be publicly presented as "Product Name 1." Moving to `2.x` signals a generational shift — a new product era — regardless of how SemVer major versions moved within `1.x`.

This decoupling of lineage from SemVer major is intentional:
- **Lineage** expresses architectural generation and product identity
- **SemVer MAJOR** expresses a breaking compatibility boundary within a release version

These can align but do not have to. A lineage may contain multiple SemVer major versions if compatibility breaks occur without warranting a new architectural generation. Conversely, a new lineage may begin at `v1.0.0` even if it succeeds a prior lineage with higher version numbers.

### 8.4 Version Scoping Within Lineage

Versions are scoped to a lineage and MUST NOT be compared across lineages.

```
(Product 1, v1.4.56) and (Product 2, v1.4.10)
are not directly comparable — they exist in different coordinate systems.
```

Fully qualified release identity SHOULD include both lineage and version:

```
nCompass1-v1.4.56
nCompass2-v1.4.10
```

A new lineage SHOULD reset its release version to `v1.0.0` upon reaching stable mode. This reinforces lineage separation and avoids the false implication that version numbers carry meaning across product generations.

---

## 9. Layer 2 — Compatibility Layer

### 9.1 Purpose

The Compatibility Layer produces the public-facing canonical release identifier. It serves as:
- The primary release identifier across all external systems (observability tools, package registries, release announcements, deployment records)
- The compatibility signal for consumers of the product

The Compatibility Layer is canonical in stable lineages. In pre-stable lineages, the Composition Layer governs the canonical version (see Section 11).

### 9.2 Always Increment

The canonical version MUST increment on every deployed release within a lineage. PATCH is always available as the safe default increment.

### 9.3 Decision Algorithm (SemVer Default)

For each release in a stable lineage, apply in order:

```
1. If any change is contract-relevant to the product or API scope
   AND is tagged `breaking` or removes previously supported behavior:
       -> bump MAJOR, reset MINOR and PATCH to 0

2. Else if any change is contract-relevant to the product scope
   AND introduces backward-compatible new capability,
   OR any change alters a declared, supported contract for engineering consumers:
       -> bump MINOR, reset PATCH to 0

3. Else (any release is shipped):
       -> bump PATCH
```

### 9.4 Decision Table (SemVer Default)

| Condition | Scope | Consumer Impact | SemVer Bump |
|-----------|-------|----------------|-------------|
| Backward-incompatible change to product or API contract | Product / API | Breaks consumers | **MAJOR** |
| Backward-compatible new capability added to product | Product | New capability available | **MINOR** |
| Declared internal contract changed for engineering consumers | Engineering | Requires internal adaptation | **MINOR** |
| Bug fixes only | Any | Behavior corrected, no contract change | **PATCH** |
| Maintenance only (docs, style, copy, assets) | Any | No behavioral change | **PATCH** |
| Internal refactors with no declared contract change | Any | No contract change | **PATCH** |
| Deployment, CI/CD, runtime, or configuration changes | Engineering | Operational only | **PATCH** |
| Any release shipped with no contract-crossing changes | Any | Observability boundary | **PATCH** |

### 9.5 Key Rules

**Highest impact wins.** Only the highest applicable effect determines the bump. Changes are not cumulative: 12 fixes produce one PATCH increment.

**PATCH is the safe default.** When no MAJOR or MINOR criteria are met, PATCH MUST be incremented.

**Internal changes do not automatically raise MINOR.** Only changes to declared, supported internal contracts trigger MINOR.

### 9.6 Examples

```
Fix-only release:     3 fixes, 2 refactors             -> 1.4.7  -> 1.4.8
Feature release:      1 new capability, 5 fixes         -> 1.4.8  -> 1.5.0
Internal contract:    Modified internal API (no UX chg) -> 1.5.0  -> 1.6.0
Breaking API change:  Removed supported endpoint        -> 1.6.0  -> 2.0.0
Dev/CI only:          Pipeline update, dev setup        -> 2.0.0  -> 2.0.1
Platform-only:        Runtime upgrade, no contract chg  -> 2.0.1  -> 2.0.2
```

---

## 10. Layer 3 — Composition Layer

The Composition Layer is the computational core of InVer. It applies a weighted derivation algorithm to classified changes, producing the internal component version and release score (change density). In pre-stable lineages, the Composition Layer is the canonical public version. In stable lineages, it continues as internal metadata, and gains a MAJOR trigger mechanism.

### 10.1 Pre-Stable Derivation Algorithm

#### 10.1.1 MINOR Increment

```
feature_pool    = feature_credit + feature_count
minor_increment = platform_flag + floor(feature_pool / 5)
new_credit      = feature_pool mod 5
```

Where:
- `platform_flag` = `1` if any `platform`-classified change exists in the release, otherwise `0`
- `feature_count` = count of `feature`-classified changes in this release
- `feature_credit` = remainder carried forward from the previous release

The feature threshold of `5` is the default. Implementations MAY make this configurable.

#### 10.1.2 Feature Carry-Forward

Features that do not reach the threshold within a single release MUST NOT be discarded. The remainder (`new_credit`) MUST be stored in persistent state and added to `feature_count` in the next release calculation.

#### 10.1.3 PATCH Value

All classified change types contribute to the PATCH value through weighted derivation. This ensures every release produces a unique canonical version, including maintenance-only releases that would otherwise produce no PATCH increment.

```
patch_increment = (feature_remainder × 10)
                + (refactor_count    ×  5)
                + (fix_count         ×  2)
                + (maintenance_count ×  1)
```

PATCH application depends on the nature of the MINOR increment in the same release:

```
if feature threshold was crossed (minor_feature_bumps > 0):
    new_patch = patch_increment          ← RESET: new capability baseline begins

if MINOR bumped by platform flag only (minor_feature_bumps == 0, platform_flag == 1):
    new_patch = old_patch + patch_increment   ← CARRY: foundation changed, not capability line

if no MINOR bump:
    new_patch = old_patch + patch_increment   ← CARRY: accumulated density within baseline
```

**Why feature_remainder and not feature_pool in PATCH:** Features that cleared the MINOR threshold are expressed in the MINOR increment. Only the residual (`feature_remainder`) represents unresolved feature density within the current minor baseline. Using `feature_pool` would double-count features that already contributed to MINOR.

**Why PATCH carries with platform-only bumps:** A platform-only MINOR bump changes the technical foundation but not the visible capability baseline. The PATCH history — accumulated fixes, refactors, maintenance, and unresolved feature density — is continuous across platform bumps and MUST be preserved.

**Feature carry-forward accumulates PATCH pressure:** Because `feature_remainder` contributes to PATCH each release and the same credits carry forward, unresolved feature density accumulates in PATCH until it eventually crosses the MINOR threshold. This is intentional — it creates versioning pressure that signals accumulated change without a MINOR advancement.

#### 10.1.4 Pre-Stable Examples

**Example 1 — Feature and platform release**

```
Starting state:
  component version: 0.18.7
  feature_credit: 2

Release contents:
  platform changes: 1
  features: 6
  fixes: 4
  refactors: 2
  maintenance: 0

Derivation:
  feature_pool      = 2 + 6 = 8
  minor_increment   = 1 (platform) + floor(8 / 5) = 1 + 1 = 2
  feature_remainder = 8 mod 5 = 3
  new_credit        = 3

  Feature threshold was crossed → PATCH resets:
  patch_increment   = (3 × 10) + (2 × 5) + (4 × 2) + (0 × 1) = 30 + 10 + 8 + 0 = 48
  new_patch         = 48  (reset)

  release_score     = (1 × 10) + (8 × 10) + (2 × 5) + (4 × 2) + (0 × 1)
                    = 10 + 80 + 10 + 8 + 0 = 108

Result:
  component version: 0.20.48
  release_score: 108
  feature_credit (carried): 3
```

Note: `release_score` (108) uses `feature_pool × 10` (total density this release). `patch_increment` (48) uses `feature_remainder × 10` (residual density in the current minor baseline). These are intentionally different.

**Example 2 — Platform-only release (continuing from Example 1)**

```
Starting state:
  component version: 0.20.48
  feature_credit: 3

Release contents:
  platform changes: 1
  features: 0
  fixes: 2
  refactors: 0
  maintenance: 1

Derivation:
  feature_pool      = 3 + 0 = 3
  minor_increment   = 1 (platform) + floor(3 / 5) = 1 + 0 = 1
  feature_remainder = 3 mod 5 = 3
  new_credit        = 3

  Platform-only MINOR bump → PATCH carries forward:
  patch_increment   = (3 × 10) + (0 × 5) + (2 × 2) + (1 × 1) = 30 + 0 + 4 + 1 = 35
  new_patch         = 48 + 35 = 83  (carry)

  release_score     = (1 × 10) + (3 × 10) + (0 × 5) + (2 × 2) + (1 × 1)
                    = 10 + 30 + 0 + 4 + 1 = 45

Result:
  component version: 0.21.83
  release_score: 45
  feature_credit (carried): 3

Note: PATCH carries forward (83 = 48 + 35). The same 3 feature credits contribute to
patch_increment again because they remain unresolved — accumulated pressure toward the
next MINOR threshold. release_score (45) reflects only this release's density.
```

### 10.2 Breaking Changes in Pre-Stable Lineages

In pre-stable lineages, changes tagged `breaking` are recorded in the changelog and release notes but do not independently trigger a version increment. Implementations SHOULD document breaking changes clearly but MUST NOT assign them a dedicated version increment in pre-stable lineages.

### 10.3 Post-Stable Composition Layer

After a lineage transitions to stable mode, the Composition Layer gains a MAJOR trigger mechanism and continues computing internal component version and release score. The Compatibility Layer (Layer 2) is canonical externally; the Composition Layer runs internally as a composition-aware counterpart.

#### 10.3.1 MAJOR Trigger

In stable lineages, the following condition triggers a MAJOR increment in the internal component version:

```
major_triggered = (platform_flag == 1) OR (any change is tagged `breaking`)
```

Both conditions are binary. Multiple platform changes OR multiple breaking-tagged changes each produce exactly one MAJOR increment — not one per change. If both conditions are true simultaneously, the MAJOR increment still occurs once.

#### 10.3.2 Post-Stable MAJOR Derivation Algorithm

```
1. Evaluate: major_triggered = (platform_flag == 1) OR (any breaking-tagged change)

2. If major_triggered:
     a. Remove platform-classified changes from the derivation counts
        (they contributed to MAJOR; they no longer drive MINOR)
     b. Remove breaking-tagged changes from their type counts for derivation
        (they contributed to MAJOR; they no longer drive MINOR or PATCH)
     c. Increment MAJOR by 1
     d. Reset MINOR to 0, reset PATCH to 0
     e. Proceed with remaining (non-platform, non-breaking) changes
        to derive MINOR and PATCH using the standard pre-stable formulas

3. If not major_triggered:
     Apply the standard pre-stable derivation for MINOR and PATCH

4. Compute release_score using ALL changes including platform and breaking
   (they are removed from derivation math but not from density measurement)
```

This separation — removing breaking/platform from derivation but retaining them in the release score — ensures the score accurately reflects the full density of the release, including the significant changes that triggered the MAJOR increment.

#### 10.3.3 Relationship to the Compatibility Layer

The post-stable Composition Layer and Compatibility Layer run independently and answer different questions:

- **Compatibility Layer (Layer 2):** *Is this upgrade safe for my consumers?* (Highest-impact-wins, contract-relevance-based)
- **Composition Layer (Layer 3):** *What is the internal composition of this release?* (Weighted derivation of all classified changes)

They may reach different conclusions from the same input, and that is expected. A platform change may be PATCH in the Compatibility Layer (no user-facing contract change) while triggering MAJOR in the Composition Layer (platform changes always trigger MAJOR internally in stable mode). Both signals are valid and serve their respective audiences.

---

## 11. Lineage Stability Modes and Canonical Version Selection

This section governs which layer is canonical.

### 11.1 Pre-Stable Mode

**Applies to:** `beta.x`, `0.x`, and `*.next` branches.

In pre-stable mode:
- The canonical release version is derived using the Composition Layer (Layer 3) rules
- No Compatibility Layer (Layer 2) version is published as the canonical release identity
- Contracts are considered unstable; no compatibility guarantees apply
- The release version carries no MAJOR component in the conventional SemVer sense, consistent with SemVer's spirit around pre-release instability

### 11.2 Stable Mode

**Applies to:** `N.x` branches where N >= 1.

In stable mode:
- The canonical release version follows the Compatibility Layer (Layer 2) external versioning strategy (SemVer by default)
- The Composition Layer continues as internal metadata; its post-stable MAJOR trigger activates (see Section 10.3)
- Contracts are considered stable; compatibility guarantees apply
- Every release MUST increment the canonical version

### 11.3 Lineage Transition

A lineage MAY transition from pre-stable to stable without changing its Layer 1 identity.

```
1.next (pre-stable) -> 1.x (stable)
```

The transition:
- Does not change the lineage (still lineage 1)
- Does change the stability mode (pre-stable → stable)
- Does change the canonical versioning policy (Composition Layer → Compatibility Layer)
- SHOULD reset the canonical version to `v1.0.0`

The `1.0.0` milestone MUST be a deliberate declaration of stable public contract — not an algorithmic output. No formula threshold triggers graduation; it is an intentional act.

### 11.4 Policy Summary

```
Layer 1 defines lineage.
The Composition Layer (Layer 3) governs canonical version in pre-stable lineages.
The Compatibility Layer (Layer 2) governs canonical version in stable lineages.
A lineage may transition from pre-stable to stable without changing its Layer 1 identity.
```

---

## 12. External Versioning Strategies

InVer provides the derivation engine. The external versioning strategy — the format and rules used to produce the canonical public version in stable lineages — is a pluggable component.

**SemVer (Semantic Versioning 2.0.0)** is the default external strategy. It is RECOMMENDED for most projects because of its broad ecosystem support and well-understood compatibility semantics.

Alternative strategies MAY be substituted. Conforming implementations that use a non-SemVer external strategy MUST:
- Document the substituted strategy clearly
- Ensure the canonical version increments on every deployed release
- Preserve the highest-impact-wins principle for determining bump level

Valid alternative strategies include:
- **0Ver** — natural fit for projects that remain permanently pre-stable by policy
- **CalVer** — suitable for time-oriented release trains
- **Custom** — organization-specific schemes, provided they satisfy the requirements above

The pre-stable behavior of InVer's Composition Layer is consistent in spirit with 0Ver — it communicates change without asserting stable API guarantees.

### 12.1 Git Tag Strategy

Because git tags operate on the repository as a global entity rather than per-branch, lineage-scoped version numbers require careful handling to avoid tag conflicts and preserve compatibility with ecosystem tooling (Composer, npm, cargo, etc.).

**Tags MUST remain standard SemVer format** (`v{major}.{minor}.{patch}`). Non-standard tag formats — including lineage-prefixed formats such as `1.x@v1.4.10` — MUST NOT be used as primary git tags because they will break package manager tooling that depends on SemVer tag parsing.

Lineage context is communicated through:
- The branch from which the release was made (always a lineage-specific branch)
- The GitHub Release title (e.g., "nCompass 1 — v1.4.10")
- The GitHub Release description and target branch selection
- The `.deployment/release.json` `target` and `source` fields

**Tag conflict prevention** relies on lineage isolation by design: a new stable lineage (e.g., `2.x`) resets its canonical version to `v1.0.0`, which starts fresh and does not conflict with existing `1.x` tags. Two lineages would only produce conflicting tag values if both independently reached the same version number at the same time, which is unlikely but possible in long-running parallel lineages.

When an implementation uses a version-controlled package registry (Packagist, npm, etc.) for a genuinely independent product lineage, the new lineage SHOULD be published as a distinct package. If both lineages are maintained within a single repository and package, the implementation MUST document that version numbers are lineage-scoped and SHOULD use GitHub Releases with clear lineage labeling to prevent consumer confusion.

---

## 13. Configuration and State Storage

InVer separates configuration (project-level, version-tracked) from state (runtime, release-by-release).

### 13.1 Configuration File

InVer configuration MUST be stored in a file named `inver.config.json` at the **project root** (not inside `.inver/`). Placing configuration at the project root makes it immediately discoverable, enables future directory-level overrides in monorepo environments, and ensures it is distinct from runtime state.

```json
{
  "schemaVersion": "1.0",
  "configVersion": 1,
  "lineage": "beta.x",
  "stabilityMode": "pre-stable",
  "externalStrategy": "semver",
  "scopes": ["product", "api", "platform", "developer"],
  "featureThreshold": 5,
  "weights": {
    "platform": 10,
    "featurePool": 10,
    "refactor": 5,
    "fix": 2,
    "maintenance": 1
  }
}
```

**`configVersion`** is a monotonically incrementing integer that MUST be incremented whenever any configurable value changes. This creates a versioned record of which configuration was active when each release score was computed. Release state files MUST record the `configVersion` active at derivation time, enabling comparison of scores produced under different weight configurations. Implementations SHOULD surface a warning when comparing scores derived under different `configVersion` values.

Directly editing `inver.config.json` is one valid approach to changing configuration. Implementations MAY also expose configuration changes through a CLI command (e.g., `inver config set weights.fix 3`), which provides additional validation and ensures `configVersion` is incremented atomically.

### 13.2 State Directory

Runtime state MUST be stored in `.inver/` at the project root. This directory contains files written and updated by InVer tooling during the release process.

```text
.inver/
  version.json          # Current component version and feature credit
  release_score.json    # Most recent release's density metadata
  changelog.json        # Machine-readable changelog (source for CHANGELOG.md)
```

**`version.json`:**

```json
{
  "schemaVersion": "1.0",
  "configVersion": 1,
  "lineage": "beta.x",
  "stabilityMode": "pre-stable",
  "componentVersion": "0.20.48",
  "canonicalVersion": "0.20.48",
  "featureCredit": 3
}
```

**`release_score.json`:**

```json
{
  "schemaVersion": "1.0",
  "configVersion": 1,
  "releaseId": "2026-W12.001",
  "lineage": "beta.x",
  "releaseScore": 108,
  "components": {
    "platformFlag": 1,
    "featurePool": 8,
    "featureRemainder": 3,
    "fixCount": 4,
    "refactorCount": 2,
    "maintenanceCount": 0
  },
  "patchIncrement": 48,
  "compatibilityEffect": "minor",
  "causedBy": ["platform", "feature_threshold"]
}
```

### 13.3 Schemas

JSON Schema validation files MUST be provided for `inver.config.json` and all state files. Schema files SHOULD be located in `schemas/inver/` at the project root, keeping them alongside configuration rather than in the state directory.

```text
schemas/
  inver/
    inver.config.v1.schema.json
    inver.version.v1.schema.json
    inver.release-score.v1.schema.json
    inver.changelog.v1.schema.json
```

Implementations MUST validate all files against their schemas before writing. Schema files SHOULD follow the same dual-version pattern used by `.deployment/schemas/`: a `schemaVersion` field in each file and a corresponding schema file per version.

---

## 14. Changelog Integration

InVer derivation MUST be driven by changelog data. Each changelog entry MUST carry a primary classification type and MAY carry one or more modifier tags. Classification MUST occur before version derivation for a release.

### 14.1 changelog.json

`changelog.json` in `.inver/` is the machine-readable source of truth for all change records. It is the input from which both version derivation and `CHANGELOG.md` are generated. It MUST NOT be manually edited in the same way a human-readable document would be — it is a structured data artifact maintained by InVer tooling.

```json
{
  "schemaVersion": "1.0",
  "entries": [
    {
      "id": "2026-W12-001",
      "releaseId": "2026-W12.001",
      "type": "feature",
      "tags": [],
      "audience": ["product"],
      "scope": "product",
      "summary": "Case managers can now filter the client list by assignment status.",
      "detail": "Adds an Unassigned filter to the client listing view.",
      "breaking": false,
      "linkedIssue": "GH343"
    },
    {
      "id": "2026-W12-002",
      "releaseId": "2026-W12.001",
      "type": "platform",
      "tags": [],
      "audience": ["developer"],
      "scope": "platform",
      "summary": "PHP runtime updated to 8.3.",
      "detail": "Lando, Composer, and CI configurations updated for PHP 8.3 compatibility.",
      "breaking": false,
      "linkedIssue": "GH319"
    }
  ]
}
```

### 14.2 Audience and Scope

Each changelog entry carries an `audience` field that maps to one or more declared scopes. This field determines which derived artifacts include the entry:

| Audience | Derived Into |
|----------|-------------|
| `product`, `api` | `CHANGELOG.md` (external consumer-facing) |
| `platform`, `developer` | Developer tooling, internal dashboards, contributor-facing views |

This separation means `CHANGELOG.md` at the project root is always a filtered, audience-appropriate document — suitable for user notifications, email announcements, and in-app feature alerts. Changes relevant only to contributors or platform operators are surfaced through separate tooling rather than polluting the consumer-facing changelog.

### 14.3 CHANGELOG.md Generation

`CHANGELOG.md` MUST be generated from `changelog.json` by filtering for entries with `audience` values of `product` or `api`. It MUST NOT be hand-authored as the primary source. Human review and editing of generated content is expected and encouraged; the generation step ensures the source of truth remains structured and machine-readable.

Entries MUST be written in language appropriate for the declared audience — external consumers of the product, not its developers. Entries SHOULD describe observable outcomes rather than implementation details.

### 14.4 Contract Boundary Tracking

The changelog is the natural place to document contract-relevant changes. The combination of `type`, `scope`, and `tags` on each entry expresses the full contract signal:

| Entry Pattern | Contract Signal |
|--------------|----------------|
| `type: feature`, no tags | New contract addition |
| `type: fix` | Correction within existing contract |
| Any type + `breaking` | Contract replacement — incompatible change |
| Any type + `deprecated` | Contract marked for future removal |
| Any type + `alternative` | Contract deprecation with preferred replacement |
| Any type + `removed` | Contract removal |

The `breaking` tag MAY appear on any primary type. A `fix` that rewrites the behavior of a major feature, a `platform` change that alters a consumed interface, or a `refactor` that removes previously relied-upon internal structure — all may legitimately carry `breaking`. The tag reflects consumer impact relative to the declared scope.

Automated assessment of contract boundary violations is possible by parsing changelog entries for `breaking`-tagged items within a scope and comparing against declared consumers of that scope. Implementations SHOULD provide tooling to surface such entries during release preparation.

### 14.5 Version Derivation from changelog.json

InVer tooling MUST count classified changes from `changelog.json` for the current release window (entries matching the current `releaseId`) to perform derivation. Classification MUST be assigned in `changelog.json` before `inver release` is invoked.

---

## 15. Implementation Guidance

### 15.1 Reference Implementation

The reference implementation of InVer is written in PHP and maintained as part of the nCompass project. It SHOULD be consulted when resolving ambiguities in this specification.

### 15.2 CLI Interface

InVer implementations SHOULD expose a CLI with the following command surface. The `inver` command name is RECOMMENDED for standalone implementations:

```bash
# Derivation
inver calculate           # Derive next version from current changelog.json entries
inver release             # Finalize release — write state files, tag, update changelog

# Configuration
inver config set <key> <value>   # Set a config value and increment configVersion atomically
inver config show                # Display current configuration

# Changelog
inver changelog add <type> "<summary>"   # Add an entry to changelog.json
inver changelog list [--release <id>]    # List changelog entries for a release

# Inspection
inver status              # Show current version, lineage, stability mode
inver score               # Show release score for current uncommitted entries
inver history             # Show version history from state files
```

Implementations embedded within a larger workflow toolset (such as `ncx` in the nCompass project) MAY namespace these commands differently while preserving the same semantics.

### 15.3 Conformance Requirements

Conforming implementations MUST:
- Implement all five primary change classification types and four modifier tags (`breaking`, `deprecated`, `removed`, `alternative`)
- Implement feature carry-forward with `feature_credit` persisted in `version.json`
- Implement the weighted PATCH formula using all change types (feature_remainder, refactor, fix, maintenance)
- Implement the patch reset/carry distinction for feature-driven vs. platform-only MINOR bumps
- Implement the Compatibility Layer decision algorithm or a documented substitute external strategy
- Implement lineage stability modes and canonical version selection per Section 11
- Ensure every release produces a new canonical version
- Implement and expose the release score using the correct `release_score` formula (includes `feature_pool` and `platform_flag`)
- Implement `changelog.json` as the machine-readable source of truth with `audience`-based filtering
- Implement `configVersion` tracking and increment it atomically on any configuration change
- Store configuration in `inver.config.json` at the project root
- Store state in `.inver/` at the project root
- Provide JSON Schema validation for all configuration and state files

Conforming implementations SHOULD:
- Implement the `.inver/` and `schemas/inver/` directory structures as specified in Section 13
- Support `stabilityMode` transitions between pre-stable and stable
- Implement the post-stable Composition Layer MAJOR trigger per Section 10.3
- Provide the CLI command surface specified in Section 15.2
- Surface warnings when comparing release scores derived under different `configVersion` values

Conforming implementations MAY:
- Extend the classification taxonomy with additional types that do not conflict with the five primary types
- Support additional scopes beyond the four recommended in Section 7.1
- Substitute alternative external versioning strategies per Section 12
- Support directory-level configuration overrides for monorepo environments

### 15.4 Workflow Independence

InVer MUST be workflow-aware but MUST NOT be workflow-dependent. Implementations MUST NOT require a specific branching strategy, release tooling, or project management convention.

---

## 16. Related Work

InVer shares conceptual DNA with systems such as WendtVer, which derives Semantic Versioning decisions from classified changes. Both approaches aim to reduce the arbitrariness of version selection by grounding version progression in structured change data. Independent convergence on this core insight — that versioning decisions should come from structured change data rather than human judgment at release time — validates the underlying problem.

InVer extends this approach in several significant ways:

- **Composition/Compatibility separation.** InVer explicitly separates the Composition Layer (Layer 3, internal) from the Compatibility Layer (Layer 2, external). WendtVer focuses on improving SemVer application; InVer generalizes the problem by treating external versioning as a pluggable presentation concern independent of the internal derivation engine.
- **Multi-scope awareness.** InVer introduces a formal scope and consumer model. Contract-relevance is evaluated per scope, meaning the same change may have different version effects on different scopes.
- **Weighted change density.** InVer introduces change density as a first-class internal signal, computed from weighted contributions of classified changes. This allows releases to be compared quantitatively beyond compatibility boundaries. The release score is intentionally separate from the public version number.
- **Pluggable external strategies.** InVer is not bound to SemVer as its external signaling layer. Other strategies may be used while preserving full InVer derivation internally.
- **Lineage model.** InVer formalizes product generation as a first-class versioning concept, decoupling lineage identity from canonical version numbers.

InVer should be understood as a **framework for version derivation and coordination** — not a single versioning scheme — that can operate alongside SemVer, CalVer, or other conventions rather than replacing them.

**Related versioning systems:**

| System | Relationship to InVer |
|--------|----------------------|
| SemVer | Default external strategy for the Compatibility Layer; InVer provides its derivation engine |
| WendtVer | Closest conceptual ancestor; shares the insight that versioning decisions should derive from structured change data; InVer extends with change density, multi-scope awareness, lineage, and pluggable external strategies |
| CalVer | Valid alternative external strategy for the Compatibility Layer |
| 0Ver | Consistent in spirit with InVer's pre-stable Composition Layer mode |
| RomVer | Acknowledges human judgment in versioning; InVer structures that judgment through classification and derivation |
| EffVer | Similar impulse to encode effort; InVer expresses this through change density as internal metadata rather than in the public version |

---

## 17. Security Considerations

InVer does not involve cryptographic operations, network communication, or authentication. The primary security considerations for implementations are:

- Feature credit and version state MUST be stored in a tamper-evident location to prevent unauthorized version manipulation.
- Classification SHOULD be performed by a trusted actor or verified tooling.
- Implementations that read changelog or commit data from external sources SHOULD validate the source before using it to drive version derivation.

---

## 18. References

**Normative:**

- [RFC 2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997. https://datatracker.ietf.org/doc/html/rfc2119
- [SEMVER] Preston-Werner, T., "Semantic Versioning 2.0.0". https://semver.org

**Informative:**

- [CALVER] "Calendar Versioning". https://calver.org
- [WENDTVER] "WendtVer". https://wendtver.org
- [ZEROEVER] "0Ver". https://0ver.org
- [ROMVER] "Romantic Versioning". https://github.com/nicowillis/romver
- [EFFVER] "EffVer". https://jacobtomlinson.dev/effver
- [KEEPACHANGELOG] "Keep a Changelog". https://keepachangelog.com
- [CONVCOMMITS] "Conventional Commits 1.0.0". https://www.conventionalcommits.org

---

## 19. Author

**Miquel Brazil**
Creator of InVer and lead maintainer of the nCompass project.

---

## 20. License and Citation

This document is licensed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**.

You are free to share and adapt this material for any purpose, including commercially, provided appropriate credit is given, a link to the license is provided, and changes are indicated.

Full license text: https://creativecommons.org/licenses/by/4.0/

© 2026 Miquel Brazil.

**Canonical citation:**

```
Brazil, M. "InVer: Intentional Versioning Framework." RFC-0001, 2026.
https://github.com/outtaknoware/nCompass/docs/rfc/RFC-0001-inver.md
```

---

## 21. Changelog

| Version | Date | Description |
|---------|------|-------------|
| Draft 1.0 | 2026-03-25 | Initial draft. Two-layer architecture: InVer component version and canonical SemVer. |
| Draft 1.1 | 2026-03-25 | Major revision. Three-layer architecture with Lineage as Layer 1. Change density as a first-class concept with definition, weights, and examples. Pluggable external versioning strategies. Lineage stability modes governing canonical version selection. Release Lines and Product Lineage model. Related Work section including WendtVer. Dual meaning of InVer (Intentional/Internal). |
| Draft 1.2 | 2026-03-25 | Correctness and completeness revision. Layer 3 renamed to Composition Layer; Layer 2 renamed to Compatibility Layer. Weighted PATCH formula corrected to include all change types (refactor, fix, maintenance, feature_remainder) — eliminating the uniqueness defect for maintenance-only pre-stable releases. Release Score corrected to use feature_pool × 10 (not feature_remainder); PATCH correctly uses feature_remainder × 10; platform_flag × 10 added to Release Score. Section 10.1.4 examples corrected (0.20.48, score 108; 0.21.83, score 45). Post-stable Composition Layer MAJOR trigger logic added (Section 10.3): platform_flag or breaking tag triggers MAJOR once; triggering changes removed from derivation counts but retained in release score. `alternative` tag added to Section 5.3; `breaking` tag clarified as applicable to any change type. changelog.json architecture added (Section 14) with dx/ux audience split and CHANGELOG.md generation rules. Contract boundary tracking via changelog documented. inver CLI command surface added (Section 15.2). configVersion tracking in inver.config.json specified with atomic increment requirement. Configuration moved to project root inver.config.json; state retained in .inver/; schemas in schemas/inver/. Git tag strategy clarified (Section 12.1): standard SemVer tags required for package manager compatibility. |
