# Output Format

Use this final shape after the dossier, prior-work triage, and reviewer pass.

## Compact Final Decision

```text
Verdict: KILL | PIVOT | RUN SMALL PILOT | PROCEED

Why:
- ...

Biggest reviewer objection:
- ...

Closest prior work:
| Work | Overlap | Delta | Confidence |
| --- | --- | --- | --- |
| ... | ... | ... | HIGH/MEDIUM/LOW/UNKNOWN |

Fatal flaws:
1.
2.
3.

Minimum next evidence:
- ...

What not to do:
- ...
```

## If Novelty Is Unknown

Use this wording rather than inventing confidence:

```text
Novelty status: UNKNOWN
Reason: no reliable prior-work search was completed / the supplied related work is insufficient.
Decision consequence: do not proceed to full implementation; run prior-work triage first.
```

## If Rebuttal Round Was Run

Add:

```text
Rebuttal audit:
| Objection | Status | Reason |
| --- | --- | --- |
| ... | SUSTAINED/PARTIALLY SUSTAINED/WITHDRAWN | ... |
```
