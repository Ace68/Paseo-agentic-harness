# Paseo — two draft specialist extensions

Prepared 2026-12-23 against Ace68/Paseo-agentic-harness main at
`59ba03faaf20b771ea47cabcfd8ffa794bbc23e3`.

## Apply the proposal

The archive contains a Git patch and a snapshot of the 17 changed files under
`files/`. Choose one method, not both. Prefer the patch, because it checks
the existing versions rather than overwriting local edits. From your clean
Paseo-agentic-harness clone:

```bash
git status --short
git rev-parse HEAD
git apply --check /path/to/paseo-two-specialists.patch
git apply /path/to/paseo-two-specialists.patch
git status --short
git diff --check
```

If the baseline changed or the check fails, review the conflicts manually.
Do not reset or discard your own changes. Review all new files as well as
the diff before committing. No remote branch or existing profile has been
modified by this proposal.

## Register the new profiles in Paseo

Open Agent profiles in your installed version. Create two new profiles:

- **EventStorming Expert** — copy the content of "When to use" and everything
  below "System prompt" from
  `agentic-harness/profiles/eventstorming-expert.md`.
- **Container Platform Engineer** — do the same from
  `agentic-harness/profiles/container-platform-engineer.md`.

Leave Mother and the eight original profiles unchanged. Use your existing
provider/model and approval conventions; verify actual read-only limitations.
Register or pass the two custom skill paths using the provider's supported
method. Pass the real accessible harness path to delegated tasks.
For EventStorming, make a licensed copy of Brandolini's reference available
to the agent if permitted; the PDF is intentionally absent from this package
and must not be added to a public repository. No container MCP or credentials
are required for the initial documentation/repository-only trial.

## Suggested acceptance runs (separate sessions)

First use each profile directly and record the actual output, source access,
tools, permissions and timing. Then launch separate Mother sessions to verify
native profile discovery and competency-driven routing. Keep all other
variables stable where practical. The following prompts are suggested for
Mother after operational readiness.

### BrewUp ERP — EventStorming

> Assess how to prepare a Process Modeling EventStorming session for a
> prioritized BrewUp ERP flow. Use the actual repo and authorized domain
> artifacts; if the participants are absent, produce a provisional
> preparation artifact rather than claiming a workshop. Discover available
> profiles before substantive work, record your competency selection, and
> delegate to EventStorming Expert when appropriate, then DDD Expert to
> examine candidate boundaries and scenarios. Preserve conflicting
> perspectives, hotspots and questions requiring human validation.
> Read-only; no implementation, architecture approval or invented stakeholder
> answers. Assess against the relevant evaluation.

### NuMes — Container Platform

> Prepare an on-premises container deployment proposal for the actual NuMes
> workspace. Discover native profiles, select competencies and record your
> reasons. Use Container Platform Engineer for the platform assessment,
> Software Architect for consequential trade-offs and Quality Guardian
> for independent review, as appropriate within the approved budget.
> Compare single-host Compose against more complex orchestration only
> where warranted by actual availability, scale or operational constraints.
> Preserve existing bounded contexts, device-type services and common
> data conversion. Account for offline constraints, device/plant-network
> isolation, data durability, rollback, health and observability.
> Do not assume specific infrastructure dependencies. Repository and public
> documentation only; no live plant or daemon/cluster access, image builds,
> pulls, file changes or deployments. Present evidence and a validation plan
> against the relevant evaluation.

These are proposed tests, not observed results. A PASS requires real evidence.
Do not revise historical experiment results or claim the expanded harness is
validated before running them.

## Verification performed on this package

All ten locally staged baseline files matched GitHub blob hashes; all new
relative links resolved against the repository tree plus extension files.
Profile sections and skill frontmatter were checked. The patch passes
`git apply --check` and applies cleanly to a local reconstruction of the
unchanged affected baseline files. Existing profiles are not in the diff.
Paseo registration, agent behavior and real runtime permissions have not yet
been tested. A pre-existing broken link to staged-orchestration.md in the
root README was left unchanged (unrelated to this extension).
