# Design

## Context

See proposal.md for why. In the seat briefs a REJECT vote already requires at least one Blocker, and APPROVE and CONDITIONAL require none. So "any Blocker vetoes" means the same thing as "any REJECT vetoes": with no REJECT left, every vote is APPROVE or CONDITIONAL, and the outcome is APPROVE plus required fixes. That makes the majority count dead code, so this change removes it rather than adding a second rule beside it.

## Goals / Non-Goals

**Goals:**
- No verified Blocker from any seat can be outvoted.
- A flaw that no code change can fix keeps the Blocker tag.
- The change stays prose-only and stays small: same three seats, same tags and votes, same report shape.

**Non-Goals:**
- Making review findings-only by default, narrowing CRITICAL for sample-sheet edits, and pruning stale hook paths. These are parked in `ROADMAP.md`.
- Changing STANDARD. A Blocker there already escalates to CRITICAL.

## Decisions

1. **Every seat's Blocker is a veto, and the majority count is removed.** Alternatives considered:
   - Give MELCHIOR-1 its own veto. This keeps two special cases, and CASPER-3 could still be outvoted on a real Blocker, such as a test that cannot fail.
   - Keep the majority and put Blockers above the tally in the report. The outcome would still say APPROVE.

   Extending the existing veto to every seat is one rule instead of two, and it keeps the word "veto" that the README, the BALTHASAR-2 brief, and `test_balthasar_veto` already use.

2. **A Blocker's fix may change the claim.** The brief's rule "if you cannot give a fix, tag it Fix" existed to stop vague Blockers. That stays: a Blocker still needs a concrete fix. What changes is that "drop or relabel the claim" counts as one. This matches `yashima-blueprint` step 4, which plans only claims that avoid an unfixable risk.

3. **Only a fix or the user clears a Blocker.** `receiving-feedback.md` rule 8 already does this for hard-rule findings. Generalizing it is the smallest way to make the veto mean "verified" without a new verification step: the author still checks each finding (rule 1), and only a disputed Blocker reaches the user. Alternative considered: let the author dismiss a Blocker with evidence. That reopens the outvote hole, because the author is not independent.

4. **The tally stays in the report.** It shows agreement between seats, and the "(2 seats)" agreement marking stays useful. The outcome line names the vetoing Blocker instead of "majority".

## Risks / Trade-offs

- [More REJECT outcomes from wrong Blockers] → Seats already have to give evidence and a concrete fix, and the author checks each Blocker first. A disputed one costs the user a one-line ruling, which keeps the user in control rather than the vote.
- [The theme drifts: the MAGI in Evangelion decide by majority] → The intro says the skill is named after the MAGI, and that here any seat's Blocker is a veto. The theme is flavor; the GLOSSARY entry is updated to match.
- [Agent behavior is not pytested] → Check it in test run 4 with a seeded confounded design, where MELCHIOR-1 should veto alone. Record the result in the run notes (ROADMAP watch).
