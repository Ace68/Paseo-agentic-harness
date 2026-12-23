# Container infrastructure workflow

Default: ASSESS. No infrastructure changes, daemon/cluster credentials retrieval or deployments. Apply the Constitution, Rulebook and quality gates. The workflow describes required behavior, not a security sandbox.

```mermaid
flowchart TD
 H[Human: objective and scope] --> M[Mother]
 M --> E[Container Platform Engineer: ASSESS]
 E --> P[PLAN: artifacts, validation and recovery]
 P --> Q[Quality Guardian: independent review]
 Q -->|FAIL or BLOCKED| M
 Q -->|PASS| G{Human approves exact plan and target?}
 G -->|No| M
 G -->|Yes| X[APPLY: isolated scoped execution]
 X --> V[VERIFY: independent checks]
 V --> S[Mother: evidence and remaining risks]
 S --> H
```

1. Discover actual profiles/tools and workspace revision. Confirm target (host/daemon context, Compose project or cluster/context/namespace), active identity, environment, privileges and allowed actions before live access. Without confirmation use only repository and official documentation. Platform availability is not authorization.
2. ASSESS existing deployment artifacts and approved non-sensitive metadata. Identify runtime versions, deployment topology, service boundaries, dependencies, networking, state and health; distinguish actual state from inferred intent.
3. PLAN alternatives and minimal artifacts. Compare simpler and more complex options against SLO/RTO/RPO, resource and skill costs, connectivity, security, platform requirements and failure domains. Include validation, migration, backup/restore and rollback. Use isolated validation only when authorized; capture redacted evidence. Involve Architect, DDD Expert, Developer, Challenger and Residuality Expert where their distinct competencies add value.
4. Quality Guardian independently reviews the exact proposal/candidate and evidence. FAIL/BLOCKED prevents acceptance. Human approval must cover plan/revision, explicit target, operations, exposure, cost/resource impacts, migration and side effects. Planning or approval of design is not authorization to apply.
5. APPLY optionally via a dedicated scoped identity and reviewed automation; never use an unrestricted host socket as a read-only boundary. Reconfirm target; stop on drift, changed scope, unexpected results and material new risks/costs. Destructive/sensitive actions require separate approval and recovery plan.
6. VERIFY actual deployed version, service health, functional behavior, data durability and operational controls against the agreed matrix. Independent Quality Guardian verdict; report results, unrun checks and residual risks. No automatic deployment or merge.

## NuMes pilot (proposed)
In the actual NuMes workspace, ask Mother to plan an on-premises container deployment of the device-type services and common monitoring data conversion, preserving accepted bounded contexts. Confirm actual dependencies and host/network constraints; do not assume any database, broker, industrial protocol or production host is present. Compare single-host Compose against a suitable multi-host approach only if requirements justify it. Include offline operation, service and device isolation, required plant-network access, retries, persistence and recovery, readiness, observability and updates. Use repository/documentation evidence only, no plant-network access, builds, daemon writes or deployment. Review with Software Architect and Quality Guardian; label all missing operational facts.
