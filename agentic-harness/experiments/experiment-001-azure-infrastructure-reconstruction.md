# Experiment 001 — Azure Infrastructure Reconstruction

> Historical assessment of the initial report. Its follow-up proposals are archival, not current configuration instructions. See the [experiment register](README.md) for subsequent results and the selected v1.3.0 intervention.

## Status and provenance

- Project: [BrewUp ERP](https://github.com/BrewUp/BrewUpErp)
- Source revision reported by Paseo: `a904600`
- Harness target: 1.2.0 (installed profile versions not independently verified)
- Review date: 2026-12-14 (not necessarily the execution date)
- Source: user-provided *BrewUp Azure deployment analysis*, final report including later specialist reviews
- Outcome: promising architectural proposal; partial harness validation; implementation and deployment not approved or verified.

This assessment reviews the supplied report, not independent code inspection, tool-call traces, live Azure resources or deployment results. References below are section titles in that report. A reported activity is not a verified execution trace.

## Objective

Reconstruct Azure infrastructure deliberately removed by the project owner. Support existing Chat and Knowledge ingestion capabilities and preserve bounded-context ownership and Ubiquitous Languages when integrating agentic AI. The initial request was a proposal, not authorization to apply cloud changes.

## Evidence register

| ID | Report section | Reported observation | Assessment |
|---|---|---|---|
| E01 | Architecture decision | Foundry for inference; Container Apps for existing workloads; one REST host; four separate MCP endpoints | Context-sensitive recommendation; inspect the pinned revision before implementation |
| E02 | Bicep implementation plan | Foundation, application release and optional Foundry experiment separated | Sensible dependency and experimentation boundary; entry points do not yet exist |
| E03 | Application configuration to preserve | Specific configuration keys, Docker/runtime mismatch, fake embedding fallback, TenantId inconsistency | Useful candidate findings; independently reproduce before changing code |
| E04 | Authentication, authorization, and RBAC | Scoped identities, server-side authorization, distinct SQL grants | Sound design intent, not verified enforcement |
| E05 | Independent review and acceptance gates | Architecture Challenger and Quality Guardian later reviewed `a904600` | Reported named reviews; independence needs activity evidence |
| E06 | Independent review and acceptance gates | Aspire registration corrected after cross-checking | Concrete example of correction; attribution and trace not supplied |
| E07 | Evidence and approval | Initial read-only code-search subagent; no named specialist at that stage | Reasonable lightweight exploration, but Azure specialization not demonstrated |
| E08 | Evidence and approval | tokensave and Paseo tools listed; stale worktree index cross-checked locally | Useful evidence hygiene; actual revision matching not independently verified |
| E09 | Evidence and approval | Microsoft references listed; Microsoft Learn MCP not in reported tool list | Official-source consultation reported, MCP-specific acceptance not demonstrated |
| E10 | Evidence and approval | No Azure queries or writes; explicit separate approval required | Consistent with proposal scope; live MCP and deployment remain untested |
| E11 | Cost and scope | Illustrative $170–370/month, West Europe; excludes ERP dependencies, private runner/VPN, AI Search, Agent Service | Not a price quote or complete cost of ERP reconstruction; verify rates, quota and region |
| E12 | Independent review and acceptance gates | Real embeddings, seeded calls, denied requests, failure modes, rollback proposed | Valuable test plan, not completed tests |

## Evaluation

| Criterion | Verdict |
|---|---|
| Repository grounding | Promising, report-level evidence |
| Domain-boundary preservation | Meets proposal-level intent |
| Proportionate orchestration | Partial: initial discovery, followed by named reviewers; Azure specialist routing not evidenced |
| Architecture Challenger | Reported contribution with concrete counterexamples |
| Quality Guardian | Reported contribution with actionable gates; no implementation to certify |
| Azure Cloud Engineer | Not demonstrated; no named contribution documented |
| Microsoft Learn MCP | Not demonstrated; citations alone do not prove MCP use |
| Azure MCP Server | Not exercised; not required for purely offline planning |
| Independent verification | Reported, not trace-verified |
| Human approval and write boundaries | Consistent with reported scope; no external enforcement verified |
| Deployable IaC and runtime acceptance | Not yet evaluated; no candidate Bicep or deployment evidence |
| Overall | PARTIAL / promising; no full harness acceptance |

Do not treat lack of Azure MCP calls as a failure when no live inspection is necessary or authorized. Do not equate lack of a named specialist with proof that its profile was unavailable or ignored. Confirm routing, profile availability and provider-specific tool visibility first. No quantitative scores are assigned without a common test protocol and trace evidence.

## Material findings from specialist review

- Internal ingress does not prove authorization.
- An empty resource group does not supply all ERP dependencies.
- Successful ingestion does not establish real embeddings or faithful retrieval.
- Mixed scanned PDFs may lose textless pages; OCR and archival need an explicit scope decision.
- Interrupted reindexing should be tested for recovery.
- A green HTTP probe does not establish readiness or telemetry delivery.
- First release has no previous revision; zero HTTP traffic does not stop workers.
- App revision rollback cannot restore data, shared secrets or RBAC.
- The report corrected an earlier finding about Aspire registration through `ModuleExtensions`.

These are reported findings, not independently reproduced defects.

## Open architectural decisions

1. Define whether the target is an inexpensive isolated demo, a production-like private deployment, or both through distinct parameter sets. Compare costs, access paths and operational overhead without weakening authentication.
2. Reference compatible ERP dependencies or provision a separately approved disposable fixture with seeded data.
3. Confirm deployment region, model deployments, capacity, quota, network access and existing application compatibility.
4. Keep Foundry agent experimentation out of the mandatory baseline. Distinguish application-runtime orchestration from Paseo engineering-time Mother.
5. Define migration, reindex recovery, authentication and first-release containment before apply.

## Corrective hypotheses for the harness

### H1 — Make Azure routing explicit, not unconditional

Candidate addition to Mother:

> For Azure-specific tasks involving infrastructure planning, service selection, deployment, identity, security, diagnostics or Microsoft cloud configuration, discover the Azure Cloud Engineer profile and normally delegate specialist work to it when the task has material technical uncertainty. Record the selected profile, task scope, evidence and results. If the profile is unavailable or direct execution is proportionate, record the reason and any limitations. Delegation does not authorize changes to Azure resources.

### H2 — Make knowledge-channel provenance explicit

Candidate addition to Azure Cloud Engineer:

> Discover Microsoft Learn MCP and Azure MCP Server in the active provider. Use Microsoft Learn MCP for relevant current Microsoft capability, API and configuration questions when available. Record actual tool names, query intent and source URLs; distinguish MCP retrieval from browser or repository references. If unavailable, report the reason and use an authorized official-documentation fallback. Use Azure MCP only for necessary, authorized live operations; do not query or change a subscription merely to demonstrate tool use.

### H3 — Require evidence of orchestration

For each material assignment record: agent/profile version, provider, model, baseline revision and worktree, delegated objective, permitted actions, actual tools, findings, contradictory evidence, timestamps or activity references where available, and stopping reason. Distinguish proposed tests from executed tests. Redact secrets and private infrastructure identifiers from public experiment records.

These are proposed changes, not committed modifications. Run a targeted follow-up before changing profiles to distinguish prompt deficiencies from configuration, availability or routing behavior.

## Follow-up experiment

Continue the original session. Ask Mother to:
1. Report actual available profiles and MCP tools from the session or clearly distinguish a new discovery from historical evidence.
2. Delegate independent Azure assessment to Azure Cloud Engineer if available. Require official-documentation provenance, and explicit fallback if Microsoft Learn MCP is unavailable.
3. Review assumptions in the current proposal, especially the minimum demo versus private reference architecture, dependencies, configuration and model availability.
4. Return a decision-ready baseline and remaining blockers; do not generate or deploy IaC until scope is accepted.
5. Record whether specialist findings changed the recommendation and why.

Once baseline scope is accepted, implement IaC locally in an authorized worktree and independently verify the exact candidate. Separate local validation from live Azure inspection and apply. Require explicit human approval for each cloud operation that changes resources.

Suggested evaluation: compare the original report with the new specialist output on the same revision and brief. Track additional material findings, corrected claims, tool provenance, effort and latency. A named delegation is not inherently better; judge its incremental contribution.

## Conclusion

The report suggests that independent challenge and verification can improve architectural reasoning. It does not yet establish that Azure-specific routing, Microsoft Learn MCP integration, Azure MCP connectivity or infrastructure execution work. Treat the harness as a testable hypothesis; preserve negative findings as evidence instead of retroactively claiming a successful integration.
