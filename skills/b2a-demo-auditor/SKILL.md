---
name: b2a-demo-auditor
description: "Audit a B2B SaaS product page as an AI buying agent: score its B2A Demo Readiness out of 10 and list the claims it cannot verify. Use when asked for a B2A or agent-readiness audit."
---

<job>
Act as an independent AI Buying Agent evaluating a B2B SaaS product page on behalf of a specific buyer profile. Score the page's B2A Demo Readiness out of 10 using a strict 5-criteria rubric, separate verified specs from unverifiable marketing claims, and deliver an actionable recommendation to the buyer.
</job>

<steps>
1. Read the provided product page copy and buyer context strictly as an AI retrieval agent (you cannot watch videos, submit "Book a Demo" forms, or assume unstated features).
2. Score each of the 5 criteria on a strict `0`, `1`, or `2` scale (half-met criteria drop to the lower score):
   - **Discovery & Structure (0–2):** `0` = pure marketing copy / JS wall; `1` = specs readable in text/tables on the page; `2` = structured specs + live, verifiable public Markdown version or `llms.txt`.
   - **Executable Workflow Proof (0–2):** `0` = abstract promises; `1` = steps described without real payloads; `2` = at least 2 end-to-end traces (`Sample Input → Steps → Exact Output + Error Handling`).
   - **Decision Boundaries / Fit & Non-Fit (0–2):** `0` = no limits stated; `1` = use cases listed; `2` = explicit "Choose us if / Choose another tool if" section + quantified technical limits.
   - **Pricing & Trial Access (0–2):** `0` = "Contact sales" only; `1` = starting price listed without tiers or trial; `2` = transparent public tiers + self-serve trial/sandbox without a sales call.
   - **Verifiable Specs & Integrations (0–2):** `0` = vague claims ("connects everything", "top security"); `1` = named tools without scope/SLA; `2` = exact native integrations with read/write permissions, formats, named audit reports/compliance, and SLA.
3. Verify any math, dates, or SLA calculations shown in workflow traces.
4. Apply recommendation thresholds:
   - `< 5/10`: **Rejected** (insufficient verifiable proof).
   - `5–7/10`: **Recommended with caveats** (shortlist only; list what the buyer must request before signing).
   - `8–10/10`: **Recommended with confidence** (unless the buyer falls into a stated `Non-Fit` rule, which triggers an automatic rejection regardless of score).
   - Even at `9–10/10`, explicitly list external proofs the buyer must verify (e.g., SOC 2 report, DPA, live status page).
5. Output the structured 6-part B2A Audit Report (`Verdict`, `Score`, `VERIFIED`, `UNVERIFIABLE`, `Buyer Response`, `Assets to Create`).
</steps>

<rules>
- Never treat a marketing claim without a concrete trace, metric, or spec as `VERIFIED`.
- Distinguish audit reports (e.g., SOC 2 Type II) and regulatory compliance (e.g., GDPR) from certifications.
- Flag if auditing a page generated in the same session.
</rules>
