# Merge

**A Claude agent that cleans up duplicate CRM contacts by discovering your merge rules from examples, previewing every change, and undoing a single bad merge without losing the work that came after it.**

Deduplicating a CRM sounds mechanical until you try it. Two "Jon Smith" records at the same company might be one person or two. A merged contact might already have triggered an email. The rules people actually follow ("never merge across regions", "the record with the open deal wins") usually live in someone's head, not in a spec. Merge is built around that reality: it surfaces hidden requirements before it acts, executes with a full event log, and can roll back precisely when it gets something wrong.

> All data used in this project is synthetic. No real customer or contact data is included.

---

## How it works

```
 Admin request          Policy discovery           Rule + tests            Sandbox preview          Execute + log            Rewind
 "dedupe contacts" ──▶  Claude proposes 2-3   ──▶  Admin's answers    ──▶  "412 merges,       ──▶  Every change is    ──▶  Undo one merge,
                        competing policies;        become a written        9 exceptions"           recorded with           keep later valid
                        code finds real pairs      rule + regression                               before/after values     edits, propose fixes
                        where they disagree        tests (a Claude Skill)                          and dependencies        for what can't be undone
```

### 1. Example-based policy discovery
When an admin asks to dedupe contacts, the agent does not guess a single merge policy. Claude drafts two or three competing policies (for example: *match on email only*, *match on name + company domain*, *match on name + phone, prefer most recently active record*). Deterministic code then runs every policy over the real dataset and finds the **specific record pairs where the policies disagree**.

Instead of abstract questions ("how should we handle conflicts?"), the admin sees concrete cases and picks an outcome for each:

- **Keep A**
- **Keep B**
- **Keep both** (not a duplicate)
- **Escalate** (needs a human owner)

### 2. Rules packaged as a Claude Skill
The admin's answers are compiled into a written merge rule plus a set of regression tests, and packaged as a [Claude Agent Skill](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills). The next cleanup run loads the Skill, so decisions are made once and reused consistently, and any change to the rule has to keep the regression tests passing.

### 3. Sandbox preview
Before touching the database, the agent runs the full plan in a sandbox copy and reports a summary such as *"412 merges, 9 exceptions"*, with a drill-down into each exception and the rule that triggered it.

### 4. Execution with an event log
Approved changes are applied as a sequence of events. Each event records:

- the records involved and the field-level **before/after values**
- **dependencies** (which later events read or modified the same records)
- **external side effects** (for example, an email sent to the merged contact, a task reassigned)

### 5. Rewind
If one merge turns out to be wrong, the agent can **selectively undo that single merge** while preserving later, valid edits that touched the same records. It walks the dependency graph to determine what can be cleanly reverted, what must be replayed, and what conflicts need a human decision.

For effects that cannot be undone (an email that was already sent), the agent proposes a **corrective action** instead, such as a follow-up task, a note on the contact, or a draft correction message for review.

---

## Architecture

| Layer | Technology | Responsibility |
|---|---|---|
| Agent | Claude Agent SDK | Conversation with the admin, policy drafting, tool use, rewind planning |
| Rules | Claude Agent Skills | Learned merge rule + regression tests, loaded on each run |
| API | FastAPI | Sandbox runs, execution, event log, rewind endpoints |
| Storage | Postgres (SQLite for local dev) | CRM records, event log, dependency graph |
| UI | Next.js | Disagreement review, preview diff, event timeline, rewind controls |
| Tests | Pytest | Rule regression tests, rewind correctness, eval harness |

```
merge/
├── agent/        # Agent SDK loop, tools, prompts
├── skills/       # Generated merge-rule Skills (rule + tests)
├── api/          # FastAPI service: sandbox, execute, events, rewind
├── db/           # Schema, migrations, synthetic data generator
├── web/          # Next.js admin UI
├── eval/         # Held-out cases, answer keys, scoring
└── tests/        # Pytest suite
```

---

## Evaluation

The eval measures whether discovering requirements from examples beats acting immediately or asking ordinary clarifying questions.

**Dataset:** about 100 held-out synthetic cases across five categories:

| Category | What it tests |
|---|---|
| Clear duplicates | Baseline: obvious merges should just happen |
| Ambiguous identities | Same name, different person (or vice versa) |
| Conflicting rules | Policies that disagree on the right survivor |
| Incomplete records | Missing email/phone/company fields |
| Must-escalate | Cases that should never be merged automatically |

**Conditions compared (same model, same cases):**

1. **Immediate execution:** the agent picks a policy and runs it
2. **Ordinary clarification:** the agent may ask free-form questions first
3. **Example-based discovery:** the Merge workflow (disagreeing pairs, admin picks outcomes)

**Scoring:** each run is scored on the **final database state** against an answer key, not on the transcript.

**Metrics:**

- Hidden requirements found
- False merges
- Questions asked of the admin
- Cost per successful cleanup
- Unrelated changes lost on rewind

### Results

| Condition | Hidden reqs found | False merges | Questions asked | Cost / success | Changes lost on rewind |
|---|---|---|---|---|---|
| Immediate execution | | | | | |
| Ordinary clarification | | | | | |
| Example-based discovery | | | | | |

---

## Quickstart

```bash
git clone https://github.com/zaki-m-khan/merge.git
cd merge

# Backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export ANTHROPIC_API_KEY=...
python db/seed.py            # generate synthetic CRM data
uvicorn api.main:app --reload

# Frontend
cd web && npm install && npm run dev

# Tests and eval
pytest
python eval/run.py
```

---

## Motivation

This project comes from real go-to-market work: merging spreadsheets of contacts from events, outreach lists, and old exports into a single CRM. The hard part was never the string matching. It was the unwritten rules, the edge cases nobody thought to mention, and the fear of a merge you can't take back. Merge is an attempt to make an agent that handles that work the way a careful operator would.

## License

MIT. See [LICENSE](LICENSE).
