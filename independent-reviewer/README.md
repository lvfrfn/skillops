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

Expect reconciled findings tied to the reviewed artifacts, with evidence and explicit verification limits. The primary agent investigates reviewer claims and owns the final conclusion.

## Requirements and boundaries

The host needs native delegation capabilities, access to the target artifacts, and enough context separation for independent initial assessments. If delegation is unavailable, the agent reports that independent review was not performed. Limitations in context separation must be disclosed.

Reviewers remain read-only. Corrections by the primary agent require authorization covering that work; the review request alone grants none. The instructions are runtime-neutral; runtime behavior has not been verified.

See [SKILL.md](SKILL.md) for the full instructions.
