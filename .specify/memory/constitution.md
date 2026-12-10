<!--
Sync Impact Report
Version change: unversioned template -> 1.0.0 (initial adoption)
Modified principles: five template placeholders -> five project principles
Added sections: Data and Publication Constraints; Development Workflow
Removed sections: none
Follow-up TODO: confirm the original ratification date.
-->
# Guelph Bike Layer Constitution

## Core Principles

### I. Preserve Source and Licence Integrity
Changes that download, transform, render, or publish City data MUST preserve
source identifiers and the meaning of source attributes. Public pages and vector
tile metadata MUST retain the City of Guelph Open Government Licence attribution
required by the data licence. Data handling changes MUST be checked against the
source service's completeness and licence requirements. This protects the
accuracy and lawful reuse of published layers.

### II. Keep Pipeline Boundaries Clear
Build stages MUST remain independently invocable through the existing CLI and
MUST read from and write to the established pipeline locations. A change to a
stage's inputs, outputs, or ordering MUST update the relevant documentation and
tests. This keeps local builds, scheduled runs, and individual debugging tasks
consistent.

### III. Make Spatial Matching Explicit and Testable
Changes to matching behavior MUST preserve the documented distinctions among
on-road facilities, off-road paths, signed routes, and their respective OSM
evidence. Changes to thresholds, coordinate units, direction checks, or gap
classification MUST include focused regression tests and update the matching
documentation. These rules prevent plausible-looking but materially incorrect
gap reports.

### IV. Preserve Operational Failure Contracts
Changes to downloads, OSM fetching, builds, or scheduling MUST preserve the
documented distinction between unavailable links, stale OSM data, and build
failures, including their established exit behavior. Tests and validation MUST
not publish to GitHub Pages or perform remote Git writes. This allows scheduled
runs to retry transient failures without disguising stale output as a fresh
success.

### V. Prefer Small Changes With Focused Verification
Changes MUST stay within the requested behavior and existing module boundaries.
Tests MUST cover changed behavior, using the existing test suite and focused
test files where practical. The full test suite MUST be run for changes that
affect shared contracts or multiple pipeline stages. New abstractions and
dependencies require a concrete need. This keeps the maintenance cost aligned
with the project's small, staged build pipeline.

## Data and Publication Constraints

The source is the City of Guelph Bike Facilities layer; OSM data is comparison
evidence, not a replacement source of City facility records. Published output
MUST retain the required City attribution. Generated datasets and build output
MUST remain generated artifacts rather than checked-in source data unless a
specific task requires otherwise. Vector generation requires tippecanoe 2.49+
and Windows uses WSL, as documented in the README.

## Development Workflow

Before changing a stage, read its implementation and nearby tests. Run `pytest`
or the narrowest relevant test file, and report any required checks that could
not be run. Use Spec Kit artifacts for proposed feature behavior and plans;
existing behavior is learned from implementation, tests, and the README rather
than retroactively specified. Keep project context notes current when durable
commands, architecture, or decisions change.

## Governance

This constitution governs project changes alongside the repository's existing
behavioral guidance. Amendments MUST be made in this file, state their rationale,
and include a Sync Impact Report for review. Reviewers MUST assess proposed
changes against these principles and the implementation evidence. Resolve the
ratification-date TODO when the original adoption date is known; do not infer it
from file creation or amendment dates.

The version uses semantic versioning: increment MAJOR for backward-incompatible
governance changes, MINOR for new or materially expanded principles, and PATCH
for clarifications that do not change obligations. Update the last-amended date
on each change. Before merging an amendment, verify its version, dates, impact
report, and consistency with the project guidance and workflow.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): confirm original adoption date | **Last Amended**: 2026-11-03
