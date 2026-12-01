# ADR-0012: Add isolated OpenAPI regression build validation

- **Status:** Proposed
- **Date:** 2026-11-16
- **Deciders:** Pending engineering lead approval
- **Tags:** openapi, regression-testing, pipelines

## Context

ReferenceAutomation's master branch uses required, automatic, path-filtered
regression build policies. The legacy REST policy excludes `REST/openapi32`.
OpenAPI already has generator baseline tests, coverage gates, and PowerShell
orchestration/restoration/publishing tests, but its manual validation workflows
do not provide automatic PR validation.

Legacy language regression pipelines can authenticate to external content
repositories and publish generated changes. That behavior is not needed to run
OpenAPI's local regression fixtures and must not be copied into this gate.

## Decision

We will add a standalone OpenAPI regression pipeline under
`REST/openapi32/pipeline-yaml`, reusing the existing Node setup/test steps and
signed Windows PowerShell 5.1 repository Pester step.

The pipeline uses a clean, credential-free `self` checkout on the existing
Windows CI pool. Azure Repos master build validation owns automatic queueing;
YAML CI and PR triggers remain disabled, following the other regression
entry points. The policy must validate the PR merge revision, not a separately
checked-out master branch.

Register a separate required, automatic policy for OpenAPI implementation/tests
and their shared helper/test dependencies. Match the existing policies' build
expiration settings after inspecting them in Azure DevOps. Keep the legacy REST
exclusion, other language policies, and governance-only check pipeline unchanged.
Pipeline definition and policy registration are deployment steps, not effects
of adding YAML.

The gate installs locked dependencies, runs the Node tests with independent
80% line-coverage gates for both generators, and runs the repository Pester suite.
Any test failure fails validation. It has no authenticated integration or
publishing steps; Git operations exercised by tests use local disposable
fixtures. Live integration/restoration and downstream rendering remain separate
validation evidence.

## Scope

**In scope:** Dedicated regression YAML, composition tests, and documented
pipeline/master-policy registration and verification.
**Out of scope:** Production publishing changes, altering manual-only jobs,
changing other regression policies, and claiming live validation from fixtures.

## Options considered

- **Dedicated fixture-based build policy (chosen)** - Reuses tested steps and
  matches the repository's directory-scoped validation model without publishing.
- **Reuse legacy REST or production generation** - Couples PR validation to
  external repositories, authentication, and publishing-capable steps.
- **Reuse the manual dry-run job directly** - Its manual-only condition would
  skip policy builds and it requires live integration configuration.
- **Add tests to governance-only check CI** - Broadens an unrelated entry point
  instead of filling the explicit OpenAPI regression-policy gap.

## Consequences

- OpenAPI and shared-helper changes gain a dedicated required PR gate once
  the definition and policy are provisioned.
- Full repository Pester execution can reveal failures outside OpenAPI.
- Agent availability and dependency restoration remain CI prerequisites.
- Provisioning, PR revision/path-filter checks, and positive/negative live
  runs must be verified separately before claiming the gate is active.
