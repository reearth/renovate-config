# renovate-config

A shareable config preset for Renovate used in Re:Earth

`renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>reearth/renovate-config"
  ]
}
```

## Security updates

Renovate takes vulnerabilities from GitHub's Dependabot alerts and from osv.dev (`osvVulnerabilityAlerts`). Dependabot alerts must be on in the repository.

Fixes skip the weekly schedule and the 3-day `minimumReleaseAge`. All fixes of a repository go into one PR, `renovate/security`, so that it needs one review. Each new fix is added to that PR.

The PR has `automerge` on. Most repositories require a CODEOWNERS review, which Renovate cannot give, so the PR still waits for an approval. Where the repository allows auto-merge, it merges as soon as it is approved and CI passes. Where no review is required, it merges when CI passes. With no CI at all, Renovate does not automerge.

Trade-offs of this setup:

- One fix that fails CI holds back every other fix in the PR.
- Code owners are assigned only if they are users. GitHub cannot assign a team, but it still requests the team's review.
- Automerge makes Renovate rebase the PR whenever the base branch moves. Where the rules dismiss stale approvals or require approval of the last push, the PR needs approving again after a rebase.

### Why lock file maintenance is off

Renovate does not fix vulnerable transitive dependencies. Its own remediation is not implemented, and osv.dev alerts cover direct dependencies, apart from Python projects that use `uv`. Lock file maintenance would refresh them, but it is off because:

- It regenerates the lock file from releases older than `minimumReleaseAge`. That can roll back a security fix released more recently, because the fix changes only the lock file.
- Renovate cannot hold back lock file maintenance by release age. Only some package managers can: Yarn 4.10 and later, recent npm and pnpm, and Cargo, with `minimumReleaseAgePackageManagerSync` on. Several repositories use older versions, such as Yarn 1, Yarn 4.5 and pnpm 10.5. There, lock file maintenance would pull in releases younger than `minimumReleaseAge`.
- `minimumReleaseAgePackageManagerSync` is experimental. It also changes ordinary updates: pnpm refuses to install when the lock file already holds a package younger than `minimumReleaseAge`.

## Validating the config

After editing `default.json`, check it with Renovate's config validator:

```sh
npx --package renovate renovate-config-validator default.json
```

It should end with `Config validated successfully`. Fix any errors, and apply any migrations it suggests.
