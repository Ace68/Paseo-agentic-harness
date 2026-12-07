---
name: muflone
description: "Implement or review CQRS, event sourcing, transports, persistence, sagas, projections and telemetry using the actual Muflone package versions."
---

# Muflone

## Activation
Load only when the project already uses Muflone or its adoption is explicitly authorized. This is a shared skill, not an agent or mandatory architecture. Start with [package register](references/packages.md); load only relevant reference sections.

## Version-first procedure
1. Inspect csproj, Directory.Packages.props, lock files and resolved dependency graph (`dotnet list package --include-transitive` where supported). Record target framework and exact versions.
2. Locate matching tag/commit or installed assembly documentation; inspect public signatures, source and tests. Default branch READMEs are discovery clues, not version guarantees. Never invent APIs or assume all packages share version numbers.
3. Identify the domain boundary and required semantics before choosing infrastructure. Preserve existing composition root and registration style; avoid building nested service providers from old examples.
4. Consult [core and testing](references/core.md), [persistence and projections](references/persistence.md), [transports](references/transports.md), [sagas and observability](references/sagas-observability.md) as required.
5. Implement only authorized changes. Compile against resolved packages, run relevant specification and integration tests and record exact outcomes. Do not upgrade or migrate without approval.
6. Report package/version/source evidence, design choices, changed files, test commands, failures and unsupported assumptions. Hand off candidate to Guardian.

## Architectural guardrails
Keep business invariants in domain behavior; application layer coordinates, infrastructure implements persistence and transport. Commands express intent; domain events are facts; integration events are explicit cross-boundary contracts. Do not assume transactional publish, exactly-once delivery, global ordering, atomic cross-store updates or automatic projection recovery. Verify actual behavior and document idempotency, concurrency, retries, replay, checkpoints, schema evolution and failure handling. Never use live production brokers or databases for experiments without approval.
