# renovate-config agent instructions

Shared Renovate preset (`chirag127/renovate-config`). Repositories extend it with
`"extends": ["github>chirag127/renovate-config"]`.

## Layout

- `default.json`: the preset. Renovate reads it from the default branch.
- `okf/`: knowledge notes (OKF v0.3). Read `okf/index.md` first.

## Commands

| Job      | Command                                                         | Healthy output (tail)                 |
| -------- | --------------------------------------------------------------- | ------------------------------------- |
| Validate | `renovate-config-validator default.json` (Renovate CLI 45.26.0) | `Config validated successfully`       |
| JSON     | `node -e "JSON.parse(require('fs').readFileSync('default.json'))"` | no output, exit 0                  |

## Rules

- Keep the preset small. Every rule needs a `description`.
- Validate `default.json` before each push.
- Never deprecate: delete or modify in place. Never keep a `log.md`; Git holds history.
- The repository is public: no private paths, emails or tokens in any file.
