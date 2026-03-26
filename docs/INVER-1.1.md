# InVer — Intentional Versioning Framework

**Version:** 1.1 (Draft)
**Status:** Adopted for nCompass pre-production phase
**RFC:** [RFC-0001](docs/rfc/RFC-0001-inver.md)

---

## Overview

**InVer (Intentional Versioning)** is a framework for deriving and coordinating versioning across multiple strategies and scopes.

The name carries a deliberate double meaning. InVer stands for both **Intentional Versioning** — because version numbers are derived from classified decisions rather than assigned arbitrarily — and **Internal Versioning** — because the richest version signal is maintained internally, separate from the simplified external presentation. This dual role is architectural, not cosmetic.

InVer combines:

- Structured change classification
- Weighted change density derivation (the internal, expressive layer)
- Scoped component identities (app, platform, API, etc.)
- A pluggable external versioning strategy (SemVer by default)
- Lineage as a first-class product era signal
- Release metadata for observability and tooling

The goal of InVer is to ensure that version numbers reflect *why* and *where* change occurred — not just *that* change occurred.

---

## Core Principles

1. **Classify by intent, not outcome.** Every change is categorized by its purpose before it affects a version.
2. **Version numbers are derived, not guessed.** Version progression is calculated from classified change data.
3. **Lineage defines the universe.** The version of a release is always evaluated within the context of its lineage. Versions are not comparable across lineages.
4. **Scopes are explicit.** Different parts of the system may carry independent version histories.
5. **Change density is a first-class signal.** The composition and magnitude of change must be computed and retained, even when simplified for external presentation.
6. **External versioning is pluggable.** InVer provides the derivation engine. The external versioning strategy — SemVer by default — is a presentation layer that may be substituted.
7. **Every release is uniquely identifiable.** The canonical version always increments on every deploy.
8. **Three layers serve three purposes.** Lineage signals product era. The canonical release version communicates compatibility. Change density explains what changed and how much.

---

## Architecture

InVer operates in three complementary layers. Each serves a distinct audience and purpose.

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

| Layer | Name | Governs | Audience |
|-------|------|---------|----------|
| 1 | **Lineage** | Product era and compatibility universe | Everyone |
| 2 | **Canonical Release Version** | Public compatibility signal (SemVer default) | Consumers, external systems |
| 3 | **InVer Derivation** | Weighted change density, internal component version | Internal tooling, changelog, QA |

Lineage stability mode determines whether Layer 2 or Layer 3 is the canonical public-facing version:
- **Pre-stable lineages** (`beta.x`, `0.x`, `*.next`) → Layer 3 is canonical
- **Stable lineages** (`N.x` where N ≥ 1) → Layer 2 is canonical; Layer 3 continues as metadata

---

## Change Density

> **SemVer communicates compatibility boundaries. InVer communicates change density.**

Change density is InVer's most original contribution. Traditional versioning compresses a release into a small number of compatibility signals, discarding information about the scale and composition of change. A release with one fix and a release with forty fixes are indistinguishable at the SemVer level if both produce a PATCH increment. Change density restores that signal.

**Change density** is a measure of the amount and type of change introduced in a release, expressed through weighted contributions of different change classifications. It allows teams to compare releases quantitatively, understand effort distribution, and calibrate QA depth and changelog detail to the actual weight of change.

The release score is the numeric expression of change density. It is internal metadata — it does not appear in the public version.

```
release_score = (feature_remainder x 10)
              + (refactor_count    x  5)
              + (fix_count         x  2)
              + (maintenance_count x  1)
```

See the full specification in [RFC-0001 §6](docs/rfc/RFC-0001-inver.md#6-change-density).

---


## Change Classification

Every change in a release must be assigned exactly one primary type:

| Type | Definition |
|------|-----------|
| **Feature** | Adds new user-facing or system-facing capability |
| **Fix** | Corrects behavior that was already intended or promised |
| **Refactor** | Reworks implementation or structure without adding capability or correcting bugs |
| **Maintenance** | Non-functional changes — documentation, style, copy, assets, config |
| **Platform** | Changes to the underlying foundation: runtime, dependencies, deployment infrastructure, architecture |

### Classification Rules

- **Refactors** do not affect version math directly. If a refactor is deep enough to alter the system's foundation (dependency injection structure, persistence strategy, routing architecture), classify it as **Platform** instead.
- **Platform** is counted as a binary flag per release — one or more platform changes counts as `1`, not as the number of individual platform changes.
- **Breaking changes** are tracked as tags (`breaking`) in release notes and changelog entries. Before 1.0, they do not independently affect version math. After 1.0, they trigger a MAJOR bump in the canonical SemVer.

### Tags (Modifiers)

Changes may also carry modifiers that affect release interpretation but not version math directly:

| Tag | Meaning |
|-----|---------|
| `breaking` | Change may break compatibility for consumers |
| `deprecated` | Behavior is marked for future removal |
| `removed` | Behavior has been removed |

---

## Scope and Consumer Model

Version impact is always evaluated relative to a **declared scope** and its **consumers**. The same change can be breaking in one scope and irrelevant in another.

### Scopes

| Scope | Consumers |
|-------|----------|
| **Product** | End users, customers, supported API clients, integrations, dashboards, external systems |
| **API** | UI layer, dashboard, external API clients, automations, webhooks |
| **Platform** | Internal developers, deployment operators, components depending on foundation |
| **Developer tooling** | Contributors, CI/CD systems, local development environments |

### Contract-Relevance

A change is **contract-relevant** to a scope if it alters the expected behavior or interface that the scope's consumers depend on.

> "Contract-relevant to the scope" is the correct boundary — not "external to the team."

Examples:

| Change | Scope | Contract-Relevant? |
|--------|-------|-------------------|
| Changed API payload format | API | ✅ Yes — API consumers depend on this |
| Changed local dev setup scripts | Developer tooling | ✅ Yes to contributors; ❌ No to product |
| Refactored internal service structure | Platform | ❌ No (unless other components depend on that structure) |
| New user-facing dashboard feature | Product | ✅ Yes — product consumers see new capability |
| Updated CI/CD pipeline | Developer tooling | ❌ No to product consumers |
| Changed internal API used by dashboard | API | ✅ Yes — dashboard (internal consumer) depends on this |

Only contract-relevant changes affect the version of their respective scope.

---

## Layer 1: InVer Component Version

The component version uses `MAJOR.MINOR.PATCH` structure. Before 1.0, the derivation is weighted and calculated. After 1.0, the canonical SemVer rules (Layer 2) take over as the primary public signal.

### Pre-1.0 Derivation

Before `1.0.0`, the system is in active development. The component version reflects the **pace and composition of change** rather than strict compatibility guarantees.

#### MINOR Increment

```
minor_increment = platform_flag + floor((feature_credit + feature_count) / 5)
```

Where:
- `platform_flag` = `1` if any platform change exists in the release, `0` otherwise (binary per release)
- `feature_count` = number of Feature-classified changes in this release
- `feature_credit` = remainder carried forward from the previous release

#### Feature Carry-Forward

Features that don't reach the threshold of 5 are not discarded — they carry forward to the next release:

```
feature_pool    = feature_credit + feature_count
minor_increment = floor(feature_pool / 5)
new_credit      = feature_pool mod 5
```

This ensures that delivered features accumulate and eventually move the version forward, even across multiple smaller releases.

#### PATCH Value

```
if minor_increment > 0 AND minor was driven by feature threshold:
    patch = fix_count           ← reset; new capability baseline begins

if minor_increment > 0 AND minor was driven by platform only:
    patch = old_patch + fix_count  ← carry forward; platform moved, not capability

if minor_increment == 0:
    patch = old_patch + fix_count  ← carry forward
```

The patch reset rule distinguishes between two kinds of minor bumps:
- **Feature-driven** minor bumps signal a new capability baseline — patch resets to reflect only fixes within that new baseline
- **Platform-only** minor bumps change the foundation but not the visible capability line — patch history carries forward

#### Release Score (Internal Metadata)

The weighted calculation below does not appear in the public version. It is recorded as `release_score` in `.inver/` metadata and may be used for changelog depth, QA scope, or release communication:

```
release_score = (feature_remainder × 10) + (refactor_count × 5) + (fix_count × 2) + (maintenance_count × 1)
```

This score tells you how much activity happened within the current minor line, without distorting the public version number.

#### Pre-1.0 Example

Starting version: `0.18.12`
Prior feature credit: `2`

Release contents:
- 1 platform change
- 6 features
- 4 fixes
- 2 refactors

Calculation:
```
feature_pool    = 2 + 6 = 8
minor_increment = 1 (platform) + floor(8 / 5) = 1 + 1 = 2
new_credit      = 8 mod 5 = 3

minor = 18 + 2 = 20
patch = 4 (reset because feature threshold was crossed)

release_score = (3 × 10) + (2 × 5) + (4 × 2) + (0 × 1) = 30 + 10 + 8 + 0 = 48
```

Result: `0.20.4` (public) with `release_score: 48` (metadata)

### Breaking Changes Pre-1.0

Before 1.0, breaking changes are tracked in release notes and changelog entries using the `breaking` tag, but do not independently trigger a version bump. In high-churn pre-release development, "breaking" is often too ambiguous to be version-significant — what constitutes a break for a developer, an internal abstraction, a config format, or a workflow assumption is frequently contested.

After 1.0, this changes. See Layer 2.

### The 1.0.0 Milestone

`1.0.0` is a **manual declaration** of stable public contract — not a formula threshold. It signals that the product's external contract is stable enough to support compatibility promises. After this declaration, Layer 2 canonical SemVer becomes the primary public-facing version signal.

---

## Layer 2: Canonical SemVer

The canonical release version follows Semantic Versioning and serves as:

- The **primary release identifier** across all systems (Sentry, deployments, debugging, tooling)
- The **compatibility signal** for consumers of the product

### Rule: Always Increment

**Every deployed release must produce a new canonical version.** This is a hard rule, driven by observability requirements. Sentry and other release-aware tools need distinct version boundaries to correctly attribute issues to releases. A release that produces no new version number appears to consumers as though it never shipped.

`PATCH` is the default bump — it is always safe to increment.

### Decision Algorithm

For each release, evaluate in order:

```
1. If any change is contract-relevant to the product or API scope
   AND introduces a backward-incompatible change:
       → bump MAJOR

2. Else if any change is contract-relevant to the product scope
   AND introduces backward-compatible new capability,
   OR any change alters a declared contract for engineering/internal consumers:
       → bump MINOR

3. Else (any release shipped):
       → bump PATCH
```

### Decision Table

| Condition | Scope | Consumer Impact | SemVer Bump |
|-----------|-------|----------------|-------------|
| Backward-incompatible change to product or API contract | Product / API | Breaks consumers | **MAJOR** |
| Backward-compatible feature added to product | Product | New capability available | **MINOR** |
| Declared internal contract changed (platform API, internal service interface) | Engineering | Requires internal adaptation, not product break | **MINOR** |
| Bug fixes only | Any | Behavior corrected, no contract change | **PATCH** |
| Maintenance only (docs, style, copy, assets) | Any | No behavioral change | **PATCH** |
| Internal refactors with no declared contract change | Any | No external or internal contract change | **PATCH** |
| Deployment, CI/CD, runtime, or configuration changes | Engineering | Operational only | **PATCH** |
| Any release shipped (observability boundary required) | Any | Release boundary — no contract change | **PATCH** |

### Key Rules

**Highest impact wins, no cumulative counting.**

SemVer bumps by one step, not by the count of changes.

```
12 fixes + 3 refactors → PATCH (one step)
1 feature + 20 fixes  → MINOR (one step)
1 breaking change + anything else → MAJOR (one step)
```

**Internal changes do not automatically raise MINOR.** Only declared, supported internal contract changes trigger MINOR. CI changes, internal refactors, tooling updates, and undeclared internal behavior changes are PATCH.

**PATCH is the safe default.** If you are unsure whether a change crosses a contract boundary, it is PATCH.

### Examples

**Example 1 — Fix-only Release**
- 3 bug fixes, 2 refactors
- Result: `1.4.7 → 1.4.8`

**Example 2 — Feature Release**
- 1 new dashboard capability, 5 fixes
- Result: `1.4.8 → 1.5.0`

**Example 3 — Internal Contract Change**
- Modified internal API used by dashboard (no user-facing change)
- Result: `1.5.0 → 1.6.0`

**Example 4 — Breaking API Change**
- Removed API endpoint used by supported clients
- Result: `1.6.0 → 2.0.0`

**Example 5 — Developer/CI Changes Only**
- Updated deployment pipeline, improved local dev setup
- Result: `2.0.0 → 2.0.1`

**Example 6 — Platform-only Release**
- Runtime upgrade, no user-facing or declared contract change
- Result: `2.0.1 → 2.0.2`

---

## Relationship Between InVer and External Versioning

These systems are complementary, not competing.

| Question | Answered By |
|----------|------------|
| What product era is this? | Layer 1 — Lineage |
| What changed in this release? | Layer 3 — InVer classification + changelog |
| How much changed? | Layer 3 — InVer release score (change density) |
| How careful does a consumer need to be upgrading? | Layer 2 — Canonical release version |
| What release do I attribute this Sentry issue to? | Layer 2 — Canonical release version |

InVer derivation (Layer 3) happens first. The canonical version (Layer 2) is produced as output. Both are computed from the same classified change data.

```
Classified changes
       |
       v
InVer Derivation (Layer 3) -> component version + release_score
       |
       v
External Strategy (Layer 2) -> canonical release version
```

---

## Repository Integration

### `.inver/` Directory

All InVer-related state and configuration lives in `.inver/` at the repository root. This gives the framework physical presence in the repo from the start, and provides the state store that tooling and the `ncx` CLI will read and write.

```text
.inver/
  config.json          # InVer configuration (weights, scope definitions)
  version.json         # Current component version and feature credit state
  release_score.json   # Latest release score and component metadata
```

### `config.json`

```json
{
  "schemaVersion": "1.0",
  "scopes": ["app", "platform", "api"],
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

### `version.json`

```json
{
  "schemaVersion": "1.0",
  "componentVersion": "0.20.4",
  "canonicalVersion": "0.20.4",
  "featureCredit": 3,
  "phase": "pre-1.0"
}
```

`phase` transitions to `"post-1.0"` when `1.0.0` is manually declared, after which SemVer derivation drives the canonical version.

### `release_score.json`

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

## Changelog Integration

InVer derivation is driven by changelog data. Each changelog entry must have a primary type and optionally a scope and tags. The `ncx` CLI and future InVer tooling read from the changelog to calculate the next version.

```markdown
### Added
- Case managers can now filter the client list by assignment status.
  <!-- type: feature -->

### Fixed
- Client records no longer appear duplicated under multiple enrollments.
  <!-- type: fix -->

### Internal
- Updated PHP runtime to 8.3.
  <!-- type: platform -->
```

The human-readable changelog entry and the machine-readable type annotation coexist. Agents draft the human-readable text; the type is assigned during classification.

---

## Future Direction

InVer is designed to become a portable, standalone library with the following roadmap:

1. **PHP reference implementation** — the canonical implementation, used in nCompass
2. **`inver` CLI** — commands for `calculate`, `release`, `classify`, and `report`
3. **Go port** — standalone binary for broad ecosystem adoption
4. **Rust port** — polished CLI/library for teams wanting the most rigorous tooling
5. **CI/CD integrations** — GitHub Actions, Composer scripts, package-manager hooks
6. **Multi-component support** — coordinating versions across app, platform, and API scopes

The core logic (change classification → version derivation) is language-agnostic. Ecosystem integrations are language-specific. This separation allows InVer to live alongside GitFlow-style branching, trunk-based development, or the nCompass workflow without requiring any of them.

> InVer should be workflow-aware, not workflow-dependent.

---

## Summary

| Layer | What It Does |
|-------|-------------|
| **Layer 1 — Lineage** | Signals product era and compatibility universe via branch structure |
| **Layer 2 — Canonical Release Version** | Pluggable external strategy (SemVer default) for public compatibility signaling |
| **Layer 3 — InVer Derivation** | Weighted `MAJOR.MINOR.PATCH` from classified changes; canonical in pre-stable lineages, metadata in stable |
| **Change density / Release score** | Weighted internal metric capturing composition and magnitude of change |
| **Scope model** | Defines which changes are contract-relevant to which consumers |
| **`.inver/` directory** | Physical state store in the repo for tooling and automation |

> A version should reflect why and where change occurred — not just that change occurred.
