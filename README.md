# EvalGate — Agent Regression & Routing Eval Harness

**Cost optimization without evals is just guesswork.** Switching traffic from a flagship model to a mid-tier or budget model only improves unit economics if *cost per correct answer* drops without breaking accuracy, schema validity, or high-stakes edge cases.

**EvalGate** is a zero-dependency, browser-based evaluation dashboard that compares a **Flagship baseline** against candidate routing policies across a representative **12-case enterprise golden dataset**—and gates rollout with an exportable JSON eval receipt.

- **Live Demo (GitHub Pages):** https://megs2284.github.io/evalgate-ai-evals/
- **Companion Repos (The Enterprise AI Product Triad):**
  1. **[TokenomicsLab Org](https://github.com/megs2284/tokenomics-lab-for-pms)** — *Models the savings* (caching, output caps, model routing, batching).
  2. **EvalGate** *(this repo)* — *Proves quality didn’t regress* (accuracy, schema adherence, latency, cost/1K).
  3. **[PauseButton](https://github.com/megs2284/pausebutton-ai-guardrails)** — *Governs the rollout* (deterministic Green/Yellow/Red approval gates with `receipts.json`).

## What You Can Test
- **3 Routing Strategies:** Compare **All Flagship**, **Confidence-Gated**, and **Aggressive Budget** policies side by side.
- **Configurable Quality Gates:** Adjust **Min Accuracy Threshold** (`70%–100%`) and **Max Regression Tolerance** (`0–4 cases`) to see the live gate verdict flip between `GREEN` (auto-pass to PauseButton), `YELLOW` (escalate to human review), and `RED` (block rollout).
- **Regression Filtering:** Toggle **Filter: Regressions Only** to isolate exactly which edge cases failed accuracy or JSON schema validation under cheaper routing.
- **Export Eval Receipt (JSON):** Copies a structured snapshot of accuracy, regressions, schema pass rate, cost/1K, savings vs. baseline, and gate verdict for PRD reviews or CI/CD handoffs.

## Sample Golden Dataset Breakdown
| Category | Example Tasks | Complexity | Where Budget Routing Breaks |
| :--- | :--- | :--- | :--- |
| Classification & Formatting | Billing vs. tech intent, CRM summary, JSON extraction, translation | Low | Typically holds parity cleanly |
| Policy & Extraction | PII detection, churn-risk tagging, exact policy-clause citation | Medium | Occasional drift on nuanced clauses |
| High-Stakes Reasoning | Refund disputes over $500, multi-hop SLA credit exceptions | High | Requires escalation to Flagship tier |

## Production Caveats (What Changes Beyond the Prototype)
This single-file prototype uses static mock evaluation data for zero-friction cross-functional reviews. In production, you would pair this workflow with:
- **Live gateway traces & continuous golden-set updates** pulled from real user escalations.
- **Automated LLM-as-a-judge + deterministic schema validators** wired into CI/CD before prompt or router changes ship.
- **Per-intent confidence thresholds** so ambiguous queries automatically fall back to a higher tier.

## Quick Start
Open `index.html` locally in any browser—no build tools, package installs, or API keys required—or use the hosted GitHub Pages link above.

## Author
Built by **Megha Verma** — Enterprise AI & Platform Product Leader focused on agentic workflows, HITL governance, evaluations, and FinOps guardrails.
