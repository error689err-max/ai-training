# Advanced Track — Cost Governance, FinOps & Anomaly Detection for GenAI

**Goal:** Turn LLM spend from an unpredictable bill into a governed, forecastable, and alertable system property. By the end you can implement per-tenant attribution, budget caps, anomaly detection, and automated optimization levers that keep cost within policy without constant human intervention.

**Why this matters:** A single poorly designed feature can cost tens of thousands of dollars per month. Without governance, cost surprises arrive after the invoice, not before. This chapter gives you the engineering controls that finance and leadership expect from a production GenAI system.

> **Setup assumed:** You have per-request cost logging (Chapter 8 Part C) and traces. You can emit custom metrics to a backend (Langfuse, Prometheus, CloudWatch, etc.).

**Suggested split:** Session 1 = Parts A–C (attribution, budgets, anomaly detection); Session 2 = Parts D–F (optimization automation, chargeback, forecasting) + deliverable.

---

## Part A — Per-Request & Per-Tenant Cost Attribution

**1. Cost must be attributed at request time, not after the invoice.**  
Every logged request must carry:
- `feature` or `product_line`
- `tenant_id` / `user_id`
- `model`
- `input_tokens`, `output_tokens`, `cost_usd`

This enables real-time dashboards and policy enforcement.

- *Build consequence:* You cannot govern what you cannot attribute.

**2. The cost attribution layer pattern.**  
Wrap every provider call with a small middleware that calculates and emits cost using the provider’s current pricing table (kept in a small JSON or database table that is updated when prices change).

- *Build consequence:* Cost becomes a first-class field in every trace and log, exactly like latency.

## Part B — Budgets, Caps & Throttling

**3. Three levels of cost control.**  
1. **Soft budget** — alert when 70% of monthly allocation is reached
2. **Hard cap** — reject or degrade new requests when the daily/tenant budget is exhausted
3. **Rate-limit by cost** — token-based rate limiting extended to “tokens per dollar” for expensive tenants

Implement the hard cap as a circuit-breaker-like guard that returns a graceful “budget exceeded” message.

- *Build consequence:* Cost governance is not “monitor and complain” — it is an active control that protects the business.

**4. Per-tenant cost quotas.**  
Store a `monthly_budget_usd` and `daily_budget_usd` per tenant. On every request, check remaining budget before calling the model. This is the LLM equivalent of API rate limiting but measured in dollars.

- *Build consequence:* One abusive or high-volume tenant cannot bankrupt the entire feature.

## Part C — Anomaly Detection on Cost

**5. Three cost anomaly signals.**  
1. **Sudden spike** — current hour cost > 3σ above 7-day rolling average
2. **Model price regression** — average cost per request increases > 20% with no corresponding quality gain
3. **Inefficient prompt drift** — input token count per request trends upward over days (prompt bloat)

Run these detectors on the same trace backend used for quality monitoring.

- *Build consequence:* You discover a 4× cost increase the same day it happens, not 30 days later on the invoice.

**6. Automated response to anomalies.**  
On detection:
- Page the on-call with the top 3 contributing features/tenants
- Automatically route new traffic to a cheaper model tier (if eval allows)
- Open a ticket with the exact prompt version and trace IDs that caused the spike

- *Build consequence:* Cost incidents are treated with the same urgency as latency or quality incidents.

## Part D — Automated Optimization Levers

**7. The cost optimization ladder (run automatically where safe).**  
1. Enable prompt caching on stable prefixes (zero code change)
2. Route easy requests (detected by cheap classifier) to smaller/faster model
3. Apply semantic cache for high-frequency stable questions
4. Trim retrieved context when `context_precision` remains high
5. Suggest prompt compression or summarization of history

Only steps 1–2 should be fully automatic; 3–5 require eval gate approval.

- *Build consequence:* Cost optimization becomes a background process, not a quarterly project.

## Part E — Chargeback, Showback & Forecasting

**8. Chargeback model.**  
At the end of each month, produce a report:
- Cost by feature / tenant / model
- Top 10 most expensive requests (with trace links)
- Month-over-month trend

Finance can then allocate budget correctly and teams can see the real cost of their features.

**9. Simple forecasting.**  
Use the last 30 days of per-request cost × projected traffic to produce a 3-month forecast. Update the forecast daily and alert when the projected monthly spend exceeds the approved budget by >15%.

- *Build consequence:* Leadership stops being surprised by GenAI bills.

## Part F — Governance Dashboard & Policy as Code

**10. The single pane of glass.**  
A dashboard that shows in real time:
- Current burn rate (USD/hour)
- Budget remaining per tenant
- Active anomalies
- Top cost drivers (features, models, tenants)
- Forecast vs actual

**11. Policy as code.**  
Store cost policies in Git:
```yaml
policies:
  - name: expensive-model-guard
    condition: model == "claude-sonnet-4-6" and cost_per_request > 0.05
    action: route_to_cheaper_model
```

The pipeline evaluates these policies on every request or on a schedule.

- *Build consequence:* Cost governance is versioned, reviewable, and auditable — exactly like security policies.

---

**Resources**
- Chapter 8 Part C (cost levers)
- adv-monitoring-drift-loop.md (trace-based monitoring)
- Cloud provider cost explorer + custom metrics examples
- OpenCost or Kubecost patterns adapted for LLM spend

**Hands-on tasks**
1. Add per-tenant cost attribution to an existing feature.
2. Implement a hard daily budget cap that gracefully degrades when exceeded.
3. Build a cost anomaly detector that pages on a 3σ spike.
4. Add automatic prompt-caching + model-tiering as background optimizations.
5. Produce a chargeback report and a 30-day forecast for your feature.

**Questions**

*Check understanding*
1. Why must cost be calculated and attributed at request time?
2. Name the three levels of cost control.
3. What are the three cost anomaly signals?
4. Which optimization levers can be fully automatic?
5. What is the difference between chargeback and showback?

*Apply it*
6. A new feature is projected to cost $18k/month. The approved budget is $12k. What automated controls would you put in place?
7. Your average cost per request jumped from $0.012 to $0.048 overnight with no deploy. Walk through the diagnosis steps.

*Stretch*
8. Design a policy-as-code rule that automatically downgrades traffic when a tenant exceeds 80% of its monthly budget.
9. How would you forecast cost for a new agentic feature that has non-linear token growth?

**Answer key** (high-level)
1. Post-invoice attribution is too late; real-time attribution enables throttling and alerting.
2. Soft budget (alert), hard cap (reject/degrade), rate-limit by cost.
3. Sudden spike, model price regression, prompt bloat (input token trend).
4. Prompt caching and easy-request routing to smaller models.
5. Chargeback = actual billing to teams; showback = visibility only.

**Deliverable:** A cost governance kit for one feature containing:
- Per-request + per-tenant cost attribution
- Hard budget cap with graceful degradation
- Anomaly detector + alerting
- Automated optimization levers (at least caching + tiering)
- Monthly chargeback report + 3-month forecast
- Policy-as-code example

**Daily update:** one line — e.g., “FinOps kit deployed: per-tenant attribution live; $500 daily cap with degradation; anomaly detector caught 4.2× spike on tenant ‘acme’ (prompt bloat); automatic caching saved 37% this week; forecast updated.”

**Time:** ~2 sessions.