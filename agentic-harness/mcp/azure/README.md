# Azure MCP setup

These are optional, provider-native configuration examples, not Paseo import files. Create the [Azure Cloud Engineer profile](../../profiles/azure-cloud-engineer.md) using its When to use and System prompt sections. Use the [Azure workflow](../../workflows/azure-infrastructure.md) and [evaluation](../../evaluations/azure-cloud-engineer-evaluation.md).

## 1. Register MCP servers with the underlying provider

Paseo uses existing provider configurations. Agent profiles and MCP server registrations are separate. Do not replace your existing Paseo configuration or paste the MCP examples into its profile JSON. The examples below are alternatives, not cumulative. Configure only the provider you intend to use.

Prerequisites on the daemon host, under its user account: provider CLI, Node.js LTS/npm/npx, Azure CLI and appropriate scoped identity. Public Microsoft Learn MCP does not require Azure authentication. Check `node --version`, `npx --version`, `az version`. For shared hosts use isolated credentials and environments. Pin a reviewed Azure MCP package version before sustained or production usage instead of `@latest`.

### Claude Code — project scope

Run in the project directory (or configure the actual worktree as appropriate):

```sh
claude mcp add --scope project --transport http microsoft-learn https://learn.microsoft.com/api/mcp
claude mcp add --scope project --transport stdio azure-mcp -- npx -y @azure/mcp@latest server start --read-only
claude mcp list
```

Alternatively merge `mcp.claude.readonly.json` into the repository's `.mcp.json`; do not overwrite existing servers. Approve trusted project MCP servers when prompted. On Windows, if native CLI spawning fails for npx, use an appropriate cmd.exe /c npx wrapper or absolute executable path per provider docs. Do not duplicate registrations.

### Codex

```sh
codex mcp add microsoft-learn --url https://learn.microsoft.com/api/mcp
codex mcp add azure-mcp -- npx -y @azure/mcp@latest server start --read-only
codex mcp list
```

Alternatively merge `mcp.codex.readonly.toml` into the provider's `~/.codex/config.toml` (user scope; or a trusted project config if supported by your installed version). Do not overwrite existing configuration. Use new agent sessions after registration. If registration exists already, inspect it instead of adding it twice.

Native registration may make tools available to other agents using that provider or project. The profile prompt is not tool isolation. For strict isolation use a dedicated host/user or supported provider-specific isolated config with restricted Azure identity; verify actual tool exposure. Do not give other profiles credentials with write access.

## 2. Azure authentication

Start with a dedicated identity or user having Reader only at the intended resource group scope; data-plane access is separate. Follow your organization's identity rules. On the daemon host, as its user:

```sh
az login --tenant "<TENANT_ID>"
az account list --output table
az account set --subscription "<SUBSCRIPTION_ID>"
az account show --query "{tenant:tenantId,subscription:id,name:name}" --output json
```

Replace placeholders. Do not run `az account set` on a shared active CLI context; isolate it first. Azure MCP may use other credentials from its Azure Identity chain, so check the actual identity and subscription in the agent's read-only test. Scope all operations explicitly. Never commit credentials or tokens. Reader is not permission to read all data-plane content.

## 3. Smoke tests in a new Paseo agent

1. Documentation: “Use Microsoft Learn MCP to find current official guidance on Azure Container Apps managed identities and Azure Service Bus. Cite the URLs, report the tools used, and distinguish GA from preview. Do not access any Azure subscription.”
2. Inventory: “Use Azure MCP Server, read-only, to list resource groups visible in subscription <SUBSCRIPTION_ID> in tenant <TENANT_ID>. Return names only, identify any scope/authentication limitation and do not modify anything.” If only resource-group-scoped Reader is granted, list metadata of that known group instead if subscription-wide listing is denied.
3. BrewUp ERP: “Assess a dev deployment of BrewUp ERP (https://github.com/BrewUp/BrewUpErp) using Container Apps, Service Bus, Key Vault and managed identity. Inspect repo conventions and use Microsoft Learn MCP to verify compatibility. Propose a Bicep or existing Terraform plan, costs and failure scenarios. Use Azure MCP only for explicitly confirmed read-only scope. No deployments or changes.”

## 4. Enable write operations only when needed

`--read-only` prevents write operations through Azure MCP; the system prompt cannot override it. It does not prevent other tools from writing. For controlled APPLY, use a separate restricted execution environment/identity, explicit human approval, and a reviewed Azure MCP configuration without `--read-only` (or approved IaC pipeline). Do not enable both a write server and the assessment server in a general-purpose session by default. Keep high-risk confirmations enabled. Never use a CLI fallback to defeat the read-only restriction. Review and verify with a separate read-only session.

## References

- https://paseo.sh/docs/agent-profiles
- https://paseo.sh/docs/providers
- https://paseo.sh/schemas/paseo.config.v1.json
- https://learn.microsoft.com/it-it/training/support/mcp-get-started
- https://github.com/MicrosoftDocs/mcp
- https://github.com/microsoft/mcp/tree/main/servers/Azure.Mcp.Server
- https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/
- https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/overview
