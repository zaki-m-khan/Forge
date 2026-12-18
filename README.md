# Forge

**Tell it the job. It builds Claude a Skill for that job, builds a place to practice it, and proves whether the Skill actually helps.**

Everyone is writing Claude Skills right now. Almost nobody can tell you if theirs works.

The usual test goes like this. You write a Skill, try it on a few prompts, read the answers, and decide it looks better. Maybe it is. Or maybe Claude would have done just as well without it, and the Skill only made the prompt longer. Maybe it never even loaded when it should have. You can't tell by reading a handful of answers, and neither can the team you hand it to.

Forge is my answer to that. You describe a use case in a few paragraphs, and Forge does the rest. It builds a small fake world where the job can be done safely, with pretend tools, made-up data and an answer key. It drafts a few different Skills for the job, plus the setup each one needs to run well (which tools Claude gets, what it has to check before it changes anything, when it has to ask a person). Then it runs a fair test, and you get back the Skill that won along with a report card that shows the evidence.

> Forge is being built right now. This README describes what it will do. Results will go here once they're real.

## Where this came from

I spent the fall as a founder's associate at a startup, building their outreach CRM. Part of that job was merging 702 rows from 9 different spreadsheets into one clean list of 289 people and 234 companies. The matching was the easy part. The hard part was every rule nobody had written down. A partner who was also a buyer had to stay both. A person who changed jobs was not a duplicate. Someone already halfway through an email sequence could not be touched.

An AI that guessed at those rules would have done real damage. And when I looked at the AI dedupe tools out there, each one used the same fixed rule for every company, and none of them could take a bad merge back.

So the first job Forge learns is that one. Clean up duplicate CRM contacts without breaking anything a sales team depends on.

## How it works

You start by writing a short brief. Something like "dedupe our CRM contacts, and never lose an open deal."

Forge turns that brief into a practice world. For the CRM job, that means about ten thousand fake contacts pulled from nine messy fake sources, with the kinds of duplicates real teams have, like work and personal emails, job changes, shared inboxes and the same person on two lists. Every record secretly knows its right answer, so Forge can grade the final state of the database instead of asking another AI whether the work looked good.

Next it finds out what you actually want. Instead of asking vague questions, Forge has Claude draft two or three different cleanup rules and runs all of them on the data. Wherever they disagree, it pulls out the real records and shows them to you. Same email, different owners, a $140K deal on one of them. Keep A, keep B, keep both, or escalate? About five answers like that usually cover it, and each one becomes a test the final Skill has to pass.

Then it writes a few competing Skills, each with its own harness. One might hand the decisions to a small rules file and let Claude handle only the odd cases. Another might have Claude decide everything but force a preview and an approval before anything gets written. The harness is the part people tend to skip, and it's often where the real gains are.

Finally it runs the trial. Every Skill is tested against no Skill at all, and against a placebo Skill that looks the same and is the same length but gives useless advice. That last comparison matters. If a Skill can't beat a placebo, all it's doing is taking up space. Every task is run several times, on tasks Forge never used while building, so a lucky run can't win.

What you get back is the winning Skill, its harness, and a report card that says how much better it did, how often it loaded when it should have, how often it loaded when it shouldn't have, what it cost, and where it still fails.

## The undo button

Agents that change real data need a way to take things back, so the CRM harness keeps a log of every change it makes, with the value before and after.

If one merge turns out to be wrong, you can undo just that one, even if fifty other changes came after it and a sales rep has edited the record since. Forge puts the record back, keeps the rep's later edit, and moves any deals or tasks back where they belong. For things that can't be undone, like an email that already went out, it tells you so and drafts a fix instead of pretending.

## What's in the repo

```
forge/
├── brief/       the use case, written in plain words
├── world/       generates the fake data, tools and answer key
├── discover/    finds where cleanup rules disagree and asks you
├── skills/      the candidate Skills and their harnesses
├── trials/      runs the fair test and the stats
├── agent/       the Claude Agent SDK loop, tools and hooks
├── web/         the screens you click through
└── docs/        the build plan and the findings
```

The agent runs on the Claude Agent SDK with Python. The screens are Next.js, and the data lives in SQLite while building and Postgres for the demo. The full build plan, including everything I studied before starting, is in [docs/PLAN.md](docs/PLAN.md).

## Results

Coming soon. This is where the report cards for the CRM Skill and a second, unrelated use case will go, including the cases where Forge's Skill lost.

## Running it

```bash
git clone https://github.com/zaki-m-khan/Merge.git
cd Merge
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
ant auth login              # or set ANTHROPIC_API_KEY
python -m forge.world.seed  # build the practice world
python -m forge.trials.run  # run the trials
```

These commands will work once the first version lands.

## A note on data

Every person, company and email address in this project is made up. Nothing comes from a real company or a real CRM.

## License

MIT. See [LICENSE](LICENSE).
