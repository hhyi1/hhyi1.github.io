---
title: "Confidence Is Not Coverage: Fail-Closed Compliance Mapping"
description: "Led a 5-person team on a 6-month Microsoft-sponsored capstone cutting first-pass regulatory gap review from 1–2 weeks to hours across 400+ pages of EU DORA and UK SS6/24."
role: "Technical Product & Project Manager"
date: 2026-06-01
stack: ["Azure AI Foundry", "Azure Data Factory", "Azure AI Search", "Copilot Studio", "BERTScore", "Cosine Similarity", "Azure DevOps", "GRC Architecture"]
liveUrl: "https://drive.google.com/file/d/1R8snGR0M1wHEIbQpzP1TNV-3hik3KVt7/view?usp=sharing"
sourceUrl: "https://drive.google.com/file/d/1n8HwPXjtuUaAIGwOpHZ5nd9Rr32BbTVN/view?usp=sharing"
---

Over a 6-month Microsoft-sponsored capstone (Jan–Jun 2026), I led a 5-member cross-functional engineering team to automate first-pass regulatory gap assessment. The original brief framed compliance as "manual, slow, and error-prone," but primary EU and UK rulebooks showed speed was only half the problem: under direct financial supervision, an overconfident AI summary creates **internal false assurance**. We built a fail-closed, multi-agent Copilot mapping 400+ pages of EU DORA and UK SS6/24 text to internal security controls at 90% mapping coverage—shifting reviewer effort from parsing legal text to resolving actual gaps.

### What shipped

- **Multi-agent compliance Copilot** (Azure Data Factory, AI Foundry, AI Search, Copilot Studio) ingesting and mapping 400+ pages of regulatory text.
- **Deterministic scoring engine** (BERTScore + cosine similarity) paired with a Risk/Priority model so every requirement-to-control match carries a reproducible triage signal.
- **Practitioner usability study** validating unassisted prompting, JSON output readability, and score utility to define the v2 UX backlog.
- **Production governance spec (v1.1)** defining a four-type obligation taxonomy, evidence expiry downgrades, reflexive audit logging, and a zero-miss pilot gate.

**Result:** Projected reduction in first-pass review from **1–2 weeks to hours** at **90% mapping coverage**. Presenting as team lead to **50+ Microsoft cybersecurity and AI professionals** secured a request to extend the Copilot to additional internal control domains.

---

## Overview

- **Setup:** 6-month Microsoft-sponsored UW Information School capstone (Jan–Jun 2026), followed by a standalone production architecture spec (Jul–Aug 2026).
- **Baseline:** Established frameworks (SOC 2, ISO 27001, NIST) ship with vendor crosswalks. New supervisory regimes ship with none. Compliance teams reconstruct control-to-rule linkages from scratch each cycle—a map that decays the moment either side changes.
- **Constraints:**
  - **Pre-GA prototyping environment:** Intermittent access and platform instability required continuous scope triage.
  - **Platform ceilings:** Long-form regulatory PDFs exceeded native token and customization limits inside Copilot Studio and Azure AI Foundry.
  - **Confidentiality:** Proprietary internal security standards, workflows, and org metrics are omitted; regulatory framing uses public EU and UK records.

## Challenge

Direct oversight of hyperscale cloud providers turns compliance from periodic attestation into live inspection:

- **EU DORA (active since Nov 2025):** Direct oversight by Joint Examination Teams for 19 designated Critical Third-Party Providers, carrying fines up to 1% of average daily worldwide turnover per day of breach.
- **UK Critical Third Parties regime (SS6/24):** Designations start a strict 90-day clock for an interim self-assessment.
- **Coordinated supervisors, divergent texts:** January 2026 EU–UK memorandum of understanding enables shared oversight across rulebooks regulators deliberately kept nonidentical (divergent incident definitions).

UK regulators also explicitly ruled out standard RAG-chatbot shortcut:
1. **Certifications prove nothing alone:** ISO 27001 does not close systemic-risk obligations without direct inspection.
2. **Anti-checkbox by design:** Regulators refused to prescribe a self-assessment template.
3. **No shared-responsibility escape hatch:** Pointing to "customer responsibility" cannot close a systemic-risk gap.

An LLM returning a high confidence score and a green check hides uncovered obligations until an examiner finds them.

## Approach

### 1. Product & Delivery Execution (TPM)

Leading a 5-member engineering team inside volatile Pre-GA environment meant managing technical risk every week:

- **Cadence & alignment:** Ran weekly Agile sprints and backlog prioritization in **Azure DevOps**, paired with weekly client standups with **Microsoft senior manager** to recalibrate scope against actual velocity and clear environment blockers.
- **Explicit trade-offs:** When native token limits forced brittle manual chunking, I cut secondary UX scope (like in-chat search) and reallocated sprint capacity to build an automated **Azure Data Factory** ingestion pipeline—trading short term polish for repeatable processing across regulation PDFs.
- **Problem reframing:** Pushed team beyond initial "automate tickets" brief after primary regulatory research showed that *defensible gap surfacing*, not ticket volume was what compliance leaders actually needed.

### 2. Shipped Architecture & Scoring
1. **Azure Data Factory** — automated ingestion, document normalization, and scalable chunking across 400+ pages of EU DORA and UK SS6/24 PDFs.
2. **Azure AI Foundry** — obligation extraction and structured reasoning.
3. **Azure AI Search** — semantic/ontology mapping, multi-signal scoring, and gap reporting.
4. **Copilot Studio** — conversational interface and remediation task generation.

<!-- Visual: 4-stage Azure pipeline diagram showing automated ADF chunking into the human review queue -->

**Why BERTScore + cosine similarity—and where they stop:**
Subjective LLM justifications do not survive audit scrutiny. I researched and built a reproducible scoring layer combining **BERTScore** (contextual token alignment) and **cosine similarity** (embedding proximity) for every requirement-to-control match.

Crucially, semantic similarity does *not* prove legal entailment—two clauses can score high on similarity while stating opposite duties (e.g., a mandate vs. an exemption). Because of that limit, we decoupled scoring into three signals:

1. **Confidence Score:** Alignment strength (BERTScore + cosine similarity).
2. **Risk Score:** Degree of uncovered regulatory obligation.
3. **Priority Score = *f*(Risk, Confidence):** Review order.

Confidence **only** sorts the human queue so clear matches clear fast and ambiguous ones get time; it never auto-approves compliance. Every requirement holds one state: `covered`, `partially covered` (named delta), `not covered` (assigned owner), or `not determined` (queued). Unmapped or weak clauses stay visibly flagged rather than silently dropped.

**Practitioner validation → scoped v2 UX specs:**
Usability testing against three research questions (unassisted prompting, JSON readability, and score utility) exposed concrete workflow gaps that shaped our prioritized next-release design specs:

<!-- Visual: User Testing & Validation matrix mapping findings to planned v2 UX specifications -->

| Testing Finding | Planned Design Spec (v2) |
| --- | --- |
| **Chat is learnable:** Users triggered runs within their first messages, though initial phrasing caused hesitation. | **Starter prompts** to remove cold-start onboarding friction. |
| **Extraction trusted over mapping**—and beat manual baselines. | **Reverse lookup** (internal standard → regulations view) for control owners. |
| **Reviewers skip straight to gaps** (*"What's the gap?"* not *"Show the mapping"*). | **Aggregate score distributions** across full runs and **run diffing** to surface changes between cycles. |

### 3. Production Hardening Spec (Jul–Aug 2026)

Post-capstone, I documented the four structural controls required to move from a working prototype to an audit-defensible production system:

- **Extraction completeness controls:** A wrong mapping gets queued and caught; an obligation never extracted is invisible to every downstream check. Every article and paragraph must reconcile to an obligation unit or an explicit, reviewed "no obligation" disposition, versioned so rulebook amendments invalidate stale determinations.
- **Temporal fail-closed logic:** Every evidence artifact carries a validity window (days for config exports; annual cycles for policies). Expiry automatically downgrades status to `not determined (evidence stale)` rather than letting dashboards stay green behind ignored alerts.
- **Four-type obligation taxonomy:** Technical controls cover only one slice of supervisory law. Obligations split into **Control** (encryption, logging), **Process/Organizational** (playbook exercises, governance reviews), **Conduct/Cooperation** (UK Fundamental Rule 6 openness), and **Contractual** (DORA Art. 30 and Nth-party clauses)—each routing to its proper owner and proof type.
- **Cross-regime reuse & reflexive auditability:** One internal control maps simultaneously to EU DORA and UK SS6/24 with a divergence report exposing intentional rulebook differences. Output stays strictly pre-decisional (humans own external assertions), while tamper-evident logs record model versions, prompts, and reviewer sign-offs so the tool can survive its own audit.

## Results & Impact

- **Workflow compression:** Automated first-pass gap assessment across **400+ pages** of EU DORA and UK SS6/24 at **90% requirement-to-control mapping coverage** (with unmatched/ambiguous clauses explicitly surfaced as gaps or `not determined`), projecting a drop from **1–2 weeks of manual review to hours**.
- **Executive & peer validation:** Presented as team lead to **50+ Microsoft cybersecurity and AI professionals**. Stakeholders confirmed the tool shifts effort from *processing* regulations to *interpreting* them and requested extending it to additional internal control domains.
- **Real-world timeline proof:** Weeks after capstone wrap (July 10, 2026), HM Treasury designated four hyperscalers under the UK CTP regime—triggering the exact 90-day self-assessment clock this system was engineered to absorb.
- **Pilot bar defined:** Replaced arbitrary accuracy targets with a gated shadow-run pilot against a completed historical review cycle requiring **zero map-miss rate** (every historical finding must have been extracted and not falsely marked covered) and Second Line methodology sign-off.

## Takeaways & Next Steps

### What surprised me

- **Orchestration defines system truth.** Execution cutoffs and token limits dictate what evidence an agent sees. Outputs are bounded by pipeline execution not data availability.
- **Precision measures wrong answers, recall measures missed obligations.** Only one of those turns into a regulatory finding.
- **The document that doesn't decay.** Point-in-time readiness assessment rots within a quarter, leaked a year later, most gaps are fixed. A continuously updated coverage map removes that decay—creating a permanently current inventory of every place an org can't prove compliance. It's also a live adversary target list and discoverable legal artifact. Classification, access control, retention, legal counsel review must be settled *before* a pilot starts, not after.

### Next steps

1. **Stateful orchestration & coverage-aware scoring:** Add object-level checkpointing and expose processing coverage (`processed objects / total objects`) so partial runs cannot emit false completeness signals.
2. **Practitioner UX v2:** Ship starter prompts, standard-to-regulation reverse lookup, aggregate run score distributions, and cross-run diffing based on usability study findings.
3. **Structured ingestion:** Expand beyond PDFs to web/structured regulatory sources (DORA RTS/ITS, PRA Rulebook, SS7/24) with consistent semantic normalization.
4. **Empirical score calibration:** Replace heuristic priority weights with weights calibrated against human reviewer sign-offs and overrides.
5. **Audit layer before pilot:** Ship version pinning and tamper-evident sign-off ledgers prior to running the gated zero-miss historical shadow run.

---

*Scope note: Regulatory facts, designation dates, statutory provisions reflect public records current as of August 2026. Organization-specific internal standards, tooling internals, compliance figures are withheld under confidentiality obligations.*
