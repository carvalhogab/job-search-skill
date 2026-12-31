# Job search skill for Claude

A Claude skill that finds job postings, removes the ones already seen, scores the rest against written criteria, and produces a shortlist for a person to decide on.

I'm a designer. I built this with Claude Code for my own use, and treated it as a design problem: how much should the AI do alone, and where should a person stay in charge?

## How it works

```
criteria file → search → filter → score → shortlist → my decision → tracker
                                                          ↑
                                              nothing is sent without me
```

1. Reads the criteria from a plain text file.
2. Runs one search per keyword through an Apify Actor, connected with Composio.
3. Removes duplicates, postings already seen, and dealbreakers.
4. Scores each posting from 1 to 5, with one line explaining why.
5. Writes a shortlist and waits for a yes or no.

## Design decisions

- **The criteria live outside the skill.** I can change what I'm looking for without touching the instructions.
- **Every score has a reason.** A number alone is hard to trust or correct.
- **The skill has a memory.** A simple CSV stops the same posting from coming back every day.
- **Spending has a limit.** Each run has a maximum cost, and larger runs need approval.
- **Empty results are treated as a problem to check.** A run can say "succeeded" and still return nothing.
- **A person decides.** The skill never applies, sends or contacts anyone.

## What's inside

| File | What it is |
|---|---|
| `skills/job-search/SKILL.md` | The skill itself |
| `examples/target-criteria.md` | Example criteria |
| `examples/seen.csv` | Example tracker |
| `examples/shortlist.md` | Example result |

All example data is made up.

## Try it

1. Copy `skills/job-search` into the `.claude/skills` folder of your project.
2. Copy the criteria example to `profile/target-criteria.md`, edit it, and add your CV as `profile/cv.md`.
3. Connect Apify through Composio.
4. Ask Claude: "Find new jobs for me."

Check the terms of any site or Actor you use before running searches.

## Built with

Claude Code · Composio · Apify
