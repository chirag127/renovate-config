---
type: Policy
title: Renovate preset decisions
description: Why one shared Renovate preset rolls out oriz-kit updates to every repository.
tags: [renovate, dependencies, automerge]
generated:
  by: claude
  at: 2026-12-10
updated: 2026-12-10
verified: 2026-12-10
sources:
  - id: presets
    resource: https://docs.renovatebot.com/config-presets/
    title: Renovate shareable config presets
  - id: automerge
    resource: https://docs.renovatebot.com/key-concepts/automerge/
    title: Renovate automerge
  - id: submodules
    resource: https://docs.renovatebot.com/modules/manager/git-submodules/
    title: Renovate git-submodules manager
  - id: mend
    resource: https://docs.renovatebot.com/mend-hosted/overview/
    title: Mend-hosted Renovate overview
---

# Renovate preset decisions

Decided 2026-12-10 (grill round 19, decision f3; research in round 18 `shared-kit.md`).

- Shared code lives in npm packages from `chirag127/oriz-kit`, released with Changesets.
  Renovate rolls the new versions out to every app repository.
- One preset repository, so a rule change reaches all repositories at once.
  Each repository extends `github>chirag127/renovate-config`[^presets].
- The free Mend Renovate Community app runs it. It covers unlimited public and private repositories[^mend].
- Minor and patch updates automerge once CI passes. GitHub native automerge is on[^automerge].
- `@chirag127/*` packages form one grouped pull request named "oriz-kit packages",
  with `minimumReleaseAge` 0 days, so own releases roll out at once.
- Third-party major updates open once a week, on Monday before 04:00.
- The `git-submodules` manager is opt-in and in beta; the preset turns it on[^submodules].
- Commit messages follow `:semanticCommits`.

[^presets]: <https://docs.renovatebot.com/config-presets/>
[^automerge]: <https://docs.renovatebot.com/key-concepts/automerge/>
[^submodules]: <https://docs.renovatebot.com/modules/manager/git-submodules/>
[^mend]: <https://docs.renovatebot.com/mend-hosted/overview/>
