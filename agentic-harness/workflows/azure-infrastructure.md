# Azure infrastructure workflow

Default: ASSESS. No cloud writes, secret retrieval or deployments. Apply the Constitution, Rulebook and quality gates. The workflow is descriptive, not an enforcement mechanism.

```mermaid
flowchart TD
 H[Human: scope and objective] --> M[Mother]
 M --> E[Azure Cloud Engineer: ASSESS]
 E --> P[PLAN: IaC, risks, costs, rollback]
 P --> Q[Quality Guardian: independent review]
 Q -->|FAIL or BLOCKED| M
 Q -->|PASS| G{Human approves exact plan?}
 G -->|No| M
 G -->|Yes| X[APPLY: isolated write identity]
 X --> V[VERIFY: independent read-only checks]
 V --> S[Mother: evidence and open decisions]
 S --> H
```

1. **Discover and scope.** Mother confirms the real profile, MCP tools, provider, identity, tenant, subscription, environment, resource group, allowed actions, budget and stopping conditions. For documentation-only tasks no Azure access is required. If live scope is missing, stay at documentation-only assessment.
2. **ASSESS.** Azure Cloud Engineer uses Microsoft Learn MCP for current official capabilities and Azure MCP Server for authorized, narrow, non-sensitive resource metadata. Verify installed tool schemas and permissions. Record observed state, official URLs, region, SKU, dependencies and unknowns. Never retrieve secrets by default.
3. **PLAN.** Produce alternatives, proposed IaC diff using existing Bicep/Terraform conventions, cost assumptions, security/reliability considerations, validation and rollback. Use safe validation/what-if/plan only when authorized; account for state and lock effects. Obtain separate workspace write authorization for files. Involve Software Architect for decisions, DDD Expert for domain semantics, Residuality Theory Expert for material stressors, Architecture Challenger for falsification, and Developer for application changes, as needed within the concurrency budget.
4. **Review and approval.** Quality Guardian independently reviews the exact candidate and evidence against the Azure gates. FAIL or BLOCKED prevents acceptance. Human approval must cover exact plan/revision, target, operations, cost implications and material side effects. Mother may relay explicit approval but may not create it. If no approval, stop after PLAN.
5. **APPLY (optional).** Use separately authorized and isolated execution with scoped write identity, preferably a reviewed IaC pipeline. The default read-only MCP session cannot apply. Never bypass it through CLI or another agent. Stop on drift, changed scope, new costs or unexpected results; seek renewed approval. Destructive or sensitive changes require separate approval and recovery plan.
6. **VERIFY.** Re-read actual state using an independent read-only session; check health, identity, networking, messaging, observability and relevant acceptance tests. Quality Guardian records PASS/FAIL/BLOCKED, evidence, candidate and deployed revision where available. Mother reports actual versus proposed work and residual risks. No automatic merge or further deployment.

## BrewUp ERP pilot

Open the [BrewUp ERP](https://github.com/BrewUp/BrewUpErp) workspace. Ask Mother to assess a development deployment using Container Apps, Service Bus, Key Vault and managed identities, without assuming these are current dependencies. Inspect repository evidence first, use Microsoft Learn MCP, propose IaC, costs, failure scenarios and rollback. Use Azure MCP only for explicitly confirmed read-only scope. No file or cloud writes, no deployment. Quality Guardian evaluates the proposal. This is a proposed experiment, not a completed assessment.
