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

This document defines **InVer (Intentional Versioning)**, a framework for deriving and coordinating versioning across multiple strategies and scopes. InVer operates as a three-layer system: a **lineage layer** that signals product era and long-term compatibility expectations, a **canonical release version layer** that communicates compatibility to consumers using a pluggable external versioning strategy, and a **derivation layer** that computes version progression from intentionally classified changes and captures change density as an internal signal.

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
9. [Layer 2 — Canonical Release Version](#9-layer-2--canonical-release-version)
10. [Layer 3 — InVer Derivation](#10-layer-3--inver-derivation)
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
Layer 3: InVer Derivation
  (change density, weighted computation, internal signal)
      |
      v
Layer 2: Canonical Release Version
  (public-facing, pluggable external strategy, compatibility signal)
```

The arrow order reflects logical dependency — lineage frames everything, derivation processes the classified changes, and the external canonical version is produced as output. All three layers are always maintained. Lineage stability mode determines which of Layer 2 or Layer 3 is the canonical public-facing version.

**Layer 1 — Lineage** answers: *what product era or release family does this work belong to?* It is expressed through branch structure and product naming. It defines the compatibility universe within which a release exists.

**Layer 2 — Canonical Release Version** answers: *how should consumers of this product treat this release?* It applies a pluggable external versioning strategy (SemVer by default) to produce the public release identifier. This layer governs stable lineages.

**Layer 3 — InVer Derivation** answers: *what changed, how much, and of what kind?* It applies the weighted derivation algorithm to classified changes, computing both the internal component version and the release score (change density). This layer governs pre-stable lineages as the canonical version, and continues as internal metadata in stable lineages.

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

Changes MAY carry one or more modifier tags in addition to their primary type. Tags affect release interpretation and changelog presentation but do not independently affect version derivation mathematics.

| Tag | Meaning |
|-----|---------|
| `breaking` | The change may break compatibility for consumers of its scope |
| `deprecated` | The behavior is marked for future removal |
| `removed` | The behavior has been removed |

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
| Feature remainder (carry-forward) | x10 | Near-threshold features represent accumulated capability momentum |
| Refactor | x5 | Structural changes carry meaningful engineering risk |
| Fix | x2 | Behavioral corrections are significant but bounded |
| Maintenance | x1 | Non-functional changes carry minimal signal |

These weights are the default configuration. Implementations MAY make them configurable per project.

### 6.3 Release Score Formula

```
release_score = (feature_remainder x 10)
              + (refactor_count    x  5)
              + (fix_count         x  2)
              + (maintenance_count x  1)
```

Where `feature_remainder` is the carry-forward credit computed in Section 10.1.2.

The release score MUST NOT appear in the public canonical version. It is internal metadata used for changelog depth, QA scope decisions, and release communication calibration.

### 6.4 Example

Two releases that would both produce a PATCH increment in SemVer:

```
Release A: 1 feature, 0 refactors, 1 fix, 0 maintenance
  release_score = (1 x 10) + (1 x 2) = 12

Release B: 0 features, 3 refactors, 4 fixes, 2 maintenance
  release_score = (3 x 5) + (4 x 2) + (2 x 1) = 25
```

Release B has higher change density despite no new features. InVer distinguishes them where SemVer cannot.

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

## 9. Layer 2 — Canonical Release Version

### 9.1 Purpose

The canonical release version is the public-facing release identifier. It serves as:
- The primary release identifier across all external systems (observability tools, package registries, release announcements, deployment records)
- The compatibility signal for consumers of the product

Layer 2 governs stable lineages. In pre-stable lineages, Layer 3 governs the canonical version (see Section 11).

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

## 10. Layer 3 — InVer Derivation

Layer 3 is the computational heart of InVer. It applies a weighted derivation algorithm to classified changes, producing the internal component version and release score. In pre-stable lineages, Layer 3 is the canonical public version. In stable lineages, it continues as internal metadata.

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

`refactor` and `maintenance` changes MUST NOT contribute to the public component version's PATCH value.

#### 10.1.4 Full Pre-Stable Example

```
Starting state:
  component version: 0.18.12
  feature_credit: 2

Release contents:
  platform changes: 1
  features: 6
  fixes: 4
  refactors: 2
  maintenance: 0

Derivation:
  feature_pool    = 2 + 6 = 8
  minor_increment = 1 + floor(8 / 5) = 2
  new_credit      = 8 mod 5 = 3
  patch           = 4  (reset: feature threshold crossed)
  release_score   = (3 x 10) + (2 x 5) + (4 x 2) + (0 x 1) = 48

Result:
  component version: 0.20.4
  release_score: 48
  feature_credit (carried): 3
```

### 10.2 Breaking Changes in Pre-Stable Lineages

In pre-stable lineages, changes tagged `breaking` are recorded in the changelog and release notes but do not independently trigger a version increment. Implementations SHOULD document breaking changes clearly but MUST NOT assign them a dedicated version increment in pre-stable lineages.

### 10.3 Post-Stable Role

After a lineage transitions to stable mode, Layer 3 continues running internally. The release score and classification counts are preserved as metadata attached to each release, useful for calibrating QA depth, changelog detail, and release communication.

---

## 11. Lineage Stability Modes and Canonical Version Selection

This section governs which layer is canonical.

### 11.1 Pre-Stable Mode

**Applies to:** `beta.x`, `0.x`, and `*.next` branches.

In pre-stable mode:
- The canonical release version is derived using Layer 3 InVer rules
- No Layer 2 canonical SemVer compatibility signal is published as the release identity
- Contracts are considered unstable; no compatibility guarantees apply
- The release version carries no MAJOR component in the conventional SemVer sense, consistent with SemVer's spirit around pre-release instability

### 11.2 Stable Mode

**Applies to:** `N.x` branches where N >= 1.

In stable mode:
- The canonical release version follows Layer 2 external versioning strategy rules (SemVer by default)
- Layer 3 InVer derivation continues as internal metadata
- Contracts are considered stable; compatibility guarantees apply
- Every release MUST increment the canonical version

### 11.3 Lineage Transition

A lineage MAY transition from pre-stable to stable without changing its Layer 1 identity.

```
1.next (pre-stable) -> 1.x (stable)
```

The transition:
- Does not change the lineage (still lineage 1)
- Does change the stability mode (pre-stable -> stable)
- Does change the canonical versioning policy (Layer 3 -> Layer 2)
- SHOULD reset the canonical version to `v1.0.0`

The `1.0.0` milestone MUST be a deliberate declaration of stable public contract — not an algorithmic output.

### 11.4 Policy Summary

```
Layer 1 defines lineage.
Layer 3 governs canonical version in pre-stable lineages.
Layer 2 governs canonical version in stable lineages.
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

The pre-stable behavior of InVer's Layer 3 derivation is consistent in spirit with 0Ver — it communicates change without asserting stable API guarantees.

---

## 13. State Storage

An implementing project MUST maintain persistent state between releases. The minimum required state is:
- Current component version (Layer 3 output)
- Current canonical version (Layer 2 or 3, depending on stability mode)
- Feature credit (integer, carried forward between releases)
- Current lineage and stability mode

Implementations SHOULD store this state in a structured, machine-readable format in the project repository. The RECOMMENDED directory is `.inver/` at the repository root.

### 13.1 Recommended State Files

**`config.json`:**

```json
{
  "schemaVersion": "1.0",
  "lineage": "beta.x",
  "stabilityMode": "pre-stable",
  "externalStrategy": "semver",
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

**`version.json`:**

```json
{
  "schemaVersion": "1.0",
  "lineage": "beta.x",
  "stabilityMode": "pre-stable",
  "componentVersion": "0.20.4",
  "canonicalVersion": "0.20.4",
  "featureCredit": 3
}
```

**`release_score.json`:**

```json
{
  "schemaVersion": "1.0",
  "releaseId": "2026-W12.001",
  "lineage": "beta.x",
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

## 14. Changelog Integration

InVer derivation SHOULD be driven by changelog data. Each changelog entry MUST carry a primary classification type. Entries MAY carry one or more modifier tags.

Classification MUST occur before version derivation for a release. Implementations SHOULD support machine-readable type annotations coexisting with human-readable changelog text.

---

## 15. Implementation Guidance

### 15.1 Reference Implementation

The reference implementation of InVer is written in PHP and maintained as part of the nCompass project.

### 15.2 Conformance Requirements

Conforming implementations MUST:
- Implement all five primary change classification types
- Implement feature carry-forward
- Implement the patch reset/carry distinction for feature-driven vs. platform-only MINOR bumps
- Implement the Layer 2 decision algorithm or a documented substitute external strategy
- Implement lineage stability modes and canonical version selection per Section 11
- Ensure every release within a stable lineage produces a new canonical version
- Maintain persistent feature credit state between releases
- Implement and expose the release score as internal metadata

Conforming implementations SHOULD:
- Support configurable feature threshold and release score weights
- Implement the `.inver/` directory structure or a compatible equivalent
- Support `stabilityMode` in state storage

Conforming implementations MAY:
- Extend the classification taxonomy with additional types that do not conflict with the five primary types
- Support additional scopes beyond the four recommended in Section 7.1
- Substitute alternative external versioning strategies per Section 12

### 15.3 Workflow Independence

InVer MUST be workflow-aware but MUST NOT be workflow-dependent. Implementations MUST NOT require a specific branching strategy, release tooling, or project management convention.

---

## 16. Related Work

InVer shares conceptual DNA with systems such as WendtVer, which derives Semantic Versioning decisions from classified changes. Both approaches aim to reduce the arbitrariness of version selection by grounding version progression in structured change data. Independent convergence on this core insight — that versioning decisions should come from structured change data rather than human judgment at release time — validates the underlying problem.

InVer extends this approach in several significant ways:

- **Internal/external separation.** InVer explicitly separates the derivation layer (Layer 3, internal) from the public signaling layer (Layer 2, external). WendtVer focuses on improving SemVer application; InVer generalizes the problem by treating external versioning as a pluggable presentation concern.
- **Multi-scope awareness.** InVer introduces a formal scope and consumer model. Contract-relevance is evaluated per scope, meaning the same change may have different version effects on different scopes.
- **Weighted change density.** InVer introduces change density as a first-class internal signal, computed from weighted contributions of classified changes. This allows releases to be compared quantitatively beyond compatibility boundaries.
- **Pluggable external strategies.** InVer is not bound to SemVer as its external signaling layer. Other strategies may be used while preserving full InVer derivation internally.
- **Lineage model.** InVer formalizes product generation as a first-class versioning concept, decoupling lineage identity from canonical version numbers.

InVer should be understood as a **framework for version derivation and coordination** — not a single versioning scheme — that can operate alongside SemVer, CalVer, or other conventions rather than replacing them.

**Related versioning systems:**

| System | Relationship to InVer |
|--------|----------------------|
| SemVer | Default external strategy for Layer 2; InVer provides its derivation engine |
| WendtVer | Closest conceptual ancestor; InVer extends with density, scope, lineage, and pluggability |
| CalVer | Valid alternative external strategy for Layer 2 |
| 0Ver | Consistent in spirit with InVer's pre-stable mode |
| RomVer | Acknowledges human judgment in versioning; InVer structures that judgment |
| EffVer | Similar impulse to encode effort; InVer expresses this through change density rather than the public version |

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
