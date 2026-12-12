---
title: "Fail-Closed Agentic AI for Regulatory Compliance"
description: "Led Microsoft capstone on EU DORA & UK SS6/24 (90% coverage, weeks to hours) and built its scoring layer."
role: "Technical Product & Project Manager"
date: 2026-06-01
stack: ["Azure Data Factory", "Azure AI Foundry", "Azure AI Search", "Copilot Studio", "Azure DevOps", "GRC"]
liveUrl: "https://drive.google.com/file/d/1R8snGR0M1wHEIbQpzP1TNV-3hik3KVt7/view?usp=sharing"
sourceUrl: "https://drive.google.com/file/d/1n8HwPXjtuUaAIGwOpHZ5nd9Rr32BbTVN/view?usp=sharing"
---
> **Confidentiality Note:** Private internal security controls, organizational workflows, internal metrics are omitted under NDA. Regulatory analysis uses public EU DORA and UK SS6/24 records and project scope aligns with publicly cleared capstone documentation.

## Summary
In enterprise AI, you rarely design for one audience. Leading **Project RADAR** over six months, I operated at the intersection of three competing realities: executive compliance goals, practitioner trust, and engineering constraints.

The initial brief framed compliance as a throughput problem: automate slow, manual ticket creation. Primary research into EU and UK financial supervision exposed a sharper failure mode: under direct examiner oversight, an overconfident AI summary that misses one obligation creates internal false assurance. I redirected our product strategy toward a fail-closed agentic pipeline mapping 400+ pages of EU DORA and UK SS6/24 text to security controls at **90% mapping coverage**, projecting first-pass review drops from **1 to 2 weeks down to hours**.

## Ownership & Impact

### What I Owned and Delivered
- **Product strategy and Reframing:** Shifted roadmap objectives from raw ticket volume to defensible gap surfacing after regulatory analysis and practitioner testing, driving 90% requirement-to-control coverage across 400+ pages of public rulebooks.
- **Hands-on technical build (Scoring Engine):** Researched and implemented the deterministic scoring layer (`BERTScore` and cosine similarity) and decoupled Risk/Priority model to replace subjective LLM rationales with reproducible triage signals.
- **Agile delivery and Team protection:** Ran weekly sprints and backlog prioritization in Azure DevOps alongside weekly standups with our Microsoft senior manager sponsor, absorbing coordination and access friction and cutting lower-priority chat features to fund an automated ingestion pipeline.
- **Usability research and Executive buy-in:** Led practitioner usability studies to scope v2 UX backlog and presented as team lead to 50+ Microsoft cybersecurity and AI professionals, validating shift from legal parsing to risk resolution and securing request to extend to additional control domains.

### What My Engineering Teammates Owned
- **Four-stage Azure pipeline:** Full engineering build across Azure Data Factory, Azure AI Foundry, Azure AI Search, Copilot Studio, Azure DevOps work-item automation, dual-view Power BI dashboards.
- **Production hardening specification:** Authored and owned enterprise production governance spec which I reviewed from a product workflow and GRC governance lens.
  

## Regulatory reality: Why standard RAG fails

Established frameworks (SOC 2/ISO 27001/NIST) ship with mature crosswalks. New direct-supervision regimes ship with none, forcing compliance teams to rebuild control-to-rule linkages from scratch every cycle as static maps decay.

* **EU DORA (active Nov 2025):** Places 19 designated Critical Third-Party Providers (CTPPs) under direct oversight by Joint Examination Teams carrying fines up to 1% of average daily worldwide turnover per breach day.
* **UK CTP regime (SS6/24):** Designations trigger strict 90-day clock for interim self-assessment (timeline publicly activated July 2026, weeks after capstone completion).
* **Coordinated supervisors, Divergent texts:** Jan 2026 EU and UK Memorandum of Understanding enables shared oversight across rulebooks intentionally kept nonidentical, including divergent incident definitions.

Public UK regulatory guidance explicitly invalidates checkbox RAG shortcuts:
1. Certifications prove nothing alone. ISO 27001 does not close systemic-risk obligations without direct inspection.
2. Anti-checkbox by design. Regulators declined to prescribe a fixed self-assessment template.
3. No shared-responsibility escape hatch. Pointing to customer responsibility can't close provider-level systemic-risk gaps.

When I observed compliance practitioners testing early prototypes, they never browsed full mappings. They asked one question: **"What's the gap and how do we address it?"**

## Approach

### 1. Deterministic scoring engine
Subjective LLM justifications can't survive audit scrutiny. I researched and co-built a reproducible scoring layer combining **BERTScore** (contextual token alignment) and **cosine similarity** (embedding proximity) for every requirement-to-control match.

Semantic similarity doesn't prove legal entailment: two clauses can score high on similarity while expressing opposite legal duties (mandate vs. exemption). To prevent false assurance we decoupled scoring into three signals:
* **Confidence Score:** Alignment strength (`BERTScore` and cosine similarity).
* **Risk Score:** Severity of uncovered regulatory obligation.
* **Priority Score:** `f(Risk, Confidence)` to rank human review queue.

Confidence only orders human review so clear matches clear fast and ambiguous ones receive scrutiny; it never auto-approves compliance. Every requirement holds 1/4 explicit states (**covered/partially covered/not covered/not determined**), keeping weak or unmapped clauses visibly flagged than dropped.

### 2. Delivery Tradeoffs and Team experience
Experience design applies internally too. Operating inside a restricted enterprise prototyping sandbox meant evolving platform limits and access delays repeatedly threatened sprint velocity. I treated engineering focus as a system to protect:
* **Scope tradeoff:** When native conversational token limits broke manual uploads of 400+ page PDFs, I cut lower-priority chat UX features so engineers had sprint capacity to ship an automated Azure Data Factory ingestion pipeline.
* **Absorbing overhead:** I owned sponsor escalations, meeting cadence and access unblocking so each team member had clear alignment on purpose and uninterrupted room to execute.

**Four stage pipeline engineering team shipped:**
1. **Ingest (`Azure Data Factory`):** Automated document ingestion, normalization, chunking across dense regulatory PDFs.
2. **Map and Score (`Azure AI Foundry` + `Azure AI Search`):** Obligation extraction, semantic/ontology mapping, multi-signal gap scoring.
3. **Remediate (`Copilot Studio` + `Azure DevOps`):** Conversational run triggers and automated creation of prioritized, traceable engineering work items.
4. **Report (`Power BI`):** Dual-view reporting separating an executive compliance readiness summary from engineering remediation tracker.

> *"Hannah, we couldn't have done this without you. I think you'll make a good PM."*  
> Feedback from our most analytical developer at final team sync:)

### 3. Practitioner Usability Study to v2 UX backlog
Usability testing across unassisted prompting, structured JSON readability, score utility exposed three concrete workflow bottlenecks that shaped our prioritized v2 specs:

| Practitioner Testing Finding | Prioritized v2 Design Spec |
| :--- | :--- |
| **Cold-start phrasing friction:** Users triggered runs on their first message but hesitated over prompt structure. | Guided starter prompts to remove onboarding friction. |
| **Bottom-up control owner workflows:** Extraction earned higher trust than manual baselines, but control owners think from controls to laws. | Reverse lookup view (`Internal Control` to `Applicable Regulations`) for control owners. |
| **Gap-first review behavior:** Reviewers bypassed full mappings and immediately asked for deltas. | Run-level score distributions and cycle-over-cycle diffing to surface new or drifting gaps. |

### 4. Production readiness review (Collaborating with Engineering)
An engineer on the team authored and owned a production hardening specification detailing the structural controls required to move RADAR from prototype to audit-defensible enterprise deployment. I reviewed the spec from a product, reviewer workflow and GRC lens to validate alignment with operational reality:

* **Extraction completeness controls:** wrong mapping gets queued and caught, an unextracted obligation is invisible downstream. Every article and paragraph must reconcile to an obligation unit or explicitly reviewed "no obligation" disposition, versioned so rulebook amendments invalidate stale determinations.
* **Temporal fail-closed logic:** Evidence artifacts carry validity windows (days for config exports, annual for policies). Expiry automatically downgrades status to `Not Determined` rather than leaving dashboards green behind ignored alerts.
* **Four-type obligation taxonomy:** Technical controls cover only one slice of supervisory law. Obligations split into **Control** (encryption, logging), **Process/Organizational** (playbook exercises, governance reviews), **Conduct/Cooperation** (UK Fundamental Rule 6 openness) and **Contractual** (DORA Art. 30 and nth-party clauses), routing each to its proper owner and proof type.
* **Cross-regime reuse and reflexive auditability:** Map each control simultaneously to EU DORA and UK SS6/24 with a divergence report exposing intentional rulebook differences. Outputs remain strictly pre-decisional (humans own external assertions) while tamper-evident logs capture model versions, prompts, signoffs.
* **Pilot evaluation bar:** Replaced arbitrary LLM accuracy targets with a gated historical shadow run requiring a **zero-miss rate** against completed historical audit findings alongside Second Line methodology signoff.

## Takeaways & Next steps

### Lessons learned
- Orchestration defines system truth. Ingestion chunking and token ceilings constrain agent outputs more than raw model capability.
- Recall beats precision in regulated domains. False positive cost reviewer minutes, missed obligations trigger examiner findings.
- Compliance maps prevent assessment decay but double as adversary target lists and discoverable artifacts. Governance, strict access control and legal review must come before piloting.


### Recommended next steps

- Stateful orchestration & coverage aware scoring- add object-level checkpointing and expose ingestion coverage metrics so partial runs can't emit false completeness signals.
- Empirical score calibration- replace initial heuristic priority weights with weights calibrated against human reviewer signoffs and overrides.
- Audit ledger before pilot- ship prompt/model version pinning and tamper evident signoff ledgers before executing gated zero-miss historical shadow run.

![Project RADAR Microsoft Sponsored Poster - Hannah Yi](./_assets/copilot-poster.png)
