# ADR-0019: Add an opt-in operation-groups output folder pattern

- **Status:** Proposed
- **Date:** 2026-12-04
- **Deciders:** Pending engineering approval
- **Tags:** openapi32, generator, versioning

## Context

Legacy REST reference pages in `azure-docs-rest-apis` live at
`docs-ref-autogen/<service>/<moniker>/<Group>/<Operation>.yml`, with an
`operation-groups.md` overview in each moniker folder. Learn lowercases those
paths, for example `/rest/api/batchservice/pools/create-pool`. Conceptual pages
link to these URLs.

The OpenAPI 3.2 generators write flat `<group>-<operation>.yml` pages and an
`index.yml` service page. A service version that moves from legacy pages to
OpenAPI 3.2 would change every operation URL. Its `index.yml` would also claim the
service landing URL that `docs-ref-conceptual/<service>/index.md` already owns.

Legacy path segments come from Swagger 2.0 operationIds. `typespec-autorest`
capitalizes each underscore-separated part (`Pools_CreatePool`), but
`@typespec/openapi3` keeps TypeSpec names (`Pools_createPool`).

## Decision

We will add an `output-folder-pattern` option to `generate-pages.mjs` and
`generate-toc.mjs`, with these values:

- `standard`, the default, keeps today's output exactly: flat lowercase pages and
  `index.yml`, with cleanup and TOC discovery limited to the output folder.
- `operation-groups` writes `<Group>/<Operation>.yml` and an
  `operation-groups.yml` service page. It capitalizes each underscore-separated
  operationId part, as `typespec-autorest` does, then hyphenates it like
  the existing naming. UIDs are unchanged.

With `operation-groups`, cleanup and TOC discovery also cover subfolders one level
deep. They skip dot-folders and any subfolder with its own `toc.yml`, which is
treated as another output boundary. Cleanup removes a subfolder only when it
becomes empty after generated pages are removed. Manifest files may name one group
folder (`Group/Name.yml`). Duplicate output paths are compared case-insensitively.

Service configuration accepts optional `output_folder_pattern`; `run.ps1` validates
it before cloning and passes it to both generators. The scheduled publishing
pipeline exposes it as `outputFolderPattern`, with `standard` as its default.

## Scope

**In scope:** page and service-page paths, cleanup and TOC discovery for
operation-group folders, manifest file validation, and configuration plumbing.
**Out of scope:** operation-group pages such as `<moniker>/Pools.yml`, which are an
open question (see below). Also out of scope are moniker
folders and `.monikers.json` (callers choose `--out`), TOC placement, and
legacy-compatible UIDs, which the 3.2 `uidGlobalUnique` schemas rule out.

## Options considered

- **Opt-in enum with `standard` as the default (chosen)**: existing integrations
  and Test baseline parity under ADR-0009 stay byte-identical, and more patterns
  can be added later.
- **Change the default layout**: rejected because it would move every published
  Foundry page and break baseline parity.
- **Lowercase `<group>/<operation>.yml`**: Learn serves the same URLs either way.
  It was rejected because a service moving in place would then need case-only
  renames, which Git on Windows handles poorly.
- **Separate flags for nesting, casing, and service file name**: rejected for now
  because no caller needs them independently. They can be added as new enum values.

## Consequences

- **Positive:** OpenAPI 3.2 output can replace a legacy moniker folder at the same
  operation URLs. Checked against production for all 143 Batch data-plane
  operations (2025-06-01 and 2026-10-01).
- **Negative / trade-off:** operation-group URLs such as
  `/rest/api/<service>/<group>` have no 3.2 page until a group page type exists.
  Capitalization follows `typespec-autorest`; hand-written Swagger with lowercase
  operationId parts produces paths that differ only in case.
- **Risk:** switching an output folder from `operation-groups` back to `standard`
  leaves group subfolders behind, because `standard` cleans only the top-level folder.

## Open questions

**Operation-group pages.** Legacy output also has a `RESTOperationGroup` page per
group, such as `Pools.yml` at `/rest/api/batchservice/pools`, which lists the group's
operations with summaries. Conceptual pages and TOCs link to these URLs. OpenAPI 3.2
has no equivalent page type yet. We will choose one of these options:

1. **Optionally generate group pages.** Groups are effectively tags: for Batch, each
   operationId prefix maps one-to-one to a tag (`JobSchedules_*` and "Job Schedules").
   The generator would write `<Group>.yml` listing each operation's UID and summary.
   This also needs a docs-ui page type, schema, and template, and a rule for
   operations with no tag or more than one tag.
2. **Redirect group URLs to the service page** as services migrate. Redirects are
   not scoped to a moniker, and a group URL keeps serving legacy pages while any
   version of the service is legacy. A redirect is only possible once the service's
   last legacy version is removed. Until then, migrated versions have no page at
   group URLs.

Suggested direction: migrate all of a service's published versions at once. Then
option 2 works at migration time, because no legacy versions remain to keep group
URLs alive, and no moniker mixes legacy and OpenAPI 3.2 pages. The cost is that
every published version needs an OpenAPI 3.2 source. Batch data plane meets this:
Learn publishes only 2025-06-01 and 2026-10-01, and both come from TypeSpec.
Services that still publish older Swagger-only versions would need those converted
or retired. Still to verify: whether redirects keep the `?view=` moniker.
