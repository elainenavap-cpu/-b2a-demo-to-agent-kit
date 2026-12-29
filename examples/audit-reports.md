# Evaluation Reports: `b2a-demo-auditor`

> **Test Protocol:** All three pages were audited with the `b2a-demo-auditor` Skill, using the same rubric and buyer profile. Passerel and SyncFlow (After) were audited one after the other in the same Claude conversation, so these are not blind tests. Reports are condensed.  
> **Buyer Context:** Operations Director of a 45-employee SMB using HubSpot, Stripe, and Slack.

---

## Test 1: `SyncFlow` (Before — Standard Marketing Landing Page)
* **Verdict:** **0/10 — Rejected** (Nothing verifiable)
* **Key Findings:** Every claim (*"revolutionizes operations"*, *"save hours every week"*, *"connect all your tools"*, *"highest security standards"*) lacked concrete traces, native integration lists, named compliance reports, or public pricing. A 2-minute video and a gated *"Book a Demo"* button cannot be inspected by an AI buying agent.

---

## Test 2: `Passerel` (Mid-Tier SaaS Page — Standard Copy with Partial Specs)
* **Verdict:** **5/10 — Recommended with caveats** *(Matches pre-test prediction: 5/10)*

| Criterion | Score | Evidence |
| :--- | :---: | :--- |
| Discovery & Structure | 1/2 | Features, tools, and starting price readable in text, but no structured specs or live `.md` / `llms.txt` verifiable. |
| Executable Workflow Proof | 1/2 | 4 steps described with one example rule, but no sample payload, exact output, or error handling. |
| Decision Boundaries (`Fit / Non-Fit`) | 1/2 | Use cases listed for 3 teams; zero exclusion rules or technical limits stated. |
| Pricing & Trial Access | 1/2 | *"From €59 excl. VAT/month"*, followed by custom quote; no tiers or self-serve trial. |
| Verifiable Specs & Integrations | 1/2 | HubSpot, Pipedrive, Stripe, and Slack named, followed by *"many other tools"*; no named audit reports or SLA. |

* **Verified:** Starting price (€59/mo) and 4 named tools.
* **Buyer Recommendation:** Shortlist only. Request a live test on a closed-won deal, a volume quote, and the DPA before signing.

---

## Test 3: `SyncFlow` (After — Full Demo-to-Agent Specification)
* **Verdict:** **9/10 — Recommended with confidence** *(1 point held back from 10/10 because live public `.md` / `llms.txt` URLs could not be fetched from a standalone file)*

| Criterion | Score | Evidence |
| :--- | :---: | :--- |
| Discovery & Structure | 1/2 | Structured tables, but live public `.md` / `llms.txt` deployment unverified in standalone file test. |
| Executable Workflow Proof | 2/2 | 2 complete JSON traces (closed-won deal → draft invoice; overdue invoice → Slack alert) with error handling. |
| Decision Boundaries (`Fit / Non-Fit`) | 2/2 | Explicit *"Choose SyncFlow if / Choose another tool if"* rules + 4 quantified technical limits. |
| Pricing & Trial Access | 2/2 | 3 public tiers (€49, €149, €349/mo) + 14-day free trial without credit card or sales call. |
| Verifiable Specs & Integrations | 2/2 | 6 native integrations with read/write scopes, JSON/CSV formats, SOC 2 Type II report named, 99.9% SLA. |

* **Verified Calculations:** Trace 1 math (`12 × €45 = €540 + €108 VAT = €648 incl. VAT`), Trace 2 overdue count (`Nov 30 → Dec 8 = 8 days`), and 99.9% SLA downtime (~43 min/month).
* **Remaining External Proofs Flagged (`UNVERIFIABLE`):** Request SOC 2 Type II report under NDA, public DPA/subprocessor links, live status page, and edge-case docs (duplicate client handling, paused-rule behavior).
