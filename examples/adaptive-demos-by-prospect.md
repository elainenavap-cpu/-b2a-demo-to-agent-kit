# Adaptive Demo Test Run — `b2a-demo-generator`

> **Test Context:** Simulating an AI buying agent querying `SyncFlow` on behalf of two distinct prospect profiles using verified product specs (`syncflow-page-apres.md`).

---

## Prompt Sent to `b2a-demo-generator`

Generate a tailored **Demo-to-Agent** package for each of these two buyers using only verified specs from `syncflow-page-apres.md`:

* **Prospect A (Small agile agency):** Founder of an 8-employee B2B agency using **Pipedrive + Stripe + Slack**, looking to automate draft invoices as soon as a deal is won (~120 invoices/month).
* **Prospect B (Exclusion / Non-Fit case):** CFO of a 60-employee private clinic using **HubSpot + Stripe**, processing **patient health data** and requiring **on-premise hosting**.

---

## Output 1 — Prospect A: B2B Agency, 8 Employees (`CONDITIONAL_FIT`)

### 1. Fit Check: Conditional Fit
```json
{
  "prospect": "A",
  "decision": "CONDITIONAL_FIT",
  "non_fit_conditions_hit": [],
  "unmet_fit_conditions": ["company_size: 8, target range: 10 to 100"],
  "action_before_purchase": "Confirm with SyncFlow that an 8-person team is accepted"
}
```

| Criterion | Need | SyncFlow Spec | Result |
| :--- | :--- | :--- | :--- |
| Company Size | 8 employees | 10 to 100 employees | Slightly below target range, not excluded |
| Stack | Pipedrive, Stripe, Slack | 3 native integrations | Match |
| Volume | ~120 invoices/month | 1,000 executions/month (Starter) | Match |
| Workflow | Draft invoice on deal won | Draft created in Stripe | Match (human validates before sending) |

### 2. Simulated Workflow Trace: Deal Won in Pipedrive → Stripe Draft → Slack Alert

**Input:**
```json
{
  "simulated": true,
  "source": "pipedrive",
  "event": "deal.won",
  "deal_id": "P-318",
  "company": "Maison Verdier",
  "billing_email": "compta@maisonverdier.example",
  "quantity": 3,
  "unit_price_eur": 650.00,
  "vat_rate": 0.20
}
```

**Execution Steps:**
1. Verify `billing_email`, `quantity`, `unit_price_eur`, and `vat_rate` are populated.
2. Search for "Maison Verdier" in Stripe; create customer if absent.
3. Calculate `3 × €650 = €1,950 excl. VAT` + `€390 VAT` = `€2,340 incl. VAT` and create draft invoice.
4. Write draft invoice ID back to the Pipedrive deal.
5. Notify `#facturation` on Slack.

**Output:**
```json
{
  "simulated": true,
  "status": "success",
  "deal_id": "P-318",
  "customer_created": true,
  "invoice": {
    "id": "DRAFT-0112",
    "state": "draft",
    "subtotal_eur": 1950.00,
    "vat_eur": 390.00,
    "total_eur": 2340.00
  },
  "crm_updated": true,
  "slack_channel": "#facturation"
}
```

**Error Case (Missing Billing Email):**
```json
{
  "simulated": true,
  "status": "needs_review",
  "deal_id": "P-318",
  "error_code": "MISSING_BILLING_EMAIL",
  "invoice": null,
  "crm_updated": false,
  "slack_channel": "#facturation",
  "next_action": "Populate billing_email in Pipedrive and retry from execution log"
}
```

### 3. Pricing Simulation: Starter Plan (€49 excl. VAT/month)
* **Users:** Up to 10 included (covers 8 employees).
* **Executions:** 1,000/month included (~120 used = 12%). No overage fees; rules pause at limit.
* **Trial:** 14 days and 500 executions free, no credit card required.

### 4. Compliance & Limits
* **Audit Report:** SOC 2 Type II (`declared`, report available under NDA).
* **Data & GDPR:** EU hosting, TLS 1.3, AES-256 (`declared`); DPA and subprocessors listed as public (links to be verified).
* **SLA & Limits:** 99.9% monthly uptime commitment; max 50 rules, 1 MB payload, 90-day logs.

---

## Output 2 — Prospect B: Private Clinic, 60 Employees (`REJECTED`)

### 1. Fit Check: Automatic Stop
```json
{
  "prospect": "B",
  "decision": "REJECTED",
  "non_fit_conditions_hit": [
    "health_data: processing patient health data",
    "on_premise: self-hosted server requirement"
  ],
  "matching_criteria": ["company_size: 60", "hubspot", "stripe"],
  "demo_generated": false,
  "pricing_generated": false
}
```

**Explanation to Buyer:** SyncFlow is not suitable for your clinic. Its specification explicitly excludes patient health data and on-premise hosting. Matching company size (60) and stack (HubSpot, Stripe) do not override these exclusions. Workflow traces and pricing are not generated.
