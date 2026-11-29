# Proposal

## Why

In a CRITICAL review, a majority vote can approve a change while one seat still holds a Blocker. MELCHIOR-1 is the only seat that judges the science, so a fatal statistical or design flaw it finds can lose 2-1. Only BALTHASAR-2's hard-rule REJECT can veto today. Separately, a seat that finds a flaw no code change can fix (for example, condition fully confounded with batch) must downgrade it from Blocker to Fix, because a Blocker requires a concrete fix. Both rules let a wrong conclusion pass review. That kind of failure is severe and irreversible once it reaches a paper, so this item is admitted under the Yashima clause (`SCOPE.md`). It came from the 2026-11-29 UX brainstorm.

## What Changes

- **Any seat's Blocker is a veto.** At CRITICAL, the outcome is REJECT while any seat has an unresolved Blocker, whatever the other votes. The majority count is gone. The report still shows each seat's vote and the tally, but as seat opinion. Without a Blocker, the outcome is APPROVE, with any CONDITIONAL seat's required fixes listed (unchanged).
- **The safety veto is folded in.** A hard-rule violation is a Blocker, so the separate safety-veto requirement is subsumed. The report still labels a hard-rule REJECT with `(hard rule N)`.
- **A Blocker keeps its tag when no code fix exists.** Its Fix may change the claim instead of the code: drop it, or relabel it as descriptive or within one batch. A Blocker still needs a concrete fix; "be careful" is not one.
- **Only a fix or the user clears a Blocker.** The author may push back with evidence as before, but a disputed Blocker from any seat goes to the user for a ruling. Today this protection applies to hard-rule findings only.
- Docs follow: magi-review `SKILL.md` (intro, step 5, report example), `seat-briefs.md` (tags, BALTHASAR-2 line), `receiving-feedback.md` rule 8, README skill table, GLOSSARY "MAGI" and "Veto" entries, and the `code-review` spec Purpose.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `code-review`: the CRITICAL outcome rule (any Blocker vetoes; the majority vote is removed), the finding format (a Blocker may carry a claim-level fix), and skeptical feedback handling (a disputed Blocker needs the user's ruling). The separate safety-veto requirement is removed as subsumed.

## Impact

- `skills/magi-review/SKILL.md`, `references/seat-briefs.md`, `references/receiving-feedback.md`: prose only, no code.
- `README.md`, `GLOSSARY.md`, `openspec/specs/code-review/spec.md` (Purpose line).
- `tests/test_skill_docs.py::test_balthasar_veto` still passes: the BALTHASAR-2 brief keeps the word "veto". No new pytest, because the outcome rule is agent behavior, checked in the next test run.
- STANDARD reviews are unchanged: a Blocker there already escalates to CRITICAL.
