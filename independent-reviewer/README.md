# Independent reviewer

Verify engineering artifacts using delegated reviewers, evidence-based reconciliation, and independent verification of authorized corrections. Use it when independent review is requested or another assessment could resolve a concrete consequential uncertainty.

## Use

Provide the artifact or revision, original requirements, review concerns, and permitted verification:

```text
$independent-reviewer Review the configuration reload proposal against the project requirements. Keep reviewers read-only and report findings here. Do not change files.
```

For an implementation with already-authorized corrections:

```text
$independent-reviewer Independently review the current implementation against the agreed requirements. Correct confirmed defects within the authorized implementation scope, then independently verify the affected behavior.
```

Expect a proportional report of reconciled findings, reviewed snapshots, completed scope, evidence, and checks, including when no actionable findings exist. Consequential independence, coverage, execution, and permission limitations remain explicit. The primary agent investigates reviewer claims and owns the final conclusion.

## Requirements and boundaries

The host needs native delegation capabilities, access to the target artifacts, and enough context separation for independent initial assessments. If delegation is unavailable, the agent reports that independent review was not performed. Report each assessment as independent, context-limited, or not performed. Correction verification may include the original defect finding and expected behavior, while excluding prior success verdicts. A new revision alone does not restore independence for unchanged behavior. Context-limited evidence cannot satisfy an explicit requirement for context-independent verification. Failed or partial reviewer execution leaves uncovered areas unverified.

Reviewers must remain read-only. Instructions alone do not establish runtime isolation; use existing native restrictions where available and disclose instruction-based enforcement otherwise. Verify artifact integrity before accepting results, without treating unchanged files as proof of no external writes. Corrections by the primary agent require authorization covering that work; the review request alone grants none. The instructions are runtime-neutral; runtime behavior has not been verified.

See [SKILL.md](SKILL.md) for the full instructions.
