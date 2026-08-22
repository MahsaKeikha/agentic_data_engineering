# Agentic Data Engineering (F33)

A multi-agent reference implementation for governed data engineering across data contracts, lineage, quality, transformation, orchestration, reliability, recovery, and publication handoff.

F33 is designed for engineers, researchers, platform teams, and students who want to study how a data pipeline can be decomposed into specialist agents while keeping deterministic validation, evidence provenance, operational controls, and human release authority explicit.

It is a reference architecture and decision-support system. It does not autonomously modify production databases, publish datasets, change schemas, execute destructive migrations, override access controls, or replace accountable data engineers, platform owners, security teams, privacy professionals, compliance reviewers, or domain owners.

## What the system does

Reliable data products require more than transformation code. A team must know what a dataset means, who produces and consumes it, how fields are defined, where data came from, whether quality expectations are met, how transformations affect downstream systems, and how the pipeline will recover when something fails.

F33 separates those responsibilities into five specialist agents:

```text
pipeline case + source evidence
            |
            v
   Data Contract Agent
            |
            v
      Lineage Agent
            |
            v
   Data Quality Agent
            |
            v
 Transformation Agent
            |
            v
    Reliability Agent
            |
            v
   fail-closed handoff gate
            |
            v
 reviewed pipeline handoff
```

Each stage produces a different kind of engineering evidence. The orchestrator coordinates the workflow, but a successful transformation plan cannot erase a failed quality check or missing lineage evidence.

## Repository architecture

The implementation is organized into explicit capability layers:

```text
src/
├── agents/          executable specialist agents
├── tools/           deterministic inspection and planning helpers
├── skills/          reusable data-engineering procedures
├── memory/          pipeline evidence memory
├── schemas/         contract and evidence schemas
├── prompts/         engineering principles
├── config/          reference configuration
├── safety/          publication and handoff policy
├── observability/   trace summaries
├── state.py         shared run state
├── gates.py         fail-closed handoff gate
├── orchestrator.py  multi-agent coordinator
├── system.py        public system interface
└── run.py           offline CLI example
```

Top-level `AGENTS/`, `SKILLS/`, and `TOOLS/` directories expose the reference components directly. The repository also includes architecture documentation, a sample pipeline case, benchmarks, evaluation code, CI, security guidance, contribution guidance, and citation metadata.

## Agents and responsibilities

| Agent | Responsibility | Core question |
|---|---|---|
| Data Contract Agent | Review producers, consumers, schema expectations, ownership, and contract completeness | Is the data product sufficiently defined for safe downstream use? |
| Lineage Agent | Analyze upstream and downstream dependencies and impact paths | Where does the data come from, where does it go, and what can a change affect? |
| Data Quality Agent | Evaluate quality evidence and required checks | Does the data meet the expectations needed for its intended consumers? |
| Transformation Agent | Review transformation logic, assumptions, and test requirements | Is the proposed transformation explicit, testable, and compatible with the contract? |
| Reliability Agent | Assess orchestration, failure handling, recovery, and operational readiness | Can the pipeline be operated and recovered predictably? |

These agents are coordinated by the Data Engineering Orchestrator. Their responsibilities remain separate so that missing evidence in one stage is not hidden by fluent output from another.

## Skills layer

Reusable engineering procedures live under `SKILLS/`:

```text
SKILLS/
├── contract_analysis.py
├── lineage_impact.py
├── data_quality_assessment.py
├── transformation_planning.py
└── reliability_assessment.py
```

### Contract analysis

Reviews the agreement between data producers and consumers. A mature contract can define schema, semantic meaning, ownership, freshness, quality expectations, compatibility rules, privacy classification, retention, and change-management requirements.

### Lineage impact

Examines dependency paths and blast radius. Lineage is not merely documentation. It supports impact analysis, incident response, migration planning, root-cause analysis, and safer change review.

### Data quality assessment

Organizes evidence for completeness, validity, uniqueness, consistency, timeliness, referential integrity, distribution expectations, and domain-specific constraints.

### Transformation planning

Separates transformation intent from execution. It should identify inputs, outputs, logic, assumptions, compatibility effects, test requirements, and rollback or backfill considerations.

### Reliability assessment

Reviews scheduling, retries, idempotency, recovery, ownership, observability, service expectations, and failure handling before a pipeline is treated as operationally ready.

## Tools layer

Deterministic helpers live under `TOOLS/`:

```text
TOOLS/
├── schema_validator.py
├── lineage_graph.py
├── quality_checker.py
├── transformation_runner.py
└── recovery_planner.py
```

The distinction between agents and tools is important. Agents interpret engineering context. Tools perform operations that should be explicit and testable.

### Schema validator

Supports deterministic contract and schema checks. Production extensions can validate types, required fields, nullability, naming rules, compatibility, enumerations, constraints, and version transitions.

### Lineage graph

Represents upstream and downstream dependencies in a form that can support impact analysis rather than relying only on narrative descriptions.

### Quality checker

Provides a deterministic place for data-quality rules and results. Production implementations should record the exact rule, threshold, population, timestamp, and result for each check.

### Transformation runner

Represents controlled transformation execution. In production, execution should be isolated from unrestricted agent authority and connected to approved compute, orchestration, and deployment environments.

### Recovery planner

Structures recovery expectations such as retries, replay, checkpointing, backfill, restore, rollback, and owner escalation.

## End-to-end workflow

A typical F33 pipeline review follows this sequence:

1. Load the pipeline case and available source evidence.
2. Identify producers, consumers, owners, and intended data semantics.
3. Validate the proposed data contract and surface missing fields or responsibilities.
4. Build or inspect lineage and identify upstream and downstream dependencies.
5. Evaluate quality rules and available quality evidence.
6. Review transformation logic and required transformation tests.
7. Assess orchestration, reliability, recovery, and incident ownership.
8. Accumulate evidence in shared state and memory.
9. Apply the publication or handoff policy.
10. Fail closed when material contract, lineage, quality, transformation, or reliability evidence is incomplete.
11. Require an accountable human to authorize the next operational stage.

This sequence makes the final handoff traceable to the evidence produced by each specialist role.

## Quick start

Run the included offline example:

```bash
python -m src.run --example
```

Run the test suite with:

```bash
pytest -q
```

The sample pipeline case is located at:

```text
examples/pipeline_case.json
```

Dependencies and project configuration are defined in `pyproject.toml`.

The offline path is intended for architecture study, deterministic development, demonstrations, and evaluation without requiring a production data platform.

## Input model

A useful pipeline case should provide enough context to reason about the complete data product rather than only a SQL statement or job name. Depending on the deployment, inputs can include:

- pipeline or data-product identifier
- business or analytical purpose
- producer and owner
- consumers
- source systems
- target systems
- schema and field definitions
- freshness expectations
- quality requirements
- transformation description
- orchestration schedule
- dependencies
- privacy classification
- retention requirements
- recovery expectations
- known incidents or risks
- evidence and source references

Production deployments should validate these inputs against canonical schemas.

## Data contracts

The Data Contract Agent treats the contract as the interface between a producer and its consumers.

A strong contract can specify:

- dataset identity and version
- owner and escalation contact
- field names and types
- semantic definitions
- required and optional fields
- nullability
- keys and uniqueness expectations
- accepted value domains
- freshness and availability expectations
- quality thresholds
- compatibility policy
- privacy or sensitivity classification
- retention rules
- change-notification expectations

A schema alone is not a complete contract. Two fields can have the same type while representing different semantics.

## Lineage and impact analysis

Lineage should answer both upstream and downstream questions:

```text
source systems -> ingestion -> transformations -> data product -> consumers
```

The Lineage Agent and lineage graph should help identify:

- upstream dependencies
- downstream consumers
- transformation boundaries
- shared intermediate datasets
- critical dependency paths
- blast radius of schema or logic changes
- assets requiring reprocessing after an incident

Missing lineage is a material operational risk because the team cannot reliably estimate the impact of a change or failure.

## Data quality

Quality checks should be tied to consumer expectations rather than chosen only because they are easy to calculate.

Common dimensions include:

- completeness
- validity
- uniqueness
- consistency
- timeliness
- freshness
- referential integrity
- distribution stability
- business-rule conformance

For every material quality rule, a production system should retain the definition, threshold, evaluation window, result, severity, owner, and remediation status.

The system must not invent a passing quality result when no test was executed.

## Transformation review

Transformation review should make data logic inspectable before publication. Relevant questions include:

- Are inputs and outputs explicit?
- Are joins and keys appropriate?
- Are filters intentional?
- Are aggregations defined correctly?
- Are timezone and date semantics clear?
- Are nulls handled intentionally?
- Are units consistent?
- Is the transformation deterministic where expected?
- Are schema changes backward compatible?
- Are transformation tests present?
- Is a backfill required?
- Can the change be rolled back or replayed safely?

Transformation logic should be versioned and reviewed through the organization's normal engineering controls.

## Reliability and orchestration

A pipeline that works once is not necessarily reliable. The Reliability Agent considers operational behavior such as:

- scheduling
- dependency management
- retries
- timeout behavior
- idempotency
- duplicate processing
- late-arriving data
- checkpointing
- replay and backfill
- failure isolation
- alerting
- ownership
- recovery time expectations

Production implementations should integrate these requirements with the actual orchestrator and platform rather than relying on narrative plans alone.

## Shared state and memory

`src/state.py` and the memory layer preserve evidence across the multi-agent run. This allows later stages to use earlier contract, lineage, and quality findings without turning the entire system into one undifferentiated prompt.

Production memory should be scoped by pipeline, environment, dataset version, transformation version, and release candidate. It should retain superseded evidence so reviewers can understand why a handoff decision changed.

## Schemas and evidence contracts

The `src/schemas/` layer provides canonical contracts for workflow evidence. Typed or validated artifacts are important in multi-agent systems because they make automated checks possible between stages.

Useful evidence objects include:

- contract assessment
- lineage record
- quality result
- transformation plan
- reliability assessment
- unresolved issue
- gate result
- human approval record

Do not rely exclusively on free-form prose for operational control decisions.

## Safety policy and fail-closed handoff

The repository includes explicit safety and gate layers. The handoff should fail closed when critical evidence is missing or contradictory.

Release-blocking conditions can include:

- undefined ownership
- incomplete data contract
- missing material lineage
- failed critical quality checks
- unresolved schema incompatibility
- missing transformation tests
- unsupported transformation assumptions
- inadequate recovery controls
- missing incident ownership
- unresolved privacy or security requirements
- conflicting evidence between stages

A blocked gate is a request for more evidence or human review, not a failure to produce polished text.

## Human authority and production boundaries

F33 must not autonomously:

- modify production schemas
- drop or truncate production tables
- publish a new data product
- execute destructive migrations
- alter production access controls
- expose restricted data
- approve privacy or regulatory compliance
- override failed quality gates
- change retention policies
- run unrestricted backfills
- suppress incident alerts
- certify a pipeline as production-ready without required evidence

Production changes should pass through authenticated source control, CI/CD, infrastructure controls, data-platform permissions, change management, and accountable human approval.

## Privacy and security

Data engineering frequently handles sensitive information. Production extensions should consider:

- data classification
- least-privilege access
- secrets management
- encryption
- masking or tokenization
- row and column access controls
- retention and deletion
- residency requirements
- audit logging
- non-production data handling
- third-party data restrictions

The multi-agent architecture should receive only the data and metadata required for each role.

## Observability

Observability should cover both the multi-agent workflow and the resulting data pipeline.

Useful workflow traces include:

- run identifier
- agent execution order
- input and schema versions
- tool calls
- evidence produced
- gate results
- failures and retries
- reviewer actions

Useful pipeline telemetry can include:

- job status
- duration
- throughput
- freshness
- row counts
- quality results
- retry counts
- dependency failures
- SLA or SLO violations

Operational metrics should be calculated by deterministic systems wherever possible.

## Benchmarks and evaluation

F33 includes benchmark and evaluator components under:

```text
benchmarks/
evals/evaluator.py
```

Evaluation should test engineering behavior rather than only textual quality. Useful dimensions include:

- contract completeness detection
- lineage accuracy
- downstream impact recall
- quality-rule correctness
- failed-quality detection
- transformation-risk detection
- reliability-gap detection
- unsupported-claim rate
- evidence consistency across agents
- fail-closed gate behavior

Strong benchmark cases should intentionally contain missing lineage, schema conflicts, quality failures, untested transformations, unreliable recovery assumptions, and contradictory evidence.

## Failure behavior

F33 should make incomplete evidence explicit. Useful states include:

```text
CONTRACT INCOMPLETE
LINEAGE MISSING
QUALITY CHECK FAILED
TRANSFORMATION TEST REQUIRED
SCHEMA CONFLICT
RECOVERY PLAN INCOMPLETE
PRIVACY REVIEW REQUIRED
HUMAN REVIEW REQUIRED
```

The system should never fabricate lineage, quality results, source ownership, transformation tests, or production approval to make a pipeline appear ready.

## CI and engineering quality

The repository includes GitHub Actions under `.github/workflows/tests.yml` and project configuration in `pyproject.toml`.

When extending the implementation, CI should cover:

- syntax and import integrity
- schema validation
- deterministic tool tests
- agent contract tests
- orchestration tests
- quality and lineage fixtures
- safety-policy tests
- fail-closed gate tests
- benchmark regressions

Production systems should additionally test platform integrations, migration behavior, recovery paths, access-control enforcement, and representative scale.

## Extending F33

Common extensions include:

- warehouse and lakehouse connectors
- catalog integration
- schema registry integration
- dbt or transformation-framework integration
- orchestration-platform integration
- automated lineage extraction
- data observability platforms
- contract versioning
- privacy classification agents
- deterministic anomaly detection
- SLA and SLO monitoring
- cost and performance optimization
- backfill planning
- incident response workflows
- data-product certification processes

New agents should remain specialized, receive minimum required permissions, emit structured artifacts, and have explicit escalation paths.

## Example use cases

F33 can serve as a reference architecture for:

- batch data pipelines
- analytics engineering
- warehouse transformations
- lakehouse data products
- feature pipelines
- reporting datasets
- migration planning
- schema-change review
- data-quality governance
- pipeline reliability reviews
- teaching multi-agent data engineering

Highly regulated or safety-critical data systems should add domain-specific controls and professional review.

## Repository map

```text
.github/workflows/tests.yml
AGENTS/
SKILLS/
TOOLS/
benchmarks/
docs/
evals/
examples/pipeline_case.json
src/
├── agents/
├── config/
├── memory/
├── observability/
├── prompts/
├── safety/
├── schemas/
├── skills/
├── tools/
├── gates.py
├── orchestrator.py
├── run.py
├── state.py
└── system.py
CHANGELOG.md
CITATION.cff
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
pyproject.toml
```

See `docs/ARCHITECTURE.md` and `docs/AGENTS_TOOLS_SKILLS.md` for additional implementation notes.

## Design principles

1. Define the data contract before treating a pipeline as a reliable product.
2. Preserve end-to-end lineage and change impact.
3. Use deterministic tools for deterministic validation.
4. Keep quality evidence explicit and reproducible.
5. Separate transformation planning from production authority.
6. Treat recovery and incident ownership as part of pipeline design.
7. Preserve structured evidence across specialist agents.
8. Fail closed when critical publication evidence is missing.
9. Give agents the minimum data and tool permissions required.
10. Keep consequential production authority with accountable humans.

## Maturity

**Reference implementation.** Production readiness requires platform-specific integration, representative-scale testing, security and privacy review, access-control validation, recovery testing, operational monitoring, and accountable human approval.

## Citation and reuse

The repository includes `CITATION.cff` for academic and technical citation. It is MIT licensed and can be studied, adapted, and extended subject to the license terms.

## AI Engineering Handbook Series

Companion books by Mahsa Keikha:

- https://a.co/d/0cbZnSMi
- https://a.co/d/07HnRY7H

## Responsible use

Use F33 as a data-engineering workflow and multi-agent architecture reference. Validate contracts, lineage, quality, transformations, access controls, reliability assumptions, and operational behavior against the real data platform before publication or production use. Final production decisions remain the responsibility of authorized humans operating under the organization's engineering, security, privacy, compliance, and change-management processes.