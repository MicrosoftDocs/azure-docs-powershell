# ADR-0018: Skip identical open reference pull requests

- **Status:** Proposed
- **Date:** 2026-12-03
- **Deciders:** Pending engineering approval

## Context

ADR-0016 creates a separate PR for each changed run. Until a content PR merges,
daily generation can repeatedly propose identical changes against the same base.

## Decision

Before committing or pushing a changed PR-mode run, enumerate all open GitHub
PRs against the configured target branch, including every result page. Only
compare PRs with the exact title `Update <serviceName> API reference`.
For Foundry this is `Update microsoft-foundry API reference`. Compare the complete
candidate PR diff with the staged generated diff; the title alone does not
establish equality, nor do commit messages, branch names, or changed-file counts.
GitHub's list endpoint has no title filter; filter before comparison/fetch calls
to avoid those requests for unrelated PRs while retaining reliable pagination.

Use GitHub's comparison merge-base revision and fetch the candidate revisions
from the configured target remote. Compare Git raw diffs with full old/new blob
IDs, file modes, and paths, with rename detection disabled. This handles binary
files and deletions without relying on truncated GitHub patch text. Compare the
entire PR, so additional changes outside the generated boundary are not ignored.
An unrelated base advancement does not prevent an otherwise identical match.

Recheck a matching PR's title, open state, and revisions and verify the target base has
not advanced during generation. A match succeeds, reports the existing PR URL,
and cleans up without committing, pushing a branch, updating the existing PR, or
opening another PR. Different changes still create a new PR. Closed PRs do not
count. Preview, no-change, and legacy branch-only behavior stay unchanged.

Enumeration, comparison, or response-validation failures fail explicitly before
publication rather than silently permitting duplicates. Credentials and API
response bodies must not appear in failure messages.

## Limitations and validation

GitHub provides no atomic compare-and-create operation: simultaneous runs can
both finish the check before either creates a PR. Operators should avoid
overlapping publishing runs for the same integration.

Use real Git fixtures to test identical changes with different commit metadata,
unrelated base advancement, different/binary/deleted content, additional PR
changes, pagination, and API failures. No live PR is required for local validation.
