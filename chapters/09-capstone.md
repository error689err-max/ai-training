# Chapter 9 — Capstone Project: Ship a Production-Grade LLM Feature

**Goal:** Take everything you have learned across Chapters 1–8 and the Advanced Track and ship one complete, defensible, production-ready LLM feature. The feature must include a running service, a permanent eval set, traces, monitoring, resilience, a one-page design-decision log, and a clear “Definition of Done.” You will be graded on **integration quality, production readiness, and the rigor of your defense** — not on novelty or complexity.

**Why this matters:** This is the moment the curriculum becomes real. You have built pieces in isolation; now you must wire them into a system that can survive real users, real cost, real failures, and real change. The capstone forces you to make the trade-off decisions a Gen-AI System Engineer faces every day and to document why you made them.

> **Setup assumed:** You have completed Chapters 1–8 plus the key advanced chapters (Architecture, Security, Monitoring, Deployment grafts). You already have working artifacts from RAG (Ch4), Agents (Ch5), Evaluation (Ch7), and Deployment (Ch8). All code is Python + provider SDKs (Anthropic/OpenAI). Docker is available for any services you run.

**Suggested split:**  
Session 1 = Parts A–C (choose brief, ground it, choose control flow)  
Session 2 = Parts D–F (prove with numbers, production shape, defend it) + final deliverable

---

## Part A — Choose Your Brief (Defaults-First)

You must pick **one** of the three production briefs below. Each comes with a free public corpus, a happy-path requirement, and a hard “must refuse” line.

**Brief 1 — Docs Copilot (Recommended default)**  
- Corpus: Public documentation of a popular open-source project (e.g., FastAPI docs or LangChain docs).  
- Happy path: Answer questions grounded in the docs with citations.  
- Must refuse: Questions about topics not present in the corpus or that would require external knowledge.

**Brief 2 — Research Agent**  
- Corpus: A curated set of 50–100 recent arXiv papers in one narrow domain.  
- Happy path: Multi-step research that uses tools to fetch, summarize, and synthesize.  
- Must refuse: Hallucinated citations or answers outside the provided papers.

**Brief 3 — Structured Extractor + Reviewer**  
- Corpus: A collection of invoices, contracts, or medical notes (synthetic but realistic).  
- Happy path: Extract structured fields + reviewer that validates totals, dates, and policy compliance.  
- Must refuse: Extraction that violates the schema or policy rules.

**Output of this Part:** Create `SCOPE.md` containing:
- Which brief you chose and why
- The exact “must refuse” contract (one sentence)
- Target traffic assumptions (e.g., 500 requests/day)
- Rough monthly cost target

- *Build consequence:* Choosing the right scope prevents “agent-washing” and keeps the project shippable in the allotted time.

## Part B — Ground It (RAG or Tool Use)

Point your retrieval or tool system at the real corpus. Implement the **refusal contract** as a checkable behavior:
- Every answer must cite sources that exist in the corpus.
- If no relevant context exists, the system must refuse with a clear message.

Reuse your existing `retrieve()` or agent loop from Chapters 4/5. Add the minimal guardrails needed to enforce the refusal contract.

- *Build consequence:* Grounding + refusal is the single most important production property. If you cannot prove this behavior, the feature is not ready.

## Part C — Choose Control Flow (Workflow vs Agent)

Fill a decision table and justify the **least-autonomous** shape that works:

| Step                  | Why an agent is unnecessary | Chosen shape          | Justification |
|-----------------------|-----------------------------|-----------------------|---------------|
| Query understanding   | Deterministic classification works | Single call           | ...           |
| Retrieval             | Pure code                   | Deterministic function| ...           |
| Answer generation     | ...                         | ...                   | ...           |
| Validation            | ...                         | ...                   | ...           |

Push work as far down the ladder as possible. Name the anti-pattern you avoided.

- *Build consequence:* Most production systems are 80% deterministic workflow. An agent should be the exception, not the default.

## Part D — Prove It With Numbers

Build a permanent **≥15-case eval set** (use the feedback-loop pattern from Ch7).  
Metrics must match output shape:
- Faithfulness + citation accuracy for Docs Copilot
- Tool-success rate + final answer quality for Research Agent
- Field-level F1 + policy-violation rate for Structured Extractor

Run a baseline, then make **one deliberate change** that moves the primary metric by a measurable amount. Document the before/after numbers.

- *Build consequence:* “It looks good” is not evidence. You must show that a change improved a real number.

## Part E — Production Shape

Turn the feature into a real service:
- Client → your backend (key server-side)
- Full request logging + OTel GenAI spans (parent + child)
- Retry + timeout + circuit breaker + fallback (the full resilience stack from Ch8)
- Streaming where appropriate
- Per-request cost, latency, and prompt-version logging
- Shadow or canary path for at least one change

Demonstrate a forced failure (429, timeout, or hard-down) and show graceful degradation.

- *Build consequence:* A notebook that works for one user is not production. The service must survive concurrency, cost, and failure.

## Part F — Defend It

Write a **one-page design-decision log** (minimum 5 decisions) in the format:

| Decision | What you chose | Build consequence | Rejected alternative | Why rejected |
|----------|----------------|-------------------|----------------------|--------------|
| Control flow | Workflow of 4 boxes | Testable, cheap, observable | Full agent | Would have hidden failures and increased cost 4× |

**Self-score** against the rubric below. Tick the binary **Definition of Done** checklist.

**Rubric (weighted):**
- Grounding & refusal contract (25%)
- Right-sized control flow (20%)
- Evaluation rigor & measurable improvement (20%)
- Production shape & resilience (20%)
- Defense quality & documentation (15%)

**Definition of Done (all must be true):**
- [ ] Running HTTP endpoint with key server-side
- [ ] ≥15-case eval set with baseline + improved metric
- [ ] Full resilience stack exercised with forced failure
- [ ] Traces + cost/latency logging
- [ ] One-page design-decision log
- [ ] Self-score + signed Definition of Done

- *Build consequence:* Shipping without a written defense means you cannot explain your choices to stakeholders or future maintainers.

---

**Resources**
- All prior chapters and advanced-track files
- Your own artifacts from RAG, Agents, Evaluation, and Deployment
- OpenTelemetry GenAI semantic conventions
- Langfuse / Arize Phoenix / Helicone (for traces and scores)

**Hands-on tasks**
1. Create `SCOPE.md` and get it reviewed (peer or self).
2. Implement grounding + refusal contract and demonstrate it with 5 test cases.
3. Build the decision table and implement the chosen control flow.
4. Create the permanent eval set and show a measurable improvement.
5. Stand up the production endpoint with the full resilience stack.
6. Run the forced-failure test and log the outcome.
7. Write the design-decision log and complete the rubric + Definition of Done.

**Questions**

*Check understanding*
1. What are the three possible briefs and the hard refusal line for each?
2. Why must the refusal contract be checkable rather than “the model usually refuses”?
3. Name the four columns of the decision table and what each represents.
4. What is the minimum size of the eval set and why must it be permanent?
5. List the five items in the Definition of Done.

*Apply it*
6. A teammate wants to use a full autonomous agent for the Docs Copilot. Write the counter-argument using the decision table format.
7. Your faithfulness score is 0.78. You change the reranker and it becomes 0.91. What must you do next before shipping?
8. The provider returns 429s under load. Walk through exactly which layers of the resilience stack fire and in what order.

*Stretch*
9. Design a second brief that reuses 70% of the artifacts from your first capstone.
10. Your design-decision log has only three entries. What two additional decisions are almost always missing in capstones and why must they be documented?

**Answer key** (high-level)
1. Docs Copilot (refuse out-of-corpus), Research Agent (refuse hallucinated citations), Structured Extractor (refuse schema/policy violations).
2. “Usually” is not testable or auditable; a checkable contract can be unit-tested and monitored.
3. Step | Why agent unnecessary | Chosen shape | Justification.
4. 15 cases; it becomes the permanent regression suite for the lifetime of the feature.
5. Running endpoint, eval set with improvement, resilience stack exercised, traces+logging, design log + DoD.

**Deliverable**  
One complete, running feature consisting of:
- `SCOPE.md`
- Working backend endpoint (Dockerized if possible)
- Permanent ≥15-case eval set + before/after numbers
- Full traces + logging
- Exercised resilience stack with proof
- One-page design-decision log
- Completed rubric self-score + signed Definition of Done

**Daily update:** one line — e.g., “Capstone Docs Copilot: SCOPE.md written; refusal contract passing 5/5 tests; eval set at 18 cases, faithfulness improved from 0.81 → 0.93 after reranker; resilience stack forced-failure test passed; design log 6 decisions.”

**Time:** ~3–4 working sessions (spread over 1–2 weeks). The capstone is the final integration exercise before the program ends.