# Advanced Track — SLOs, SLIs & Error Budgets for LLM Features

**Goal:** Define, measure, and operate against Service Level Objectives that are meaningful for LLM systems. By the end you can write LLM-specific SLOs, calculate error budgets, and use them to drive rollback and prioritization decisions.

**Why this matters:** Traditional backend SLOs (availability, latency) are necessary but insufficient for GenAI. A feature can be 99.9% available yet deliver low-quality or hallucinated answers. This chapter gives you the quality, cost, and reliability SLOs that actually protect the user experience.

> **Setup assumed:** You have the four core production metrics from Chapter 8 (quality, latency, cost, error rate) and traces. You can emit custom metrics and alerts.

**Suggested split:** Session 1 = Parts A–C (SLI definitions, SLO targets, error budget calculation); Session 2 = Parts D–F (budget-driven decisions, multi-metric SLOs, tooling) + deliverable.

---

## Part A — LLM-Specific SLIs

**1. The four mandatory SLIs for every LLM feature.**  
1. **Quality SLI** — % of responses that pass the validated faithfulness / groundedness judge (or citation accuracy for RAG)
2. **Latency SLI** — p95 or p99 end-to-end latency (TTFT for streaming features)
3. **Cost SLI** — average cost per request (or cost per successful answer)
4. **Reliability SLI** — % of requests that complete without error or refusal (excluding intentional refusals)

- *Build consequence:* These four replace the generic “availability” SLI for GenAI.

**2. How to measure each SLI from traces.**  
- Quality → attach judge score to every sampled trace
- Latency → use the parent span duration
- Cost → sum `cost_usd` from child inference spans
- Reliability → count traces that end with success vs. error/refusal

- *Build consequence:* All four SLIs are derivable from the same trace data you already emit.

## Part B — Setting Realistic SLO Targets

**3. The defaults-first target ladder.**  
Start with these conservative targets and tighten only after you have data:

| SLI          | Starter Target | Good Target | Excellent Target |
|--------------|----------------|-------------|------------------|
| Quality      | ≥ 85%          | ≥ 92%       | ≥ 96%            |
| p95 Latency  | ≤ 4.0 s        | ≤ 2.5 s     | ≤ 1.5 s          |
| Cost/request | ≤ $0.03        | ≤ $0.015    | ≤ $0.008         |
| Reliability  | ≥ 99.0%        | ≥ 99.5%     | ≥ 99.9%          |

Adjust based on your eval set and user expectations.

- *Build consequence:* Unrealistic targets cause constant paging; too-loose targets hide problems.

**4. The “good enough for now” rule.**  
Never set an SLO tighter than what your current eval set and production data actually achieve. Improve the system first, then raise the bar.

- *Build consequence:* SLOs are commitments, not aspirations.

## Part C — Error Budget Calculation & Consumption

**5. Error budget formula.**  
`Error Budget = (1 - SLO target) × total requests in period`

Example (monthly, 99.5% reliability SLO, 1M requests):
- Allowed errors = 0.005 × 1,000,000 = 5,000 errors

Track consumption daily. When you have burned 50% of the budget with 10 days left in the month, you are in danger.

- *Build consequence:* Error budget turns “we had some failures” into a quantifiable, actionable number.

**6. Fast vs slow budget burn.**  
- Fast burn (budget exhausted in < 3 days) → immediate rollback or feature disable
- Slow burn → investigate root cause and fix before next release

- *Build consequence:* The budget tells you whether to panic or plan.

## Part D — Using Error Budgets to Drive Decisions

**7. The three error-budget policies.**  
1. **No new features when budget < 30% remaining** (protect reliability)
2. **Automatic rollback on fast burn** (protect users)
3. **SLO review before every major release** (force quality discussion)

These policies are stored as code and enforced by the CI/CD pipeline.

- *Build consequence:* Error budgets become the objective mechanism that prevents “just one more feature” from destroying reliability.

**8. Multi-metric composite SLO.**  
A single feature can have multiple SLOs. The overall availability is the **minimum** of all individual SLOs (or a weighted combination). Example:
- If quality SLO is 92% and reliability SLO is 99.5%, the feature is only as reliable as its weakest link.

- *Build consequence:* You cannot trade quality for reliability or vice versa.

## Part E — Tooling & Alerting on Error Budgets

**9. Burn-rate alerts.**  
Alert when:
- 1-hour burn rate > 2× normal (fast burn)
- 24-hour burn rate projects to exhaust monthly budget before month end

Use the same observability backend (Langfuse, Phoenix, etc.) that already holds your traces and scores.

**10. Error budget dashboard.**  
One screen showing:
- Current budget remaining for each SLI
- Burn rate (hourly, daily)
- Top contributors to budget consumption (feature, tenant, model)
- Time to exhaustion at current rate

- *Build consequence:* The team sees the health of the system in the same language used by leadership.

## Part F — SLO Reviews & Continuous Improvement

**11. Monthly SLO review ritual.**  
- Did we meet all SLOs?
- Which SLIs consumed the most budget?
- Should any target be raised or lowered?
- What engineering work is required to improve the weakest SLI?

Document decisions and feed improvements back into the eval set and architecture.

- *Build consequence:* SLOs are living commitments that drive the roadmap, not static numbers.

---

**Resources**
- Chapter 8 (four production metrics)
- adv-monitoring-drift-loop.md (continuous improvement loop)
- Google SRE workbook chapters on error budgets (adapted to LLM context)
- OpenTelemetry + custom metric examples for LLM SLIs

**Hands-on tasks**
1. Define the four SLIs and realistic targets for one of your features.
2. Implement error budget calculation and a burn-rate alert.
3. Add a policy that blocks new deploys when any error budget is < 30%.
4. Build a dashboard showing budget remaining and top budget consumers.
5. Run a monthly SLO review and produce a one-page improvement plan.

**Questions**

*Check understanding*
1. What are the four mandatory LLM SLIs?
2. Why should you never set an SLO tighter than current performance?
3. How do you calculate monthly error budget?
4. What is a fast-burn vs slow-burn response?
5. Why is the overall SLO the minimum of all individual SLOs?

*Apply it*
6. Quality is at 88% (target 92%) and reliability is at 99.8% (target 99.5%). Which error budget is being consumed faster and what should you do?
7. You have burned 70% of the quality error budget with 12 days left in the month. Write the incident response.

*Stretch*
8. Design a composite SLO that weights quality at 60% and latency at 40%.
9. How would you adapt error budgets for a multi-tenant platform where different tenants have different SLOs?

**Answer key** (high-level)
1. Quality, Latency (p95/p99), Cost per request, Reliability.
2. SLOs are promises; setting unreachable targets causes constant failure and alert fatigue.
3. (1 – target) × total requests in the period.
4. Fast burn → immediate action/rollback; slow burn → planned fix.
5. The feature is only as good as its weakest dimension.

**Deliverable:** An SLO governance kit containing:
- Four defined SLIs with targets for one feature
- Error budget calculation + burn-rate alerts
- Policy that blocks deploys on low budget
- Error budget dashboard
- One-page monthly SLO review template + example output

**Daily update:** one line — e.g., “SLOs defined: quality 92%, p95 latency 2.5s, cost $0.015, reliability 99.5%; error budget live with burn-rate alerts; deploy blocked at <30% budget; dashboard shows quality budget at 42% remaining.”

**Time:** ~2 sessions.