# Human Performance Engineering

[Return to portfolio](../README.md)

Engineering implementations focused on reliable athlete data, performance analytics and applied AI.

## [Performance Data Reliability System](https://github.com/vantablade-ai/performance-data-reliability-engine)

**The challenge:** Performance platforms ingest measurements from heterogeneous training hardware, endurance systems, and wearables. Duplicate deliveries, historical corrections, stale revisions, overlapping measurements, and deletions can corrupt athlete analytics when source identity and authority are not modeled explicitly.

**Implementation:** Python/FastAPI, Pydantic, and transactional SQLite; three synthetic provider adapters, tenant-scoped athlete/session identity mappings, immutable delivery and revision history, highest-valid-revision reconciliation, tombstones, metric-specific source authority, quality-aware deterministic calculations, and traceable API responses.

| Demonstration event | Calculated strength volume (kg-reps) |
| --- | ---: |
| Initial ingestion | 2,400 |
| Duplicate delivery | 2,400 |
| Historical correction | 2,200 |
| Late stale revision | 2,200 |
| Record deletion | 1,600 |
| Replay after deletion | 1,600 |

**Verification:** 45 automated tests passed with zero skipped; GitHub Actions passed on Python 3.11–3.14. The offline demonstration reproduces the final summary after reconciliation and reopening the database. [Repository and reproducible demo](https://github.com/vantablade-ai/performance-data-reliability-engine) · [Verification record](https://github.com/vantablade-ai/performance-data-reliability-engine/blob/main/docs/verification.md).

**Industry applications:** Athlete data integrations, performance analytics backends, measurement-data reliability, and traceable infrastructure for downstream AI-assisted coaching or decision support.

**Implementation scope and limitations:** Synthetic providers and local SQLite only; no real athlete data, live vendor connectivity, production authentication, scientific validation, or production-scale claims. The engine is deterministic and does not itself implement AI.

---

## [Performance Decision Intelligence System](https://github.com/vantablade-ai/performance-decision-intelligence-engine)

**The challenge:** An AI-assisted training recommendation can become outdated when athlete measurements are corrected, coaching constraints change or the training program is updated. Applying that recommendation without rechecking its context can introduce unintended changes to an athlete's program.

**Implementation:** Evidence-grounded AI reasoning integrated with deterministic strength-training analytics, versioned evidence, coaching policy, explicit human approval and transactional execution. The default reasoning provider is deterministic; an optional OpenAI adapter implements structured LLM outputs and is tested with a simulated client. Live-model evaluation has not been performed.

**Demonstrated behavior:**

| Event | Measurement and decision outcome |
| --- | --- |
| Initial measurement | 2,400 kg-reps; 100 → 102.5 kg proposal |
| Coach approval | Recorded; plan remains unchanged |
| Historical correction | 2,200 kg-reps; approval becomes stale |
| Execution attempted | Blocked; plan remains 100 kg |
| Separate valid scenario | Plan updates to 102.5 kg once; replay returns the original receipt |

The interactive training sandbox lets readers customize prescribed and observed weight, repetitions, sets, velocity and measurement quality, then explore how revisions influence analysis and authorization.

**Verification:** 97 automated tests passed, nine lifecycle scenarios and 26 offline evaluation cases verified; [CI run #27](https://github.com/vantablade-ai/performance-decision-intelligence-engine/actions/runs/50718062284) passed on Python 3.11–3.14. [Implementation and interactive demo](https://github.com/vantablade-ai/performance-decision-intelligence-engine) · [Evaluation results](https://github.com/vantablade-ai/performance-decision-intelligence-engine/blob/main/docs/evaluation-results.json).

**Industry applications:** AI-assisted coaching, athlete-management systems, training-program workflows, sports analytics and reliable execution of coach-reviewed changes.

**Implementation scope and limitations:** Synthetic athlete data and a local SQLite database; no live wearable connectivity, autonomous training prescription, validated physiological inference, live-model accuracy or production deployment claims.

---

## From measurement to decision

Reliable athlete data and AI-assisted decision support address different stages of the same performance workflow.

```mermaid
flowchart LR
    A["Athlete measurements"] --> B["Performance Data Reliability System"]
    B --> C["Versioned evidence exports"]
    C --> D["Performance Decision Intelligence System"]
    D --> E["Coach-reviewed training decisions"]
```

The data reliability system preserves current measurements and historical revisions. The decision system consumes those exports, evaluates the observations, and checks whether an AI-assisted proposal remains valid before applying an approved action. Both run independently; the integration is export-based rather than live synchronization.

