---
title: "Install the updated Triage and credentials workflows"
issue: https://github.com/NobleFactor/devlore-registry/issues/107
status: draft
created: 2026-12-15
updated: 2026-12-15
documents:
  - kind: Rollout plan
    url: https://github.com/NobleFactor/noblefactor-engprod/blob/develop/docs/plans/feature/688-workflow-deprecations.md#issue-688
    text: "Workflow deprecations across five repositories"
---

# Install the updated Triage and credentials workflows

## Issue 107

- [ ] Prepare the registry changes in parallel with the other consumer repositories. Install the organization Triage workflow, daily credentials check and its script. Compare the configuration as well. Verify the three files against the merged engprod sources, run the applicable workflow and script checks, then compare all four files with the templates published by [the organization rollout](https://github.com/NobleFactor/.github/issues/27) before merging this PR into `develop`.
- [ ] On the default branch, use an ordinary new or transferred issue to verify token creation and Triage placement, and dispatch the credentials workflow to check the repository’s effective `ISSUE_TRACKING_CLIENT_ID`. Record the PR, revision, both run links and attempts on the local issue and [coordinating issue](https://github.com/NobleFactor/noblefactor-engprod/issues/688). Inspect every job’s annotations and full log through cleanup for both deprecation warnings.
