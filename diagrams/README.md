# PulseStream Health — Companion Architecture Diagrams
## Principal AI Architecture Case Study
### Detailed Diagram Explanations

These diagrams accompany the PulseStream Health monograph and follow the dense, color-coded, icon-rich enterprise architecture standard. Each includes a bottom LEGEND row. All mechanisms and confirmed outcomes are drawn from the monograph (Oct 2022 – Jun 2023, 22-member programme, 124+ biomarker signals). Raw peak event rates and monthly AWS spend are marked Not established.

---

## 01. Enterprise System Context & 5-Tier Streaming Topology (C4 Level 1–2)
**Maps to Chapters 2 & 5**

Establishes the system boundary and internal platform shape of PulseStream Health as a high-throughput AWS streaming and clinical data-integration platform.

**External Sources**: Diagnostic lab, wearable telemetry, and partner clinical HL7 FHIR feeds.

**5 Tiers**:
- T1 Intake & Buffering: Stateless Python/Docker intake services on Amazon EKS + multi-AZ Apache Kafka (Amazon MSK)
- T2 Canonicalization: Version-aware HL7 FHIR adapters projecting into one versioned canonical internal observation contract
- T3 Stateful Enrichment: Apache Flink streaming jobs normalizing and enriching 124+ biomarker signals
- T4 Canonical State & Replay: Amazon RDS (PostgreSQL) explicit amendment store + immutable Amazon S3 retention
- T5 Downstream Consumption: Low-latency query feeds and reproducible feature streams for predictive ML pipelines

**Cross-cutting Planes**: Security/Governance and Observability/SRE.

**Legend** distinguishes primary observation flow, partner intake, and governance attestation. Confirmed outcome: sub-second availability across 124+ biomarker signals.

---

## 02. AWS VPC, EKS, MSK & KMS Security Boundary Architecture
**Maps to Chapters 5.2 & 10**

Details the isolated network and encryption perimeter.

**Components**:
- Isolated Amazon VPC private subnets hosting EKS intake/adapter pods, multi-AZ MSK, Flink clusters, RDS PostgreSQL, and S3
- Least-privilege AWS IAM roles per workload
- AWS KMS encryption across MSK, RDS, and S3 (TLS in transit)
- AWS CloudTrail immutable clinical-access audit trails

**Legend** maps VPC boundaries, IAM least-privilege, KMS encryption, and CloudTrail audit.

---

## 03. Biomarker Observation & Late-Amendment Sequence
**Maps to Chapters 6 & 7**

Traces an incoming HL7 FHIR observation end-to-end, including late correction handling.

**Sequence**:
1. Stateless EKS intake validates envelope, archives raw payload to Amazon S3, and publishes to Amazon MSK (ack independent of enrichment)
2. Version-aware FHIR adapter emits canonical internal observation contract stamped with (source_system, source_observation_id, source_version)
3. Apache Flink enriches across 124+ biomarker signals and classifies NEW_OBSERVATION vs. AMENDMENT
4. RDS PostgreSQL persists with explicit amendment lineage
5. Downstream query/ML feeds receive new observations immediately; late amendments emit typed AMENDMENT_APPLIED events without firing as fresh clinical signals

**Legend** distinguishes intake durability, canonicalization, enrichment, and amendment suppression.

---

## 04. Decoupled Intake vs. Enrichment Burst-Absorption Architecture
**Maps to Chapters 1.2, 4.1 & 9**

Visualizes how durable buffering isolates intake from enrichment under partner bursts.

**Flow**:
- Stateless EKS intake writes directly to multi-AZ Amazon MSK
- MSK partition buffering absorbs 10× partner lab bursts with zero dropped raw events
- Apache Flink consumes at bounded backpressure and scales independently
- RDS writes remain isolated from intake acceptance

**Confirmed invariant**: Zero dropped raw events; sub-second steady-state availability; independent horizontal scaling of EKS pods vs. Flink task managers.

**Legend** maps intake, MSK shock absorber, enrichment, and isolation boundaries.

---

## 05. Version-Aware HL7 FHIR Adapter & Canonical Contract Boundary
**Maps to Chapters 3, 5.1 & 7**

Isolates external partner FHIR version heterogeneity.

**Boundary**:
- Heterogeneous external HL7 FHIR versions terminate at isolated adapter layers on Amazon EKS
- One versioned internal canonical observation contract is emitted, stamped with source-scoped identity
- Downstream query, Flink, RDS, and ML feature consumers never couple to partner FHIR version quirks

**Legend** maps external versions, adapter isolation, and stable canonical contract.

---

## 06. Source-Scoped Identity & Explicit Amendment State Machine
**Maps to Chapters 7 & 11**

Depicts append-only clinical observation versioning.

**States**:
- ORIGINAL → AMENDMENT / ENTERED_IN_ERROR
- Unique key (source_system, source_observation_id, source_version)
- supersedes_id pointers and is_current flags in Amazon RDS (PostgreSQL)
- Late corrections update canonical state without firing as fresh signals

**Legend** color-codes states and provenance chain.

---

## 07. Immutable Amazon S3 Controlled Replay & ML Feature Parity Flow
**Maps to Chapters 8 & 11**

Guarantees deterministic historical reconstruction without live-traffic impact.

**Flow**:
- Immutable raw FHIR envelopes and analytical snapshots persist in Amazon S3
- Controlled replay into isolated Flink replay pipelines
- Deterministic historical backfills for enrichment fixes or ML feature recomputation
- Zero mutation of live production records; zero degradation of live sub-second traffic

**Legend** distinguishes raw archive, analytical retention, isolated replay path, and live path.

---

## 08. Independent Pipeline-Stage SLO & CloudWatch / CloudTrail Telemetry Map
**Maps to Chapter 11**

Enables pinpoint incident triage across the streaming fabric.

**SLO Domains**:
- Intake durability / freshness SLOs
- MSK consumer-lag / backlog alerts
- Flink enrichment visibility SLOs
- AWS CloudTrail clinical-access audit lineage

**Legend** maps each SLO domain to its telemetry source (Amazon CloudWatch metrics/alarms, AWS CloudTrail).

---

*All diagrams are grounded exclusively in confirmed outcomes and architectural decisions from the PulseStream Health monograph.*
