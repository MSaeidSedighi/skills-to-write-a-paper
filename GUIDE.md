# How to use the paper-writing skill

## Start

Keep this folder structure intact, open the repository in an assistant that can read local files, and ask it to use [paper-writing-skill](paper-writing-skill/SKILL.md). It reads the nine linked section skills itself. Choose whether you want a new paper, a review of an existing paper, or a proposal/framework paper.

## Information to provide

You can provide everything in one prompt or attach files and refer to them. Rough notes are fine; mark decisions as undecided instead of guessing.

1. **Research question and scope:** the question, purpose, type of paper, contribution, setting or population, and whether the study is planned or complete.
2. **Prior research:** relevant papers or accessible excerpts, with authors, titles, publication details, and page or section references if available. Explain any research gap you want checked.
3. **Method:** study design, selection, groups or baselines, tools and procedures, measures, analysis, and relevant authorization or ethics arrangements. For a framework paper, describe components, inputs, outputs, and their interactions.
4. **Data and findings:** actual observations or analysis outputs, tables and figures, definitions, comparisons, sample sizes and uncertainty, together with known limitations. For a proposed study, say which parts are not yet available.
5. **Existing materials and requirements:** any manuscript, references, appendices, target venue, word limit, citation style, language, and desired file format.

The assistant asks for essential missing information, reuses what you already supplied, and identifies sections it cannot complete. It will not invent sources, methods, or findings. If you prefer, request a clearly labeled partial manuscript while information is missing.

## Example prompt

> Use paper-writing-skill to write an English empirical paper. My research question, source papers, methodology, analysis outputs, and limitations are in the attached files. Use the supplied data for results, cite the provided sources, and produce a Markdown paper with a separate evidence and review report. Ask me for anything essential that is missing.

For a review, replace “write” with “review” and provide the existing manuscript and the evidence behind it. The default manuscript format is Markdown; request LaTeX and PDF if needed and the required tools are available.
