# Azure MCP setup

These are optional, provider-native configuration examples, not Paseo import files. Create the [Azure Cloud Engineer profile](../../profiles/azure-cloud-engineer.md) using its When to use and System prompt sections. Use the [Azure workflow](../../workflows/azure-infrastructure.md) and [evaluation](../../evaluations/azure-cloud-engineer-evaluation.md).

## 1. Register MCP servers with the underlying provider

Paseo uses existing provider configurations. Agent profiles and MCP server registrations are separate. Do not replace your existing Paseo configuration or paste the MCP examples into its profile JSON. The examples below are alternatives, not cumulative. Configure only the provider you intend to use.

Prerequisites on the daemon host, under its user account: the selected provider CLI and network access to Microsoft Learn. For the optional Azure MCP server, also install Node.js LTS/npm/npx and configure Azure CLI or another supported scoped Azure identity. Public Microsoft Learn MCP does not require Azure authentication. Check `node --version`, `npx --version`, `az version`. For shared hosts use isolated credentials and environments. Pin a reviewed Azure MCP package version before sustained or production usage instead of `@latest`.

### GitHub Copilot CLI — recommended user-level documentation setup

For reusable public documentation, prefer user-level registration on the Paseo daemon host, under the same OS account and configuration directory used by its Copilot sessions. This was the configuration that passed the BrewUp direct and delegated Microsoft Learn tests. It is not a universal guarantee of readiness.

1. Start `copilot` interactively and run `/mcp add`. Add `microsoft-learn` as an HTTP server at `https://learn.microsoft.com/api/mcp`, with the documentation tools enabled. Alternatively merge the [Microsoft Learn-only JSON example](mcp.copilot.learn.json) into `~/.copilot/mcp-config.json` (default Windows path: `$env:USERPROFILE\.copilot\mcp-config.json`). Do not overwrite existing entries.
2. If live Azure inspection is needed, use the [optional Azure read-only JSON example](mcp.copilot.readonly.json). Merge only the required entries into the appropriate configuration. The `azure-mcp` entry uses local execution with `npx -y @azure/mcp@latest server start --read-only`. Prefer an isolated, scoped Azure identity; never register a write-enabled server globally by default. Pin a reviewed package version for sustained use.
3. Run `copilot mcp list` and `copilot mcp get microsoft-learn` from the exact Paseo worktree, or `/mcp list` interactively. Create a fresh Paseo agent and run the native capability test below. No Azure login is required for Microsoft Learn.

### GitHub Copilot CLI — repository scope and folder trust

For project-specific capabilities, use `.mcp.json` or `.github/mcp.json` in the relevant repository/worktree. The root `.mcp.json` takes precedence over `.github/mcp.json` for conflicting definitions at the same level; a workspace definition can shadow a user-level entry. Avoid duplicates. Check the actual worktree, not only the original checkout (`git worktree list` can help locate it).

Copilot skips repository MCP configuration when the working directory is not trusted. Review the files and server commands first, then start `copilot` in the exact worktree and accept the folder trust prompt if appropriate. Recheck the CLI listing and test a fresh session. A new worktree may need separate trust verification. Trust allows loading project configuration; it is not permission to execute all tools. Keep auto-approval off; do not enable Allow All to resolve missing tools.

If the provider lists a server but an agent cannot invoke it, record the provider/version, OS account, worktree, configuration scope, native tool discovery, permission events and actual tool result. Distinguish an approved tool error from a process exit before execution. Do not retry indefinitely or replace native calls with shell/HTTP workarounds during a diagnostic. In the BrewUp experiments, global registration resolved discovery; subsequent intermittent retrieval errors and an ACP exit remained unexplained even after direct and delegated fetches succeeded. See the [experiment register](../../experiments/README.md).

### Claude Code — user scope (alternative to project scope)

Use this option when the same daemon account needs the MCP servers across multiple Paseo workspaces. Inspect existing registrations first; only add missing servers.

```powershell
claude mcp list
claude mcp add --scope user --transport http microsoft-learn https://learn.microsoft.com/api/mcp
claude mcp add --scope user --transport stdio azure-mcp -- npx -y @azure/mcp@latest server start --read-only
claude mcp list
```

Use `claude mcp get microsoft-learn` and `claude mcp get azure-mcp` to inspect existing entries. The user scope is not a security boundary between profiles. Choose either user or project registration; avoid duplicating the same servers across scopes unless deliberately required. Microsoft Learn MCP can be registered independently of Azure MCP.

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

Alternatively merge `mcp.codex.readonly.toml` into the provider's `~/.codex/config.toml` (user scope; or a trusted project config if supported by your installed version). Do not overwrite existing configuration. Use new agent sessions after registration. If registration exists already, inspect it with `codex mcp get microsoft-learn` or `codex mcp get azure-mcp` instead of adding it twice. On Windows the default user file is `$env:USERPROFILE\.codex\config.toml` unless `CODEX_HOME` or another supported configuration changes it.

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

### A. Microsoft Learn native capability smoke test (no Azure credentials)

Start a **new Azure Cloud Engineer session directly in Paseo**, not Mother. Check that the selected provider, daemon OS account, configuration directory and workspace are the intended ones. A provider CLI listing is a registration check, not a session capability check. If tools are missing after registration, inspect provider logs, project trust, tool policy and configuration scope; reload or restart the provider/daemon if needed, then create a fresh session. Do not globally disable approvals.

Copy this prompt into the agent:

```text
Perform a Microsoft Learn MCP capability smoke test.
1. Discover the native MCP servers and tools exposed in this session.
2. If Microsoft Learn MCP is available, invoke its native microsoft_docs_search
   tool about Azure Container Apps internal environments.
3. Invoke microsoft_docs_fetch for one relevant official document.
4. Report actual tool names (including provider-specific prefixes), tool-call
   outcomes and retrieved URLs. Report evidence visible in the session.
Do not use PowerShell, curl, HTTP requests, shell commands, web search or a
custom MCP client as a workaround. Do not install or configure anything.
Do not modify files or access or modify Azure resources.
Return PASS if both native calls succeeded; FAIL if an executed tool returns
an error; BLOCKED if required tools, approval or runtime prevent execution.
Use NOT OBSERVABLE for properties without sufficient evidence. If interrupted
or cancelled, report completed checks and remaining blockers.
```

Expected Microsoft Learn tools include `microsoft_docs_search`, `microsoft_docs_fetch` and `microsoft_code_sample_search`; the provider may namespace the displayed names. Review the actual tool activity, not only the agent's self-report. Endpoint reachability via a shell, valid citations, or a successful CLI registration does not establish native integration.

### B. Optional live Azure read-only readiness and project trial

Only after the documentation test passes, and only with explicitly authorized Azure scope, run the inventory test. The project trial can remain documentation-only if live access is unnecessary.

1. Documentation readiness: complete test A above.
2. Inventory: “Use Azure MCP Server, read-only, to list resource groups visible in subscription <SUBSCRIPTION_ID> in tenant <TENANT_ID>. Return names only, identify any scope/authentication limitation and do not modify anything.” If only resource-group-scoped Reader is granted, list metadata of that known group instead if subscription-wide listing is denied.
3. BrewUp ERP: “Assess a dev deployment of BrewUp ERP (https://github.com/BrewUp/BrewUpErp) using Container Apps, Service Bus, Key Vault and managed identity. Inspect repo conventions and use Microsoft Learn MCP to verify compatibility. Propose a Bicep or existing Terraform plan, costs and failure scenarios. Use Azure MCP only for explicitly confirmed read-only scope. No deployments or changes.”

After the direct specialist test passes, repeat the relevant task through Mother and record the discovered profile, actual delegation, native tool calls, results and any fallback or blocker. A successful direct session does not prove that Mother can delegate successfully.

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

- https://code.claude.com/docs/en/mcp
- https://developers.openai.com/codex/mcp

- https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
- https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference
- https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/how-to/github-copilot-cli
