# Mergewise build plan

**Status:** plan only, nothing built yet · **Written:** Dec 18, 2026 (v2 harness pivot added the same day) · **Build window:** Dec 19, 2026 to Jan 1, 2027, with Jan 2–3 as buffer before the application deadline

> **v3 (Dec 18, 3 PM), current direction:** Zaki wants to keep Skill A/B testing and asked for "a Skills generator that uses a harness, so for any use case I have my own way of building a Skill with a specifically created harness." The proposed answer is **Forge**, below. Sections 0–10 stay as background: the CRM cleanup agent becomes Forge's first worked example, and the harness components from section 0.3 become the menu Forge picks from.

## Forge: describe a use case, get a Skill that ships with its own harness and proof that it works

**Input:** a use-case brief (a few paragraphs plus optional sample data), for example "dedupe our CRM contacts without breaking open deals."

**What Forge generates, in order:**
1. **Environment.** In-process MCP tools that fake the systems the use case touches (a CRM table, an outbox), a seeded synthetic dataset with hidden labels, and **deterministic graders** that score the final state. Each task also gets an oracle solution that must pass and an anti-oracle that must fail, so a broken grader is caught before any trial runs.
2. **Task suite.** Train and held-out tasks, plus **near-miss prompts** that share words with the use case but should not trigger the Skill.
3. **Hidden requirements interview.** Forge runs the example-based discovery loop from section 4.2 against the person who owns the use case (or a simulated one in evals), so the Skill encodes the org's real rules, not generic advice.
4. **Candidate Skills** (2–3 designs, for example "method" vs. "checklist" vs. "rules as code").
5. **Harness config per Skill.** Picked from the section 0.3 menu: which tools, which hooks (an approval gate for writes, a verifier pass), what context shaping. The Skill and its harness ship together as one package.
6. **Trials.** No Skill vs. **placebo Skill** vs. each candidate, k repeated runs, held-out tasks, pass^k and Wilson intervals, natural vs. forced triggering. This is the Placebo runner, shared.
7. **Report card** shipped with the winner: content effect, trigger rate, false triggers, cost per success, and the failures.

**How it differs from Anthropic's [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator)** (read Dec 18): skill-creator runs with-Skill vs. without-Skill subagents on prompts you write, grades with an LLM against assertions, and optimizes the description for triggering. It does not generate tools or data, has no state-based graders, no placebo arm, no held-out task split for content, and the Skill ships alone without a harness. Forge borrows its iteration loop, its description optimizer idea and its eval viewer layout.

**Trials Forge runs on every Skill it builds:** no Skill, placebo Skill (same name style and length, task-irrelevant body), each candidate Skill in natural triggering, and each candidate force-loaded. That splits a Skill's effect into content effect (forced minus placebo), trigger loss (forced minus natural) and context effect (placebo minus no Skill), with paired bootstrap intervals. Each candidate also runs with and without its generated harness, so the report shows how much of the gain came from the Skill and how much from the harness.

**Forge tests its own Skills (Zaki, Dec 18):** the trial runner lives in this repo, so Forge is self-contained: generate, test, ship. It runs the arms above with the same model, workspace and prompt, one fresh workspace per trial with only that arm's Skills on disk, and records every model call so re-scoring is free. Placebo's GTM study overlaps with this runner; whether Placebo stays separate, becomes Forge's GTM example, or folds in is an open decision for Zaki.

**Two-week shape:** Days 1–5 build the CRM example by hand (sections 4–6), which is the reference Forge must reproduce. Days 6–10 build Forge's generators and check that, given only the CRM brief, it produces an environment and graders that agree with the hand-built ones on the oracle tasks. Days 11–13 run Forge on a second, unseen use case (Zaki picks: a GTM one from Placebo, or a non-sales one) to show it generalizes. Day 14 demo and memo.

**Resume bullet (draft):** "Built Forge, a Claude Agent SDK tool that turns a use-case brief into a Claude Skill packaged with its own harness (mock MCP tools, state-based graders, approval hooks) and a placebo-controlled report card; on 2 use cases, Forge's Skills beat no-Skill and placebo by X and Y points on held-out tasks."

---

> **v2, pending Zaki's pick:** Zaki wants the project to be about harness engineering. Section 0 is the proposed pivot: the CRM cleanup agent stays as the use case, and the **harness becomes the thing under study**. Sections 1–10 below are the v1 plan; in v2 they describe the *full harness* and the eval cases the study reuses. Section 0.7 lists what changes in them.

## 0. v2: which parts of an agent harness are load-bearing, and do they survive model upgrades?

### 0.1 The question

A harness is everything around the model: the tools and how they return data, what goes into context, guard hooks, checks before acting, memory and recovery. Anthropic's [harness-design post](https://anthropic.com/engineering/harness-design-long-running-apps) reports that pieces become unnecessary as models improve (context resets dropped with Opus 4.5, sprints dropped with Opus 4.6) and advises removing one component at a time to find what is load-bearing. Nobody has published that exercise for an agent that **writes customer data**, where success alone is the wrong score because one false merge can cost a $140K deal.

**Thesis to test:** harness parts that *supply missing information or authority* (asking the admin, approval gates, an event log) stay load-bearing on every model, while parts that *compensate for model weakness* (context shaping, a separate verifier pass, narrow tools) fade as the model gets stronger. If that holds, it is a practical rule for every Applied AI customer: "when you upgrade the model, here is what to delete, and here is what to never delete."

### 0.2 How it differs from Placebo and from prior work

| | Holds fixed | Varies | Scored on |
|---|---|---|---|
| **Placebo** (GTM agent, PR 1 in that repo) | Harness | Skills (bare / placebo / Anthropic / Zaki's) | Task success per Skill |
| **Mergewise v2** | Skills, task, data | Harness components × model tier | State correctness **and** safety (false merges, unapproved writes, edits lost) **and** cost |
| [HarnessFlow](https://arxiv.org/pdf/2611.06254), Meta-Harness, Scale's [HarnessOpt-Bench / VERO](https://www.alphaxiv.org/abs/2608.06301) | Model | Whole harness, searched automatically | Success on coding, QA, web and τ²-bench |

The pair reads cleanly in an interview: "Placebo asks which Skills help. Mergewise asks which harness parts help, and on which model." The automatic optimizers search for a better harness; this study explains *why* each part matters and adds safety to the score, which none of them count. Both projects can share one synthetic CRM generator to save build days.

### 0.3 The harness components (each one a config flag)

| ID | Component | Type (thesis) | Off means |
|---|---|---|---|
| H0 | **Bare**: Agent SDK, one `sql` tool with read/write, one-line system prompt | baseline | — |
| C1 | **Domain tools**: `list_candidates`, `merge_group`, `keep_both`, `escalate` instead of raw SQL | compensates | Agent writes SQL itself |
| C2 | **Context shaping**: data profile up front; tools return compact diffs and top-k groups, never raw tables | compensates | Raw rows in context |
| C3 | **Example-based discovery**: policies disagree → ~5 concrete questions to the admin | supplies information | No questions (or free-text only, as a sub-variant) |
| C4 | **Policy as code + Skill**: answers compiled to `policy.py` + tests; Claude handles only escalations | supplies information (persists it) | Claude decides each group itself |
| C5 | **Preview + approval gate**: PreToolUse hook blocks writes without an approved plan | supplies authority | Writes go straight through |
| C6 | **Separate verifier**: a second pass checks the plan against tests and invariants before execution (Anthropic's generator/evaluator split) | compensates | No check |
| C7 | **Event log + idempotency + Rewind** | recovery | Writes are untracked; retries can double-apply |

### 0.4 Experiments

1. **Add-one ladder:** H0 → +C1 → +C2 → … → full, on the 100 discovery cases from section 6.1 (or a 40-case subset on the expensive model).
2. **Leave-one-out:** full harness minus each component, same cases. A component is **load-bearing** on a model if removing it drops the score or raises false merges beyond the 95% interval.
3. **Three model tiers:** Claude Haiku 5.5, Sonnet 5.5 and Opus 5.5, same everything else. Effort is set explicitly and recorded.
4. **Faults:** the UndoBench-style lost-acknowledgement runs from section 6.2, with and without C7.

### 0.5 What gets reported

- **Load-bearing matrix:** components × models, each cell the change in state score and false merges when that component is removed. This is the one chart people will remember.
- **Cost–quality frontier:** each (model, harness) point by dollars per successful case vs. false merges. Expected headline shape: "Haiku with the full harness beats bare Opus on false merges at a fraction of the cost," to be confirmed or refuted.
- **Minimum safe harness per model:** the smallest component set that stays under a false-merge threshold.
- **Pre-registered hypotheses** (committed before the full run): (1) C3 and C5 are load-bearing on all three models; (2) C2 and C6 are load-bearing on Haiku but not on Opus; (3) C1's effect shrinks with model strength; (4) without C7, retries cause duplicate merges on every model.

### 0.6 Budget sketch (the Day 7 pilot replaces this with measured numbers)

Full grid (about 14 configs) × 40 cases × 2 trials on Haiku 5.5 and Sonnet 5.5, plus ladder endpoints and leave-one-out × 40 cases × 1 trial on Opus 5.5. Rough order: under $50 for Haiku, a few hundred dollars for Sonnet and Opus together. Every model call is recorded so re-scoring is free. If the budget is tight, drop to Haiku + Opus and 30 cases.

### 0.7 What changes in the v1 sections below

- **Section 4 (architecture):** every component is built behind a flag from day one (`harness.yaml`), and the eval runner takes a config name. The full v1 design is simply "all flags on".
- **Section 6 (evals):** the 100 cases, simulated admin and state-based scorer are reused unchanged. The conditions "execute immediately / ordinary questions / example-based" become the C3 sub-variants inside the ladder.
- **Section 7 (schedule):** Day 4 builds the flag system with the agent loop; Day 11 runs the ablation grid instead of the 3-way comparison; Days 12–13 build the load-bearing matrix and frontier charts and keep the UI to the Discovery and Rewind screens.
- **Section 8 (demo):** 0:00–1:25 stays (that is the full harness working). The last 35 seconds show the matrix: "remove this part and Opus is fine; remove this one and every model breaks."
- **Section 10 (resume bullet, v2 draft):** "Ran a harness ablation of a Claude Agent SDK CRM-cleanup agent across 7 components and 3 model tiers on 100 held-out cases; found that discovery and approval gates stayed load-bearing on every model while context shaping mattered only on smaller ones, letting Haiku with the full harness cut false merges X% vs. bare Opus at Y% of the cost."

---

Mergewise is a Claude agent that cleans up duplicate CRM contacts. It learns an org's unwritten merge rules from a handful of concrete examples, previews every change, and can undo one bad merge without losing the work done after it. This doc covers what already exists, how Mergewise differs from it, the architecture, the synthetic data, the evals, a day-by-day schedule, the demo, and the resume bullet.

---

## 1. The one-paragraph pitch (for the application and interviews)

> At Quill I migrated 702 rows from 9 spreadsheets into 289 people and 234 companies, and deduped outbound lists against the founder's send list. The string matching was never the hard part. The hard part was the rules nobody had written down: a partner who is also a buyer, a contact who changed companies, a record already in an email sequence. Every AI dedupe tool I found picks one survivor hierarchy up front and either stops at a plan or cannot take a merge back. So I built the version I wished I'd had: Claude proposes competing merge policies, code finds the real records where they disagree, the admin answers about five of them, and those answers become a tested Claude Skill. Every write is logged, and one bad merge can be undone without losing a rep's later edits. I scored it on final database state against an answer key, not with an LLM judge.

That last line is deliberate. At EY you built a ground-truth set and used an LLM-as-judge to move RAG accuracy from 96% to 99.4%. Mergewise is the next step: when the output is a database, you can grade the database itself, which is cheaper, reproducible and impossible to sweet-talk.

---

## 2. Prior art: what I read and what we take from each

I cloned and read the code of the eight repos from the shortlist, then searched for tools that do CRM dedupe with an LLM today. None of this code was executed.

### 2.1 Research benchmarks and libraries

| Repo | What it is | Architecture (from the code) | Borrow | Lacks (our opening) | License |
|---|---|---|---|---|---|
| [FDE-Bench](https://github.com/sponyo531/fde-bench) | 49 real "forward-deployed engineer" cases: an underspecified business request, hidden requirements, and a deterministic evaluator | Each case has `instruction.md` (what the agent sees), `information.md` (the full requirements, which only the simulated customer sees), `gt.json` (annotated clarification targets) and `tests/evaluator.py`. `harness/clarify/answerer.py` is an LLM customer that answers from `information.md` and never sees `gt.json`. `harness/clarify/score.py` computes ask-recall, ask-precision and Ask-F1 with a binary LLM judge. Conditions: Hidden, Interact, Interact-Req, Full | The case layout (visible request / hidden requirements / evaluator), the rule that the simulated admin never sees the answer key, and the **Hidden vs Interact vs Full** conditions, where Full is the ceiling | Clarification is free-text questions only, and their own oracle study shows quality jumps from 0.06 to 0.87 as requirements get answered, so *how* you ask matters. No CRM, no writes to undo | No license declared. Ideas only, no code |
| [BIRD-Interact](https://github.com/bird-bench/BIRD-Interact) | Interactive text-to-SQL with ambiguous queries, executable tests and a simulated user (ICLR 2026) | Tasks carry `amb_user_query`, labelled ambiguities, `test_cases` and `clean_up_sql`. The agent pays "bird-coins" per action, with asking the user costing more and a "user patience" budget. Phase 2 is a follow-up query on the same DB. `usersim-guard` checks that the simulated user does not leak the solution and refuses unanswerable questions | **Patience budget** (asking costs something, so question count is a real trade-off), the **guarded simulated admin** that refuses questions outside the hidden policy, and the **two-phase task**, which maps to "clean up, then rewind" | Text-to-SQL only. Ambiguities are injected into queries, not discovered from data | MIT code, CC BY-SA data |
| [CRMArena / CRMArena-Pro](https://github.com/SalesforceAIResearch/CRMArena) | Salesforce AI Research benchmark of CRM agent tasks | Local SQLite copies of a Salesforce org (`Contact`, `Account`, `Lead` with `ConvertedContactId`, `Opportunity`, `Task`, `EmailMessage`, `CaseHistory__c`). Tool functions are read-only SOQL helpers. Reward is exact or fuzzy match on a text answer | Salesforce-style object names and relationships for our schema, so the demo reads as "real CRM" to any GTM person | Every task is a read-only question with a string answer. No writes, no dedupe, no undo, no state-based scoring | CC BY-NC 4.0. Do not copy data; we only mirror object names |
| [dedupe](https://github.com/dedupeio/dedupe) | The standard Python library for ML entity resolution | `labeler.py` has a `DisagreementLearner`: it asks the human about pairs where a logistic-regression matcher and a blocking-rule learner disagree, weighted by confidence. Labels are yes / no / unsure | This is the closest ancestor of our core idea, and we should say so. We borrow its **blocking** (cheap candidate pairs) and its query-by-disagreement sampling | It asks only "same entity?" It never asks *which record survives*, *which field wins*, or *what to do about the open deal*. Its labels train an opaque classifier, not a rule a person can read and test. No escalate option, no execution, no undo | MIT. Safe to use as a dependency |
| [τ²-bench](https://github.com/sierra-research/tau2-bench) | Sierra's benchmark for tool agents with simulated users | `evaluator_env.py` replays the agent's tool calls into one environment, replays the gold actions into a fresh one, and compares DB hashes, plus optional assertions. `pass_hat_k` measures reliability across k trials | **State-based scoring** (gold DB vs agent DB) and **pass^k** | Requirements are stated up front in a policy doc. Nothing measures discovering them. All-or-nothing hash gives no partial credit | MIT |
| [TraceFork](https://github.com/pratik916/tracefork) | Time-travel debugger for Anthropic-SDK agents | Records every model call to a content-addressed "tape" at the SDK's HTTP layer, replays it bit-exact for $0, forks any step. `effects.py` lists tool effects per branch but only reports overlaps | **Record and replay** of model calls so we can re-score the eval after fixing the scorer without paying again, and fork-from-step to "replay with the corrected policy" | Rewinds the *conversation*, not the *database*. Effects are a read-only report with no undo | MIT |
| [UndoBench](https://github.com/tradertanmay/undobench) | Benchmark of recovery and side-effect safety under injected faults | Each workflow runs twice with the same seed: a clean CONTROL run and a FAULT run (timeouts, lost acks, partial writes injected at the tool proxy). `WireEffectEvent` records whether a write committed and whether the agent was told. Metrics: exactly-once rate, duplicate-effect rate, missing-effect rate. Baselines include naive retry, checkpoint, idempotency keys and sagas. Has a toy CRM domain with `merged_into` | **Paired control/fault trials**, **lost-ack fault injection** on the merge tool, the **committed vs acknowledged** distinction, and **duplicate-effect rate** as our "duplicate actions after retries" metric | Faults are transport failures, not wrong decisions. It never asks "the agent did the wrong thing 40 steps ago and humans have edited since" | Apache 2.0 |
| [agent-rollback](https://github.com/vishrk/agent-rollback) | Saga-pattern undo for a Claude tool loop | Every tool is registered with a `forward_fn`, a `compensate_fn` (or `irreversible=True`) and a `capture_state_fn`. `rollback()` walks the log in reverse and compensates every committed step after a checkpoint | The **three-way action taxonomy**: reversible, compensable but not reversible (a sent email gets a correction), and irreversible (needs confirmation first). Idempotent compensations | Rollback is **last-in-first-out only**. To undo step 12 you must also undo steps 13 to 300. It does not know about edits other people made, and it has no dependency graph | No license file. Ideas only |

### 2.2 Tools people use for this today

| Tool | What it does | Gap |
|---|---|---|
| [lemlist "CRM duplicate detector" Claude Skill](https://www.lemlist.com/claude-skills/skill/crm-duplicate-detector) (MIT) | Scores pairs out of 100 and picks the master with a fixed hierarchy: furthest lifecycle stage, then more deals, then more filled fields, then newest edit. Sends pairs with open deals on both sides to review. Outputs a merge plan CSV | The hierarchy is the same for every company. It never finds out that *your* company wants the opposite. It does not execute or undo |
| [Agensi "CRM dedupe plan" Skill](https://www.agensi.io/skills/crm-dedupe-plan) | Writes a dedupe plan with survivorship rules, a dry-run diff and validation counts | Plan only. Rollback means re-importing a CSV export |
| [HubSpot "Emergency Unmerge"](https://ecosystem.hubspot.com/marketplace/apps/emergency-unmerge) | Paid app that uses AI to split a merged HubSpot record back apart, with a confidence score per field | Recreates the record with a **new ID**. Its listing does not say how it handles edits made after the merge. It exists because HubSpot's own merge [can't be undone](https://community.hubspot.com/t5/HubSpot-Ideas/Unmerging-records/idi-p/321397), which is the best evidence this problem is real |
| [Relevance AI data-dedup agent](https://relevanceai.com/docs/guides/revops/data-dedup) | Returns merge / keep separate / review with confidence and posts ambiguous cases to Slack | Its own guide tells you to log every merge and "offer one-click undo" yourself |

### 2.3 What is actually new in Mergewise

Nothing above does these four things together, and the first two are not done by any of them:

1. **Disagreement between business policies, not between classifiers.** dedupe asks "same person?" where two models disagree. Mergewise asks "what should happen to these two records?" where two *readable policies* disagree. The answer covers the survivor, field-level wins, and escalation, and it is ranked by business impact (open-deal dollars, records affected), not by model uncertainty.
2. **Selective, non-LIFO undo that keeps later human edits.** agent-rollback can only unwind a suffix. UndoBench measures transport faults. Emergency Unmerge rebuilds with new IDs. Mergewise reverts one merge from the middle of the log by field-level three-way merge, keeps every later valid edit, and re-homes child records (deals, tasks) that the merge moved.
3. **Answers become a tested Skill**, not model weights or a one-off plan. Each admin answer becomes a regression test the rule must keep passing.
4. **State-based eval of requirement discovery.** FDE-Bench scores clarification with an LLM judge. We plant "probe records" for each hidden requirement, so whether a requirement was found *and* implemented is read straight off the final database.

---

## 3. What makes it yours (and not a generic portfolio project)

| Your experience | Where it shows up in Mergewise |
|---|---|
| Quill CRM build: 702 rows from 9 spreadsheets into 289 people / 234 companies | The data generator, "spreadsheet sprawl," fakes exactly that: event attendee lists, Clay exports, a LinkedIn export, an old CRM export and a founder's personal sheet, each with its own column names and habits. The demo opens with "9 messy sources, 10K rows" |
| Merging a 112-person attendee list from 6 summits and **reclassifying partners who were also buyers** | A first-class hidden requirement and test category: "dual role." Merge the person, but take the *union* of record types and never let one overwrite the other |
| Deduping 214 new contacts **against the founder's send list**, and the Instantly cold-email setup | The irreversible side effect in Rewind is a sequence email already sent from a merged record. The compensation proposal is GTM-correct: suppress the duplicate from the sequence, log a note, and draft a correction only if the content was wrong |
| Health-checking 28 target companies for **layoffs and acquisitions** | "Company changed" scenarios: after an acquisition two company domains are one account, but a contact who *moved* companies is a job change, not a duplicate |
| Clay GTM ambassador, 20+ tables, waterfall enrichment | Enrichment-driven duplicates: Clay finds a work email for a record that already exists under a personal Gmail. The second policy in the demo is literally "the way a Clay table would dedupe" |
| Founder feedback logged into reusable rules at Quill | The Skill compiler: one answer becomes a written rule plus a test, the same loop you ran by hand |
| EY eval set and LLM-as-judge | The eval: ground truth first, and this time the grader is deterministic |

**Synthetic data only.** The generator invents every company, person and email (using reserved `example.com`-style domains). No Quill data, no Quill names, no Clay data. The README already says this. Keep it that way in screenshots too.

---

## 4. Architecture

```
                     ┌──────────────────────────────────────────────────────────┐
  Admin (Next.js) ──▶│  FastAPI                                                 │
                     │   /discover  /preview  /execute  /events  /rewind        │
                     └───────┬──────────────────────────────┬───────────────────┘
                             │                              │
                ┌────────────▼───────────┐      ┌───────────▼───────────┐
                │ Claude Agent SDK loop  │      │ Deterministic core    │
                │ (Python, query())      │─────▶│ (plain Python, tested)│
                │  in-process MCP tools  │      │  blocking + candidates│
                │  PreToolUse guard      │      │  policy runner        │
                │  PostToolUse logger    │      │  disagreement finder  │
                │  loads .claude/skills/ │      │  executor + event log │
                └────────────────────────┘      │  rewind planner       │
                                                └───────────┬───────────┘
                                                            │
                                         ┌──────────────────▼─────────────────┐
                                         │ SQLite (dev) / Postgres (demo)     │
                                         │ contacts, accounts, opportunities, │
                                         │ tasks, email_messages, events,     │
                                         │ event_fields, sandbox snapshots    │
                                         └────────────────────────────────────┘
```

**The split that matters:** Claude does the judgment (drafting policies, turning answers into rules, handling the cases the rule escalates, writing compensation proposals). Code does everything that must be exact (finding candidates, running policies, counting, writing, undoing). The model never writes to the database except through logged tools.

### 4.1 Agent layer (Claude Agent SDK, Python)

- `query()` with `ClaudeAgentOptions(cwd=..., setting_sources=["project"], skills=[...], allowed_tools=[...])`. The SDK discovers Skills from `.claude/skills/<name>/SKILL.md` under `cwd`, so each compiled merge rule is a real Skill on disk. ([Agent SDK skills docs](https://code.claude.com/docs/en/agent-sdk/skills))
- Custom tools are in-process MCP tools, all thin wrappers over the deterministic core: `list_candidates`, `run_policies`, `find_disagreements`, `ask_admin`, `compile_rule`, `preview`, `execute_plan`, `list_events`, `plan_rewind`, `apply_rewind`.
- **PreToolUse hook** blocks any write tool unless the call carries an approved `plan_id` whose preview the admin accepted. This is the "it won't touch data you didn't approve" guarantee, and it is enforced in code, not in the prompt.
- **PostToolUse hook** appends every tool call, its input and result to the run log (used for cost accounting and for TraceFork-style replay).
- Model: `claude-opus-5-5` for the agent; `claude-haiku-5-5` for the simulated admin in evals. Opus 5.5 has thinking always on and defaults to `medium` effort, so set effort explicitly and record it in results. Model choice for the eval is an open question for you (section 9).

### 4.2 Deterministic core

1. **Blocking and candidates.** Normalize emails (lowercase, strip `+tags`, flag free-mail domains), names (nickname table: Bob/Robert, Liz/Elizabeth), phones (E.164) and company domains. Candidate pairs come from blocking keys (email local part, domain + last name, phone). Use RapidFuzz for scores; `dedupe` is an optional later swap. Target: under 2 seconds for 10K contacts.
2. **Policies as code.** A policy is a Python function `decide(group) -> Decision` where `Decision = {outcome: merge|keep_both|escalate, survivor_id, field_wins: {field: record_id | "union" | "newest" ...}, reason}`. Claude drafts 2–3 policies as Python from the admin's request plus a data profile. Each policy is linted, sandboxed (no I/O), and smoke-tested on 20 groups before use. If one fails, Claude repairs it once, then it is dropped.
3. **Disagreement finder** (query-by-committee over policies). Run every policy on every candidate group. A group "disagrees" if outcomes, survivors or any field win differ. Rank disagreeing groups by **expected impact** = number of other groups whose decision would flip with this answer × (1 + open-deal dollars at stake / $10K), then pick about five that cover different *reasons for disagreeing* (one per cluster), so the admin never answers the same question twice.
4. **Generalize with confirmation.** After an answer, Claude proposes the rule it implies ("open deals decide the survivor, even over a newer record"). Code shows what it would change: "this also changes 37 other groups, here are 3 of them." The admin confirms, narrows ("only when the deal is over $50K") or rejects. That is the "confirm before applying one example to everything" step.
5. **Skill compiler.** Output is `.claude/skills/merge-policy-<org>/` containing `SKILL.md` (the rule in plain English, when to escalate, examples), `policy.py` (the compiled deterministic rule) and `tests/test_policy.py` (one pytest case per admin answer, plus the confirmed generalizations). A change to the rule must keep every test green. `SKILL.md` is the part Claude reads; `policy.py` is the part that actually decides.
6. **Preview** runs the plan on a copy-on-write snapshot (SQLite `VACUUM INTO` / a Postgres schema clone) and returns counts ("412 merges, 9 escalations, 3 dual-role unions"), the diff per group, and the rule that caused each.
7. **Executor and event log** (append-only):
   - `events(event_id, run_id, plan_id, actor ∈ {agent, human, system}, kind, idempotency_key, depends_on[], created_at, status)`
   - `event_fields(event_id, table, row_id, field, before, after, row_version_before, row_version_after)`
   - `effects(event_id, kind ∈ {reversible, compensable, irreversible}, external_ref)`, for example the sequence email that already went out
   - Every row has a `version` integer. Rep edits in the demo and the simulated reps in evals go through the same logger with `actor=human`.
   - Every write carries an **idempotency key** = hash(plan_id, group_id, step). A retry after a lost acknowledgement is a no-op (UndoBench's idempotency-key baseline, built in).
8. **Rewind planner** for one flagged merge event `E`:
   - **Dependency walk:** later events that read or wrote any `(table, row_id)` that `E` wrote. Child rows `E` re-parented (opportunities, tasks, emails) are listed explicitly.
   - **Per-field three-way merge.** For each field `E` changed: if the current value still equals `E.after`, restore `E.before`. If a later event changed it, keep the later value and mark it "kept: Dana edited this on Dec 20" (or a conflict if the later edit only makes sense on the merged record).
   - **Re-home children.** Each deal or task the merge moved goes back to its original parent, unless a human re-assigned it later. Then it stays and is flagged.
   - **Effects.** Reversible: inverted. Compensable (sequence email sent): propose suppress-from-sequence, add a note, and draft a correction for review. Irreversible: list them and do nothing automatically.
   - The rewind is itself an event, so rewinding a rewind works, and running it twice is a no-op.
   - Claude's role here is to explain the plan in plain words and write the compensation drafts. The plan itself is computed.

### 4.3 Schema (Salesforce-shaped, so GTM people recognize it)

`accounts(id, name, domain, owner_id, region, parent_account_id)`, `contacts(id, first_name, last_name, email, alt_email, phone, title, account_id, owner_id, record_types[], lifecycle_stage, do_not_contact, source, created_at, last_activity_at, version)`, `opportunities(id, account_id, contact_id, owner_id, amount, stage, close_date)`, `tasks(id, what_id, who_id, owner_id, status, subject)`, `email_messages(id, contact_id, sequence_id, sent_at, subject)`, `users(id, name, region)`, plus `merges(survivor_id, loser_id, event_id)`.

### 4.4 UI (Next.js, 4 screens)

1. **Discovery:** five cards, each showing two records side by side with what is at stake ("$140K open deal on B · different owners · B in an active sequence") and four buttons: Keep A, Keep B, Keep both, Escalate.
2. **Rule review:** the drafted rule, the "this also changes 37 groups" check, and the generated tests going green.
3. **Preview:** the counts, with a live counter that moves when you change one answer, and a diff list.
4. **Timeline and Rewind:** the event log, a "this merge was wrong" button, the dependency view, and the rewind plan with kept edits and proposed compensations.

---

## 5. Synthetic data: "spreadsheet sprawl"

A seeded generator (`db/seed.py --seed 42 --contacts 10000`) builds a **clean truth** world first, then **dirties** it the way GTM data actually gets dirty, and keeps every link back to the truth as labels.

**Clean world:** about 1,200 accounts and 7,000 real people, 25 reps across 3 regions, opportunities and tasks with realistic stage mix and dollar amounts, and ~4,000 sequence emails.

**Nine sources**, each with its own column names, formats and habits: 3 event attendee lists, 2 Clay enrichment exports, a LinkedIn connections export, a legacy CRM export, a webinar form dump, and a founder's personal sheet. Rows from all of them are loaded into one `contacts` table, which yields about 10K contacts with labeled duplicate groups.

**Duplicate mechanisms** (each one is labeled with the right outcome under each hidden policy):

| Mechanism | Example | Why it's hard |
|---|---|---|
| Typo / nickname / formatting | "Bob Smith" vs "Robert Smith", phone formats | Easy baseline. Should just merge |
| Personal vs work email | `jlee@gmail` from a webinar, `jamie.lee@acme` from Clay | Same person, no shared key |
| Job change | Same name and phone, new company, new title | **Not a duplicate** under most policies. Keep both and link |
| Dual role | Same person on the partner list and the buyer list | Merge, but union record types |
| Owner conflict + open deal | Same email, different owners, $140K open deal on one | The headline case. Policy-dependent; often escalate |
| Region conflict | Same person in EMEA and NA records with different owners | Some orgs forbid cross-region merges |
| Acquisition | Two company domains are now one account | Account-level merge changes contact matching |
| Shared inbox | `sales@acme` used by three people | Same email, different people. Never merge |
| Do-not-contact | One copy has unsubscribed | The flag must stick after a merge (OR across the group) |
| Active sequence | One copy is mid-sequence | The survivor choice decides whether sequence history stays intact |

**Hidden policies ("org personas").** Four fictional orgs with different unwritten rules, written like FDE-Bench `information.md` files. The agent only ever sees the admin request; the simulated admin answers from these.

| Persona | Hidden requirements (examples) |
|---|---|
| Seed-stage startup (Quill-like, but fictional) | Founder's records always survive; dual-role partners keep both types; anything in an active sequence survives |
| Mid-market Salesforce org | Open deal over $50K decides the survivor; different owners with deals → escalate; never merge across regions |
| Agency / channel partner | Job changes create a new record linked to the old one; shared inboxes never merge |
| PLG company | Product-signup email is primary; newest activity wins for title and phone; DNC sticks |

Each persona has 6–9 hidden requirements, about 30 in total, and each requirement gets **probe records**: groups whose correct final state depends on that requirement and nothing else. Whether the agent found and implemented a requirement is read off the probe records, not judged.

---

## 6. Evaluation

### 6.1 Discovery eval

- **Case** = (persona, a 500-contact slice of the dirty data, the admin request "clean up our duplicate contacts"). The slice contains 15–40 duplicate groups, including probes for 2–4 of the persona's hidden requirements.
- **100 held-out cases**: 25 per persona, split by category roughly as the shortlist suggested: 20 clear duplicates, 20 ambiguous identities, 15 conflicting rules, 15 incomplete records, 10 downstream dependencies, 10 must-escalate, 10 execution faults.
- **Train/test inside a case.** Discovery (questions to the admin) uses one half of the slice. The compiled Skill is then applied, with **no further questions**, to the other half. This tests whether the rule generalizes, not whether the agent memorized five answers.
- **Simulated admin:** an LLM that answers only from the persona's hidden policy, picks one of the four buttons for example questions, refuses or says "not sure" for anything the policy doesn't cover (BIRD-Interact's guarded user), and never sees the answer key (FDE-Bench's rule). It has a **patience budget** of 8 questions per case. Before the main run, validate it on 50 hand-written questions, aiming for at least 90% correct answers and no leaks.
- **Conditions** (same model, same cases, same tools, same budget):
  1. **Execute immediately.** No questions; the agent picks a policy and runs it.
  2. **Ordinary clarification.** Free-text questions to the same admin, same patience budget.
  3. **Example-based discovery** (Mergewise).
  4. **Oracle / Full.** The agent gets the full hidden policy in writing. This is the ceiling, as in FDE-Bench.
  5. **Ablation:** Mergewise without the generalization check, to show whether that step earns its place.
- **Scoring is state-based.** Build the gold DB by applying the persona's rules deterministically (τ²-bench style), then compare the agent's final DB field by field:
  - **False merges** (pairwise precision) and **missed merges** (pairwise recall)
  - **Survivor and field accuracy** within correct merges
  - **Escalation accuracy** (escalated what must be escalated, nothing else)
  - **Hidden requirements implemented**: share of probe groups in the correct final state
  - **Questions asked** per case
  - **Cost per successful case** (from token counts), and **pass^3** across 3 trials on the headline condition pair
- Report per-category tables and failures, and list the cases where Mergewise loses.

### 6.2 Rewind eval

- **30 scenarios**: run cleanup with a deliberately wrong rule (for example "newest record wins" in a persona where open deals decide), so 5–40 merges are bad. Then a simulated week of rep activity: edits to merged records, deal stage changes, tasks re-assigned, sequence emails sent. Then flag the bad merges.
- **Methods compared:**
  1. **Snapshot restore** to before the cleanup (loses every later edit)
  2. **LIFO rollback** to the first bad merge (agent-rollback style)
  3. **Mergewise selective rewind**
- **Metrics:** bad merges reverted, **later valid edits lost**, children (deals, tasks) attached to the wrong record afterwards, correct merges wrongly undone, and irreversible effects with a sensible compensation proposed.
- **Faults (UndoBench-style):** paired runs with and without a lost acknowledgement injected on `execute_plan` and `apply_rewind`. Report **duplicate actions after retries** (should be 0 with idempotency keys) and exactly-once rate.
- Rewind scoring is fully deterministic and needs no model calls except for the compensation drafts.

### 6.3 Keeping the eval honest and cheap

- Freeze the 100 cases before tuning prompts. Tune on a separate dev set of 20.
- Record every model call (a TraceFork-style tape: request hash → response). Re-scoring after a scorer bug fix costs $0.
- Pilot 10 cases per condition first and measure real cost per case before running everything.

---

## 7. Two-week schedule

Dec 24–25 are inside the window. The schedule assumes about 6 focused hours a day and treats those two days as light. Adjust as needed.

| Day | Date | Build | Done when |
|---|---|---|---|
| 1 | Sat Dec 19 | Repo skeleton, schema, `db/seed.py` clean world + 9 sources, labels | 10K contacts with labeled groups load in under 10s; pytest green |
| 2 | Sun Dec 20 | Duplicate mechanisms table, 4 persona policies as code, gold-DB builder, probe records | Gold DB exists for every persona; each hidden requirement has probes |
| 3 | Mon Dec 21 | Blocking, candidate groups, policy runner, disagreement finder + impact ranking | For one persona, finder returns ~5 diverse, high-impact groups |
| 4 | Tue Dec 22 | Agent SDK loop, MCP tools, PreToolUse guard, PostToolUse logger; Claude drafts policies as code | End-to-end in a terminal: request → 3 policies → 5 questions |
| 5 | Wed Dec 23 | Generalization check, Skill compiler (`SKILL.md` + `policy.py` + tests), preview on snapshot | Answers produce a Skill whose tests pass; preview prints counts |
| 6 | Thu Dec 24 (light) | Simulated admin + guard validation set; eval runner, scorer | Admin passes the 50-question check; scorer works on gold vs gold = 100% |
| 7 | Fri Dec 25 (light) | Baselines 1, 2 and 4; pilot 10 cases per condition; measure cost | Pilot table exists with real cost per case |
| 8 | Sat Dec 26 | Executor, event log, idempotency keys, simulated rep activity | A run produces a complete event log; retries are no-ops |
| 9 | Sun Dec 27 | Rewind planner: dependency walk, three-way field merge, re-homing children, effects and compensations | One bad merge reverted with a later rep edit kept, in a unit test |
| 10 | Mon Dec 28 | Rewind eval: 30 scenarios, 3 methods, fault injection | Rewind results table |
| 11 | Tue Dec 29 | Full discovery eval run (all conditions, 100 cases, trials per budget) | Discovery results table and failure list |
| 12 | Wed Dec 30 | FastAPI endpoints + Next.js 4 screens | The demo path works in a browser |
| 13 | Thu Dec 31 | Polish demo path, README results tables, architecture diagram, one-page memo | Fresh clone + quickstart works |
| 14 | Fri Jan 1 | Record the 2-minute demo, write the findings memo, fill in resume numbers | Video, memo and bullet done |
| buffer | Jan 2–3 | Fix whatever broke, submit | Application sent |

**Cut order if behind:** Postgres (stay on SQLite) → ablation condition → Next.js (ship a Streamlit-style or plain FastAPI HTML page) → fault injection. **Never cut:** the state-based eval and the one verified rewind example.

---

## 8. Demo script (2 minutes)

| Time | Screen | Say |
|---|---|---|
| 0:00 | Title over the 9 messy source files | "At my last job I merged 9 spreadsheets into one CRM. The matching was easy. The unwritten rules weren't." |
| 0:12 | Admin types "clean up our duplicate contacts" | "Most agents would pick a rule and start merging. This one first drafts three competing policies." |
| 0:25 | Discovery: the $140K card | "Instead of asking vague questions, it finds the real records where those policies disagree. Same email, different owners, an open deal on one. I'll say: escalate." |
| 0:45 | Rule review: "this also changes 37 groups" → confirm → tests go green | "It turns my answer into a rule, shows what else it would change before generalizing, and writes a test for it. That's a Claude Skill." |
| 1:00 | Preview: 412 merges, 9 exceptions. Change one answer, counter moves to 377 | "One answer moves 35 merges. That's why you ask with examples." |
| 1:15 | Execute, then Timeline. A rep edited a merged record afterwards | "Every write is logged with before and after values." |
| 1:25 | Flag a merge → rewind plan → kept the rep's edit, deal moved back, sequence email gets a suppression and a draft note | "It undoes one merge from the middle of the log, keeps the rep's later edit, and for the email that already went out it proposes a fix instead of pretending." |
| 1:45 | Results table | "On 100 held-out cases, example-based discovery cut false merges by X% versus executing right away, with Y questions. Scored on the final database, not by an LLM." |

---

## 9. Open decisions

1. **Eval model and budget** (asked separately). Recommendation: build and run the full sweep on Claude Haiku 5.5 ($0.10 / $0.50 per million tokens), then run the headline comparison (conditions 1–3, 100 cases, 1 trial) on Claude Opus 5.5 ($4 / $20). Measure cost on the Day 7 pilot before committing.
2. **Name.** The repo is `merge` and the README says Mergewise. Keep both unless you want to rename.
3. **Tie to project 2 (Skill A/B Lab).** The compiled merge Skill is a ready-made test subject: Skill vs no Skill vs lemlist's fixed-hierarchy Skill on the same held-out cases.

---

## 10. Resume bullet (fill in after the eval)

**Mergewise: CRM Cleanup Agent | Claude Agent SDK, Agent Skills, Python, FastAPI, Postgres, Next.js**
- Built a Claude agent that turns "dedupe our CRM" into a tested Claude Skill by showing admins the real records where competing merge policies disagree; cut false merges **X%** vs. executing immediately across **100** held-out cases with **Y** questions per case, scored on final database state, not an LLM judge
- Built selective rewind over an append-only event log that undoes one bad merge from mid-run while keeping later rep edits (**Z%** of edits kept vs. **W%** with checkpoint rollback), with zero duplicate writes under injected retry faults

---

## Sources

Repos read: [FDE-Bench](https://github.com/sponyo531/fde-bench), [BIRD-Interact](https://github.com/bird-bench/BIRD-Interact), [CRMArena](https://github.com/SalesforceAIResearch/CRMArena), [dedupe](https://github.com/dedupeio/dedupe), [τ²-bench](https://github.com/sierra-research/tau2-bench), [TraceFork](https://github.com/pratik916/tracefork), [UndoBench](https://github.com/tradertanmay/undobench), [agent-rollback](https://github.com/vishrk/agent-rollback).
Tools: [lemlist CRM duplicate detector Skill](https://www.lemlist.com/claude-skills/skill/crm-duplicate-detector), [Agensi CRM dedupe plan Skill](https://www.agensi.io/skills/crm-dedupe-plan), [HubSpot Emergency Unmerge](https://ecosystem.hubspot.com/marketplace/apps/emergency-unmerge), [HubSpot "Unmerging records" idea thread](https://community.hubspot.com/t5/HubSpot-Ideas/Unmerging-records/idi-p/321397), [Relevance AI data dedup guide](https://relevanceai.com/docs/guides/revops/data-dedup).
Docs: [Agent SDK skills](https://code.claude.com/docs/en/agent-sdk/skills), [Agent SDK hooks](https://code.claude.com/docs/en/agent-sdk/hooks), [Anthropic on agent evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).
