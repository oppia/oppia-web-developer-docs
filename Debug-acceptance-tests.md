# Debugging acceptance tests

The legacy WebdriverIO runner was removed in
[PR #27149](https://github.com/oppia/oppia/pull/27149). Use the
[[Acceptance Tests guide|Acceptance-Tests]] to debug current tests.

## Reproduce a failure

Find the suite and its framework in
[acceptance.json](https://github.com/oppia/oppia/blob/develop/core/tests/ci-test-suite-configs/acceptance.json).
From the Oppia repository root, run

```console
python -m scripts.run_acceptance_tests --suite="<suite-name>"
```

For Playwright suites, use the inspector with

```console
PWDEBUG=1 python -m scripts.run_acceptance_tests --suite="<suite-name>"
```

See [Fixing flakes in acceptance tests](https://github.com/oppia/oppia/wiki/Acceptance-Tests#fixing-flakes-in-acceptance-tests)
and [Diagnosis](https://github.com/oppia/oppia/wiki/Acceptance-Tests#2-diagnosis) for CI reproduction, recordings
and traces. Create a [[debugging doc|Debugging-Docs]] when asking for help.
