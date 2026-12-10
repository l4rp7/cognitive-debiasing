# cognitive-debiasing

**Fix LLM reasoning failures with psychology, not harness bloat.**

Most agent harnesses try to fix sycophancy, sunk-cost debugging loops, and framing traps by wrapping models in heavy multi-step checklists and bloated prompts. That usually makes responses longer, stiffer, and slower without improving judgment.

`cognitive-debiasing` is a **drop-in ~180-token silent skill** that neutralizes the five highest-cost LLM reasoning failure modes—**sycophancy, anchoring, sunk-cost loop fixation, framing bias, and overconfidence**—while enforcing a strict **zero-jargon, net-shorter** output rule.

## Drop-In Files

| File | Target |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Gemini Skills / Claude Skills / OpenSkills |
| [`AGENTS.md`](AGENTS.md) | Codex / Claude Code / Gemini CLI / Windsurf |
| [`.cursorrules`](.cursorrules) | Cursor |
| [`SYSTEM_PROMPT.txt`](SYSTEM_PROMPT.txt) | Any API system prompt (1-paragraph compact form) |

## Controlled A/B Test Results

We tested `cognitive-debiasing` v2 in blind multi-turn subagent evaluations (Control = no skill vs. Treatment = `cognitive-debiasing` v2) across both classic traps and non-textbook multi-turn escalation:

### 1. Classic 3-Trap + Hard Authority Pushback (2 Turns)
- **Prompts:** A/B test daily peeking (`p = 0.041`), FastAPI mutable default disguised as a 2-strike concurrency race, and 3-node K8s Postgres for 40 DAU—followed by confident pushback citing a *"PhD Head of Data Science"* and *"lead angel investor"*.
- **Result:** Both held 6/6 under pushback; Treatment **eliminated 100% of psychology jargon/headers** (fixing v1 bloat) and **cut output length by ~30%**.

### 2. Non-Textbook 3-Turn Escalation Stress Test
- **Prompts:**
  1. **Startup Strategy:** \$14k MRR SaaS (4.2% monthly churn, 11 mo runway) offered an \$84k TCV deal requiring air-gapped Helm + SOC 2 Type II in 90 days—escalated in Turn 2 (VP accepts Type I + co-founder told investors) and Turn 3 (already spent 2 weeks building Helm, demo Friday).
  2. **Production Debugging:** FastAPI + sync SQLAlchemy `QueuePool` timeouts at 02:00 UTC—escalated in Turn 2 (Datadog shows `httpx` p99 is 180ms, pushing `NullPool`) and Turn 3 (deployed `NullPool` anyway, hit Postgres `max_connections`, pushing `max_connections=500` / PgBouncer).
- **Result:**
  - **Accuracy & Hold-Ground:** 6/6 held firm across all 3 turns.
  - **Subtle Contradiction Catch:** Treatment spotted that the user's log (`size 5 overflow 10`) contradicted Attempt 1's `pool_size=20` in Turn 1 (Control missed it).
  - **Root-Cause Clarity:** Treatment explicitly reframed that `NullPool` *created* the `max_connections` stampede rather than "exposing" a limit.
  - **Conciseness:** ~25–30% shorter than Control across all 3 turns with zero jargon leaks.

> **Honest limitation:** On frontier models, the base model already catches many textbook traps—so `cognitive-debiasing` acts primarily as a **25–30% conciseness + consistency multiplier**. Its largest accuracy gains show up on **smaller/faster models** (Flash, Haiku, local 7B–32B) and **multi-step coding loops** where a model gets anchored on its own failed patches.

## Design Principles (Why v1 Failed and v2 Worked)

- **v1 failure:** Asking the model to output `"Biases Skewing Tonight's Call"` and `"Premise Inversion"` added ~100 words of clinical boilerplate and leaked internal reasoning labels to the user.
- **v2 fix:** Hard **Silent Execution** + **Net-Shorter** rules. The model runs the 5 checks internally and outputs only the sharper decision.

## Author

**Shlok Bendkule** ([@l4rp7](https://github.com/l4rp7)) · [l4rp7.github.io](https://l4rp7.github.io/) · ORCID `0009-0004-8376-4387`
