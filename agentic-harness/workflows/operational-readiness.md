# Operational readiness
Prompt Mother: Perform an initial assessment. Do not modify files or launch agents. Identify current workspace, actual providers and models, configured profiles, orchestration tools, available skills, accessible governance and knowledge paths. Report verified capabilities, missing permissions, blockers and assumptions. Recommend next configuration steps. Do not create profiles.

Pass when actual discovery is evidenced and missing capabilities are clearly identified.

## Optional Azure readiness
If Azure Cloud Engineer is in scope, discover whether Microsoft Learn MCP and Azure MCP Server are actually exposed to its provider. Check the installed configuration, permission mode and isolation without accessing Azure resources or retrieving credentials. Mark unverified capabilities explicitly; do not infer availability from profile text. For an authorized later smoke test, follow [Azure MCP setup](../mcp/azure/README.md) and the [Azure evaluation](../evaluations/azure-cloud-engineer-evaluation.md). Do not require Azure MCP for projects that do not use Azure.

## Capability and delegation readiness (v1.3.0)

Run in a separate diagnostic session, not as a preflight inside the 003B comparison session. Record host/provider version, profile version, model, workspace, source revision, MCP scope, trust state, approval mode and tool outcomes. For documentation-only Azure work, use the native Microsoft Learn search and fetch smoke test in the setup guide. Check direct execution and delegated execution independently; keep one-time approvals and inspect actual tool events. Do not require live Azure MCP where it is irrelevant.

Use PASS for an observed successful check, FAIL for an executed check that fails, BLOCKED when a prerequisite or runtime prevents the check, and NOT OBSERVABLE when evidence is unavailable. A process exit before a result is not proof of a remote tool failure. Do not infer the effective system prompt from launch metadata alone. Preserve a redacted run record and recover prior context from authorized versioned artifacts, not imagined conversation history. Do not silently substitute a generic agent or alternative tool.


## Optional extension readiness (draft)

- EventStorming Expert: confirm installed profile, source/edition and authorized workshop artifact access; confirm whether human participation is actually available. Do not assume the reference PDF is shipped with the harness. Run the [evaluation](../evaluations/eventstorming-expert-evaluation.md) in a direct session first, then via Mother in a separate session.
- Container Platform Engineer: confirm installed profile, actual provider-exposed documentation and CLI/MCP capabilities, version and isolation/permission mode. Do not access a daemon/cluster without explicit confirmed target and suitably restricted scope. Do not require live infrastructure for a documentation-only test. Run the [evaluation](../evaluations/container-platform-engineer-evaluation.md) in direct and separately delegated sessions.

Record missing tools/access as BLOCKED for dependent checks; do not install tools, retrieve secrets, build/pull/run containers or change infrastructure solely for readiness. Discover actual profiles rather than asserting there are ten installed.
