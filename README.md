# journal-writer

**A rough idea, a dataset, or a half-finished draft in. A submission-ready Q1/Q2 manuscript out.**

An agent skill that runs a paper through the five stages most manuscripts actually fail at — framing, evidence, drafting, voice, and the audit before you hit submit. It is opinionated about one thing: **the writing is never allowed to outrun the data.**

```
/journal-writer "I have a thesis chapter on low-light image enhancement — what can I publish in Q1?"
```

> **Status: v1.0.** Prompt-only skill: no scripts, no network calls, no model weights. It was checked statically (frontmatter, description length, required markers, body structure). It has **not** produced a real submitted manuscript, and journal policies, limits and quartiles change — the skill is built to ask you to verify them against the venue's current author guidelines rather than assert them from memory.

## Why a workflow, not a "write my paper" prompt

Most AI drafting fails a paper in three predictable ways: it invents citations and numbers, it states journal facts it cannot know, and it writes claims stronger than the evidence. This skill is built around refusing all three.

| Failure | What the skill does instead |
|---|---|
| Invented citations, DOIs, baselines, numbers | Writes `[VERIFY CITATION]` / `[VERIFY DATA]` inline and tells you what would resolve it. Your numbers are copied exactly, never rounded or improved. |
| Confidently wrong about a journal | Asks for or looks up the current author guidelines; if it cannot check, emits an explicit **"Assumed (verify...)"** block |
| Overclaiming verbs | Every claim is mapped to the table, figure or ablation that supports it before drafting |
| Generic AI prose | A two-pass humanizer that strips AI patterns while preserving 100% of numbers, equations, LaTeX and `\cite` keys |
| Silent AI-assistance use | Flags the journal's disclosure policy once — the duty stays with you, the author |

## The five stages

| Stage | What happens | Gate |
|---|---|---|
| **0 — Angle refinement** | 3–5 question intake in one batch, six novelty-sharpening tests, 2–3 contribution angles compared side by side, then a locked **Research Blueprint** (falsifiable RQs, novelty matrix, figure/table plan, go/no-go rule) | You confirm the blueprint before anything is drafted |
| **1 — Venue alignment** | Journal requirements checked or explicitly assumed, plus a **Claim-to-Evidence Map**: every claim → its evidence → its status | No claim proceeds unbacked |
| **2 — Structured drafting** | Section by section (Abstract → Conclusion), each with a target share of the word budget and a list of what that section must not do | Drafted one section at a time, never dumped |
| **3 — Two-pass humanizer** | Pass 1 removes AI patterns and tightens; Pass 2 is a skeptical co-author read-through for cadence and hedging | Numbers, equations, `\cite` and `\ref` survive intact |
| **4 — Audit** | Citation and cross-reference consistency, then a ranked pre-submission reviewer critique and a checklist | Open `[VERIFY ...]` items must be zero |

It also handles the part nobody plans for: **responding to reviewers** — comments split into atomic items, classified, and answered with a revision table pointing at exact section/page/line locations.

## Install

Python 3.8+, standard library only. In the folder that holds this README:

```bash
python install.py
```

Windows: `py -3 install.py`. It validates the skill, then copies it to `~/.claude/skills/journal-writer` and stops, copying nothing, if a check fails. Other agents: `python install.py --target agents` (`~/.agents/skills`) or `--dest <folder>`. `python install.py --check` validates without copying. Restart your agent afterwards.

Manual install: copy this folder to `<your skills folder>/journal-writer`. The folder name must match the `name` in `SKILL.md`.

## What's in the box

```
SKILL.md        # the whole five-stage workflow, templates and checklists
install.py      # validate + install to a skills folder
```

That is deliberate. The skill is instructions for an agent, not a program; there is nothing to compile, no environment to break, and no API key to leak. The value is in the stage gates and the refusal rules.

## Honesty rules the skill enforces

- **Never fabricate** numbers, experiments, datasets, baselines, quotes, DOIs or bibliography entries.
- **Never assert journal facts from memory** — impact factors, quartiles, limits and policies are checked or flagged as assumptions.
- **Claims never outrun evidence** — each verb must be as strong as the data behind it.
- **Humanizing is style, not concealment** — if the venue requires AI-use disclosure, the skill says so and leaves the decision to you.
- **No promised experiments** in reviewer replies; anything not yet run is marked `[RESULT PENDING: ...]`.

## Requirements

- Python 3.8+ for `install.py` only.
- No API keys, no network access from this repo. The *agent* benefits from web search to check journal guidelines; without it, it asks you and marks the block "Assumed".

## Licence and credits

MIT — see [`LICENSE`](LICENSE). Authored by **Takbir Zaman Bhuiyan ([@TakbirZaman](https://github.com/TakbirZaman))**, 2026. Provenance notes in [`CREDITS.md`](CREDITS.md). No third-party text, code or data is bundled.

The reporting standards named in Stage 1 (CONSORT, PRISMA, STROBE, TRIPOD, ARRIVE) are referenced by name only, as things to look up — no checklist text from them is reproduced here.