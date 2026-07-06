# Data Governance Review Skill

`data-governance-review` is a Codex skill for reviewing, designing, and improving data governance projects.

It helps analyze whether a data governance design covers:

- Data quality
- Data contracts
- Data lineage
- Permissions and access control
- Privacy protection
- Audit trails
- Metadata/catalog control plane
- Lakehouse catalog, versioning, release, and rollback

## When To Use

Use this skill when you want Codex to:

- Review a data governance architecture or project design.
- Evaluate whether a design covers quality, contracts, lineage, permissions, privacy, and audit.
- Compare governance platforms such as OpenMetadata and DataHub.
- Map governance requirements to open-source projects.
- Build an MVP or 30/60/90 day rollout plan for data governance.

Example prompt:

```text
Use $data-governance-review to review my data governance design across quality, contracts, lineage, security, privacy, and audit.
```

## Structure

```text
data-governance-review/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── implementation-principles.md
    ├── project-map.md
    └── six-capability-assessment.md
```

## References

- `references/project-map.md`  
  Maps 17 open-source projects to data governance capabilities.

- `references/implementation-principles.md`  
  Contains full landing principles, anti-patterns, project mapping, and a 30/60/90 day plan.

- `references/six-capability-assessment.md`  
  Provides a focused assessment framework for data quality, contracts, lineage, permissions, privacy, and audit.

## Covered OSS Projects

The project map includes:

- OpenMetadata
- DataHub
- Apache Atlas
- Apache Ranger
- OpenLineage
- Marquez
- ODD Platform
- Great Expectations
- Soda Core
- Deequ
- Data Contract CLI
- Unity Catalog
- Apache Gravitino
- Project Nessie
- lakeFS
- Presidio
- OPA

## Validation

Validate the skill with:

```bash
python3 /Users/dsou/.codex/skills/.system/skill-creator/scripts/quick_validate.py /Users/dsou/.codex/skills/data-governance-review
```

Expected output:

```text
Skill is valid!
```

## Source Workspace

The original workshop materials are stored locally at:

```text
/Users/dsou/Documents/test_idea/workshop/data-governance
```

The uploaded GitHub repository contains the reusable skill package, not the large cloned source repositories.
