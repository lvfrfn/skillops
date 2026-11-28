# Testing principles

Guide agents in selecting, writing, and reviewing tests that detect plausible defects or verify meaningful contracts. The skill applies across languages and technologies, with examples covering ineffective assertions, test boundaries, dependencies, and evidence of regression protection.

## Use

Ask the agent to inspect existing verification before choosing new tests:

```text
$testing-principles Add meaningful regression protection for the session-expiry fix. Use the project's existing test tooling and explain what behavior was verified.
```

For a review:

```text
$testing-principles Review the tests in the current diff for ineffective assertions, redundant cases, and unnecessary mocking. Keep the review read-only.
```

Expect decisions based on behavior and relevant failure modes. Existing tests may already cover a change; the skill does not require new tests for every edit. Coverage and test counts alone do not justify adding tests.

## Requirements and boundaries

The agent needs access to the relevant code, contracts, and existing checks. Execution depends on the tooling and permissions available in the host environment; the skill requires no particular integration and installs none.

Applicable language, framework, or technology skills take precedence over conflicting general guidance, within the host's instruction hierarchy. The skill follows governing project requirements and leaves the development workflow, including TDD, to those requirements or the user's instructions. Compatibility outside Codex has not been runtime-tested.

See [SKILL.md](SKILL.md) for the instructions and [examples and sources](references/examples-and-sources.md) for contrasting cases and research conclusions.
