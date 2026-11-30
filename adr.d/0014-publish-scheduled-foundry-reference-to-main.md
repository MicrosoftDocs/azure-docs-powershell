# ADR-0014: Publish scheduled reference documentation

- **Status:** Proposed
- **Date:** 2026-11-23
- **Deciders:** Pending engineering approval
- **Tags:** openapi, reference-documentation, publishing

## Context

Foundry generation currently creates a new validation branch for each run.
The next step is to update the maintained reference on the documentation
repository's main branch without a manual branch transfer.

## Decision

Change the manual/scheduled reference caller to use the existing production
pull, generate, and push steps. Rename the YAML to
scheduled-reference-publishing.yml and use the display name
Reference Documentation Publishing. Run daily at 03:00 UTC: 7 PM PST in
Redmond during winter and 8 PM PDT during summer. This fixed UTC schedule
does not adjust for daylight saving time.
After merge, the operator must update the existing ADO definition's name and
YAML path before the next run; renaming the file does not update the definition.
Remove only the branch-prefix input. Parameterize the service name and retain target repository/branch, UID, and
output-folder parameters with their original Foundry defaults. The target
branch defaults to main; manual runs can select another valid short branch
name except live. Repository access remains subject to connection permissions.

Add an explicit publishing mode to external configuration initialization.
Only that mode accepts manual or scheduled runs and non-validation destinations;
the default manual production-validation mode still requires validation/.
Validate before authentication or cloning. Keep configuration external, run
Node/Pester gates before authenticated generation, and remove temporary
configuration even on failure. Dry-run generation restores output; it reuses
the production path, not the strictly read-only authentication workflow.

Reuse shared publisher PR/live exclusions, rebase, and force-with-lease
concurrency handling. No generated diff is a successful no-op. Do not change
shared Git helpers, generators, PR regression, or reusable validation-branch
publishing. Those validation branches remain available to other integrations.

Use the existing CommitMsg metadata extension to describe regeneration, service,
UID, output folder, and configured specification repository/branch/path in
documentation commits. Retain the shared CI Update subject and build reason/link;
do not change commit messages for other shared publisher consumers.

Workflow names are integration-neutral: specification -> generator ->
documentation. Foundry values remain default integration settings, not
hard-coded service identity. The current adapter remains OpenAPI 3.2;
supporting other generator types is outside this change.

## Rollout and consequences

This supersedes ADR-0011's validation-branch destination only for the Foundry
caller and ADR-0013's choice of caller template. Other consumers are unchanged.
This is an intentional publishing behavior change, not a branch rename:
the default false dry-run value now updates docs main.

Review the destination and generated diff, authorize the pipeline identity for
main under repository policy, and confirm the normal publishing configuration
exists before enabling the definition/schedule. Never bypass branch protection.
Run a manual dry run before an approved publishing run. Check the generated
commit, authored-content preservation, navigation, and downstream rendering.
Local fixtures do not establish live acceptance. To stop writes, disable the
definition/schedule or set dryRun true through review; reverting content is a
separate documentation-repository operation.
