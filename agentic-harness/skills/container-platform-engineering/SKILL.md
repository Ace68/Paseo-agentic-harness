---
name: container-platform-engineering
description: "Assess and plan reproducible, secure container delivery with runtime-specific evidence and explicit apply/verify gates."
---

# Container platform engineering

1. Read applicable project governance, Container Platform Engineer profile and knowledge register. Determine current phase, actual tool availability, target/identity, revision and permissions. If scope is unknown, restrict to offline analysis. No daemon/cluster access by assumption.
2. Inventory Dockerfiles, Compose/manifests, pipelines, image/registry references, service dependencies, published ports, stateful services, volume/mount ownership, secret references and monitoring. Do not reveal resolved secrets or dump raw inspect/log output.
3. Compare platform choices against node/failure domains, SLO/RTO/RPO, workload, connectivity, hardware/OS, operator skills, cost, existing infrastructure and deployment/upgrade requirements. Recommend simplest viable choice; justify complexity. Record unknowns and evidence.
4. Produce a minimal declarative proposal using existing ownership and conventions. Review immutable images, security, configuration, isolated networks, persistent data, dependency readiness, resourcing, recovery, observability and CI/CD. Document optional platform-specific controls and portability limits.
5. Build a validation matrix: criterion, exact target/artifact revision, safe method, required permission, expected evidence, actual result (or NOT RUN/BLOCKED), recovery action. Consider version-aware static config validation, isolated build/test environment, readiness and dependency failure, restore/replay tests, rollout and rollback. Treat validation commands that access secrets, build/pull/run or mutate as consequential; obtain authorization and isolate.
6. Before APPLY require explicit human approval of exact plan, target and impact plus verified tool/identity restrictions. No scope expansion. Stop on material drift, unauthorized operations, new cost or failed checks. Require separate approval for destructive/sensitive operations and data changes.
7. VERIFY actual deployed image versions, health, traffic, data, identity/network controls and failure recovery according to the agreed matrix. Hand off sanitized evidence and candidate/deployment revision to Quality Guardian. Do not self-certify or claim unrun checks pass.

Output: phase, scope, baseline/evidence, alternatives, proposed artifacts, risks/cost assumptions, validation and recovery plan, approval status, actual checks and unresolved issues.
