# McCallum Clarke — Human Performance Engineering Portfolio

**Software & Applied AI Engineer | Human Performance Technology | Founder, VantaBlade**

### Advancing human performance through engineering and AI.

This portfolio documents my work at the intersection of athletic performance, reliable software systems and applied artificial intelligence. My focus is on turning complex athlete measurements into trustworthy information, understanding individual responses to training, and supporting better performance decisions through engineering.

The primary evidence is the domain-specific engineering work below. Broader product systems and foundational implementations remain available as supporting technical evidence.

---

## Performance engineering projects

### [Performance Data Reliability System](https://github.com/vantablade-ai/performance-data-reliability-system)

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

**Verification:** 45 automated tests passed with zero skipped; GitHub Actions passed on Python 3.11–3.14. The offline demonstration reproduces the final summary after reconciliation and reopening the database. [Repository and reproducible demo](https://github.com/vantablade-ai/performance-data-reliability-system) · [Verification record](https://github.com/vantablade-ai/performance-data-reliability-system/blob/main/docs/verification.md).

**Industry applications:** Athlete data integrations, performance analytics backends, measurement-data reliability, and traceable infrastructure for downstream AI-assisted coaching or decision support.

**Implementation scope and limitations:** Synthetic providers and local SQLite only; no real athlete data, live vendor connectivity, production authentication, scientific validation, or production-scale claims. The engine is deterministic and does not itself implement AI.

---

### [Performance Decision Intelligence System](https://github.com/vantablade-ai/performance-decision-intelligence-system)

**The challenge:** Improvements in one physical capability may coexist with declines in another. Performance technology must distinguish comparable observations from uncertain explanations, while preventing outdated recommendations from becoming unintended training changes.

**Implementation:** Longitudinal performance analytics, ten synthetic athlete profiles, nine scoped analytical tools, bounded AI orchestration, evidence-linked hypotheses and uncertainty, and an independent coach-reviewed decision lifecycle. Optional OpenAI Responses integration is transport-tested; the reproducible demonstrations use deterministic and scripted providers.

**Investigation example:** In a synthetic ten-week history, squat maximum rises 12%, countermovement jump declines 2% and reactive strength index declines 10%. The system can examine training exposure, test compatibility and competing explanations without claiming a physiological cause. A version-bound optional strength-session attachment preserves original source revisions.

**Demonstrated decision integrity:**

| Event | Measurement and decision outcome |
| --- | --- |
| Initial measurement | 2,400 kg-reps; 100 → 102.5 kg proposal |
| Coach approval | Recorded; plan remains unchanged |
| Historical correction | 2,200 kg-reps; approval becomes stale |
| Execution attempted | Blocked; plan remains 100 kg |
| Separate valid scenario | Plan updates to 102.5 kg once; replay returns the original receipt |

The interactive training sandbox lets readers customize prescribed and observed weight, repetitions, sets, velocity and measurement quality, then explore how revisions influence analysis and authorization.

**Verification:** 199 automated tests passed on Python 3.11–3.14, nine decision scenarios and 26 decision evaluation cases. Offline investigation checks: 30/30 deterministic and 30/30 scripted in the original benchmark; 12/12 deterministic and 11/12 scripted in the separate challenge. Zero persisted plan or policy changes were observed in 84 investigation runs. Pinned SDK mock transport and Chromium interaction checks passed. [Implementation](https://github.com/vantablade-ai/performance-decision-intelligence-system) · [Verification and methodology](https://github.com/vantablade-ai/performance-decision-intelligence-system/blob/main/docs/v2-implementation-report.md).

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
    D --> I["AI-assisted performance investigation"]
    D --> E["Coach-reviewed training decisions"]
```

The data reliability system preserves current measurements and historical revisions. The decision system consumes those exports, optionally attaches the versioned strength session to an investigation, and separately checks whether a coach-reviewed proposal remains valid before executing an approved action. Imported sessions remain distinct from the synthetic longitudinal series. Both run independently; the integration is export-based rather than live synchronization.

[Browse human performance engineering implementations →](human-performance/README.md)

## Engineering direction

- Reliable athlete data infrastructure and provider integrations
- Performance measurement, quality and analytics
- Individual performance and adaptation modeling
- Longitudinal AI investigation, analytical tool calling and controlled decision support
- Personalized training technology and performance software platforms

These are areas of focus, not claims that all capabilities have already been implemented or scientifically validated. New projects will be added only when implemented and verified.

## Engineering philosophy

Reliable intelligence begins with reliable data. Measurements, observations and interpretations must remain distinguishable; individual context and uncertainty matter. AI should extend human understanding without assuming unrestricted decision authority. Technical claims should be supported by reproducible evidence.

## Engineering capabilities

**Backend & data:** Python, FastAPI, PostgreSQL, Supabase, APIs, provider integrations, data pipelines and reliable workflows.

**Applied AI:** Evidence-grounded reasoning, structured outputs, deterministic policy and human-in-the-loop workflows.

**Product engineering:** React, Next.js, TypeScript, SaaS systems, analytics and end-to-end software development.

## Supporting engineering evidence

The following work establishes the transferable technical foundations behind my performance technology focus:

- [Engineering foundations](engineering-foundations/README.md) — production-derived backend reliability, controlled AI, data intake, webhook workflows, automation and detailed capability evidence.
- [Implemented product systems](product-systems/README.md) — existing VantaBlade product case studies, preserved in their original domain and implementation scope and limitations.

## Collaboration

Through VantaBlade, I am focused on solving commercial and technical challenges in human performance technology. Open to collaborating with companies and engineering teams developing reliable athlete data systems, performance analytics, applied AI and performance software.

[Website](https://www.vantablade.io) · [LinkedIn](https://www.linkedin.com/in/mccallum-clarke-976161366/) · [GitHub profile](https://github.com/vantablade-ai)
