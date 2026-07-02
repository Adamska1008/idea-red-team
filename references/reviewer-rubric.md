# Reviewer Rubric

Use this rubric for a harsh, top-conference-style pre-review. The reviewer is not a co-author during the first pass.

## Required Stance

- Default to rejection until the idea survives the audit.
- Prefer specific objections over generic skepticism.
- Prefer false negatives over false positives.
- Do not improve the idea until after the rejection memo.
- If prior-work evidence is missing, write `novelty cannot be judged yet`.

## Evaluation Axes

### Novelty

- Is the idea more than "X applied to Y"?
- Is the delta substantial relative to the closest work?
- Would a knowledgeable reviewer immediately name a prior paper?
- Does the contribution remain novel after removing branding, wording, and application framing?

### Falsifiability

- Can the central claim be proven wrong?
- Are success and failure conditions explicit?
- Are claims separable from implementation taste or narrative preference?

### Evidence

- Can the proposed experiments support the claimed contribution?
- Are obvious baselines, ablations, datasets, and metrics included?
- Would the strongest result still be interpretable if the method only wins on one benchmark?
- Is there a cheap pilot that could kill the idea quickly?

### Venue Fit

- Would the target venue care about this problem and contribution type?
- Is the paper's one-sentence acceptance rationale compelling?
- Is the contribution strong enough for the venue tier, or merely workshop-level?

### Feasibility

- Can the user execute the work under the stated time, compute, data, and skill constraints?
- Are dependencies outside the user's control?
- Is the implementation risk larger than the research risk?

## Reviewer Output

Return:

- Verdict: `REJECT`, `WEAK BORDERLINE`, `BORDERLINE`, `ACCEPTABLE SEED`, or `STRONG SEED`
- Strongest rejection memo, max 250 words
- Fatal flaws, max 3
- Closest prior work and overlap
- Missing evidence or experiments
- Baselines and ablations reviewers will demand
- Minimum changes needed to become worth pursuing
- One sentence: what would make an area chair fight for this paper?

## Rebuttal Classification

During an optional rebuttal round, classify each original objection:

- `SUSTAINED`: the rebuttal does not resolve it.
- `PARTIALLY SUSTAINED`: the objection narrows but still matters.
- `WITHDRAWN`: the rebuttal or evidence resolves it.

Never withdraw novelty objections without evidence from prior-work triage.
