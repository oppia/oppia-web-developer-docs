# End-to-end tests

The legacy WebdriverIO test infrastructure was removed in
[PR #27149](https://github.com/oppia/oppia/pull/27149). For end-to-end coverage,
follow the [[Acceptance Tests guide|Acceptance-Tests]].

## Run acceptance tests

From the Oppia repository root, find the suite name in
[acceptance.json](https://github.com/oppia/oppia/blob/develop/core/tests/ci-test-suite-configs/acceptance.json)
and run

```console
python -m scripts.run_acceptance_tests --suite="<suite-name>"
```

The runner selects Puppeteer or Playwright using the suite's `framework` field.
See [Fixing flakes in acceptance tests](https://github.com/oppia/oppia/wiki/Acceptance-Tests#fixing-flakes-in-acceptance-tests)
for investigation guidance.

## Codeowner checks

For acceptance tests, review the relevant checks in
[[Oppia's code owners and checks|Oppia's-code-owners-and-checks-to-be-carried-out-by-developers]]
and follow the conventions of the suite's framework.
