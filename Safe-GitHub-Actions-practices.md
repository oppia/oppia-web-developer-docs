## Table of contents

* [Scope](#scope)
* [Limit token permissions](#limit-token-permissions)
* [Handle workflow inputs safely](#handle-workflow-inputs-safely)
* [Review and pin third-party actions](#review-and-pin-third-party-actions)
* [Review workflow changes](#review-workflow-changes)

## Scope

Follow these practices when adding or changing Oppia's GitHub Actions workflows. Reviewers should check them alongside the [[general review instructions|Instructions-for-Reviewers]].

## Limit token permissions

Set the workflow's top-level permissions to an empty mapping:

```yaml
permissions: {}
```

Grant only the permissions each job needs in that job's `permissions` mapping. For example, a job that checks out repository content normally needs `contents: read`. See GitHub's [permissions reference](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions) for the available permissions.

Keep jobs with write permissions small. Put checks and other work that does not need write access in separate jobs. Passing data between jobs does not make that data trusted: validate it again before using it in a privileged job. Do not check out or execute untrusted pull request code in a privileged job.

Prefer `GITHUB_TOKEN` when it supports the required operation. If a custom token is necessary, use a fine-grained personal access token or a GitHub App token with access limited to the required repositories and operations. Avoid classic personal access tokens. Store credentials as GitHub secrets, and do not print them in logs.

## Handle workflow inputs safely

Treat issue titles, pull request titles, branch names, and manually supplied inputs as untrusted data. GitHub substitutes `${{ ... }}` expressions before running a script. Inserting an untrusted value directly into `run:` can therefore turn that value into shell code.

Pass values through an environment variable instead. This illustrative Bash step checks for a `docs:` title prefix without inserting the title into the script. Adapt the format check to your workflow; this example does not define Oppia's PR title convention.

```yaml
- name: Check documentation PR title
  shell: bash
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: |
    if [[ "$PR_TITLE" != docs:* ]]; then
      printf '%s\n' 'The title must start with docs:.'
      exit 1
    fi
```

Quote variable expansions, validate the value against the format the operation expects, and do not pass it to `eval` or another shell as executable code. An environment variable prevents script interpolation; it does not validate a filename, URL, identifier, or command option.

See GitHub's [script injection guidance](https://docs.github.com/en/actions/reference/security/secure-use#good-practices-for-mitigating-script-injection-attacks).

## Review and pin third-party actions

Before adding an action, apply Oppia's [[dependency vetting procedures|Third-party-libraries#requirements-for-new-dependencies]]. Review its source, dependencies, requested permissions, and handling of repository data and credentials. Actions run code inside the job and can access credentials available to that job, including `GITHUB_TOKEN` through the `github.token` context.

Pin third-party actions to a full, 40-character commit SHA in `uses:`. Verify that the commit belongs to the intended upstream repository. A branch or version tag can move, so it does not identify a fixed revision. Record the corresponding release in a comment to make updates easier to review. Recheck the source changes when updating the pin; pinning does not establish that an action is safe.

Apply the same review and pinning requirements to third-party reusable workflows. See GitHub's [third-party action guidance](https://docs.github.com/en/actions/reference/security/secure-use#using-third-party-actions).

## Review workflow changes

Before approving a workflow change, confirm that:

* Top-level permissions are `{}`, and each job requests only the permissions it needs.
* Jobs with write access contain minimal code and do not execute untrusted pull request content.
* Custom tokens are scoped appropriately and credentials are not logged.
* Untrusted values stay out of script interpolation and are validated before use.
* Third-party actions and reusable workflows have been vetted and pinned to verified full commit SHAs.
