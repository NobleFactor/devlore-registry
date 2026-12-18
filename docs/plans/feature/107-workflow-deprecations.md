---
title: "Install the updated Triage and credentials workflows"
issue: https://github.com/NobleFactor/devlore-registry/issues/107
status: complete
created: 2026-12-15
updated: 2026-12-17
documents:
  - kind: Rollout plan
    url: https://github.com/NobleFactor/noblefactor-engprod/blob/develop/docs/plans/feature/688-workflow-deprecations.md#issue-688
    text: "Workflow deprecations across five repositories"
---

# Install the updated Triage and credentials workflows

## Issue 107

- [x] Installed the organization Triage workflow, daily credentials workflow and credentials-check script. All three files and the existing credentials configuration match the [engprod source at d055fcf8](https://github.com/NobleFactor/noblefactor-engprod/tree/d055fcf8b3a4002c5647639856ad509a3ae636bb/workflow-templates) byte for byte. Both workflows and the configuration parsed, and the shell syntax, formatting and lint checks passed.
- [x] Before merging into `develop`, compare both workflows, the script and the configuration with the templates published by [the organization rollout](https://github.com/NobleFactor/.github/issues/27). Record the upstream revision. [Compared on 2026-12-17](https://github.com/NobleFactor/devlore-registry/issues/107#issuecomment-7820908376): at the head of [#108](https://github.com/NobleFactor/devlore-registry/pull/108), 94aab891, all four files match NobleFactor/.github `main` at [0c93ce80](https://github.com/NobleFactor/.github/commit/0c93ce809d11be33b9c7ffec56923c848e49d12b), the merge of [NobleFactor/.github#28](https://github.com/NobleFactor/.github/pull/28), blob for blob and mode for mode.
- [x] On the default branch, use an ordinary new or transferred issue to verify token creation and Triage placement, and dispatch the credentials workflow to check the repository’s effective `ISSUE_TRACKING_CLIENT_ID`. The issue is a bug, logged once [#108](https://github.com/NobleFactor/devlore-registry/pull/108) merges, for the weekly `Sync model limits` workflow: it failed all twelve of its scheduled runs, from March 15 to May 31, and has not run since. Record the PR, revision, both run links and attempts on the local issue and [coordinating issue](https://github.com/NobleFactor/noblefactor-engprod/issues/688). Inspect every job’s annotations and full log through cleanup for both deprecation warnings. [Recorded on 2026-12-17](https://github.com/NobleFactor/devlore-registry/issues/107#issuecomment-7824940600), and [on the coordinating issue](https://github.com/NobleFactor/noblefactor-engprod/issues/688#issuecomment-7824940982): #108 merged as [0f65e6b9](https://github.com/NobleFactor/devlore-registry/commit/0f65e6b9525756ee51aa45e710a260f6442045e5). Opening the bug, [#111](https://github.com/NobleFactor/devlore-registry/issues/111), ran [Triage, attempt 1](https://github.com/NobleFactor/devlore-registry/actions/runs/50178460524/attempts/1), which minted the token and put the issue on Triage: devlore. The [credentials check, attempt 1](https://github.com/NobleFactor/devlore-registry/actions/runs/50180326017/attempts/1), dispatched on `develop`, confirmed the effective client ID. Both ran on 0f65e6b9 and succeeded, with no annotations and neither warning in their logs.
- [x] After both runs are recorded, tick the box above and set this plan’s status to `complete` in a documentation-only follow-up to [#108](https://github.com/NobleFactor/devlore-registry/pull/108). The follow-up closes [#107](https://github.com/NobleFactor/devlore-registry/issues/107) when it merges, after the Standards Auditor clears the closure. Done in [#109](https://github.com/NobleFactor/devlore-registry/pull/109).
