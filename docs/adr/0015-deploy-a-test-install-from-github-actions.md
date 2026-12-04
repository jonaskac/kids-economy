---
status: proposed
date: 2026-12-04
deciders: [Jonas Kac]
---

# 0015 — Keep a test Install on main, deployed by our own GitHub Actions workflow

## Context and problem statement

ADR-0014 lets anyone install Kids Economy with the "Deploy to Sliplane" button. We also need
our own running copy to try every change on a phone, and Jonas does not want that copy to depend
on the third-party button or on clicking anything.

## Decision drivers

- A live test Install that follows `main` without manual steps.
- Deploy exactly the image that CI built and published, not a second build.
- Few secrets, easy to rotate; works on Sliplane's plain features.

## Considered options

1. Use the "Deploy to Sliplane" button once, then redeploy by hand.
2. A workflow that calls the Sliplane service's deploy hook with the image tag to deploy.
3. A workflow that drives the Sliplane API or CLI (create and update services from CI).

## Decision outcome

Chosen option: 2, because the deploy hook is a single secret URL, needs no API token with
account-wide rights, and lets us choose the tag. `release.yml` also tags each image
`sha-<commit>`; `deploy.yml` runs after it on `main` and deploys that exact tag. It can also be
run by hand with any tag (`edge`, a Release, an older `sha-…`) to roll forward or back.

### Consequences

- Good: every merge to `main` is live on the test Install within minutes.
- Good: rollback is "Run workflow" with an older tag.
- Bad: the Sliplane service and database are set up once by hand (docs/deploy.md); a deploy hook
  cannot create them.
- Bad: the hook URL is a secret; if it leaks it must be rotated in Sliplane and GitHub.

### Confirmation

The "Deploy test Install" run is green after a merge, and the test Install's `/api/health`
answers.

## More information

[Sliplane: GitHub Actions integration](https://docs.sliplane.io/guides/github-actions),
ADR-0007, ADR-0014, glossary: Install, Release.
