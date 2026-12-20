# Human Performance Engineering

[Return to portfolio](../README.md)

Implemented, independently inspectable engineering demonstrations focused on athlete data infrastructure, performance analytics and applied AI.

## [Performance Data Reliability Engine](https://github.com/vantablade-ai/performance-data-reliability-engine)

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
