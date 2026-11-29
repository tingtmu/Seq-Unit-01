# Tasks

## 1. Seat briefs

- [ ] 1.1 In `skills/magi-review/references/seat-briefs.md` Common header, change the Blocker tag: a Blocker needs a concrete Fix, which may change the claim instead of the code (drop it, or relabel it as descriptive or within one batch) when no code change can fix the flaw; tag it Fix only if no concrete fix of either kind exists. Verify `test_common_header_has_finding_format` passes.
- [ ] 1.2 In the BALTHASAR-2 section, replace "Your hard-rule REJECT is a veto over the other seats" with wording that any seat's Blocker is a veto, keeping the `(hard rule N)` label. Verify `test_balthasar_veto` passes.

## 2. Skill flow and feedback rules

- [ ] 2.1 In `skills/magi-review/SKILL.md`, rewrite step 5: any unresolved Blocker from any seat is a veto (outcome REJECT, naming the seat and the Blocker, with `(hard rule N)` when it cites one); otherwise APPROVE, with CONDITIONAL seats' required fixes listed; the tally is shown as seat opinion. Remove "the majority of the three decides". Update the intro line and the report example's outcome line. Verify by reading that no "majority" or "2 of 3" remains in the skill folder (`grep -rn "majority\|2 of 3" skills/magi-review`).
- [ ] 2.2 In step 7 of `SKILL.md` and rule 8 of `references/receiving-feedback.md`, extend the user-ruling rule from hard-rule findings to every Blocker: only a fix or the user's explicit ruling clears a Blocker. Verify both files say so and that rule 2 (push back with evidence) is unchanged.

## 3. Docs that describe the vote

- [ ] 3.1 Update the `magi-review` row in `README.md` (replace "A 2/3 majority wins; BALTHASAR can veto on hard-rule violations" with "any seat's Blocker is a veto"), and the review line about raw data if it still says only hard-rule violations veto. Verify `grep -n "majority" README.md` finds nothing about the review outcome.
- [ ] 3.2 Update the GLOSSARY "MAGI" entry so it matches: named for the Evangelion supercomputers, and here any seat's Blocker vetoes. Verify the entry no longer says the panel decides by majority vote.
- [ ] 3.3 Update the Purpose line of `openspec/specs/code-review/spec.md` ("three-seat majority vote" becomes "three-seat review where any seat's Blocker is a veto"). Verify `openspec validate magi-review-blocker-blocks --strict` passes.

## 4. Integration

- [ ] 4.1 Run the full suite (`.venv/Scripts/python -m pytest`) and confirm it passes.
- [ ] 4.2 Add a test run 4 watch item to `ROADMAP.md`: on a seeded confounded design, MELCHIOR-1 alone vetoes with a claim-level fix, and a disputed Blocker goes to the user. Mark the ROADMAP item `done` once archived.

## Workflow follow-up

- Review gate after apply (AGENTS.md): run the tests, commit, then a fresh-context reviewer.
- Archive the change and run the post-archive review gate.
