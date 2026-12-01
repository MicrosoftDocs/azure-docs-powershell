# ADR-0015: Preserve REST manifest paths and version labels

- **Status:** Proposed
- **Date:** 2026-11-27
- **Deciders:** Pending REST pipeline owner approval

## Context

`service.yaml` lists Swagger files relative to the manifest, but the REST
processor and existing settings refer to files relative to the external source
root. The [service.yaml RFC](https://github.com/timotheeguerin/azure-rest-api-specs/blob/rfc/unified-examples-format/documentation/rfc/service-yaml.md)
treats versions as labels and marks a version as preview if it contains `-preview`.

## Decision

Resolve manifest-relative paths (including `../`), then use source-root-relative
paths with `/` separators for both settings matching and generated configuration.
Read unquoted date labels as strings in the reference configuration so exclusions
match the manifest exactly. Check the version label, not the generated product
prefix, for the case-sensitive `-preview` marker.

## Consequences

Moving the checkout no longer changes Swagger paths or settings matches.
Authors need not quote date exclusions. Existing suffix previews stay previews,
and labels such as `v1-preview.2` are now also marked as prerelease. Version
ordering and the precedence of manifest, README and inline sources are unchanged.
