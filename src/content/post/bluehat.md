---
title: "No one can prove what the agent did"
publishDate: 2026-05-20
description: "Why a system can pass every audit and still leak, and what I learned building for the gap."
tags: ["agentic-ai", "copilot", "grc", "systems-thinking"]
---

After two days at Microsoft BlueHat 2026 with AI red teamers one pattern repeated:
> when an agentic system goes wrong, almost nobody can prove what it actually did.

Before, I thought the goal was stopping agents from misbehaving. I recognized the higher priority is **accountability**. Traditional audits check what an agent is permitted to do, never what it actually did. That leaves organizations compliant on paper and exposed in practice.

Three takeaways:
1. Data is the attack surface now
Agents cannot be reliably separate trusted instructions from untrusted data. Malicious prompts buried in emails, documents, calendar invites gets read as a command and executed.
- Old bug, higher stakes- it’s SQL injection/XSS with autonomy. A speaker put it: “all that is old is new again.” You cannot trust content just because it arrived through a normal channel.
- Unpatchable by design- in a paper published this month, [“AI agents may always fall for prompt injections”](https://arxiv.org/abs/2605.17634) Abdelnabi and Bagdasarian argue that you cannot cleanly separate instructions from data in current LLMs without breaking what makes agents useful. Any defense written as a prompt can be overridden by another prompt.

2. Soft guardrails fail, only hard ones hold
Probabilistic defenses- polite refusals, warning banners, rubber stamping “humans in the loop” fail against a motivated attacker.
- 1% is a breach at scale- Anthropic’s published attack success rate for Claude Opus 4.5 with adversarial training is ~1%, a figure the [company itself frames as meaningful risk](https://www.anthropic.com/research/prompt-injection-defenses), noting no browser agent is immune. At enterprise volume a 1% failure rate guarantees eventual compromise.
- Determinism over hope- hard gates structurally constrain what an agent can do, whether the model cooperates or not. They won’t stop every attack but [keep the damage bounded to something you can reason about](https://cloudsecurityalliance.org/blog/2026/05/29/understanding-the-blast-radius-how-cloud-threat-detection-speeds-up-incident-scoping).

Least privilege and separation of duties exist so the person writing the check can’t also sign it. Agentic AI raises the cost of ignoring those basics.

3. Accountability is a governance problem in technical disguise
When prevention is incomplete, traceability has to carry the weight. Even the impossibility paper lands on [least privilege permissions, human confirmation for consequential actions and comprehensive audit trails](https://arxiv.org/abs/2605.17634)- detection and proof rather than a smarter model.
- That constraint shaped my capstone, a compliance copilot. Regulatory obligations shift faster than teams can actually map them, leaving compliance teams spending [~60% of their time collecting evidence and reconciling spreadsheets](https://cypago.com/why-your-compliance-team-is-drowning-in-spreadsheets/) instead of exercising judgement. Our tool handles the structured first pass: normalizing text, quantifying coverage and flagging gaps so humans can focus on the review.

**Reliability** comes from three architectural constraints:
1. Separation of retrieval and reasoning. Evidence is fetched once and downstream stages reason strictly over that fixed set. No refetching, no improvising around missing facts.
2. Enforce structured contracts. Every stage outputs bounded inspectable data do failure surface visibly instead of hiding inside fluent text.
3. Fail closed. Missing evidence triggers a flag, never a guess.

An agent that infers when it should flag is how you pass an audit and still leak.

## Where this leaves us
Safety lives in the structure around the model: what the system is allowed to assume, what it’s forced to admit it doesn’t know and whether a human can trace an output back to its source.
Regulators are catching up to this. With EU AI Act’s high risk obligations (+ automatic record keeping) taking effect August 2026 alongside ISO/IEC 42001 and NIST’s evolving agentic guidance, “show your work” is becoming a baseline legal requirement.
GRC teams are already merging security, risk, compliance into one function. Without provable records of what autonomous systems actually did, merging those teams just consolidates the blind spot.
Every layer of the stack needs the same shift: stop trusting by default. Require retrieved evidence, flag missing data and keep a record that holds up when someone checks.

![Hannah Yi, UW Informatics Grad at Microsoft BlueHat Conference 2026.](./_assets/bh.jpg)

If you’re tackling agent security or governance right now, tell me what’s breaking in practice. I’d really value hearing how you’re approaching them. [in/hhyi](https://www.linkedin.com/in/hhyi/)
