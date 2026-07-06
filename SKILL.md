---
name: data-governance-review
description: Review, design, and improve data governance projects. Use when the user asks Codex to analyze a data governance architecture, evaluate whether a design covers data quality, data contracts, lineage, permissions, privacy, audit, metadata catalogs, lakehouse governance, or map an implementation to open-source projects such as OpenMetadata, DataHub, OpenLineage, Marquez, Ranger, OPA, Presidio, Soda, Great Expectations, Deequ, Data Contract CLI, Unity Catalog, Gravitino, Nessie, or lakeFS.
---

# Data Governance Review

Use this skill to turn a data governance idea, project design, architecture diagram, or module list into an actionable review.

## Workflow

1. Identify the user's scope.
   - If they ask for a full governance architecture, read `references/implementation-principles.md`.
   - If they focus on quality, contracts, lineage, permissions, privacy, or audit, read `references/six-capability-assessment.md`.
   - If they ask for open-source project selection or comparison, read `references/project-map.md`.

2. Normalize the design into these layers:
   - Business objective and governed data domains.
   - Data asset ownership and stewardship.
   - Metadata/catalog control plane.
   - Data quality and contract gates.
   - Lineage and impact analysis.
   - Permission, privacy, and audit controls.
   - Lakehouse catalog, versioning, release, and rollback.
   - Governance workflow and operating metrics.

3. Score maturity for each relevant capability:
   - `0`: no design or only verbal agreement.
   - `1`: documented or locally implemented, but not automatically enforced.
   - `2`: platformized, automatically executed, and recorded.
   - `3`: connected to owners, workflows, alerts, audit, and release gates.

4. Produce findings in this order:
   - Current coverage.
   - Critical gaps and risks.
   - Recommended target architecture.
   - MVP scope.
   - 30/60/90 day rollout.
   - Open-source project mapping.
   - Specific next actions.

## Review Heuristics

- Treat governance as an operating system, not a static catalog.
- Prefer a narrow business-critical loop over broad platform coverage.
- Require an owner for every critical data asset.
- Ensure quality failures, contract changes, and access decisions produce auditable events.
- Connect privacy classification to permissions and audit.
- Connect lineage to impact analysis, not only visualization.
- Put executable checks in CI/CD, orchestration, or release gates.
- Avoid proposing every project at once; map each tool to a clear capability boundary.

## Common Output Templates

### Capability Review

```text
Overall conclusion:
Current design covers ______, but has material gaps in ______.

Capability scores:
- Data quality: _/3
- Data contracts: _/3
- Lineage: _/3
- Permissions: _/3
- Privacy: _/3
- Audit: _/3

Critical risks:
1. ______
2. ______
3. ______

Recommended next steps:
1. ______
2. ______
3. ______
```

### Tool Mapping

```text
Metadata/catalog:
- Recommended: ______
- Why: ______

Quality/contracts:
- Recommended: ______
- Why: ______

Lineage:
- Recommended: ______
- Why: ______

Permissions/privacy/audit:
- Recommended: ______
- Why: ______
```

## Bundled References

- `references/project-map.md`: local project inventory, capability mapping, and study order.
- `references/implementation-principles.md`: full data governance landing principles, anti-patterns, and 30/60/90 day plan.
- `references/six-capability-assessment.md`: focused framework for quality, contracts, lineage, permissions, privacy, and audit.

## Local Source Artifacts

When working in the original workshop workspace, the source material is under:

- `/Users/dsou/Documents/test_idea/workshop/data-governance/projects`
- `/Users/dsou/Documents/test_idea/workshop/data-governance/analysis`
- `/Users/dsou/Documents/test_idea/workshop/data-governance.zip`
