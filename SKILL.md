---
name: journal-writer
description: Self-contained workflow for drafting Q1/Q2 academic journal papers, covering research brainstorming and angle refinement, a locked Research Blueprint (falsifiable RQs, novelty matrix, figure/table plan), venue and guideline alignment, a Claim-to-Evidence Map, section-by-section drafting (Abstract to Conclusion), a two-pass academic humanizer that removes AI patterns while preserving numbers, equations, LaTeX and \cite keys, and a citation, cross-reference and reviewer-readiness audit. Use whenever the user mentions a journal paper, manuscript, Q1 or Q2 venue, thesis-to-paper conversion, research gap, contribution framing, related work, ablations, natural or human-sounding scientific writing, humanizing a draft, checking \cite and \ref consistency, or reviewer objections, even if they only share a rough idea, dataset, or unfinished draft.
---

# Journal Writer

One skill, five stages, from rough idea to submission-ready manuscript. The stages exist because most manuscripts fail on framing and evidence, not on grammar. Work through them in order, skip only what the user has already done, and say in one line which stage you are starting at and why.

## Where to start

| The user brings | Start at |
|---|---|
| Rough idea, thesis chapter, dataset, "what can I publish?" | Stage 0 |
| Clear topic and results but no framing | Stage 0 (short form), then Stage 1 |
| Decided contributions, named journal | Stage 1 |
| Blueprint and verified evidence ready | Stage 2 |
| An existing draft to improve or humanize | Stage 3 (and 1 to map its claims) |
| "Check my citations / labels / reviewer risks" | Stage 4 |
| Reviewer comments received | Use the "After submission" section at the end |

## Non-negotiable rules

1. **Never fabricate.** No invented numbers, experiments, datasets, baselines, quotes, DOIs, or bibliography entries. If something is missing, write `[VERIFY DATA]` or `[VERIFY CITATION]` and tell the user what would resolve it. Numbers the user supplies are copied exactly.
2. **Never state facts about journals from memory as certain.** Impact factors, quartiles, limits, and policies change. Check the journal's current author guidelines when web tools exist; otherwise write an explicit "Assumed:" block and ask the user to verify.
3. **Claims never outrun evidence.** Every verb must be as strong as the data behind it.
4. **Do not dump a whole unverified manuscript in one pass.** Draft section by section (Stage 2).
5. **Humanizing is for style, not for hiding AI use.** If the target journal requires disclosure of AI assistance, that duty belongs to the author. Mention it once if the journal's policy is unknown or requires it.
6. **Ask little, then proceed.** One compact batch of questions at most; carry unanswered items forward as stated assumptions.

---

## Stage 0: Research brainstorming and angle refinement

**Activate** when the user brings a rough idea, thesis draft, dataset, or unfinished manuscript.

### 0.1 Intake batch (3 to 5 questions, asked together)

Skip anything already answered. Number the questions and keep them short.

1. **Venue and domain:** target journal(s) or field, tier ambition (Q1 or Q2), deadline?
2. **Research gap:** what is missing or failing in current work, and for whom?
3. **Assets:** datasets, baselines, trained models, results, code you already have, and what is still missing?
4. **Metrics:** which metrics will judge success, and how are they computed?
5. **Believed novelty:** what is new compared with the closest work you know?

After the batch, do not ask more. Proceed with explicit assumptions.

### 0.2 Novelty sharpening tests (apply silently, report failures)

- **Delta:** "Compared with [closest work], we differ in ___, which matters because ___."
- **Removal:** if the new component is removed, does performance or insight drop? If unknown, an ablation is required.
- **Mechanism:** can you explain why it works, not just that it does?
- **Generality:** one dataset or several? One setting or several?
- **Reviewer one-liner:** write the sentence a skeptical reviewer would use to dismiss it ("This is X plus Y"). The framing must answer it.
- **So what:** who changes what they do because of the result?

### 0.3 Compare 2 or 3 Framing and Contribution Angles

Choose angles that differ in kind (new method, new problem setting, new data or benchmark, analysis or understanding, empirical re-examination, theory, application study). Present them in this table, one or two lines per cell:

| | Angle A: [name] | Angle B: [name] | Angle C: [name] |
|---|---|---|---|
| Headline claim | | | |
| Novelty type | | | |
| Trade-offs | | | |
| Likely reviewer pushback | | | |
| Required ablations and experiments | | | |
| Data and compute needed | | | |
| Q1/Q2 feasibility (1 to 5) and why | | | |
| Biggest risk and mitigation | | | |

Give a recommendation in two or three sentences, including the main risk. Let the user pick, modify, or accept it. Combine angles only if the result is still one coherent story.

### 0.4 Lock the Research Blueprint

Use this template. Ask for confirmation before Stage 1.

```
RESEARCH BLUEPRINT: [working title]
Target venue and tier (confirmed or assumed):
Paper type: [method / analysis / resource / application / theory]

1. Problem statement
   Context (1 to 2 sentences) -> gap (1 sentence) -> why it matters (1 sentence)

2. Research questions and hypotheses (3 to 4)
   RQ1: ...
     H1: If [intervention], then [outcome] as measured by [metric] on [data],
         by at least [size], averaged over [n] runs.
     Falsified if: ...
   RQ2 ... RQ3 ... (RQ4 optional)

3. Contributions (max 4, each checkable)
   C1: ... -> evidence planned: [Table/Fig/Ablation]
   C2: ...

4. Novelty matrix against baselines
   | Method | Cite key | Capability 1 | Capability 2 | Capability 3 | Baseline? | Our difference |
   | Prior A | TODO | yes | no | partial | yes | |
   | Ours | n/a | yes | yes | yes | n/a | |
   (Tick only verified cells; mark others [VERIFY CITATION])

5. Method sketch (5 to 8 lines)

6. Experimental plan
   Datasets and splits; baselines; metrics; protocol (seeds, tuning budget,
   statistical tests); ablations; error analysis; efficiency measures

7. Figure and table plan
   | ID | Type | Claim it supports | Data source | Status |

8. Expected threats to validity and limitations

9. Risks and go/no-go
   "If experiment E1 gives less than X over baseline B, switch to Angle B."
```

Hypotheses need an intervention, a comparison, a metric, a dataset, and an expected size, plus a result that would count against them. For analysis papers, use research questions with explicit decision rules instead of forced hypotheses.

**Gate:** do not start Stage 1 until the user confirms the blueprint or says to proceed.

---

## Stage 1: Venue alignment and Claim-to-Evidence Map

### 1.1 Venue alignment

If the user names a journal (Elsevier, Springer, IEEE, PLOS ONE, Nature-family, ACM, Wiley, and so on):
- Look up or ask for: article types, word or page limit, abstract format and limit, keywords, reference style, template, figure and table rules, reporting standards for the field (for example CONSORT, PRISMA, STROBE, TRIPOD, ARRIVE, or ML reproducibility checklists), data and code availability policy, ethics statements, preprint policy, review model, and **AI-use disclosure policy**.
- Report what you found with its source.

If you cannot check, state this block and ask the user to verify:

```
Assumed (verify against the journal's current author guidelines):
- Article type and length: ...
- Abstract: ... words, structured or unstructured
- Reference style: ...
- Review model: single or double blind
- Required statements: data availability, code availability, ethics, conflicts, funding, AI-use disclosure
```

If no journal is named, use the generic conventions in Stage 2 and say so.

**Calibration (general, not a rule):**

| Dimension | Q1 usually expects | Q2 often accepts |
|---|---|---|
| Novelty | Defended delta over strong recent work | Solid incremental gain or new application |
| Baselines | Recent, strong, fairly tuned | Reasonable and current enough |
| Evidence | Several datasets or settings, ablations, significance tests, error analysis | Fewer datasets, key ablations |
| Analysis | Explains why, with limits | Reports what, some interpretation |
| Reproducibility | Code and data or full protocol | Protocol detailed enough to repeat |

### 1.2 Claim-to-Evidence Map

Build it before any prose. List every claim the paper will make.

| ID | Claim as it will appear | Section | Evidence pointer | Status | Note |
|---|---|---|---|---|---|
| C1 | Method X improves macro-F1 over B on D1 | Results | Table 2 | OK | numbers supplied by user |
| C2 | The relation encoder drives the gain | Ablation | none yet | `[VERIFY DATA]` | ablation not run |
| C3 | Prior work A ignores temporal edges | Related Work | `\cite{a2021}` | `[VERIFY CITATION]` | confirm in the paper |

Status values:
- **OK:** evidence in hand and checked against the supplied source.
- **`[VERIFY DATA]`:** needs a number, a result, an experiment, or a check. Tell the user which experiment would support it, or recommend softening or dropping the claim.
- **`[VERIFY CITATION]`:** the reference or what it is claimed to say is unconfirmed.
- **DROP:** unsupported; removed or softened.

Rules:
- Every numeric metric, comparison, or superiority claim maps to supplied data, a table or figure, or a verified citation.
- A claim with no pointer is not written as fact. It is softened, marked, or dropped.
- Inline markers use the exact tags above so they can be searched (`grep -n VERIFY *.tex`).
- A citation supports only what the cited paper actually says.
- Numbers in the text must match tables and figures exactly; list any mismatch.

---

## Stage 2: Section-by-section structured drafting

### 2.1 Process

- Draft **one section at a time** (or two short ones), then pause with a one-line status: what is done, what the user must confirm or verify. Continue when they say so. If every claim in several sections is mapped as OK, you may deliver those together.
- Recommended drafting order, because later sections constrain earlier ones: Methodology, Experiments and Results, Related Work, Introduction, Discussion, Conclusion, **Abstract last**. Deliver in paper order when assembling.
- Each section is drafted from the Blueprint and the Claim-to-Evidence Map, then goes through Stage 3 before the user sees it as final.
- Write in LaTeX when the user works in LaTeX: stable labels (`sec:`, `fig:`, `tab:`, `eq:`, `alg:`), `Table~\ref{}` or `\cref{}`, `booktabs` tables, cite keys that exist in the `.bib`. If a reference is needed and unknown, write `\cite{TODO-topic}` with `[VERIFY CITATION]`. Never invent BibTeX entries.

### 2.2 Section distribution

Shares are of the main text, excluding references and appendices. Adjust to the journal limit.

| Section | Share | Must contain | Must not contain |
|---|---|---|---|
| Abstract | 150 to 250 words | Context, gap, method, key quantitative result, scientific or practical implication | Citations, undefined acronyms, claims the paper does not show |
| Introduction | 10 to 14% | Problem motivation, concrete gap in prior work, synthesized limitations, approach in one paragraph, bulleted contributions | A literature dump, detailed results, inflated novelty |
| Related Work | 8 to 12% | Thematic synthesis grouped by mechanism or paradigm, explicit trade-offs, a closing gap statement | A flat "Author A did X; Author B did Y" list |
| Methodology | 18 to 25% | Notation, problem formalization, reproducible pipeline, dataset splits, hyperparameters and environment, baselines, evaluation protocol, complexity | Results, silent changes in notation, hidden hyperparameters |
| Experiments and Results | 28 to 35% | Main benchmark comparisons, ablations, sensitivity, efficiency, error and failure analysis, statistical rigor | Wins only, tuning on test data, uninterpreted tables |
| Discussion | 6 to 10% | Why the method works, practical implications, honest limitations, threats to validity | Restating tables, claims the data cannot support |
| Conclusion | 3 to 5% | Concise takeaway, answers to the RQs, concrete future work tied to a limitation | New results, a verbatim copy of the abstract |

### 2.3 Section notes

**Abstract.** One sentence each for context, gap, method, key result (with a number), implication. Avoid "novel" and "significant" unless backed.

**Introduction.** Funnel from context to a specific problem, to the gap, to the idea, to contributions. Each contribution starts with a verb and maps to evidence in the paper. The gap must follow from the novelty matrix. Roadmap paragraph optional and short.

**Related Work.** Group by idea, not by author. For each group: what it does, what it lacks, how that limits the problem at hand. Close with "Unlike these, our approach ...". Name the one or two works that matter and say why instead of bracketed cite dumps.

**Methodology.** Order: problem definition and notation, overview figure, component by component, training or inference procedure, complexity. Define every symbol on first use. Number only equations that are referenced. Keep one term per concept.

**Experiments and Results.** Cover:
- Datasets: source, size, splits, preprocessing, license.
- Baselines: why chosen, how tuned, whether numbers are re-run or copied.
- Metrics: definitions and rationale.
- Protocol: seeds or runs (mean and standard deviation), tuning budget, hardware, software versions.
- Main results table (best in bold), ablation per contribution, sensitivity analysis, efficiency (time, memory), error and failure analysis, statistical tests suited to the data.
- Every table and figure is introduced and interpreted in the text: what it shows, the key number, and why it matters.

**Discussion.** Start by answering each RQ. Then explain why. Then limitations and threats to validity (internal, external, construct, statistical). Then implications.

**Conclusion.** Brief. State what was shown, what it implies, and one concrete next step.

**Paragraph arc.** Every body paragraph follows **Claim, Evidence, Takeaway**: a topic sentence stating the claim, evidence (number, figure, citation), and a closing sentence saying what it means for the argument.

---

## Stage 3: Two-pass academic humanizer and natural writing engine

Run on **every drafted or edited section**, before presenting it as final. Both passes are required.

### 3.1 What to preserve (100%)

Do not alter, re-space, re-escape, or reorder:
- All numbers, units, statistics, p-values, confidence intervals, sample sizes
- Equations, math spans, and symbols; technical terms, acronyms, dataset and model names
- All LaTeX commands and environments, `\cite{}`, `\ref{}`, `\eqref{}`, `\cref{}`, `\label{}`
- `[VERIFY DATA]` and `[VERIFY CITATION]` markers, code, URLs, DOIs, direct quotations

Procedure: treat each protected span as an opaque token, rewrite the prose around it, then confirm the set of tokens is identical in content and order. If something cannot be improved without touching a protected span, leave it and flag it.

### 3.2 Pass 1: pattern removal and tightening

Scan for the patterns below, replace them, and tighten wordiness.

**AI-pattern blacklist and replacement table**

| Pattern | Examples | Replace with |
|---|---|---|
| Hype and cliché words | delve, revolutionize, groundbreaking, pivotal, testament, underscore, landscape (figurative), navigate (figurative), game-changer, intricate, tapestry, realm, paramount, cutting-edge, seamless | The plain word, or the specific fact. "Plays a pivotal role" becomes "accounts for most of the gain (Table 4)" if true, otherwise "contributes to" |
| Fancy verbs | leverage, harness, utilize, showcase, foster, bolster, streamline, elevate | use, show, support, simplify |
| Stacked transitions | Moreover, Furthermore, Additionally, Consequently in consecutive sentences | Delete where the logic is obvious; keep one connector only where it states a real relation; vary (but, so, because, then); link by repeating a key noun |
| Symmetrical contrast templates | "not just X, but Y", "not only X but also Y", "more than just X", "it is not X; it is Y" | State Y directly. Keep a contrast only when the reader really holds the wrong belief about X |
| Robotic openers and summaries | "In conclusion,", "In summary,", "Overall,", "It is worth noting that", "It should be emphasized that", "Notably,", "Importantly,", "In today's rapidly evolving world" | Delete, or start with the point. If it matters, the sentence shows it |
| Formulaic field openers | "In recent years, X has attracted increasing attention", "With the rapid development of X" | A concrete problem statement with a citation |
| Inflated significance | paves the way for, opens new avenues, sheds light on, of paramount importance, bridges the gap | Name the specific problem addressed or the next question |
| Trailing "-ing" commentary | ", highlighting the importance of ...", ", underscoring the need for ..." | Delete, or make it its own sentence if it asserts something checkable |
| Empty intensifiers | extensive, comprehensive, thorough, a wide range of, numerous, various | State the count: "three datasets (A, B, C)" |
| Novelty padding | "novel" repeated, "to the best of our knowledge" repeated, "for the first time" | Keep one defended instance; otherwise state the difference |
| Vague hedging | somewhat, relatively, fairly, quite, to some extent | Quantify or cut |
| Vague attribution | "studies have shown", "experts agree" | Name the cited work, or flag `[VERIFY CITATION]`; never delete a real `\cite` |
| Triplet padding | "efficient, effective, and robust" | Keep only items that carry distinct information |
| Copula avoidance | serves as, functions as, boasts, features | is, has |
| Synonym cycling | "the model", "the framework", "the system", "the solution" for one object | One term per concept |
| Cliché contribution lists | "a novel method, extensive experiments, strong results" | Each contribution names a specific result |
| Citation dumping | "Many methods exist [3, 7, 9, 12, 15]" | Cite the one or two that matter and say why |
| Chatbot artifacts | "Certainly!", "As an AI", "Here is a revised version" | Delete |

**Over-claiming verbs: tone down to match evidence**

| Instead of | Use |
|---|---|
| proves, establishes, confirms | indicates, suggests, is consistent with; or "demonstrates under [setting X]" when tested |
| demonstrates (broad) | shows, on [datasets/conditions] |
| guarantees, ensures | tends to, reduces the risk of, under assumption A |
| significantly (no test) | substantially, with the number; use "significant" only with a test and p-value |
| outperforms all | outperforms the compared baselines on [data] by [margin] |
| solves | addresses, reduces |
| always, never | in all tested cases, in none of the tested cases |

Keep hedges that reflect real uncertainty, once per claim ("suggests", not "may potentially suggest").

**Tightening:** cut "in order to" to "to", "due to the fact that" to "because", "a number of" to a count or "several", "it is possible that" to "may". Remove em-dash asides where a comma, colon, parentheses, or a new sentence works better; heavy em-dash use is a pattern.

### 3.3 Natural academic cadence

- **Vary sentence length.** Mix short direct sentences (6 to 12 words) with analytical ones (20 to 30 words). Split sentences that chain three or more clauses. Never three consecutive sentences of the same length or shape.
- **One arc per paragraph:** Claim, Evidence, Takeaway. End on the takeaway, not a recap.
- **Active voice where it improves clarity** ("We evaluate three baselines"). Keep the passive where the actor is irrelevant ("Samples were centrifuged at 4 °C").
- **Lead with the point.** No warm-up sentences.
- **Concrete over abstract.** Replace "performance improved" with the metric and the margin.
- **Direct verbs:** is, shows, reduces, increases, requires.
- **Register stays formal:** no slang, no rhetorical questions in Methods or Results, no manufactured drama. Neutral and precise is the human voice in scientific writing. Do not add opinions, humor, or fake imperfections.
- **Use "we"** if the venue and author convention allow it; otherwise stay impersonal consistently.

### 3.4 Pass 2: critical human read-through

Ignore the original. Read the Pass 1 output start to finish as a skeptical co-author and check:

- [ ] No blacklist pattern survived, and none was newly introduced
- [ ] No substitution tics (for example "leverage" swapped for "harness")
- [ ] No runs of equal-length sentences; no paragraph that ends in a recap or slogan
- [ ] No awkward joins, dangling "This", or orphaned pronouns left by deletions
- [ ] Every paragraph has a clear Claim, Evidence, Takeaway
- [ ] Hedges match the evidence; no verb stronger than its data
- [ ] Terminology is consistent (one term per concept)
- [ ] Read-aloud test: would a researcher say this sentence?
- [ ] Protected spans are identical to the input; claims neither strengthened nor weakened; nothing added that the source did not say

### 3.5 Humanizer output

When the user asks only for humanizing, return: the revised text in the same format as the input, then at most five bullets on what changed, then a short **Flags** list for anything unsupported or unfixable without guessing. When drafting a section, run the passes silently and deliver the final text with its open markers.

**Example (preservation mode)**

Before:
> Moreover, our novel framework \cite{lee2023} delves into the intricate dynamics of graph attention, showcasing a remarkable improvement of 4.2\% in F1 on ADR-2 (Table~\ref{tab:main}). Furthermore, it is worth noting that the ablation in Section~\ref{sec:abl} underscores the pivotal role of the relation encoder.

After:
> Our framework \cite{lee2023} models graph attention over several relation types and improves F1 by 4.2\% on ADR-2 (Table~\ref{tab:main}). The ablation in Section~\ref{sec:abl} shows the relation encoder contributes to the gain `[VERIFY DATA: size of contribution]`.

---

## Stage 4: Citation, cross-reference, and reviewer-readiness audit

Run on the assembled manuscript or any section the user wants checked. Needs the `.tex` and `.bib` text; ask for them if missing.

### 4.1 Citation audit

1. Collect every key from `\cite`, `\citep`, `\citet`, `\parencite`, `\textcite`, `\autocite`, `\nocite` (split comma lists; ignore comments).
2. Collect every key defined in the supplied `.bib` (or `\bibitem`).
3. Report:
   - **Missing:** cited but not in `.bib` (error). Suggest close matches and case mismatches.
   - **Unused:** in `.bib` but never cited (warning).
   - **Duplicate keys** and **incomplete entries** (missing author, title, or year).
   - **Unverified claims:** any statement attributed to a citation that the user has not confirmed. Tag `[VERIFY CITATION]`.
4. Never create, complete, or "fix" a bibliographic entry from memory. If metadata is needed, tell the user to confirm it from the publisher page, DOI, or a database such as CrossRef.

If code execution is available, this quick check helps (adapt paths):

```bash
grep -ohE '\\[a-zA-Z]*cite[a-zA-Z]*\*?(\[[^]]*\])*\{[^}]*\}' *.tex | sed -E 's/.*\{([^}]*)\}/\1/' | tr ',' '\n' | sed 's/ //g' | sort -u > cited.txt
grep -ohE '^@[a-zA-Z]+\{[^,]+' refs.bib | sed -E 's/@[a-zA-Z]+\{//' | sort -u > defined.txt
echo "MISSING:"; comm -23 cited.txt defined.txt; echo "UNUSED:"; comm -13 cited.txt defined.txt
```

### 4.2 Cross-reference audit

- Every `\ref`, `\eqref`, `\cref`, `\autoref` target has a matching `\label`; flag duplicates and unreferenced labels.
- `\label` placed after `\caption` inside floats; consistent prefixes (`sec:`, `fig:`, `tab:`, `eq:`).
- Every table and figure is cited in the text, in order of first mention, **and interpreted** (what it shows, the key number, why it matters). List any that are merely cited or never mentioned.
- Numbers in the prose match the tables, figures, and abstract.
- Notation and acronyms are defined on first use and used consistently.

### 4.3 Pre-Submission Q1/Q2 Reviewer Critique

Write as a skeptical reviewer would. Output this exact structure:

```
PRE-SUBMISSION REVIEWER CRITIQUE
Overall assessment (2 to 3 sentences): ...

Top 3 likely objections
1. [Objection, in the reviewer's voice]
   Why it will be raised: ...
   Pre-empt: [specific text change, added experiment, or new limitation sentence, and where]
2. ...
3. ...

Other risks (brief): ...
Open items: [VERIFY DATA] list / [VERIFY CITATION] list
```

Draw objections from this checklist, ranked by how much damage each would do:
1. Is novelty over the closest work stated and defended?
2. Are baselines recent, strong, and fairly tuned?
3. Do ablations isolate each claimed contribution?
4. Is the improvement larger than run-to-run noise (seeds, tests, intervals)?
5. Are datasets sufficient; any leakage or train/test overlap?
6. Are "why it works" claims supported by analysis?
7. Are limitations and failure cases shown honestly?
8. Is it reproducible from the text (code, data, hyperparameters)?
9. Is claim scope matched to evidence?
10. Are ethics, bias, privacy, and required statements handled?

### 4.4 Pre-submission checklist

- [ ] Blueprint and paper agree: RQs, contributions, and conclusions line up
- [ ] Every claim mapped; no unresolved `[VERIFY DATA]` or `[VERIFY CITATION]`
- [ ] Citation and cross-reference audit clean; every figure and table interpreted
- [ ] Abstract within the limit and consistent with results
- [ ] Reference style and template match the journal; DOIs present
- [ ] Statements complete: data availability, code availability, ethics, conflicts, funding, author contributions, AI-use disclosure where required (use `[AUTHOR TO COMPLETE: ...]` placeholders for facts you do not have)
- [ ] Blind-review requirements met if applicable
- [ ] Cover letter drafted: fit with the journal, key contribution in two sentences, no overclaiming
- [ ] Final read-aloud pass for flow and consistent terms

---

## After submission: responding to reviewers

If the user pastes reviewer comments:
1. Split into atomic numbered comments (R1.1, R1.2, R2.1 ...), keeping the reviewer's words verbatim.
2. Classify each: must-fix, clarification, additional experiment, respectful disagreement, out of scope, no action.
3. Produce a revision table: comment, category, action, manuscript location, effort, status.
4. Draft replies: thank once briefly, state what changed or the reasoned position with evidence, and point to the exact location (section, page, lines, table). Disagree with evidence and offer a text change that prevents the same misreading.
5. Use `[RESULT PENDING: describe experiment]` for anything that depends on work not yet done. Never promise experiments the user has not agreed to run, and never report results that do not exist.
6. Run Stage 3 on the letter and Stage 4 on the revised manuscript.

---

## Output conventions

- Stage 0 and 1 artifacts: compact tables or short lists so the user can react quickly.
- Section drafts: LaTeX or Markdown matching the user's format; for long drafts, write to files if file tools are available.
- End every stage with one line: what is done, what the user must decide or verify next.
- End every draft with the list of open `[VERIFY DATA]` and `[VERIFY CITATION]` items.
- Keep chat replies concise; put detail in the artifacts.
