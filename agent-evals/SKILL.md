---
name: agent-evals
description: "Design, build, audit, and maintain evaluations (evals) for AI agents, based on Anthropic's engineering guide 'Demystifying evals for AI agents' (Jan 2026). Use when the user wants to create an eval suite for an agent, write test tasks or graders, choose between code/LLM/human graders, pick pass@k vs pass^k, debug flaky or suspicious eval scores, decide capability vs regression evals, or review an existing eval harness. Triggers: 'agent evals', 'build evals', 'eval suite', 'LLM-as-judge', 'grader', 'pass@k', 'regression eval', '/agent-evals'."
---

# Agent Evals

A working protocol for building evals for AI agents, distilled from Anthropic's engineering post
[Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
(Jan 9, 2026 — Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe).

The core idea: agents act over many turns (tool calls, state changes, adapting to intermediate
results), which makes them useful **and** hard to evaluate. Without evals, teams get stuck in
reactive loops — finding problems in production, where fixing one breaks another. Evals make
regressions and behaviour changes visible before users see them.

## Modes

Figure out which mode the user needs, then follow the matching section:

| User says… | Mode |
|---|---|
| "Help me build evals for my agent", "we have no evals" | **Build** → Roadmap (Steps 0–8) |
| "Write graders / a rubric for X" | **Grader design** → Graders section |
| "Our eval score is weird / dropped / stuck at 0% or 100%" | **Audit** → Audit checklist |
| "Review our eval setup" | **Review** → Audit checklist + Roadmap gaps |

Always inspect the actual agent code, harness, and any existing tasks in the repo before proposing anything.

---

## Vocabulary (use these terms consistently)

- **Task** (test case): one test with defined inputs and success criteria.
- **Trial**: one attempt at a task. Run several, because agent output varies.
- **Grader**: logic scoring one aspect of performance. A task can have several graders, each with several assertions.
- **Transcript** (trace/trajectory): full record of a trial — outputs, tool calls, reasoning, intermediate results (for the Claude API: the final messages array).
- **Outcome**: the final state of the environment. The agent *saying* "flight booked" is not the outcome; a reservation row existing in the database is.
- **Evaluation harness**: infra that runs tasks, records transcripts, grades, and aggregates.
- **Agent harness** (scaffold): what turns a model into an agent. You always evaluate model **+** harness together.
- **Eval suite**: a set of tasks for one capability area (e.g. support: refunds, cancellations, escalations).

---

## Graders

Combine three types. Each grades the **transcript**, the **outcome**, or both.

| Type | Methods | Strengths | Weaknesses |
|---|---|---|---|
| **Code-based** | exact/regex/fuzzy match; fail-to-pass & pass-to-pass tests; lint/type/security static analysis; outcome/state checks; tool-call checks; transcript stats (turns, tokens) | fast, cheap, objective, reproducible, easy to debug | brittle to valid variation, no nuance, weak on subjective tasks |
| **Model-based** (LLM-as-judge) | rubric scoring, natural-language assertions, pairwise comparison, reference-based, multi-judge consensus | flexible, scalable, handles open-ended output | non-deterministic, costlier, **must be calibrated against humans** |
| **Human** | SME review, crowdsourcing, spot-checks, A/B tests, inter-annotator agreement | gold standard, calibrates the LLM judges | slow, expensive, scarce experts |

**Scoring schemes:** weighted (combined score ≥ threshold), binary (every grader must pass), or hybrid.

### Grader design rules
1. **Prefer deterministic graders**; use LLM judges where needed; use humans to validate.
2. **Grade the outcome, not the exact path.** Rigid "must call tools in this order" checks punish valid alternative solutions.
3. **Give partial credit** where it is meaningful (verified identity + diagnosed the problem but failed the refund > failed immediately).
4. **LLM judges:** structured rubric; one isolated judge per dimension; include an **"Unknown"/cannot-judge** escape hatch; calibrate against human labels until agreement is good, then spot-check occasionally.
5. **Hunt grader bugs.** Example from the post: a model scored 42% on CORE-Bench partly because grading rejected `96.12` when `96.124991…` was expected; after fixing grading, ambiguous specs, and unreproducible tasks (and loosening the scaffold), it scored 95%. METR found tasks that penalised agents for following the stated instructions.
6. **Make graders hack-resistant:** passing must require actually solving the problem.

---

## Capability vs regression evals

- **Capability evals** — "what can it do well?" Should start with a **low** pass rate: a hill to climb.
- **Regression evals** — "does it still do what it used to?" Target ~**100%**; any drop means something broke.
- Capability tasks that become reliably passed **graduate** into the regression suite.

## Non-determinism: pass@k vs pass^k

- **pass@k** — P(at least one of k trials succeeds). Rises with k. Use when one success is enough (e.g. coding with a verifier).
- **pass^k** — P(all k trials succeed). Falls with k. Use for customer-facing agents where consistency matters. 75% per-trial over 3 trials → 0.75³ ≈ **42%**.
- At k=1 they are equal. By k=10, pass@k → ~100% while pass^k → ~0%. **Always state which one you report.**

---

## Patterns by agent type

**Coding agents**
- Natural fit for deterministic graders: does it run, do tests pass (fail-to-pass without breaking pass-to-pass — the SWE-bench Verified pattern).
- Then grade the transcript: code-quality heuristics + LLM rubric for tool use / user interaction.
- Example task (fix auth bypass): unit tests; LLM code-quality rubric; static analysis (`ruff`, `mypy`, `bandit`); state check on security logs; expected tool calls (read `src/auth/*`, edit, run tests).
- Track: turns, tool calls, total tokens, time-to-first-token, output tokens/sec, time-to-last-token.
- In practice: start with unit tests + one quality rubric; add graders only when needed.

**Conversational / support agents**
- Measure end-state **and** interaction quality. Usually needs a second LLM **simulating the user** (persona, adversarial variants). See τ-Bench / τ²-Bench.
- Example (refund): ticket resolved (state check); < 10 turns (transcript constraint); appropriate tone (LLM rubric); required tools `verify_identity`, `process_refund` with amount ≤ 100, `send_confirmation`.

**Research agents**
- "Good" depends on context (market scan ≠ due diligence ≠ scientific report); experts disagree; ground truth drifts.
- Combine: **groundedness** (claims supported by retrieved sources), **coverage** (key facts present), **source quality** (authoritative, not just first hit). Exact match for objective facts (e.g. a quarterly revenue figure). Re-calibrate rubrics against experts often.

**Computer-use / browser agents**
- Check real outcome state: URL/page state **and** backend state (order actually placed, not just a confirmation page). OS-level: file system, app config, DB contents, UI properties.
- Trade-off: DOM-based is fast but token-heavy; screenshots are slower but token-efficient. Eval whether the agent picks the right modality per task.

---

## Roadmap: zero to one

### Collect tasks
- **Step 0 — Start early.** 20–50 simple tasks drawn from real failures is enough. Early changes have big effect sizes, so small samples work. Waiting means reverse-engineering criteria from a live system.
- **Step 1 — Start from what you already test by hand:** pre-release checks, common user flows, bug tracker and support queue items (prioritised by user impact).
- **Step 2 — Unambiguous tasks with reference solutions.** Two domain experts should independently reach the same pass/fail verdict. Every task must be passable by a correctly instructed agent — write a reference solution that passes all graders. With frontier models, **0% pass@100 usually means the task is broken**, not the agent.
- **Step 3 — Balanced sets.** Test where a behaviour *should* and *should not* happen (e.g. "search for today's weather" vs "who founded Apple?" — no search needed). Guards against both over- and under-triggering.

### Build harness and graders
- **Step 4 — Stable, isolated environment** that matches production. Each trial starts clean. Shared state, caches, or resource exhaustion cause correlated failures and can inflate scores (an agent once gained an edge by reading git history left from earlier trials). Trials that fail from the same infra limit are not independent.
- **Step 5 — Design graders** using the rules above.

### Maintain and use
- **Step 6 — Read transcripts.** You cannot know graders work without reading many trials. Failures should look *fair*: clear what went wrong and why. Build/adopt a transcript viewer.
- **Step 7 — Watch for saturation.** At ~100% an eval only catches regressions, not improvement. One-shot evals can miss gains on long-horizon tasks. Don't trust a score until someone has read transcripts. Revise when grading is unfair, tasks ambiguous, valid solutions penalised, or the harness constrains the model.
- **Step 8 — Ownership.** A core team owns infra; domain experts / product / support / sales contribute tasks (e.g. as PRs). Maintain evals like unit tests. Practise **eval-driven development**: write the eval for a capability before the agent has it.

---

## Audit checklist (for suspicious scores or eval reviews)

- [ ] Is it clear whether this is a capability or regression suite, and is the pass rate in the expected range?
- [ ] Is pass@k or pass^k reported, and is it the right one for the product?
- [ ] Enough trials per task to separate signal from noise?
- [ ] Does every task have a reference solution that passes all graders?
- [ ] Any task at 0% across many trials? → suspect the task/grader first.
- [ ] Are graders checking the **outcome** (real state) rather than the agent's claims or an exact tool sequence?
- [ ] Numeric / string graders tolerant of valid formatting differences?
- [ ] LLM judges: structured rubric, one dimension each, "Unknown" option, calibrated against human labels?
- [ ] Trials isolated (clean env, no leftover files/git history/caches, no shared resource exhaustion)?
- [ ] Harness behaves like production (same tools, prompts, limits)?
- [ ] Balanced positive/negative cases for triggering behaviours?
- [ ] Has someone actually read a sample of passing **and** failing transcripts?
- [ ] Is the suite saturated? If so, graduate it to regression and add harder tasks.
- [ ] Are cost/latency/token metrics tracked alongside pass rate?

## Where evals sit among other methods

Use layered methods (the "Swiss cheese" model — each layer catches the others' misses):
- **Automated evals** — pre-launch and in CI on every change.
- **Production monitoring** — after launch; real behaviour, but reactive and noisy.
- **A/B tests** — once there is enough traffic; real outcomes, but slow.
- **User feedback** — surfaces surprises; sparse, skews severe.
- **Manual transcript review** — sample weekly; builds intuition.
- **Systematic human studies** — reserve for calibrating LLM graders.

Frameworks (pick one quickly, then invest in the tasks): Harbor, Braintrust, LangSmith, Langfuse, Arize Phoenix.

---

## Output

When building or reviewing, deliver:
1. **Suite plan** — capability areas, capability vs regression split, metric (pass@k / pass^k) and trials per task.
2. **Task list** — 20–50 starter tasks, each with: input, success criteria, reference solution, positive/negative label where relevant.
3. **Grader spec per task** — type (code / LLM / human), what it checks (outcome vs transcript), scoring scheme, rubric text for any LLM judge.
4. **Harness notes** — isolation, production parity, tracked metrics (pass rate, turns, tokens, latency, cost).
5. **Risks** — likely grader bugs, ambiguity, saturation, hacking vectors — and a transcript-review plan.

If the repo has a test framework, write the tasks and graders as real code in it rather than prose.

Closing reminders: start early, source tasks from real failures, define unambiguous success criteria,
combine grader types, keep tasks hard enough, iterate on signal-to-noise, and **read the transcripts**.
