# McCallum Clarke — Human Performance Engineering Portfolio

**Software & Applied AI Engineer | Human Performance Technology | Founder, VantaBlade**

### Advancing human performance through engineering and AI.

This portfolio documents my work at the intersection of athletic performance, reliable software systems and applied artificial intelligence. My focus is on turning complex athlete measurements into trustworthy information, understanding individual responses to training, and supporting better performance decisions through engineering.

The primary evidence is the domain-specific engineering work below. Broader product systems and foundational implementations remain available as supporting technical evidence.

---

## Performance engineering projects

### [Performance Data Reliability Engine](https://github.com/vantablade-ai/performance-data-reliability-engine)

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

[Browse human performance engineering implementations →](human-performance/README.md)

## Engineering direction

- Reliable athlete data infrastructure and provider integrations
- Performance measurement, quality and analytics
- Individual performance and adaptation modeling
- Evidence-grounded AI interpretation and controlled decision support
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
