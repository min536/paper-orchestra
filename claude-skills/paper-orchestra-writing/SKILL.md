---
name: paper-orchestra-writing
description: Turn raw research materials (idea notes, experiment logs, result tables) into a full LaTeX paper draft by following Google's PaperOrchestra pipeline (outline → literature review → section writing → reviewer-driven refinement), with Claude itself doing each stage. Use when the user wants to write or restructure a whole paper or a major part of one (intro + related work, full draft, revision against reviewer comments) from their own notes and results, e.g. "이 실험 결과로 논문 초안 써줘", "인트로/관련연구 써줘", "리뷰 반영해서 고쳐줘". Not for single-paragraph polishing (use scientific-writing) or for finding papers alone (use paper-lookup / citation-management).
metadata:
  origin: fork of google-research/paper-orchestra (Apache-2.0), adapted for Claude Code
  source_repo: https://github.com/min536/paper-orchestra
---

# PaperOrchestra-style paper writing (Claude-native)

The upstream repo is a Python pipeline that calls Gemini/OpenAI APIs. This skill does
NOT run that pipeline (no extra API keys or spend). Instead Claude runs the same four
stages itself, using the upstream prompts as the stage specs.

Upstream prompts live in the local fork clone:
`~/skill-sources/paper-orchestra/methods/prompts/` and `.../autoraters/prompts/`.
Read only the prompt file for the stage you are in.

## Inputs to gather first (ask once if missing)

1. `idea.md`: method, contributions, system model / assumptions.
2. `experimental_log.md`: every number that may appear in the paper (simulation settings,
   baselines, metrics, ablations). This is the ground truth: never invent numbers.
3. Target venue + LaTeX template. Upstream ships `templates/cvpr2025` and `templates/iclr2025`.
   For IEEE venues (INFOCOM, ICC, GLOBECOM, TWC, JSAC, TMC), use the user's IEEEtran template
   or ask for it; pull formatting rules from the `venue-templates` skill.
4. A cutoff date for "prior work" (papers after it are concurrent work, not baselines).

## Stage 1: Outline (`methods/prompts/outline_agent.py`)
Produce `outline.json`: section skeleton from the template, per-section points, a
plotting plan (figure_id, plot/diagram, data source), and a literature search plan:
Intro = macro context (10-20 papers), Related Work = 2-4 method clusters (30-50 papers),
each with a limitation hypothesis and "bridge" to our method.

## Stage 2: Literature review (`methods/prompts/literature_review_agent.py`)
Run the search plan with `paper-lookup` (arXiv / Semantic Scholar / OpenAlex) and build
BibTeX with `citation-management`. Verify every paper exists; keep a `citation_map.json`
(key, title, year, abstract). Write Intro + Related Work citing ONLY collected papers.
Never claim SOTA over a paper that is not a baseline in `experimental_log.md`.

## Stage 3: Section writing (`methods/prompts/section_writing_agent.py`)
Fill the remaining sections (system model, method, evaluation, conclusion) from
`outline.json`. Tables use booktabs with numbers copied exactly from the log.
Figures: write plotting code with `scientific-visualization` / `seaborn`; diagrams with
`markdown-mermaid-writing` or TikZ.

## Stage 4: Review → refinement (`methods/prompts/content_refinement_agent.py`)
Get a structured review (use the `peer-review` skill, or the user's real reviews),
then revise the paper to address weaknesses and answer questions inside the text.
Keep a `worklog.json` of edits. Requests for new experiments not in the log are listed
for the user, not fabricated.

## Optional quality check (`autoraters/prompts/`)
For two drafts, run the side-by-side rubric in `sxs_quality_prompts.py` /
`lit_review_quality_prompts.py` and report which is better and why.

## Rules
- Compile with `latexmk -pdf` if available and fix errors before handing over.
- Output into a new folder next to the user's materials (e.g. `draft_YYMMDD/`); never
  overwrite their existing .tex without asking.
- Running the original Python pipeline needs GEMINI/OPENAI + Semantic Scholar keys; only do
  that if the user explicitly asks, and never read their .env.
