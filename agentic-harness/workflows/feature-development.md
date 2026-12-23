# Controlled feature development

1. Mother discovers profiles, project constraints, baseline and authorized scope. Read-only until implementation authorized.
2. If knowledge is fragmented or a workshop artifact requires review, optionally involve EventStorming Expert for scoped discovery before DDD Expert; see [EventStorming discovery](eventstorming-discovery.md). DDD Expert clarifies business rules and acceptance scenarios when needed; Architect assesses boundary/contract implications when material. Escalate unresolved decisions to human. Committee is optional, not mandatory for routine changes.
3. Mother hands accepted specification, relevant skills and bounded write scope to Developer in isolated worktree. Muflone skill activates only where relevant.
4. Developer implements and reports exact candidate, diff and actual tests.
5. Quality Guardian independently verifies that candidate, runs authorized tests and returns gate matrix and PASS/FAIL/BLOCKED. Missing mandatory evidence blocks acceptance.
6. Mother routes failures to Developer for bounded correction (default two iterations unless otherwise authorized), then re-verifies exact new revision. If still blocked, escalate. No automatic merging or production deployment.
7. Mother presents evidence, residual risks and candidate for human approval.

## BrewUp ERP experiment
Select a small existing behavior in a real checked-out bounded context. First establish actual rules, package versions and baseline tests. Ask the human to approve one focused change and acceptance scenarios. Do not invent a feature or modify code during readiness. Use Muflone only if confirmed in that context. Record both positive and negative domain tests; run transport/persistence tests if impacted. Keep production credentials and infrastructure out of the experiment.
