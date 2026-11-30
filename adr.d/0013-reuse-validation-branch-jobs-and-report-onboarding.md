# ADR-0013: Reuse validation-branch jobs

- **Status:** Proposed
- **Date:** 2026-11-16
- **Deciders:** Pending engineering approval
- **Tags:** openapi, onboarding, pipelines

## Context

The scheduled validation-branch entry combines Foundry integration defaults,
its schedule, and reusable execution. Onboarding another integration would copy
that execution and its safety checks for each new integration.

## Decision

Extract a fixed OpenAPI validation-branch job template. Require explicit
integration inputs and service connection, default new callers to read-only
dry runs, and retain the existing Foundry wrapper's parameters, schedule,
diagnostic name, and publishing default. Keep manual/schedule-only execution,
tests before authenticated generation, independent read-only/publishing routing,
the new-head lease, output-only checks, and successful-checkout cleanup.

Require an explicit successful completion object from the selected script.
Keep existing completion-object contracts and publishing decisions unchanged.
Use task logs, test results, and remote diff review for acceptance rather than
adding a separate onboarding report subsystem.

## Scope and rollout

This increment does not unify configuration, alter production publishing,
provision ADO definitions/policies, or add another implementation type.
Templates remain OpenAPI-local under ADR-0007. The existing Foundry definition
needs no parameter migration. New callers use the reusable job in
ReferenceAutomation, where `checkout: self` supplies the automation.

Composition tests verify wrapper defaults, explicit parameters, test ordering,
and explicit completion validation. Pester tests cover routing, real generation,
restoration, output boundaries, and publishing safety.
Local results do not prove Azure template expansion, live permissions, or
rendering; record these separately after merge/deployment.
