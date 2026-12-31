# ADR-0017: Support optional OpenAPI operation manifests

- **Status:** Proposed
- **Date:** 2026-12-02
- **Deciders:** Pending engineering approval

## Context

The Test repository's OpenAPI page generator accepts an operation manifest to
select representative operations, retain authored filenames and UIDs, and
override operation servers. ReferenceAutomation needs this opt-in behavior
without changing full generation for existing integrations.
This supersedes ADR-0009's exclusion of manifest support, not its default
full-spec transformation or baseline guarantees.

## Decision

Expose an optional `representativeOperationsFile` scheduled-pipeline parameter,
defaulting to a single space so the Azure DevOps Run Pipeline form accepts a
blank input. Omitted, empty, or whitespace-only values omit the service
configuration field and generate all operations. All nonblank values are paths,
not sentinels, and map to `representative_operations_file`.
Resolve it relative to the specification source repository root at the configured
source revision, using the existing containment and reparse-point checks.
Do not discover manifests automatically or load them from the target repository.

Pass the resolved file as `generate-pages.mjs --manifest`. Match the Test manifest
shape: a non-empty `operations` array containing `operationId`, a flat `.yml`
filename, a UID, and optional native OpenAPI `servers`. Validate identities,
filenames, duplicate entries, server objects, and selected operation existence
before cleanup or writing. Reject invalid explicit inputs rather than falling
back to full generation. Omission retains existing generation and inheritance.

The TOC generator continues to read generated pages; it needs no manifest input.
Existing output ownership, internal-xref validation, dry-run restoration, and
protected-branch PR publication remain unchanged under ADR-0006 and ADR-0016.
Manifest selection replaces the generated page set, so previously generated
unselected pages are removed; authored Markdown and unrelated YAML are preserved.

## Validation

Exercise selection, stable identities and links, server overrides and inheritance,
invalid manifests without output mutation, source-path containment, missing files,
real generation with preview restoration, and unchanged manifest-free generation.
