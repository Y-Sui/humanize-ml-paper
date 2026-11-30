# Language evidence and scope

This file records the source observations behind the language guidance integrated into `prose.md`, `introduction.md`, `contributions.md` and `experiments.md`. It is provenance for the same default workflow, not a second style or a runtime switch.

## Source set

Read on 2026-11-23 from the supplied `thesis-latex/mywork/` directory. The core set contains eight manuscript versions from seven research families. The workshop and full What-If papers are versions of one study; agreement between them is not independent replication. Directory/year labels identify the supplied snapshots, not verified publication dates, acceptance or current paper status. Manuscripts can contain co-author edits and assisted text, so these are observations about the supplied writing, not proof that each sentence was written individually by the user.

| Key | Main file relative to the supplied source root |
|---|---|
| TableUnderstanding23 | `Structure + LLM (ACL)/main.tex` |
| FiDeLiS25 | `CAMERA_READY_ACL-25-FiDeLiS/main.tex` |
| OKGQA25 | `CAMERA_READY_ACL-25-OKGQA/main.tex` |
| MetaR26 | `ACL-26-Meta-Reasoner/main.tex` |
| WhatIfWorkshop26 | `ICLR-26-Workshop-What-If-Analysis/iclr2026/main.tex` |
| Conversation26 | `ICML-26-Conversation/main.tex` |
| TACT26 | `NIPS-26-Agent-Drift/main.tex` |
| WhatIf26 | `NIPS-26-What-If-Analysis/main.tex` |

`Table Provider (EMNLP)` was read as an early partial draft: the method is brief, the related-work file is fragmentary and the conclusion is empty. It is excluded from the eight-version counts. `abstract_todo.tex`, commented alternatives, LaTeX instruction files and checklists are not positive language examples.

The local `NIPS-26-What-If-Analysis/CLAUDE.md` is a separate source of explicit writing preferences. A preference in that file is distinguished below from a frequency in the manuscript text. Its venue, template and figure instructions are outside this language integration.

On 2026-11-30, an additional explicit writing preference was recorded from a user-endorsed research note (*Don't Just Penalize Reward Hacking—Learn From It*, Notion), documented below as E7. Like the `CLAUDE.md` directives, E7 is an explicit exposition preference rather than a frequency count from the original six-house corpus or the eight-manuscript set.

## Observations and integrated decisions

| ID | Evidence | Decision in the shared guidance |
|---|---|---|
| E1 | The explicit directive prefers use/show/help. Older versions contain more ornate verbs; the main-text extractor finds none of leverage/utilize/harness/empower/facilitate in TACT26 or WhatIf26 and one sentence containing that family in Conversation26. This is a small-sample observation. | Prefer ordinary, precise verbs and familiar combinations; retain established technical senses. Do not reproduce older inflated wording. |
| E2 | “Specifically” occurs somewhere in six of eight main texts, but not in TACT26 or WhatIf26. This does not measure second-sentence position or establish a quota. | Choose the next sentence by the relation it expresses, without a fixed opener or position. |
| E3 | “We find” occurs in seven of eight main texts. Neither “We have the following observations” nor “We attribute” occurs in the eight extracted main texts. | A finding can be stated directly or as a short bold claim, followed by evidence and a calibrated interpretation. These are alternatives within one workflow. |
| E4 | Conditions using given/once/if occur across all eight versions. A comma followed by “so” occurs in four, including all three recent Conversation26/TACT26/WhatIf26 texts. The source passages name a concrete prior object and give its consequence. | Preserve causal and conditional links; do not ban causal “so” or mid-sentence “therefore” by position or frequency. Check the inference itself. |
| E5 | Conversation26 explains the ranking baseline's role; TACT26 motivates step labels before the extraction method; WhatIf26 describes the state/action/predicted-change task in ordinary words. Recent introductions use a central question to identify a testable uncertainty. | State purpose and observable behavior before formal notation when needed; make referents explicit and let the subsequent study answer its central question. |
| E6 | The writing directive explicitly asks for “We want to ...” goal framing, ordinary words, connected sentences and no defensive justifications. The exact goal frame occurs in only one extracted version. Decorative em dashes are absent in TACT26 and WhatIf26 but present in Conversation26. | Goal framing is available, not a repeated obligatory sentence pattern. Avoid decorative phrasing and unsupported defensive prose; do not claim these preferences occur uniformly in every source. |
| E7 | The user-endorsed Notion exposition opens directly with the core problem question and straightforward baseline, explains concretely why the baseline's supervision signal is insufficient, reframes the problem with one vivid quoted decision-point example (“not only ..., but also ...”), walks through the method step by step (“Concretely, ...”) around one clean objective plus its simplest case, and addresses the obvious alternative directly. | Direct question-to-mechanism exposition is a first-class option for Abstracts and Introductions (`prose.md` §2–§3, §13; `introduction.md` §0). Avoid unnecessary throat-clearing before the core question, ground the key shift in one concrete decision-point example, walk through the mechanism around one clean objective, and evaluate the obvious alternative directly. |

These observations support language choices. They do not automatically change the page budgets, venue rules, math conventions, drawing defaults or optional figure adapters; E7 adds a direct question-to-mechanism option for Abstracts and Introductions alongside the original house templates. Scientific claims and numerical results must come from the current task, not these style sources. A source slip such as “In specific” is corrected rather than imitated.

## Short source excerpts

The following fragments are literal source excerpts, used to verify the rhetorical move. They are not substitute facts or reusable result claims. Surrounding revisions in `examples.md` §16 are synthetic.

| ID | Source file and line | Excerpt |
|---|---|---|
| E1 | `NIPS-26-What-If-Analysis/CLAUDE.md:27` | Prefer "use" over "utilize" |
| E3 | `NIPS-26-What-If-Analysis/src/abstract.tex:34` | We find that strong reasoning ability and model size alone are not enough |
| E4 | `NIPS-26-Agent-Drift/src/introduction.tex:14` | These failures matter because they affect both task success and efficiency. |
| E4 | `NIPS-26-Agent-Drift/src/method.tex:33` | This tight link between drift and resolve rate motivates our approach |
| E5 | `NIPS-26-Agent-Drift/src/method.tex:38` | To extract drift axes, we need labels for each trajectory step |
| E5 | `ICML-26-Conversation/src/methods.tex:31` | This baseline helps measure whether the generated critiques lead to actual improvements after revision. |
| E5 | `NIPS-26-What-If-Analysis/src/abstract.tex:31` | Given the current game state and a candidate action |
| E6 | `NIPS-26-What-If-Analysis/CLAUDE.md:46` | State goals directly as intentions |

## Reproduction and limits

The unmodified `tools/build_corpus.py` followed the eight main files and their active inputs, removed percent comments, normalized math/references, and marked main/appendix/caption/statement regions. The counts above use only `region == "main"` with case-insensitive phrase matching; an entry is manuscript presence, not an independent-author count. File/line markers and sentence splitting are approximate, so the short excerpts were checked in the raw active source lines separately. This is not a statistical estimate of all writing habits.

The generated corpus, source configuration, per-file hashes and observations remain outside the skill at `/dockerdata/agent_work/language-distillation_20261123/`. They are local analysis artifacts, not runtime dependencies. The skill ships only this evidence summary and short excerpts; it does not ship the full manuscripts, an author corpus, a vocabulary profile or a new selection mode. The existing phrase index and 1,272-entry lexicon retain their original six-house/16-reference source counts; none of their counts is relabelled as the new corpus.

To repeat the extraction, supply a JSON config listing the eight main paths and run:

```bash
python3 tools/build_corpus.py --config /path/to/sources.json --out /path/to/private-corpus
python3 tools/ps.py "We find" --corpus /path/to/private-corpus/corpus.jsonl -q
```

Checks of sentence length, connective shares and lexical frequency are advisory. They cannot certify grammar, causal validity, readable explanation or individual authorship. No blinded generation comparison has been run; the evidence here establishes traceable source choices and internal consistency, not a measured improvement in generated-paper quality.
