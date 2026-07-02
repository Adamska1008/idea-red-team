---
name: research-idea-red-team
description: Red-team a research idea before implementation or submission. Use for harsh novelty checks, closest-prior-work triage, top-conference venue fit, fatal-flaw audits, reviewer simulation, kill-argument workflows, or deciding whether to kill, pivot, pilot, or proceed with a research idea. Do not use for friendly brainstorming until the strongest rejection case is complete.
---

# Research Idea Red Team

Use this skill as a pre-implementation kill gate for research ideas. Treat the idea as unproven until novelty, falsifiability, evidence, venue fit, and feasibility survive adversarial review.

The goal is not to be encouraging. Prefer false negatives over false positives. Do not improve or polish the idea until after the rejection memo and fatal-flaw audit are complete.

## Inputs

Collect or infer:

- Idea description
- Target venue or venue tier
- Field and subfield
- Contribution type: new problem, method, setting, benchmark, theory, system, dataset, or analysis
- Claimed novelty and mechanism
- Expected empirical or theoretical claim
- Available constraints: time, compute, data, implementation ability, collaborators
- Known related work

If critical information is missing, ask at most three concise questions. If enough context exists, proceed and mark assumptions explicitly.

## Workflow

1. Build an idea dossier.
   - Use `references/idea-dossier-template.md` when a reusable artifact is useful.
   - Include the one-sentence contribution, claimed novelty, mechanism, expected evidence, target venue, constraints, known related work, and open uncertainties.

2. Extract 3-5 core claims.
   - Separate claims about novelty, mechanism, empirical performance, practical value, and venue relevance.
   - Rewrite vague claims into falsifiable claims where possible.

3. Run prior-work triage.
   - Search scholarly sources when tools and user permissions allow it.
   - Prefer primary sources: arXiv, Semantic Scholar, OpenAlex, ACL Anthology, DBLP, Papers with Code, and recent target-venue proceedings.
   - For each close work, record citation, year, link or identifier, overlap, and delta.
   - If no reliable search was performed, set novelty to `UNKNOWN`; do not guess.

4. Run the adversarial reviewer pass.
   - If the user explicitly asked for a subagent or reviewer agent, spawn `research_idea_reviewer` when available. Use `templates/codex/research-idea-reviewer.toml` as the custom-agent template if it has not been installed yet.
   - Give the reviewer only the dossier, prior-work table, target-venue assumptions, and constraints.
   - Ask for the strongest rejection memo before any improvement suggestions.
   - If subagents are unavailable, perform a clearly labeled single-agent adversarial pass and state that it was not independent.
   - Use `references/reviewer-rubric.md` for the rubric.

5. Optionally run a rebuttal round.
   - Write a short, honest author rebuttal to the strongest objections.
   - Ask the reviewer to classify each objection as `SUSTAINED`, `PARTIALLY SUSTAINED`, or `WITHDRAWN`.
   - Keep unresolved objections visible in the final decision.

6. Make the kill-gate decision.
   - Use `references/output-format.md`.
   - Return one of: `KILL`, `PIVOT`, `RUN SMALL PILOT`, `PROCEED`.
   - Include why, the biggest reviewer objection, the minimum next evidence, and what not to do.

## Decision Rules

Use `KILL` when the idea is mostly a known result, an obvious "X applied to Y" without a real delta, unfalsifiable, unsupported by feasible experiments, or irrelevant to the target venue.

Use `PIVOT` when the current framing fails but a narrower or different claim could become interesting.

Use `RUN SMALL PILOT` when the idea is risky but has a cheap, decisive experiment that could falsify it quickly.

Use `PROCEED` only when the idea has a credible novelty delta, a falsifiable claim, feasible evidence, reviewer-demanded baselines are identifiable, and the venue-fit story can be stated in one strong sentence.

## Guardrails

- Do not treat LLM novelty judgment as ground truth.
- Do not cite papers that were not actually found or supplied.
- Do not bury uncertainty; mark `UNKNOWN` where evidence is missing.
- Do not praise the idea before completing the fatal-flaw audit.
- Do not recommend full implementation when a cheap pilot can resolve the core risk.
- Do not let the parent agent act as both friendly advisor and final reviewer without separating the passes.
