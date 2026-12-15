---
title: "Install the updated Triage and credentials workflows"
issue: https://github.com/NobleFactor/devlore-registry/issues/107
status: active
created: 2026-12-15
updated: 2026-12-15
documents:
  - kind: Rollout plan
    url: https://github.com/NobleFactor/noblefactor-engprod/blob/develop/docs/plans/feature/688-workflow-deprecations.md#issue-688
    text: "Workflow deprecations across five repositories"
---

# Install the updated Triage and credentials workflows

## Issue 107

- [x] Installed the organization Triage workflow, daily credentials workflow and credentials-check script. All three files and the existing credentials configuration match the [engprod source at d055fcf8](https://github.com/NobleFactor/noblefactor-engprod/tree/d055fcf8b3a4002c5647639856ad509a3ae636bb/workflow-templates) byte for byte. Both workflows and the configuration parsed, and the shell syntax, formatting and lint checks passed.
- [ ] Before merging into `develop`, compare both workflows, the script and the configuration with the templates published by [the organization rollout](https://github.com/NobleFactor/.github/issues/27). Record the upstream revision.
- [ ] On the default branch, use an ordinary new or transferred issue to verify token creation and Triage placement, and dispatch the credentials workflow to check the repository’s effective `ISSUE_TRACKING_CLIENT_ID`. Record the PR, revision, both run links and attempts on the local issue and [coordinating issue](https://github.com/NobleFactor/noblefactor-engprod/issues/688). Inspect every job’s annotations and full log through cleanup for both deprecation warnings.
