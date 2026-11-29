# Review Process

Review or re-review engineering proposals, plans, implementations, configurations, tests, documentation, and PR/MR changes. Conclusions use scoped analysis, actionable evidence, and explicit verification limits.

## Use

Provide the artifact and its requirements, your concerns, and whether verification should remain static or include permitted execution. For change reviews, also provide the comparison baseline:

```text
$review-process Review the current branch against main for retry regressions. Use static inspection only and report findings here.
```

For a standalone artifact:

```text
$review-process Review the deployment proposal for feasibility, unsupported assumptions, and whether its verification demonstrates the requirements. Use static inspection only.
```

For a follow-up:

```text
$review-process Re-review the updated branch against main and reassess the previous findings. Keep the review read-only.
```

Expect findings ordered by priority, tied to the reviewed revisions, with relevant triggering conditions, impact, evidence, and recommended corrections. Regression causality applies to change reviews. The conclusion distinguishes demonstrated defects, optional improvements, and missing verification, including an Inconclusive outcome when essential evidence is unavailable.

## Requirements and boundaries

The agent needs access to the exact artifact version and relevant project contracts; change reviews also need baseline revisions. Remote review and discussion handling depend on tools available in the host environment; this skill requires no particular integration or other skill and installs none. Source citations are explanatory references, not dependencies.

Reviews are read-only by default. Editing, publishing comments, approving, pushing, or resolving discussions requires separate authorization. The workflow is agent-neutral; behavior outside Codex has not been runtime-tested.

See [SKILL.md](SKILL.md) for the full instructions.
