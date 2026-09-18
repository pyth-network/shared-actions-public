# Shared Actions

Reusable GitHub Actions workflows used across the pyth-network GitHub Organization.
These workflows are referenced by organization-wide repository rulesets.

## Available Workflows

### AI Gatekeeper (`ai-gatekeeper.yaml`)

Enforces **human** review requirements for AI-generated pull requests. This workflow prevents self-approval scenarios
where the person who requested AI assistance is the sole approver of the resulting PR.

A bot-authored PR needs two unique human approvals. Every other PR passes
straight away, and docs-only changes are exempt.

The workflow publishes one check run, named:

```
Bot Proxy Gatekeeper (Human Review)
```

That name is what the rulesets require, so the one thing this workflow must
never do is finish without publishing it. A required check that is missing
looks exactly like a workflow that was never triggered, and the PR then sits
blocked with nothing to click on.

#### Wiring it up

Add a thin caller to the consuming repository, on its default branch:

```yaml
# .github/workflows/ci-ai-gatekeeper.yml
name: AI Gatekeeper

on:
  pull_request_target:
    types: [opened, synchronize, reopened, ready_for_review]
  pull_request_review:
    types: [submitted, dismissed]
  workflow_dispatch:
    inputs:
      pr:
        description: PR number to re-evaluate.
        type: string
        required: true

jobs:
  gatekeeper:
    name: Bot Proxy Gatekeeper
    uses: pyth-network/shared-actions-public/.github/workflows/ai-gatekeeper.yaml@main
    permissions:
      contents: read
      pull-requests: write
      issues: write
      checks: write
    with:
      pr: ${{ inputs.pr }}
```

Two details in there are load-bearing:

* **`pull_request_target`, not `pull_request`.** On a `pull_request` event
  raised by a fork or by Dependabot, the token cannot be granted `checks:
  write`, and a job that asks for it fails before any step runs. That
  produces a workflow run with no jobs, no check run, and a PR blocked
  forever. `pull_request_target` runs from the base branch with a normal
  token. It is safe here because the workflow checks out no code.
* **A ruleset cannot attach this workflow directly.** Ruleset-attached
  workflows only run on the default activity types of `pull_request`,
  `pull_request_target` and `merge_group`; `pull_request_review` is ignored,
  and the gatekeeper has to re-evaluate when a reviewer approves.

#### Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `pr` | `""` | PR number to evaluate, for callers with no `pull_request` event context (a manual dispatch). Empty means "take it from the event"; empty with no event is an error, since there is nothing to publish a check against. |
| `exempt_paths` | `""` | Newline-separated regular expressions matched against changed file paths. A bot-authored PR is exempt when every changed file matches either the built-in docs patterns or one of these. Patterns go to `jq`'s `test()`, so add `(?i)` for case-insensitive matching. |

#### Unblocking a PR by hand

Dispatch the caller with `pr` set to the PR number. The workflow
re-evaluates that one PR and republishes the check against its current
head commit. This is the break-glass for a run that was cancelled, or
one that died before it could publish.

#### The one case this does not repair, on purpose

A head commit pushed by another workflow using `GITHUB_TOKEN` raises no
`synchronize` event, so the gatekeeper never sees it. It is tempting to
add a scheduled sweep that fills in any head commit with no check.
Do not: a `GITHUB_TOKEN` push suppresses *every* workflow, not just this
one, so that commit has no build and no test either. Since this check is
in some repos the only required status check, a sweep would turn
"blocked and visible" into "mergeable and untested".

The fix belongs in the workflow doing the push: give it a token that is
not `GITHUB_TOKEN` (a GitHub App installation token or a PAT) so the
push raises the events the rest of CI needs anyway.
