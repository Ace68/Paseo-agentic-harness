# Quality gates
| Gate | Pass condition |
|---|---|
| Context | Baseline revision, objective and constraints identified |
| Delegation | Actual profiles, permissions, scope and deliverables confirmed |
| Evidence | Claims traceable to sources or explicitly marked hypotheses |
| Independence | First reports produced before cross-review |
| Validation | Test outcomes actual or explicitly not run |
| Synthesis | Material disagreements and limitations retained |
| Approval | Material decisions remain proposed until accepted |
If a gate fails, report partial or blocked; do not silently waive it.

## Implementation gates
| Gate | Pass condition |
|---|---|
| Scope | Authorized candidate and diff match approved task |
| Domain | Acceptance criteria and invariants traceable |
| Dependencies | Actual package versions and API compatibility verified |
| Build/tests | Mandatory checks run against exact candidate with recorded outcomes |
| Independent review | Quality Guardian reports PASS; no unresolved blocking findings |

An unavailable mandatory check is BLOCKED. Waivers require explicit human authorization and recorded risk; no automatic merge.

## Azure infrastructure gates
| Gate | Pass condition |
|---|---|
| Scope and identity | Tenant, subscription, environment, resource group and actual identity confirmed before live access |
| MCP evidence | Actual tool capabilities and official references recorded; no secret exposure |
| Plan | Exact proposed change, existing IaC ownership, cost assumptions, security, validation and rollback reviewed |
| Apply authorization | Explicit human approval of exact plan, target and side effects; isolated scoped write identity and tooling verified |
| Verification | Actual resulting state and acceptance checks independently verified; Quality Guardian reports PASS |

Apply gates only to relevant phases; PLAN acceptance is not approval to APPLY. Mandatory unavailable evidence is BLOCKED. No waiver of RBAC, approval or secret-handling constraints. See [Azure infrastructure workflow](../workflows/azure-infrastructure.md).
