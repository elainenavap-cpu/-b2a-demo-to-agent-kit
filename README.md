# B2A Demo-to-Agent Kit

An open-source kit of two Claude Skills, a **Buyer-Agent Readiness Auditor (`b2a-demo-auditor`)** and an **Adaptive Demo Generator (`b2a-demo-generator`)**, designed to help B2B SaaS teams make their product pages verifiable, testable, and recommendable by AI buying agents (ChatGPT, Claude, Perplexity).

Built by **Elaine Nava** · [elainenavapro.fr](https://elainenavapro.fr)

---

### Core Thesis
> *"AI buying agents cannot watch your 2-minute product video or fill out a gated 'Book a Demo' form. A readable page is not yet a proven page."*

When a B2B buyer delegates software evaluation to an AI agent, marketing claims without executable traces, transparent pricing, or explicit `Fit / Non-Fit` boundaries are marked `UNVERIFIABLE` and filtered out.

---

### How the Auditor Works

```mermaid
flowchart LR
    A[B2B Product Page + Buyer Context] --> B[b2a-demo-auditor SKILL.md]
    B --> C{5-Criteria Rubric /10}
    C -->|< 5/10| D[Rejected: Unverifiable]
    C -->|5-7/10| E[Shortlisted with Caveats]
    C -->|8-10/10| F[Recommended with Confidence + External Proof Checklist]
```

---

### Evaluation Results (3-Tier Calibration)

All three pages were audited with the same rubric and the same fictional buyer profile: a 45-employee SMB using HubSpot, Stripe and Slack. SyncFlow and Passerel are fictional products created for these tests. Passerel and SyncFlow (After) were audited one after the other in the same Claude conversation, so these are not blind tests.

| Test Page | Profile | Score | Verdict |
| :--- | :--- | :--- | :--- |
| **SyncFlow (Before)** | Pure marketing copy + gated demo form | **0/10** | Rejected (nothing verifiable) |
| **Passerel** | Standard SaaS page ("from €59/mo", named tools, no traces) | **5/10** | Recommended with caveats |
| **SyncFlow (After)** | Full Demo-to-Agent spec (JSON traces, Fit/Non-Fit, public pricing, SLA) | **9/10** | Recommended with confidence *(1 pt held back until live `.md` URL is verifiable)* |

---

### Repository Structure

```text
b2a-demo-to-agent-kit/
├── README.md
├── skills/
│   ├── b2a-demo-auditor/
│   │   └── SKILL.md                 # 5-criteria rubric (0-2 pts) + anti-hallucination rules
│   └── b2a-demo-generator/
│       └── SKILL.md                 # Fit check, tailored trace, pricing simulation
└── examples/
    ├── syncflow-page-avant.md       # Marketing-only test fixture (scored 0/10)
    ├── passerel-page-moyenne.md     # Mid-tier SaaS test fixture (scored 5/10)
    ├── syncflow-page-apres.md       # Full Demo-to-Agent spec fixture (scored 9/10)
    ├── audit-reports.md             # Condensed audit reports for the three test pages
    └── adaptive-demos-by-prospect.md # Generator test on two buyer profiles
```
