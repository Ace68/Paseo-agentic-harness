# Operational readiness
Prompt Mother: Perform an initial assessment. Do not modify files or launch agents. Identify current workspace, actual providers and models, configured profiles, orchestration tools, available skills, accessible governance and knowledge paths. Report verified capabilities, missing permissions, blockers and assumptions. Recommend next configuration steps. Do not create profiles.

Pass when actual discovery is evidenced and missing capabilities are clearly identified.

## Optional Azure readiness
If Azure Cloud Engineer is in scope, discover whether Microsoft Learn MCP and Azure MCP Server are actually exposed to its provider. Check the installed configuration, permission mode and isolation without accessing Azure resources or retrieving credentials. Mark unverified capabilities explicitly; do not infer availability from profile text. For an authorized later smoke test, follow [Azure MCP setup](../mcp/azure/README.md) and the [Azure evaluation](../evaluations/azure-cloud-engineer-evaluation.md). Do not require Azure MCP for projects that do not use Azure.
