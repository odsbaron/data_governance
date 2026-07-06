# Data Governance OSS Project Map

Use this reference when selecting open-source projects, comparing architectures, or mapping a data governance design to implementation components.

## Local Source

The original workshop workspace contains cloned repositories and analysis notes:

- Repositories: `/Users/dsou/Documents/test_idea/workshop/data-governance/projects`
- Analysis: `/Users/dsou/Documents/test_idea/workshop/data-governance/analysis`
- Archive: `/Users/dsou/Documents/test_idea/workshop/data-governance.zip`

## Project Inventory

| Project | Folder | Primary role |
| --- | --- | --- |
| OpenMetadata | `OpenMetadata` | Full metadata, context, governance, quality, lineage, contract, and AI context platform |
| DataHub | `datahub` | Schema-first metadata graph, stream metadata events, discovery, governance, observability |
| Apache Atlas | `atlas` | Classic Hadoop-era metadata governance, taxonomy, lineage, classification |
| Apache Ranger | `ranger` | Centralized authorization, policy management, audit, ecosystem plugins |
| OpenLineage | `OpenLineage` | Open standard for lineage events and facets |
| Marquez | `marquez` | OpenLineage metadata service and visualization |
| ODD Platform | `odd-platform` | Data discovery and observability platform |
| Great Expectations | `great_expectations` | Expectations-based data tests and validation |
| Soda Core | `soda-core` | Data quality and data contract verification engine |
| Deequ | `deequ` | Spark-scale data unit tests, profiling, and anomaly detection |
| Data Contract CLI | `datacontract-cli` | Open Data Contract Standard tooling, lint, test, export/import |
| Unity Catalog | `unitycatalog` | Open multimodal catalog for data and AI assets |
| Apache Gravitino | `gravitino` | Federated metadata lake and multi-engine catalog |
| Project Nessie | `nessie` | Transactional data lake catalog with Git-like semantics |
| lakeFS | `lakeFS` | Object-storage data versioning, branches, rollback, write-audit-publish |
| Presidio | `presidio` | PII detection, masking, anonymization, redaction |
| OPA | `opa` | Policy as code and externalized authorization decisions |

## Capability Mapping

| Capability | Primary projects | Supporting projects |
| --- | --- | --- |
| Metadata control plane | OpenMetadata, DataHub | Atlas, ODD Platform |
| Business glossary and ownership | OpenMetadata, DataHub | Atlas |
| Data quality | Great Expectations, Soda Core, Deequ | OpenMetadata, DataHub |
| Data contracts | Data Contract CLI, Soda Core | OpenMetadata |
| Lineage | OpenLineage, Marquez | OpenMetadata, DataHub, Gravitino |
| Authorization | Ranger, OPA | OpenMetadata, DataHub |
| Privacy | Presidio | Ranger, OPA, OpenMetadata, DataHub |
| Audit | Ranger, DataHub, OpenMetadata | OPA |
| Lakehouse catalog | Unity Catalog, Gravitino | Nessie |
| Versioning/release/rollback | lakeFS, Nessie | Unity Catalog, Gravitino |

## Recommended Study Order

1. Read OpenMetadata and DataHub for full platform architecture.
2. Read OpenLineage and Marquez for lineage event modeling.
3. Compare Great Expectations, Soda Core, Deequ, and Data Contract CLI for quality and contracts.
4. Compare Ranger, OPA, and Presidio for authorization, privacy, and audit.
5. Compare Unity Catalog, Gravitino, Nessie, and lakeFS for lakehouse catalog and data release governance.

## Selection Guidance

### When the user needs a full governance platform

Start with OpenMetadata or DataHub.

- Prefer OpenMetadata when the design emphasizes data products, governance workflows, quality incidents, contracts, business semantics, and AI context.
- Prefer DataHub when the design emphasizes metadata graph, event-driven metadata changes, large organizational scale, and federated ownership.

### When the user needs lineage

Start with OpenLineage as the event standard.

- Use Marquez as a reference implementation and visualization service.
- Use platform-native lineage in OpenMetadata or DataHub when a full catalog is already selected.

### When the user needs quality and contracts

Split the problem:

- Use Great Expectations for expressive data tests and validation docs.
- Use Soda Core for YAML-based quality and contract verification.
- Use Deequ for Spark-scale checks and profiling.
- Use Data Contract CLI for Open Data Contract Standard, contract linting, CI/CD, and export/import.

### When the user needs permissions, privacy, and audit

Use multiple layers:

- Ranger for data-platform enforcement and audit in Hadoop/lake ecosystems.
- OPA for policy-as-code and service/API decision points.
- Presidio for PII detection and anonymization.
- Feed classifications and tags into OpenMetadata/DataHub to connect policy to metadata context.

### When the user needs lakehouse governance

Separate catalog from versioning:

- Unity Catalog or Gravitino for multi-engine catalog and governance APIs.
- Nessie for transactional catalog branching.
- lakeFS for object-storage data versioning and write-audit-publish workflows.

## Anti-Patterns

- Do not propose a catalog-only design as complete governance.
- Do not propose lineage without impact-analysis use cases.
- Do not propose permissions without sensitive classification and audit.
- Do not propose contracts that are not executable in CI/CD or orchestration.
- Do not propose all projects at once; choose a minimal coherent stack.
