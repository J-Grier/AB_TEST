# Causal A/B Testing Deep Dive
### A Production-Grade Experimentation Case Study

# Executive Summary
This project presents an end-to-end causal A/B testing workflow designed to reflect how experiments are actually run in production environments.

Rather than stopping at statistical significance, the analysis emphasizes experimental validity, guardrails, iterative design correction, and disciplined shipping decisions. Multiple experiment iterations are intentionally documented to show how real-world constraints—such as stability regressions and platform-specific risk—shape outcomes.

The project is structured to directly answer:
“Tell me about an experiment you ran.”

---
### P — Purpose

The purpose of this project is to demonstrate how causal A/B testing functions as a **decision-making system**, not just a statistical exercise.

In real product environments, experiments often fail due to:
- Randomization errors (e.g., sample ratio mismatch)
- Instrumentation and logging issues
- Heavy-tailed metrics that inflate variance
- Guardrail violations that block shipping despite positive lift
- Segment-specific risks hidden by aggregate results

This project focuses on how to:
- Detect and diagnose these failures
- Iterate on experimental design and rollout strategy
- Make defensible ship / no-ship decisions under constraints

---

### A — Analysis

Data and Design
- Synthetic data is used to guarantee true randomization and to surface known experimentation failure modes.
- Unit of randomization: user
- Assignment: deterministic, stratified randomization (device × region)
- Analysis population: intent-to-treat (ITT)
- Pre-period and post-period windows included for variance reduction
- Outcome distribution intentionally heavy-tailed to reflect real revenue behavior

Metrics
Primary metric:
- CUPED-adjusted revenue per user (post-period)

Guardrails:
- Crash rate (post-period)
- Logging completeness (missing revenue events)

Only the primary metric determines success; guardrails must remain within tolerance for any ship decision.

Statistical Methods
- SRM tests and balance checks for validity
- Diff-in-means estimation using Welch t-tests
- Variance reduction via CUPED
- Robustness checks for heavy-tailed outcomes
- Segment-level guardrail evaluation
- Ramp-based stop-loss logic

---

### C — Choice

Pre-Registered Decision Rules
All success criteria are defined before results are observed.

- Minimum detectable lift: +0.5%
- Crash rate increase threshold: +0.05 percentage points
- Logging missingness difference: ≤ 0.2 percentage points
- 95% confidence intervals
- No post-hoc metric substitution

Decision Structure
- Early ramp stages (10%, 25%) are treated as **safety gates**, not success declarations
- Final ship decision is evaluated at 50% exposure
- Guardrail violations block shipping regardless of primary metric performance

Iteration Outcomes
- Iteration 1: Debug run → invalid due to SRM and logging differences
- Iteration 2: Clean design → lift observed, stability violated
- Iteration 3: Stratified ramp → risk concentrated on Android
- Iteration 4: Full Android gating → stability restored, lift lost
- Iteration 5: Partial Android exposure → lift partially recovered
- Iteration 6: Two-tier ramp with mitigation → ship criteria met

The final ship decision is made only when **both causal lift and operational safety** are satisfied.

---

### E — Execution (Strategy)

Final Rollout Strategy
- Ship using a partial Android exposure policy
- Maintain deterministic assignment and ITT analysis
- Enforce segment-level guardrails
- Monitor stability metrics continuously during rollout

Post-Ship Monitoring
At 100% assignment, causal inference is no longer possible. Metrics are monitored operationally only:

- Exposure rate reflects rollout policy
- Crash rates tracked overall and by platform
- Revenue monitored for anomaly detection, not attribution

Follow-Up Plan
- Maintain partial Android exposure until platform-specific remediation is validated
- Run a targeted Android-only confirmation experiment after fixes
- Gradually expand exposure as guardrails allow

---

# Key Takeaways

- A/B testing is an iterative system, not a single comparison
- Most experiment failures are operational, not statistical
- Guardrails are constraints, not tradeoffs
- Early ramps exist to prevent harm, not to declare success
- Treatment modification is often required before shipping
- Pre-registered decision rules enable confident “do not ship” calls
- Segment-aware rollout strategies are common in production systems

---

How to Run
Open the notebook and run all cells top to bottom.
No external data dependencies are required.

---

Audience
This project is intended for:
- Product experimentation teams
- Data scientists and applied researchers
- Interviews in product analytics, experimentation, and causal inference roles
