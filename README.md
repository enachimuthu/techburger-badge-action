# TechBurger Badge Sync — GitHub Action

Keeps embedded TechBurger artifacts (stack `diagram.svg` and profile `badge.svg`)
fresh inside a GitHub repository.

## Why commit the artifact?

The public render URLs (`/api/v1/stacks/{slug}/diagram.svg`,
`/api/v1/users/{slug}/badge.svg`) always serve the latest image, but GitHub's
camo image proxy can cache remote images for hours or days, and direct remote
images break if a README is rendered offline. Committing the artifact into the
repo makes the README deterministic while the action keeps it current.

## Usage

Add this workflow to your repository, for example as `.github/workflows/techburger-badge.yml`:

```yaml
name: Sync TechBurger artifacts

on:
  push:
    branches: [main]        # refresh on push
  schedule:
    - cron: '15 6 * * 1'    # and weekly, since platform data changes
                            # independently of repo pushes
  workflow_dispatch:        # manual trigger

permissions:
  contents: write           # required — the action commits the artifacts

jobs:
  techburger:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: enachimuthu/techburger-badge-action@v1
        with:
          stack-slug: my-stack-slug      # optional — diagram.svg
          user-slug: my-profile-slug     # optional — badge.svg
```

At least one of `stack-slug` / `user-slug` is required. Both may be given to
sync the diagram and the badge in one run.

Then reference the committed artifacts in your README:

```markdown
[![My tech stack](.github/techburger/techburger-diagram.svg)](https://thetechburger.com/stacks/my-stack-slug)
[![TechBurger profile](.github/techburger/techburger-badge.svg)](https://thetechburger.com/users/my-profile-slug)
```

## Inputs

| Input | Default | Notes |
|-------|---------|-------|
| `stack-slug` | — | Public stack slug; downloads `techburger-diagram.svg` |
| `user-slug` | — | Public profile slug; downloads `techburger-badge.svg` |
| `badge-style` | `summary` | Profile badge style: `summary` (name, title, counts), `skill` (top 3 skills by composite score) or `compact` (one-line, shields.io-style) |
| `output-dir` | `.github/techburger` | Where artifacts are committed |
| `base-url` | `https://thetechburger.com` | Deployment base URL. Must be reachable from GitHub's runners, so `localhost` does not work |
| `commit-message` | `chore: refresh TechBurger stack artifacts` | Used when artifacts change |

## Behavior

- Commits as `github-actions[bot]`; skips the commit when nothing changed.
- Fails the job if the artifact endpoints return an error (private/deleted
  stack or profile, unreachable deployment) — a failure never deletes the
  previously committed artifact.
- Artifacts must be **public**: private stacks and profiles return 404.
- Inputs are validated before anything runs: slugs are letters, digits and
  hyphens; `base-url` must be `http(s)://`; `output-dir` must be a relative
  path inside the repository.

