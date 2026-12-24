# Tutorial – Investigating an acceptance-test flake

A flaky test passes and fails without a relevant code change. This guide
outlines how to investigate intermittent failures in acceptance tests.

## Prerequisites

Set up Oppia locally using the [[installation guide|Installing-Oppia]] and read
the [[Acceptance Tests guide|Acceptance-Tests]].

## Inspect the failure

1. Open the failed GitHub Actions run and find the first error in the test log.
2. Note the suite name, the failing action and the expected page state.
3. Check available screenshots, recordings or traces to see what the browser
   displayed at the time of failure.

## Reproduce locally

Find the suite and its framework in
[acceptance.json](https://github.com/oppia/oppia/blob/develop/core/tests/ci-test-suite-configs/acceptance.json).
From the Oppia root, run

```console
python -m scripts.run_acceptance_tests --suite="<suite-name>"
```

For a Playwright suite, prefix the command with `PWDEBUG=1` to open the
inspector. See the [[debugging guide|Debug-acceptance-tests]] for more detail.

## Investigate timing

For example, a test might try to click a button before the page has finished
loading. Check whether the test navigated to the expected page and whether the
button is visible and ready for interaction. Inspect the suite's utilities
before changing a wait condition. Prefer waiting for the specific expected
state over adding a fixed delay.

## Verify the fix

Run the affected suite locally, then use the stress-test workflow described in
[Fixing Flakes in Acceptance Tests](https://github.com/oppia/oppia/wiki/Acceptance-Tests#fixing-flakes-in-acceptance-tests).
Record the failing run, your hypothesis and the verification results in a
[[debugging doc|Debugging-Docs]] when asking for help.
