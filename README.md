# PulseStream Health — High-Throughput Clinical Streaming & Biomarker Integration Platform

![Cloud](https://img.shields.io/static/v1?label=Cloud&message=Amazon+Web+Services+%28AWS%29&color=FF9900&style=flat-square)
![Role](https://img.shields.io/static/v1?label=Role&message=Principal+AI+Architect&color=0F5257&style=flat-square)
![Duration](https://img.shields.io/static/v1?label=Duration&message=9+Months+%28Oct+2022+-+Jun+2023%29&color=1e293b&style=flat-square)
![Team](https://img.shields.io/static/v1?label=Programme&message=22+Members+%7C+4+Teams&color=475569&style=flat-square)
![Latency](https://img.shields.io/static/v1?label=Biomarkers&message=Sub-Second+%7C+124%2B+Signals&color=16a34a&style=flat-square)

> **Anonymization & Confidentiality Notice:** *PulseStream Health* is an anonymized codename for a high-throughput digital-health clinical streaming platform on AWS. All confirmed outcomes reflect verified programme capabilities across 124+ biomarker signals; illustrative SQL snippets contain zero proprietary client code or PHI.

---

## Executive Overview

Architected a high-throughput **AWS clinical streaming and data-integration platform** unifying multi-version external **HL7 FHIR** observation feeds behind **one versioned canonical internal contract**—delivering **sub-second availability across 124+ biomarker signals** for downstream query and predictive ML pipelines while absorbing irregular partner bursts and late clinical amendments without losing provenance.

- **Full Architecture Monograph (9-Page PDF):** [`docs/PulseStream_Health_Principal_AI_Architect.pdf`](docs/06_PulseStream_Health_Principal_AI_Architecture_Monograph.pdf)
- **Companion Diagrams Index:** [`diagrams/README.md`](diagrams/README.md)

---

## Confirmed Production Outcomes

| Metric | Confirmed Result | Architectural Driver |
|---|---|---|
| **Biomarker Availability** | **Sub-second availability across 124+ signals** | Decoupled Amazon MSK → Apache Flink streaming enrichment feeding query & ML pipelines |
| **Burst Durability** | **Zero dropped raw events** under partner bursts | Stateless Amazon EKS intake decoupled from Flink enrichment via multi-AZ MSK buffering |
| **Amendment Integrity** | **Corrections never fire as fresh signals** | Source-scoped identity & explicit amendment state machine in Amazon RDS (PostgreSQL) |
| **Reproducibility & Lineage** | **Controlled S3 replay & full provenance** | Immutable Amazon S3 source/analytical retention + AWS CloudTrail clinical-access audits |

---

## High-Level Architecture (Decoupled MSK + Flink Streaming & Controlled S3 Replay)

```mermaid
flowchart TB
    subgraph External["External Clinical & Diagnostic Feeds"]
        FHIR["Multi-Version HL7 FHIR Partner Observation Feeds"]
    end

    subgraph Intake["Tier 1-2: Stateless Intake & Canonicalization (Amazon EKS)"]
        ING["Stateless Python / Docker Intake Services"]
        MSK["Apache Kafka / Amazon MSK (Multi-AZ Durable Buffer)"]
        ADP["Version-Aware HL7 FHIR Adapters -> One Canonical Contract"]
    end

    subgraph Stream["Tier 3: Stateful Streaming Enrichment"]
        FLINK["Apache Flink Streaming Enrichment<br/>124+ Biomarkers · Unit Normalization · Amendment Detection"]
    end

    subgraph State["Tier 4-5: Canonical State, Replay & Downstream Feeds (Isolated VPC + KMS)"]
        RDS["Amazon RDS (PostgreSQL)<br/>Source-Scoped Identity & Explicit Amendment Semantics"]
        S3["Amazon S3 Immutable Source & Analytical Retention<br/>(Controlled Replay Over In-Place Mutation)"]
        ML["Sub-Second Query APIs & Predictive ML Feature Feeds"]
    end

    subgraph Ops["Security & Independent Stage SLOs"]
        OBS["Amazon CloudWatch (Intake vs. Enrichment SLOs) & AWS CloudTrail"]
    end

    FHIR --> ING --> MSK --> ADP --> FLINK
    ING --> S3
    FLINK --> RDS
    FLINK --> ML
    FLINK --> S3
    S3 -. "Controlled Replay" .-> FLINK
    FLINK -.-> OBS
```

---

## 3-Phase Delivery Timeline (Oct 2022 – Jun 2023)

1. **Phase 1 — Durable Intake, Canonical Identity & Security Baseline *(Oct – Dec 2022)*:** Apache Kafka / Amazon MSK durable intake backbone, source-scoped identity/amendment model in Amazon RDS (PostgreSQL), isolated Amazon VPC / least-privilege AWS IAM / AWS KMS baseline, stateless Python/Docker services on Amazon EKS via Terraform.
2. **Phase 2 — Version-Aware FHIR Adapters & Controlled S3 Replay *(Jan – Mar 2023)*:** Version-aware HL7 FHIR adapters behind one versioned canonical internal contract paired with immutable Amazon S3 source and analytical retention for controlled replay.
3. **Phase 3 — Flink Enrichment, Downstream ML Feeds & SLO Governance *(Apr – Jun 2023)*:** Apache Flink streaming enrichment and downstream predictive ML feeds decoupled from intake with independent freshness, visibility, and backlog SLOs plus Amazon CloudWatch and AWS CloudTrail audit trails.

---

## Key Architecture Decisions & Trade-Offs

- **Decouple Apache Flink Enrichment from Amazon MSK Intake:** Accepted a bounded eventual-consistency window so irregular partner bursts never dropped raw clinical events and Flink scaled independently.
- **Explicit Amendment Semantics in Amazon RDS (PostgreSQL):** Enforced source-scoped identity `(source_system, source_observation_id, source_version)` and superseding amendment links so late lab corrections never fired as fresh signals.
- **Immutable Amazon S3 Controlled Replay Over In-Place Mutation:** Guaranteed reproducible historical ML feature parity and deterministic bug recovery without live-traffic contention.
- **Independent Intake vs. Enrichment SLOs:** Separated freshness, visibility, and consumer-backlog monitoring across pipeline stages for pinpoint incident triage.

---

## Core Tech Stack

| Layer | Technologies |
|---|---|
| **Streaming & Processing** | Apache Kafka / Amazon MSK, Apache Flink |
| **Interoperability & Compute** | HL7 FHIR, Python, Docker, Amazon EKS |
| **Canonical State & Replay** | Amazon RDS (PostgreSQL), Amazon S3 |
| **Security, IaC & Observability** | Terraform, Amazon VPC, AWS IAM, AWS KMS, Amazon CloudWatch, AWS CloudTrail |

---

## Programme Leadership & Team Topology (22 Members, 4 Teams)

- **Role:** Principal AI Architect owning TOGAF ADM data/application architecture contracts, C4 context/container views, ADRs, and AWS Well-Architected reliability alignment across four cross-functional teams.
- **Teams:** *Streaming Intake & Connectors · Flink Enrichment & Canonical State · Downstream ML/Query Feeds · Platform SRE & Governance* (1 Principal AI Architect, 2 Tech Leads, 4 Streaming/Flink, 3 Data, 4 Backend & FHIR Adapter, 2 ML/Feature, 2 Platform/SRE, 1 Security, 2 QA & Data-Quality, 1 Engineering Manager).

---

## Repository Structure

```text
pulsestream-health-streaming/
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── .gitattributes
├── docs/
│   └── 06_PulseStream_Health_Principal_AI_Architecture_Monograph.pdf
└── diagrams/
    └── README.md   # Companion architecture diagrams index (8 diagrams)
```

---

## Author

**Jyotirmoy Bardhan** — Principal AI Architect
