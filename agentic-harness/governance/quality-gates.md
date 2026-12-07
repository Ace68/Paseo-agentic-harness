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
