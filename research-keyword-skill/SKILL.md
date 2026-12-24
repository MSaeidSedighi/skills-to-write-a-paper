---
name: research-keyword-skill
description: Extract, suggest, and evaluate research-paper keywords for relevance, specificity, searchability, and redundancy.
---

# Research paper keywords

Identify searchable terms that represent the paper's central problem, domain, and method. Suggest and evaluate keywords using the supplied research evidence, and explain why each proposed term is retained, replaced, merged, removed, or left unverified. Use the user's language unless another output language is requested.

## Inputs and missing information

Use the whole paper, its title and abstract, relevant sections, research notes, or a description supplied in conversation. A user may provide one or more files or a folder; inspect relevant accessible materials using available tools, including their content rather than filenames alone. Report unreadable or inaccessible files, do not claim to have examined them, and ask the user for the missing text or an accessible copy. Avoid assuming that every file in a folder is part of the same paper; ask when the intended materials are ambiguous. Identify:

- The research question or problem, its main concepts, and the study's domain and scope.
- The method or study design and any central population, dataset, system, or setting.
- The contribution or findings where available, if relevant to identifying the study's concepts.
- Any initial keyword list, target journal or indexing system, requested language, and keyword-count or vocabulary constraints.

Ask focused questions together for missing essential research context. For generation or a final evidence-based evaluation, obtain enough information to identify the problem, domain, and method; a full paper is helpful but not required. Ask about relevant scope or contribution when unclear and accept that details may be unknown or inapplicable. Do not invent concepts, methods, findings, or indexing requirements.

When a user supplies only a keyword list for evaluation, first give a brief, labeled preliminary review of visible repetition, possible synonymy, and generality. Do not assume relevance or issue a final evidence-based score. Ask for the paper or missing context and wait. If the user cannot provide it or explicitly wants an evaluation without it, provide a clearly labeled partial review, mark relevance and uncertain synonymy as unverified, and score only assessable criteria. Reuse context already gathered when evaluating your own suggestions; do not ask for it again. If essential information remains missing for generation, explain what is needed and offer an explicitly incomplete list only if useful.

## Terminology search

By default, when suggesting keywords, search accessible relevant scholarly papers or indexing vocabularies for terminology used for similar problems, domains, and methods. Inspect actual keywords, titles, or abstracts as available, and cite the sources and the terms they informed. Use this as a terminology check, not a literature review or a search for research gaps or novelty. Never copy a list wholesale, claim a term is widely used from a few examples, or add a term unsupported by the user's study. External papers cannot establish facts or findings about the user's research.

When useful and available, Google Trends can supplement the scholarly check for topics with enough public search interest. It measures relative public search interest, not scholarly prevalence or absolute search volume; report the terms, region, and period for any comparison. Popularity never overrides accuracy, and sparse data must not be treated as a reliable ranking.

If the user opts out, search is unavailable, or no useful sources can be accessed, proceed with the supplied research information and state that the terminology search could not be completed. Do not fabricate sources, results, or trend data.

## Writing and selection guidelines

1. Extract the main concepts from the research question, domain, and method. Include a relevant population, setting, or contribution when it materially helps identify the work; do not add a term solely because it sounds popular. Distinguish the study's evidence from external terminology sources.
2. Form concise, recognizable, searchable terms or phrases that accurately describe those concepts. Prefer field-appropriate wording and meaningful specificity. Avoid very broad terms that could describe many unrelated papers and terms so narrow that they misrepresent or unnecessarily restrict the study.
3. Compare candidate phrases in context. Remove exact duplicates and merge synonyms that refer to the same concept; retain distinct terms if they denote meaningfully different concepts or an explicit venue/indexing requirement calls for both. Explain the choice and do not treat every related term as a synonym. Consider spelling variants and abbreviations, but expand or retain them according to audience and venue rules.
4. Remove terms that contradict or are unrelated to the supplied research, explaining why. If a term's relevance cannot be decided from available evidence, mark it unverified and ask for clarification rather than asserting it is irrelevant. Do not infer that a method, population, or result is present merely from a proposed keyword.
5. Select a balanced list covering the main problem, domain, and method where appropriate. By default, provide at least five distinct, supported keywords. If the supplied material does not support five, identify possible keeps and removals as preliminary, ask for further details that could reveal additional relevant concepts, and wait. Do not present a final list or final scores until the user responds, and do not pad the list with redundant, irrelevant, or invented terms. If the user cannot provide more detail, clearly label a shorter list as incomplete and explain why. Follow an explicit venue requirement or user-requested count when it differs from this default. The class guidance generally recommends more than five; this default follows the user's requested minimum of five.

## Evaluation and scoring

Evaluate the suggested list and any user-provided list using the same rubric. Explain deductions using individual terms and the available research information.

| Criterion | Points | What to assess |
| --- | ---: | --- |
| Coverage | 25 | Representation of the main problem, domain, and method, with other important concepts as appropriate. |
| Relevance and accuracy | 25 | Whether each term is supported by and accurately represents the research. |
| Specificity and searchability | 25 | Appropriate specificity, recognizable terminology, and usefulness for finding the paper. |
| Distinctness | 15 | Avoidance of duplicates and unnecessary synonyms while retaining meaningful distinctions. |
| Format and constraints | 10 | Clear, consistent phrases and compliance with known language, count, and venue rules. |

For each initial term and each suggested addition, record a decision and a short reason grounded in the research or the text of the list. If relevance cannot be assessed, mark that category **unverified** and report the score and maximum for the assessable categories only, such as 55/75 assessed points; do not convert it into a score out of 100. Similarly omit another category from the assessed maximum if it cannot be meaningfully evaluated. Identify unknown venue requirements and uncertainty. Do not infer that a source proves a claim merely because it contains a keyword.

## Output

Once enough context is available, provide:

1. A brief summary of the research concepts and any uncertainty, plus the sources consulted and terms informed by them if the terminology search was completed; otherwise state why it was not completed.
2. A recommended keyword list, with the number of terms and a short explanation of its coverage.
3. A decision table covering every user-provided term and suggested addition: term, keep/merge/remove/replace/unverified, and reason. Name the retained term when merging or replacing.
4. The initial list's score when provided and the recommended list's score, each with category breakdown and main deductions. Explain any unverified checks and unknown requirements.

## Example: synonyms and an unrelated term

**Input:** A cross-sectional questionnaire studies the association between daily social media use and sleep quality among university students. Initial keywords: “social media use,” “social networking use,” “sleep quality,” “university students,” “cross-sectional survey,” and “quantum computing.” In this study, the first two phrases refer to the same activity; quantum computing is unrelated.

**Illustrative response:** Keep “social media use,” “sleep quality,” “university students,” and “cross-sectional survey.” Merge “social networking use” into “social media use” because the supplied context treats them as synonyms. Remove “quantum computing” because it does not describe the study. The four-term list is not padded merely to reach a count; a fuller response would include the rubric scores and decision table.

**Criterion tested:** Explain why equivalent terms are merged and an unrelated term is removed while preserving relevant concepts. This example is illustrative, not a record of an independent test.
