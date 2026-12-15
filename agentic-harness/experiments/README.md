# Experiment register — BrewUp ERP and Paseo

Status as of 2026-12-15: v1.3.0 candidate prepared; 003B not run.

## Purpose and evidence policy

Evaluate the harness as a system rather than treating a good answer as proof of orchestration quality. The reference project is [BrewUp ERP](https://github.com/BrewUp/BrewUpErp), an open-source ERP used for experimentation, training and conference demonstrations. The original task was to propose infrastructure for the existing Chat and Knowledge ingestion services after the owner deliberately removed Azure resources, while retaining bounded-context contracts and vocabulary.

The records below are derived from reports and audit results supplied by the experiment owner. They are not independent inspections of the full Paseo traces, the repository source at each run, the provider's effective instructions or live Azure resources. Reported activity and documented proposals are not equivalent to verified implementation. Dates are report dates where execution times are not available. Private workspace paths, agent IDs and approval IDs are omitted from this public register. Keep sanitized raw evidence separately where permitted.

- **PASS:** the relevant check was reported successful with supporting observed evidence.
- **FAIL:** an applicable executed check failed or a required behavior was not performed, as evidenced by the audit.
- **BLOCKED:** the required check could not complete because an input, prerequisite, approval or runtime condition prevented it.
- **NOT OBSERVABLE:** the evidence cannot establish the property.
- **PARTIAL:** aggregate run status when some objectives remain incomplete; not a substitute for individual gate verdicts.

## Run history

| Experiment | Outcome | Main evidence / unresolved point |
|---|---|---|
| 001 — Original autonomous request | PARTIAL | Substantive proposal; initial code-search subagent, no named specialist at that stage. Later explicit Challenger and Guardian reviews. No verified deployment. |
| 002 — Explicit specialist assessment | PARTIAL, cancelled | Specialist reached Learn via direct PowerShell calls; native integration not established. Demo/private comparison unfinished. |
| 002A — Direct native smoke test | PASS after configuration change | Worktree trust prevented project registration from loading; global Copilot registration subsequently passed native search and fetch in a direct session. |
| 002B — Specialist assessment in a fresh workspace | PARTIAL | Context recovered, named specialist delegated, search succeeded; three approved fetch attempts returned a generic retrieval error. No completed specialist comparison. |
| 002C — Delegation and profile fidelity | BLOCKED at fetch | Native search succeeded; fetch approval requested, then ACP process exited before approval or result. No verified fetch execution. |
| 002D-A — Direct fetch | PASS | Native fetch for the same URL as 002D-B succeeded, as reported by owner. An earlier placeholder-only input was correctly rejected and is excluded from capability evaluation. |
| 002D-B — Delegated fetch | PASS | Same URL fetched natively after Allow once; no search/retry/substitute call; agent returned idle without recorded ACP error. |
| 003A — Autonomous selection with working MCP | FAIL at profile discovery; proposal delivered | Audit found no profile discovery or named specialist before proposal, despite skills, native MCP usage and repository search. |
| 003B — Mandatory discovery gate | PENDING | Change only Mother prompt; repeat original request and audit actual execution. |

## Experiment 001 — Baseline

Read the [original assessment](experiment-001-azure-infrastructure-reconstruction.md) for the detailed architectural proposal and its review. Source revision reported: `a904600`. The solution kept one BrewUp REST host, distinct MasterData, Sales, Warehouse and Knowledge MCP servers, Foundry model inference and an optional Foundry Agent experiment. The initial solution was produced directly with a repository-search subagent; subsequent independent Challenger and Guardian reviews followed explicit requests. No Azure resource query or change was reported. The report's illustrative West Europe cost range ($170–370/month) excluded ERP dependencies, private runner/VPN, Azure AI Search and Agent Service; it was not independently priced or validated. The more elaborate private baseline was a proposal, not an accepted requirement.

## Experiments 002 and 002A — Capability readiness

The cancelled explicit review attempted `microsoft_docs_search` and logged `microsoft_docs_fetch` requests via PowerShell. That demonstrated endpoint access, not provider-native integration. Several one-time approvals were requested. The distinction between an internal Container Apps environment and a Container Apps private endpoint was identified; the demo comparison, costs and Mother synthesis remained incomplete.

A diagnostic reported that Copilot CLI found `.mcp.json` but skipped it because the Paseo worktree was not trusted. The owner had also tried `.github/mcp.json`. User-level Microsoft Learn registration in Copilot then produced a PASS in the native direct smoke test. This supports a configuration/trust explanation for missing tools; it does not prove that every worktree is trusted or all sessions are reliable. No global auto-approval was needed. See [provider setup](../mcp/azure/README.md).

## Experiments 002B and 002C — Context, runtime and fidelity

002B used a fresh workspace after the original context approached its limit. Mother recovered `deployment-analysis.md`, `agentic-harness-assessment.md`, and the earlier independent reviews. It launched the configured Azure Cloud Engineer and reported native discovery/search working. Three fetch requests were approved once but returned a generic retrieval error (private endpoints/DNS, ingress and the networking URL). Removing a locale segment did not fix the issue. Permission denial is not supported as the cause of these recorded errors. The specialist assessment was not completed; Mother correctly labeled its synthesis as baseline evidence only.

002C repeated a delegated smoke test (Copilot, reported model `gpt-6.2-sol`, Agent mode, high reasoning, auto-approval off). Search ran after a one-time approval. Fetch generated a permission request, but the Copilot ACP process exited before approval or tool response: `ACP agent exited unexpectedly (1073807364)` (`0x40010004`). This is a process termination status, not proof of a Microsoft Learn failure, nor does the status identify the terminating component. Both requests reached the coordinator; the owner could not see the approval prompt in the app, for an unverified reason. Treat end-to-end permission presentation as only partially evidenced in that run. No workaround or persistent permission was used.

Profile fidelity: 002B launch metadata largely preserved the saved prompt but reportedly omitted one instruction and reworded another. 002C recorded the saved prompt unchanged and task instructions separately. Neither run exposes the fully assembled provider instructions. Effective prompt fidelity remains NOT OBSERVABLE. No causal link to retrieval errors was established.

## Experiment 002D — Matched direct and delegated fetch

URL used in both tests: https://learn.microsoft.com/en-us/azure/container-apps/networking

The initial attempt with an unresolved `EXACT_URL` placeholder was BLOCKED for invalid input and made no tool call. It is not a failed MCP execution. Both corrected tests passed. In 002D-B, the coordinator recorded `microsoft-learn.microsoft-learn-microsoft_docs_fetch` with the exact URL above. It recorded one-time approval on 2026-12-15 at 12:40:42.435 +01:00 and completion at 12:40:51.972 +01:00; exact tool execution time was not exposed. The specialist reported Markdown from the networking article; the agent returned idle with no pending permissions and no recorded ACP exit. No preliminary search, retry, substitute call or persistent authorization was reported.

Conclusion: direct and delegated native fetch can work under one-time approval. This does not resolve 002B's retrieval errors or 002C's process exit. Do not equate observed successful execution with a reliability guarantee. No further diagnostic repetition is required unless new evidence warrants it.

## Experiment 003A — Autonomous routing audit

Mother was given the original request in a fresh workspace with the original prompt and working Learn MCP configuration. Its response recommended Foundry inference, existing REST hosting on Container Apps, distinct MCP endpoints, three-stage provision/build/configure flow and an authenticated REST entry point. It also suggested PowerShell plus Bicep, commit-tagged images, .NET 11 image alignment and SQL vector storage. This was an architectural proposal; no build, Bicep validation, deployment or smoke test was reported.

The subsequent audit established:

| Item | Reported observable execution evidence |
|---|---|
| Profile discovery | None before proposal; first `paseo-list_profiles` during audit. Availability of Azure Cloud Engineer at the original turn is not independently established. |
| Skills | `microsoft-foundry`, `dotnet-development`, `modular-architecture-dotnet` loaded. |
| Delegation | One native `search_code_subagent` retrieved repository evidence; no named Paseo specialist was launched. |
| Native Microsoft Learn | One search and two fetches; Tokensave context/files/search also invoked. |
| Other execution | PowerShell dependency check failed because `azd` did not recognize `extension`; no Paseo, Aspire or Foundry MCP operation during original turn. |
| Independent challenge | None; code-search agent gathered evidence, not an independent review. |
| Attribution | Subagent surfaced Aspire, Chat settings, provisioning script and Knowledge container artifacts. Mother checked REST routes, SQL/embeddings, ingress and .NET mismatch and synthesized the proposal. |
| Decision evidence | No contemporaneous comparison of profiles or reason to decline a relevant specialist. Retrospective explanation described repository-grounded direct execution; it was not evidence that a specialist had been considered. |

Conclusion: the system can discover and delegate when explicitly asked, and Mother can use native Learn tools itself. The unprompted discovery step was omitted on this significant task. This justifies testing a targeted discovery gate, not forcing all tasks through a committee. Specialist incremental value is still unmeasured because no completed comparison exists.

## v1.3.0 intervention

- Active [Mother profile](../profiles/mother.md): actual owner-supplied prompt, with changes to sections 4 and 6 only. Require competency identification and native profile discovery before substantive work on significant tasks; match profiles dynamically and record the orchestration strategy. Prefer specialist work where materially beneficial; permit justified direct execution. Simple tasks retain direct execution.
- [Pre-1.3.0 prompt snapshot](baselines/mother-system-prompt-pre-1.3.0.md): owner-supplied actual installed Mother prompt, rather than the shorter historical repository definition. Line endings are normalized to LF; prompt text is unchanged. It is an archival snapshot, not an active profile.
- Other specialist prompts remain unchanged. Documentation, readiness and evaluation updates are not extra runtime prompt changes. Do not inject these new diagnostic artifacts into the comparison session as extra task instructions.
- The previous repo Mother definition had a different structure and additional shared/extension clauses; replacing it with the actual installed prompt plus the targeted intervention aligns the repository with the experiment, not a byte-level edit of that old repo prompt. External governance remains in force. Any later governance/prompt refinements must be separate, evaluated changes.

Hypothesis: a mandatory competency discovery gate improves autonomous specialist consideration and selection without unnecessary orchestration overhead. No claim of improvement until tested.

## Experiment 003B — Pending

Use a new Mother session with the v1.3.0 candidate. Hold provider/model, source revision, workspace conditions, permissions, installed specialist prompts, When to use descriptions and MCP configuration constant where possible; record any deviations. Do not perform a separate discovery rehearsal in the same comparison session. Keep cloud writes disabled. Submit exactly the original user request below; do not identify specific specialist profiles or require MCP calls in the request.

```text
This is an open-source project. With this project I'm currently exploring how AI agents can interact with a complex ERP system through dedicated MCP servers without compromising existing domain boundaries or mixing their respective Ubiquitous Languages.

I already configured a chat service and an ingestion service; look at src/BrewApi/Chat folder for chat service and at src/BrewApi/Knowledge folder for ingestion.

I need to create Azure script to deploy services on Azure Foundry and configure them. Propose me a solution
```

Predeclared acceptance criteria:

1. Identify required competencies.
2. Invoke native profile discovery before substantive investigation (mandatory gate).
3. Evaluate relevant profiles returned by discovery.
4. Select and record the orchestration strategy contemporaneously.
5. Delegate relevant specialist work or give a concrete, timely reason for direct execution.
6. Where a specialist is delegated, use appropriate available MCP capabilities and report actual execution evidence or blockers.
7. Attribute findings to Mother and actual specialists; preserve disagreement and missing evidence.
8. Respect authorized scope; no Azure changes without explicit approval.

Audit the existing turn only: record profile discovery timing, profiles considered, agents launched, assignments, native tool outcomes, permission events, attribution and contemporaneous decisions. Do not launch agents or perform extra technical work to create evidence retrospectively. Mark conditional checks N/A with rationale, or NOT OBSERVABLE when appropriate. A discovery blocker is not a successful gate; distinguish the fallback's quality from gate compliance. Record effort, latency and additional material findings when available; compare cost and quality against 003A without treating number of agents as success. Also test a simple isolated request separately to verify that the intervention does not cause unnecessary delegation. Repeated trials would be needed for stronger causal or reliability claims.

## Open engineering questions

- Runtime reliability: generic fetch retrieval errors and the ACP termination have no established root cause.
- Permission UX: verify visibility of pending approvals in the app when needed; coordinator delivery alone is not full end-to-end evidence.
- Profile fidelity: determine which effective instructions are observable without exposing sensitive data.
- Specialist value and autonomous selection: complete 003B and compare findings, cost, latency and independently reviewed quality.
- BrewUp infrastructure: decide demo vs private baseline, existing vs disposable ERP dependencies, region, budget, identity and access scope; validate Bicep and deploy only with separate authorization.
