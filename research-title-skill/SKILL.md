---
name: research-title-skill
description: Draft and evaluate research-paper titles using supplied evidence and a review of relevant published title wording and patterns.
---

# Research paper title

Create three distinct, accurate, concise titles that show what the research does. Evaluate titles against the information available, separating checks of the title itself from claims that require supporting evidence. Use the user's language unless another output language is requested.

## Inputs

Use any research information already supplied, including a draft, abstract, notes, or full paper. Identify:

- The research question or purpose, and the subject or phenomenon studied.
- What was done and the study design or method, including whether the evidence is correlational, experimental, or another kind.
- The study's scope: population, data, setting, domain, or other relevant boundaries.
- The main output or contribution, if there is one, and any distinctive supported feature, method, or novelty.
- Any proposed title to evaluate, plus the target venue, language, and title constraints if known.

Ask focused questions together for any missing information essential to the requested task; do not ask again for information already supplied. For both generation and evaluation, obtain at least the purpose or question, what was studied, and what was done or the study design. Ask about scope and contribution if unclear; accept that either may be unknown or inapplicable. A full paper is welcome but not mandatory. Do not infer these facts from the title being evaluated or invent missing details.

When the user supplies a title for evaluation without this essential context, first give a brief, clearly labeled preliminary review of what the title itself shows, such as wording, clarity, length, and apparent elements. Do not assign a final score or assume that its claims match the study. Then ask for the missing research information together and wait for the response before completing the evaluation. If the user cannot provide the information or explicitly requests an assessment without it, offer a clearly marked partial assessment, scoring only what can be assessed and identifying unverified claims. When evaluating the three titles you generated, reuse the research context already gathered for generation; do not ask for it again. If essential information remains unavailable for generation, explain what is needed; do not fabricate three complete titles.

## Published-title review

By default, before suggesting titles, search accessible scholarly sources for published titles on similar research questions, subjects, methods, populations, or contexts. Examine the titles' wording, terminology, structure, and how they express the study's subject, method, and context. Summarize useful patterns and cite the titles or sources consulted. Use those patterns to inform the three suggestions without copying a published title or claiming that a term is prevalent from a handful of examples.

This is a review of **title construction**, not a literature review or novelty assessment. Do not investigate research gaps, compare the study's contributions with the literature, or claim that it is novel or distinct based on this search. Describe the user's contribution only as supported by the information they supplied. The searched publications do not establish facts or results about the user's research.

Google Trends may supplement this search for topics with sufficient public search interest, if available. Its results represent relative search interest, not absolute search volume or scholarly usage. State the region, period, and compared terms when reporting a comparison, and do not infer meaningful differences from insufficient data. Never choose a popular term that misrepresents the study or strengthens its claims beyond the evidence.

If the user opts out, search is unavailable, or no relevant titles can be accessed, proceed using the supplied information and state why the published-title review could not be completed. Do not invent sources, search results, or trend data.

## Writing guidelines

1. Extract the purpose, scope, method, contribution, and limits of the supplied evidence. Note which facts are explicit, uncertain, or unavailable.
2. Consider the class's A–D framework where applicable: **A** is the research output or subject; **B** the purpose or problem; **C** a distinctive characteristic or method; **D** the context or domain. For product-oriented research, retain A. For other studies, identify the subject or phenomenon rather than inventing a product. Select B, C, and D for relevance and information value. D can be omitted when the title is long or the context is not essential; retain it when omission would misrepresent scope. Give priority to details that communicate the research and its actual novelty.
3. Use the patterns “A to achieve B through C in D,” “a C-like A,” and “a C-oriented A to achieve B in D” as flexible starting points, not mandatory templates. Select a few meaningful terms, preferably three to seven principal terms, without forcing a fixed word count.
4. Write three meaningfully different titles. Each should accurately represent the work, guide the reader, use clear descriptive rather than promotional language, avoid unnecessary jargon, and be neither excessively short nor long. Include a method or context when it materially distinguishes the work; avoid unsupported superlatives and acronyms that obscure meaning. Respect known venue constraints.
5. Match claim strength to the design and evidence. For example, a correlational study supports wording such as “association” or “relationship,” not an unsupported claim that one variable causes, improves, or changes another. Do not imply a product, outcome, population, comparison, or novelty that was not supplied.

## Evaluation and scoring

Evaluate the three generated titles and any user-provided title using the same rubric. Explain deductions with specific phrases and supplied facts; suggest a correction for each significant issue. Apply these categories out of 100:

| Criterion | Points | What to assess |
| --- | ---: | --- |
| Research representation | 30 | Whether the title identifies the central subject, purpose, or contribution and conveys what was done. |
| Evidence and claim accuracy | 25 | Whether scope, method, causal strength, and other claims agree with supplied evidence. |
| Informative specificity | 20 | Whether useful purpose, method, distinctive feature, and context are included without misleading omissions. |
| Clarity and concision | 15 | Readability, descriptive wording, manageable length, and avoidance of needless jargon or promotion. |
| Presentation and constraints | 10 | Grammar and compliance with known language and venue requirements. |

Award partial points based on the evidence and explain the main deductions. Score accuracy only when the supplied research information permits a meaningful check; if it does not, mark that category **unverified**, report the sum and maximum of the categories actually assessed (for example, 60/75 assessed points), and do not present it as a total out of 100 or treat missing evidence as proof of error. Identify other unverified claims or unknown venue requirements explicitly. A title can be checked for wording and stated information on its own, but its consistency with the study cannot be established from the title alone. Even a full paper does not automatically establish every claim: identify the relevant supporting text when available.

After obtaining the available research context, give the user's title a final score and explain its strengths, deductions, unsupported claims, and suggested corrections. If the user explicitly chooses or must proceed without sufficient context, use the partial-assessment approach above. Do not claim that omitted components are certainly absent from the study.

## Output

After obtaining enough information, provide:

1. A brief summary of the research facts used and any important uncertainty, plus the published titles or sources consulted and the useful wording or title patterns observed. If the review was not completed, state why.
2. Three numbered title options, each with its score or assessed-points score, category breakdown, and a concise explanation of its strengths and deductions.
3. The same assessment for any title supplied by the user, including an explanation and correction of unsupported claims.
4. A recommended option with a short reason, followed by any checks that remain unverified or information needed to complete them.

## Example: causal claim in a correlational study

**Input**

> Research question: Is university students' daily social media use associated with sleep quality? An observational, cross-sectional survey of 200 university students measured self-reported daily use and sleep quality. The study examined associations and did not establish causation. Proposed title: “Social Media Use Causes Poor Sleep Quality in University Students.”

**Example output**

Facts used: The study examines an association in a cross-sectional survey of university students. The user has not supplied the results, so the direction and strength of any association remain unverified.

1. **Social Media Use and Sleep Quality Among University Students: A Cross-Sectional Survey** — **94/100** (representation 29/30; evidence 25/25; specificity 19/20; clarity 13/15; presentation 8/10). Clearly states the variables, population, and design; somewhat long.
2. **The Association Between Social Media Use and Sleep Quality in University Students** — **90/100** (representation 28/30; evidence 25/25; specificity 16/20; clarity 13/15; presentation 8/10). Clear and appropriately noncausal; it omits the survey design.
3. **Daily Social Media Use and Sleep Quality in a Survey of University Students** — **92/100** (representation 29/30; evidence 25/25; specificity 18/20; clarity 12/15; presentation 8/10). Includes daily use and the survey context, though it does not identify the cross-sectional design.

**Provided title: “Social Media Use Causes Poor Sleep Quality in University Students” — 64/100** (representation 25/30; evidence 5/25; specificity 14/20; clarity 12/15; presentation 8/10). “Causes” overstates a correlational design, and “poor” implies a finding not supplied. Replace the causal claim with “and” or “association between,” as in option 1.

**Recommendation:** Option 1 makes the study design explicit. The actual results and any venue-specific title rules remain unverified.

**Criterion tested:** A correlational design must not be described as establishing causation, and an unspecified result must not be assumed.
