# Spec Delta

## MODIFIED Requirements

### Requirement: Three-seat vote at CRITICAL
At CRITICAL, three independent seats SHALL review the same change in parallel: MELCHIOR-1 (science), BALTHASAR-2 (safety), CASPER-3 (craft). Each SHALL vote APPROVE, CONDITIONAL, or REJECT, with findings. Any seat's unresolved Blocker SHALL veto: the outcome is REJECT whatever the other votes. Otherwise it SHALL be APPROVE, listing CONDITIONAL seats' required fixes. A declined required fix SHALL go to the user for a ruling.

#### Scenario: Two approve, one rejects
- **WHEN** MELCHIOR and CASPER vote APPROVE and BALTHASAR votes REJECT with a Blocker that cites no hard rule
- **THEN** the outcome is REJECT, naming BALTHASAR's Blocker as the veto

#### Scenario: Science seat outvoted
- **WHEN** BALTHASAR and CASPER vote APPROVE and MELCHIOR votes REJECT with a Blocker (for example, condition fully confounded with batch)
- **THEN** the outcome is REJECT, naming MELCHIOR's Blocker as the veto

#### Scenario: Secret committed
- **WHEN** BALTHASAR rejects because a credential appears in the diff
- **THEN** the outcome is REJECT, labelled with the hard rule, even if the other two seats approve

#### Scenario: Vote tally shown
- **WHEN** a CRITICAL review completes
- **THEN** the report shows each seat's vote and the tally, states which Blocker, if any, set the outcome, and reports every seat's findings, including those from seats whose vote did not set the outcome

#### Scenario: Conditional vote decides
- **WHEN** MELCHIOR votes CONDITIONAL, CASPER votes APPROVE, and BALTHASAR votes APPROVE
- **THEN** the report shows a single outcome, APPROVE, and lists MELCHIOR's required fixes, without a second "otherwise REJECT" outcome

#### Scenario: Required fix declined
- **WHEN** the author declines a required fix from a CONDITIONAL vote
- **THEN** the disagreement goes to the user for an explicit ruling instead of the outcome silently standing as APPROVE

### Requirement: Finding format
Every finding SHALL include a `file:line` location, a tag (Blocker, Fix, Nit, or Pre-existing), the evidence, and a concrete fix. A Blocker's fix MAY change the claim instead of the code (drop it, or relabel it as descriptive or limited in scope) when no code change can remedy the flaw. A Blocker without any concrete fix SHALL NOT be reported as a Blocker. Reports SHALL also list "Cannot verify from diff" items and "Declined to judge" items. Reports SHALL NOT include secret values.

#### Scenario: Unverifiable claim
- **WHEN** a reviewer cannot confirm behavior from the diff alone
- **THEN** it lists the item under "Cannot verify from diff" instead of guessing

#### Scenario: Flaw no code change can fix
- **WHEN** a seat finds that condition equals batch in the sample sheet and the change reports a condition effect
- **THEN** it reports a Blocker whose fix is to drop the claim or relabel it as within-batch or descriptive, instead of downgrading it to Fix

### Requirement: Skeptical feedback handling
The authoring agent SHALL verify each finding against the code before acting on it. It SHALL push back with evidence when a finding is wrong, and SHALL NOT agree performatively. A Blocker SHALL be cleared only by a fix or by the user's explicit ruling, never by the author's pushback alone. Fix rounds SHALL be limited to one re-review of the new changes only, and settled findings SHALL NOT be raised again.

#### Scenario: Incorrect finding
- **WHEN** a finding claims a function is unused but a grep shows a caller
- **THEN** the author rejects the finding, citing the caller

#### Scenario: Disputed Blocker
- **WHEN** the author believes a MELCHIOR Blocker is wrong and has evidence
- **THEN** the author presents both positions to the user, and the outcome stays REJECT until the user rules

#### Scenario: Re-review scope
- **WHEN** fixes are made after a review
- **THEN** at most one re-review runs, limited to the fix diff

## REMOVED Requirements

### Requirement: Safety veto
**Reason**: Subsumed by "Three-seat vote at CRITICAL": a hard-rule violation is a Blocker, and any seat's Blocker is now a veto. The "Secret committed" scenario moved there.
**Migration**: None for users. A hard-rule REJECT still sets the outcome and is still labelled `(hard rule N)` in the report.
