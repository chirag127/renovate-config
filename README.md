# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for `chirag127` repositories.

## Use it

Add a `renovate.json` to the repository root:

```json
{
  "extends": ["github>chirag127/renovate-config"]
}
```

Install the free Mend Renovate Community app on the repository. It reads this preset from the default
branch of this repository.

## What it does

- Starts from `config:recommended` and uses semantic commit messages (`:semanticCommits`).
- Automerges minor and patch updates once CI is green, with GitHub native automerge.
- Opens third-party major updates once a week (Monday, before 04:00).
- Groups all `@chirag127/*` packages into one "oriz-kit packages" pull request with no release-age wait.
- Updates Git submodules (the Renovate `git-submodules` manager is opt-in).

## Change it

Edit `default.json`. Every repository that extends the preset picks up the change on its next Renovate run.

## License

MIT
