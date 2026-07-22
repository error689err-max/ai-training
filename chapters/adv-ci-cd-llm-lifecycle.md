# Advanced Track — CI/CD & Artifact Lifecycle for LLM Systems

**Goal:** Treat prompts, models, eval sets, and guardrails as first-class deployable artifacts with the same rigor as code. By the end you can build a GitOps-style pipeline that runs eval gates, versions everything, supports instant rollback, and prevents silent regressions in production.

**Why this matters:** Most LLM production incidents are caused by untracked prompt or model changes. Without CI/CD, “I just tweaked the system prompt” becomes a 3 a.m. outage. This chapter turns the conceptual “prompt is a deployable artifact” from Chapter 8 into an automated, auditable reality.

> **Setup assumed:** You have a deployed LLM feature (Chapter 8) that already emits traces and logs prompt version + model. You can run GitHub Actions / GitLab CI or an equivalent. Docker is available.

**Suggested split:** Session 1 = Parts A–C (artifact inventory, pipeline stages, eval gate); Session 2 = Parts D–F (rollback, canary automation, multi-environment) + deliverable.

---

## Part A — The Artifact Inventory

**1. Everything that affects behavior must be versioned.**  
List of first-class artifacts:
- Prompts (system + few-shot templates)
- Model pins (exact provider + version string)
- Eval sets (the permanent regression suite)
- Guardrail configurations (redaction rules, injection classifiers, output sanitizers)
- Retrieval configuration (chunk size, k, reranker, metadata filters)
- Few-shot examples

Each must live in Git with a clear owner and review process.

- *Build consequence:* If it is not in Git and versioned, it will eventually cause an incident that cannot be reproduced.

**2. The single source of truth rule.**  
The version in Git (plus the eval score attached to that commit) is the only truth. Never edit prompts directly in the provider console or in production.

- *Build consequence:* “Which prompt is live right now?” must be answerable in < 10 seconds by looking at Git.

## Part B — The CI/CD Pipeline Stages

**3. The mandatory stages for every change.**  
1. **Lint & schema check** (prompt templates are valid, no secrets, model name is pinned)
2. **Offline eval gate** — run the permanent eval set; fail the pipeline if any metric regresses beyond threshold
3. **Security / PII scan** (run redaction + injection classifiers on the prompt and any new few-shots)
4. **Build & package** (Docker image or serverless bundle that includes the exact prompt version)
5. **Deploy to staging** (shadow mode or canary)
6. **Production canary / gradual rollout** (with automated rollback on SLO breach)
7. **Post-deploy verification** (run probe set + online judge sample)

- *Build consequence:* Every change that reaches users must have passed an automated eval gate. Manual “looks good” is not acceptable.

**4. Eval gate implementation pattern.**  
```yaml
# .github/workflows/llm-deploy.yml
- name: Run eval gate
  run: |
    python -m eval.run --prompt-version ${{ github.sha }} \
      --threshold faithfulness=0.90 context_precision=0.85
  # Fail the job if any metric drops below threshold
```

The eval script must be deterministic and use the same judge that runs in production.

- *Build consequence:* The gate is the only thing standing between a bad prompt and users.

## Part C — Versioning & Rollback Mechanics

**5. Semantic versioning for prompts.**  
Use `MAJOR.MINOR.PATCH` where:
- MAJOR = breaking change to refusal contract or output schema
- MINOR = new capability or improved few-shots
- PATCH = wording tweak that does not change behavior

Attach the eval score to every tag.

**6. Instant rollback.**  
Because the prompt lives in the deployed artifact (or as a config map), rolling back is a single `git revert` + redeploy or a config flip. The previous version already has a known eval score.

- *Build consequence:* You should be able to roll back any prompt change in under 2 minutes.

## Part D — Automated Canary & Shadow Integration

**7. Wire the pipeline to the Chapter 8 rollout ladder.**  
After the eval gate passes:
- Deploy to shadow (replay live traffic, score with online judge)
- If shadow passes quality bar → 5% canary
- Watch the four production metrics (quality, latency, cost, error rate)
- Automatic rollback on SLO breach or rising refusal rate

- *Build consequence:* The pipeline now owns the entire safe-release process.

## Part E — Multi-Environment & Promotion

**8. Three environments minimum.**  
- `dev` — fast iteration, relaxed gates
- `staging` — full eval gate + shadow
- `prod` — canary + monitoring

Promotion between environments is gated by the same eval set (with environment-specific thresholds if needed).

**9. Model deprecation automation.**  
When a provider announces deprecation, the pipeline should:
- Fail new deploys that still use the old model
- Trigger a migration PR that updates the pin and re-runs the eval gate

- *Build consequence:* You never wake up to a surprise model retirement.

## Part F — Observability of the Pipeline Itself

**10. Pipeline metrics that matter.**  
- Eval gate pass rate over time
- Time from commit to production
- Number of rollbacks per week
- “Which commit introduced this regression?” traceability (link every production trace back to the exact Git SHA of the prompt)

- *Build consequence:* You can answer “when did quality drop and which change caused it?” in seconds.

---

**Resources**
- Chapter 8 (Parts E & G) — prompt versioning and shadow/canary
- Chapter 7 (eval gate and permanent eval set)
- GitHub Actions / GitLab CI examples for LLM workloads
- OpenTelemetry GenAI + trace-to-commit linking patterns

**Hands-on tasks**
1. Inventory all artifacts for one of your existing features and put them under Git with clear owners.
2. Implement the eval-gate stage in a CI pipeline (fail the job on regression).
3. Add prompt-version tagging and a one-click rollback mechanism.
4. Wire the pipeline to trigger a shadow deployment and automatic canary on success.
5. Demonstrate a forced rollback within 2 minutes of a bad change.

**Questions**

*Check understanding*
1. Why must prompts live in Git rather than a provider console?
2. Name the seven mandatory CI/CD stages.
3. What does semantic versioning mean for prompts?
4. How does the eval gate prevent silent regressions?
5. What is the maximum acceptable time for a production rollback?

*Apply it*
6. A teammate wants to edit the system prompt directly in production “just to test.” Write the policy response.
7. Your eval gate is passing but production quality dropped after a deploy. What two things are most likely missing from your pipeline?

*Stretch*
8. Design a pipeline that automatically creates a migration PR when a model is deprecated.
9. How would you extend the pipeline to support A/B testing of two prompt versions in production?

**Answer key** (high-level)
1. Untracked changes cause un-reproducible incidents; Git gives audit, review, and instant rollback.
2. Lint → Eval gate → Security scan → Build → Staging → Canary → Post-deploy verification.
3. MAJOR = breaking contract change; MINOR = capability; PATCH = wording.
4. It runs the permanent regression suite on every change and blocks deployment on failure.
5. < 2 minutes (single git revert or config flip).

**Deliverable:** A working CI/CD pipeline (GitHub Actions or equivalent) for one LLM feature that includes:
- Artifact inventory in Git
- Automated eval gate that fails the pipeline on regression
- Prompt versioning + one-click rollback
- Shadow → canary promotion
- Pipeline dashboard showing gate pass rate and rollback count

**Daily update:** one line — e.g., “CI/CD pipeline live: eval gate blocks bad prompt (faithfulness 0.87 < 0.90); rollback tested in 47 seconds; shadow canary now automatic on gate pass.”

**Time:** ~2 sessions.