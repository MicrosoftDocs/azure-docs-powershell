# ADR-0016: Publish scheduled reference through pull requests

- **Status:** Proposed
- **Date:** 2026-11-30
- **Deciders:** Pending engineering approval
- **Tags:** openapi, reference-documentation, publishing

## Context

The documentation repository protects main against direct pushes. Scheduled
reference generation must propose updates through normal review rather than
bypass that protection. ADR-0014's direct-publishing decision is superseded
for the scheduled caller only.

## Decision

Keep the integration parameters and daily 03:00 UTC schedule. For each
manual/scheduled non-preview run with generated changes, create a unique
openapi-ref-<area>-<Build.BuildNumber> branch and open a GitHub pull request
against the selected target branch (main by default). Do not update earlier
PRs, auto-merge, or push the target branch. A no-change run succeeds without
pushing or creating a PR. Preview runs remain non-publishing.

Derive area from the lowercase service name, replacing non-alphanumeric runs
with hyphens. Use the ADO build number as-is rather than adding a separate date
or daily counter. Reject unsafe build
numbers. Existing heads (including same-build retries) fail without overwriting;
queue a new run to obtain a new build number.

Reuse the validation-branch publisher's clean disposable checkout, real
generation, complete inventory/output-boundary checks, existing-base check,
and empty-ref lease. Add an explicit PR mode without changing existing
validation-branch callers' no-diff/error behavior. Preserve the useful CI
Update metadata from the scheduled configuration.

Use the existing token broker with contents/write and pullrequests/write
permissions. PR creation failures fail the job and identify the pushed branch
for recovery; never report branch publication alone as a successful PR run.
Successful runs log the verified PR URL and remove the disposable checkout.
Failed checkouts are retained; external configuration is removed in finally.

## Rollout

Authorize the GitHub App to create branches and PRs without granting protection
bypass. Existing content branch policies and human review remain authoritative.
No live content run is part of this implementation. Test generation, no diff,
preview restoration, scoped commits, unchanged base, concurrency, PR API failures,
and malformed responses locally. After merge, validate manually before enabling
the schedule. Each changed run intentionally creates a separate review request;
owners are responsible for closing superseded PRs and deleting merged branches.
