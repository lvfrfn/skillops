# Testing examples and sources

Use these examples to distinguish meaningful verification from checks that can pass despite a relevant defect. The code is pseudocode; adapt the interface and tooling to the project. The [skill entrypoint](../SKILL.md) owns the instructions.

## Independent expectations and boundary cases

Suppose the contract requires a token to be rejected at or after its expiry. Computing the expectation with the production predicate preserves any defect in that predicate:

```text
expected = is_expired(token, now)
assert validate(token, now).expired == expected
```

Use independently chosen inputs and outcomes through the validation interface:

```text
token = signed_token(expires_at = 200)
assert validate(token, now = 199).accepted == true
assert validate(token, now = 200).error == EXPIRED
```

The equality boundary distinguishes an incorrect strict comparison from the agreed expiry rule. These scenarios can be separate cases in the project's test style. If the contract defines a grace period, derive cases from that contract instead.

## Shared constants and helper reuse

Suppose a protocol specification requires version `3`. Deriving the expected version from the same production constant cannot detect an incorrect constant:

```text
assert emit_frame(payload).version == PROTOCOL_VERSION
```

For the specification's numeric requirement, use its independently established value:

```text
assert emit_frame(payload).version == 3
```

A different test may legitimately use a shared constant to verify default selection and overrides:

```text
assert resolve_timeout({}) == DEFAULT_TIMEOUT
assert resolve_timeout({timeout: 7}) == 7
```

Those assertions verify which value is selected; they do not independently verify the numeric default. The same distinction applies to production mappings and helpers. Reuse outside the test's verification purpose can simplify setup without making the expected result circular.

## Test granularity and additional protection

Suppose an existing application-level test verifies a trimmed, uppercased label through its supported interface. Adding a test for every internal accessor or normalization helper solely because it exists can repeat that verification. A separate test earns its place when it protects a distinct behavior, boundary, or credible failure mode.

Several ordinary labels that follow the same transformation may add no distinct protection. An empty label, a relevant encoding boundary, or a configuration that changes normalization may expose different defects even when cases share an output or code path. Select cases from the supported contract instead of enumerating every constructible input.

If the only proposed changes are redundant tests, leave the suite unchanged and run its relevant existing checks. New or changed guarantees still need appropriate verification. Intentional overlap between unit and integration tests can detect different failures, such as a correct normalization function wired to the wrong input.

## Supported failures and speculative requirements

Suppose an internal calculation receives positive integer quantities from a validated application boundary. Constructing an unreachable internal state and adding new production coercion to make its test pass can introduce an unsupported behavior change. Establish how the state could occur and whether its handling belongs to the supported contract.

The public input boundary may still need tests for invalid quantities and its error response. Types alone do not establish runtime validation, and concrete security or compatibility concerns can justify additional cases. Characterization tests may also preserve behavior that real consumers rely on even when existing documentation is incomplete.

## Negative tests that skip verification

This test can pass when deletion incorrectly succeeds because the assertion runs only after rejection:

```text
response = delete_record(unauthorized_user, existing_record)
if response.status == FORBIDDEN:
    assert load(existing_record.id) == original_record
```

Make both the rejection and preservation of the record observable:

```text
response = delete_record(unauthorized_user, existing_record)
assert response.status == FORBIDDEN
assert load(existing_record.id) == original_record
```

The fixture must contain an existing record accessible through the verification interface. An absent fixture or unrelated earlier rejection must not masquerade as proof that the authorization rule worked.

## Persistence and test doubles

A configured response proves little about a write that must survive closing the store:

```text
repository.save = stub_returning(SUCCESS)
assert service.store(record) == SUCCESS
```

For a durable-storage contract, use an isolated real store and check the result after reopening it:

```text
store = open_test_store(path)
service(store).store(record)
store.close()
reopened = open_test_store(path)
assert reopened.load(record.id) == expected_record
reopened.close()
```

This can reveal a missing commit that the stubbed test cannot detect. A separate test with a double may still verify the service's handling of a storage failure. Neither test establishes the other's contract.

## Proportional setup and production changes

For a single calculation scenario, direct inputs and a contract-derived expected result may be sufficient:

```text
assert invoice_total([{quantity: 2, unit_price: 150}]) == 300
```

A fixture factory, invoice builder, base test class, and custom assertion library would need a demonstrated benefit to justify their added complexity. A helper that manages a real database's cleanup can be worthwhile even for a single integration test. Assess the verification and lifecycle management enabled, rather than imposing a minimum number of callers.

Exposing private calculation methods or adding wrappers around every collaborator solely for generated tests can unnecessarily expand production APIs. A targeted clock seam may instead enable reliable expiry verification. That verification benefit can justify the production change within the authorized scope, without requiring a separate change in runtime behavior.

## Contextual exceptions

| Situation | Misleading approach | Meaningful verification |
| --- | --- | --- |
| A payment retry must preserve an idempotency key. | Assert the existence of a configured mock. | Invoke the real retry logic and inspect the emitted keys and relevant outcomes. |
| A notification must be sent at most once. | Reject every call-count assertion as an implementation detail. | Verify the contractual limit through the real notification logic and a controlled sender. |
| A serializer implements a wire format. | Reject every exact-text assertion as brittle. | Compare emitted bytes with independently reviewed protocol fixtures. |
| A JSON library owns syntax validation. | Reproduce its general parser test suite. | Verify the application's invalid-input response and absence of unintended writes. |
| A schema library enforces a configured lower bound. | Assume the library's tests prove the configured application rule. | Verify the application accepts and rejects the appropriate boundary inputs. |
| A dependency's result contract is uncertain. | Assume non-null results or invent a null-handling requirement solely for a generated test. | Establish the applicable version's contract before selecting application-owned handling or integration checks. |
| A service transforms a request before forwarding it. | Stub the dependency and assert only its configured success result. | Compare the emitted request with independently established expected fields through the real transformation. |
| A private helper is renamed without changing behavior. | Add a test solely because the diff changes code. | Run existing behavioral tests that already protect its consumers. |
| Existing time control supports the scenario. | Add an interface around every collaborator to enable mocks. | Use the existing clock seam and keep relevant collaborators real. |
| A required check fails. | Lower its threshold or skip the failing case. | Investigate the cause and report the failure or fix the underlying defect within scope. |

## Coverage and reporting

A test may execute a calculation and assert only that the result exists. The calculation can count as covered while returning an incorrect amount. Adding more inputs with the same weak assertion increases test count without necessarily improving verification.

Check the expected amount or another meaningful contract using independently established expectations. Interpret any accompanying coverage result according to the tool's measurement, collection scope, and exclusions.

Suppose supported contracts and plausible failure modes have meaningful verification, but a required coverage target remains unmet. Adding assertions that only increase measured execution provides no additional protection. Report the conflict; any change to the requirement needs evidence and appropriate authorization.

A useful report identifies the protected behavior and its limits, for example:

```text
Verified rejection at the expiry boundary and acceptance immediately before it.
The boundary case failed against the pre-fix version because it accepted the
expired token, and passed after the comparison was corrected.
Clock-skew handling was not exercised.
```

Use that wording only when those observations were actually obtained. Missing pre-fix evidence, skipped checks, and unavailable environments remain verification gaps.

## Public skill comparison

These public skills and installation listings are research sources, with no installation or invocation requirement. Installation counts do not establish the correctness of their instructions.

| Source | Transferable guidance | Boundary for this skill |
| --- | --- | --- |
| [Superpowers TDD](https://github.com/obra/superpowers/blob/main/skills/test-driven-development/SKILL.md), [installation listing](https://www.skills.sh/obra/superpowers/test-driven-development) | Confirm that a failure concerns the intended behavior, then verify success. Its [test-writing reference](https://github.com/obra/superpowers/blob/main/skills/test-driven-development/writing-good-tests.md) also discusses independent expectations and naming the defect a test catches. | Adopt failure evidence proportionately. Explicit requirements determine the testing workflow; per-function test counts do not establish necessity. |
| [Anthropic webapp-testing](https://github.com/anthropics/skills/blob/main/skills/webapp-testing/SKILL.md), [installation listing](https://www.skills.sh/anthropics/skills/webapp-testing) | Inspect rendered application state before choosing interactions and selectors. | Generalize to observing actual interfaces. Browser APIs, waiting strategies, and server helpers are outside this language-neutral skill. |
| [wshobson JavaScript testing patterns](https://github.com/wshobson/agents/blob/main/plugins/javascript-typescript/skills/javascript-testing-patterns/SKILL.md), [installation listing](https://www.skills.sh/wshobson/agents/javascript-testing-patterns) | Organize scenarios clearly, verify error handling, and clean up state. | Language-specific tooling is outside this skill's scope. Do not turn example coverage targets or mocking patterns into universal requirements. |

## Primary testing guidelines

These sources support the principles and contextual exceptions. They are references for rationale, with no runtime fetching requirement.

- [Google: Unit testing](https://abseil.io/resources/swe-book/html/ch12.html) supports behavioral tests through appropriate public interfaces, readable setup, and resilience to internal refactoring.
- [Google: Test doubles](https://abseil.io/resources/swe-book/html/ch13.html) explains the tradeoffs of real dependencies, fakes, and interaction testing, including meaningful contracts about call counts and ordering.
- [Google: Testing overview](https://abseil.io/resources/swe-book/html/ch11.html) distinguishes code execution measured by coverage from verification of its results.
- [Google: What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html#tests) asks whether tests fail when code is broken and whether their assertions are useful and maintainable.
- [pytest: Flaky tests](https://docs.pytest.org/en/stable/explanation/flaky.html) explains uncontrolled state, ordering dependencies, cleanup, and timing as causes of unreliable test results.
