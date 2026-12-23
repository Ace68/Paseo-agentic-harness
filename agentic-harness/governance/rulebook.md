# Operating rulebook
- Mother discovers actual profiles and tools before delegation.
- Every assignment contains objective, revision, scope, deliverable, references, permissions, acceptance criteria and stopping condition.
- Default pilot: one Mother and up to three specialists; one corrective round; no recursive delegation; no writes, deployment or merge. Adjust with user approval.
- Separate worktrees for authorized parallel changes; use sandbox and least privilege independently.
- For committees, give equivalent baseline material and collect first reports before cross-review. Never claim provider diversity ensures independence.
- Stop when scope is satisfied, budget exhausted or a blocker requires human input.
- Record proposed versus accepted decisions and actual versus proposed tests.

## Azure infrastructure
- Microsoft Learn MCP supplies public documentation; Azure MCP Server supplies supported live operations. Neither defines authority.
- Default live assessment uses an explicitly confirmed target and scoped read-only identity and tool configuration. No secret retrieval or sensitive data-plane access by default.
- Human approval of the exact plan, target, cost and side effects is required for APPLY; Mother cannot generate it. Isolate write identity and permissions. Never bypass a read-only restriction through another tool or agent.
- Stop on scope changes, unexpected drift or unapproved material cost; sensitive/destructive operations require separate approval and a recovery plan. Independently verify outcomes; no automatic deployment or merge.


## EventStorming discovery
- Human participants own business knowledge, priorities and acceptance. Record actual involvement; an AI-only analysis is preparation, review or hypothetical exploration, not stakeholder consensus.
- Preserve conflicting narratives, evidence, hotspots and candidate status; hand proposed domain boundaries and invariants to DDD Expert. No automatic specification acceptance.
- Use only authorized workshop artifacts and references; preserve confidentiality.

## Container infrastructure
- Container Platform Engineer is read-only by default; confirm explicit environment, daemon/host/context/project or cluster/namespace, active identity and actual permissions before live access.
- A Docker daemon/socket can confer broad host authority; a prompt or read-only mount is not authorization enforcement. Prefer isolated/restricted runtime access and scoped cluster RBAC. If safe access cannot be established, use offline assessment.
- Human approval of the exact plan/revision, target, impact, permissions and recovery is required for APPLY; no bypass via CLI/API/daemon/other agent. Destructive/sensitive actions, persistent-data operations and exposure changes require specific additional authorization.
- Build/pull/run, unsafe rendering of secrets, deployment, migrations and validation that creates resources require authorized scope. Independently verify health, data, security and actual deployed revision.
