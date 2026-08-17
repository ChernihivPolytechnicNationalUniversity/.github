This organization releases with **Gitflow + SemVer + Conventional Commits**, shipped
through **GitOps**: work accumulates on `dev`, a release PR lands it on `main`, and
`semantic-release` computes the version and cuts the release automatically from the
commit history — no one pushes a `v*.*.*` tag by hand, and CI never touches the
cluster. The shared CI/CD machinery lives in
[`shared-actions`](https://github.com/ChernihivPolytechnicNationalUniversity/shared-actions);
delivery to the cluster is handled by Kargo and Argo CD, configured in
[`du-platform`](https://github.com/ChernihivPolytechnicNationalUniversity/du-platform).

Prerequisites: [branch strategy](./branch-strategy.md) (Gitflow, rulesets),
[versioning](./versioning.md) (SemVer), [commit convention](./commit-convention.md)
(Conventional Commits — what `semantic-release` parses to pick the version),
[PR guidelines](./pull-request-guidelines.md).

## The release flow

```text
feature/* ──PR──► dev ──semantic-release──► X.Y.Z-rc.N image ──► GHCR
                                                                    │
                                                     Kargo (prerelease Warehouse)
                                                                    ▼
                                                              dev environment
dev ──release PR──► main ──semantic-release──► X.Y.Z (promotes the rc digest, no rebuild)
                              │                                    │
                              │                            Kargo (release Warehouse)
                              ▼                                    ▼
                     back-merge PR ──► dev              Argo CD syncs ──► production
```

1. **Develop.** `feature/*` / `bugfix/*` branches merge into `dev` via PR (squash or
   merge commit). Every merge to `dev` runs the reusable
   [`shared-actions` `gitops-prerelease.yml`](https://github.com/ChernihivPolytechnicNationalUniversity/shared-actions/blob/main/.github/workflows/gitops-prerelease.yml)
   workflow: `semantic-release` looks at the commits since the last release — parsing
   [Conventional Commits](./commit-convention.md), including `!` breaking-change
   markers in the subject — and, if there's anything releasable, cuts the next
   **prerelease** `X.Y.Z-rc.N` (its own git tag, created by the workflow, not by a
   person) and builds + pushes the image to GHCR (`docker-build-push` action).
2. **Dev delivery.** [Kargo](https://kargo.akuity.io) (project `du-services`, defined in
   `du-platform`'s `k8s/gitops/delivery/`) runs a `Warehouse` per release channel; the
   prerelease `Warehouse` picks up the new `rc` image tag — a GitHub org webhook on the
   `package` event, received at `kargo-webhooks.digituni.org`, refreshes it as soon as
   the push lands — and its dev `Stage` promotes it: Kargo writes the new `image.tag`
   into `du-platform/k8s/services/<service>/values-dev.yaml` (committed to `main` by a
   GitHub App). Argo CD (`argocd.digituni.org`) syncs the change into the dev
   environment.
3. **Release PR.** When `dev` holds a shippable increment, open a PR `dev → main`.
   `main` requires 1 approval and merges by **merge commit only** (ruleset-enforced).
   The PR description summarizes the increment — it becomes the de-facto release note.
4. **Release = the merge itself.** Nobody chooses or pushes a version. Merging the
   release PR runs the reusable
   [`shared-actions` `gitops-release.yml`](https://github.com/ChernihivPolytechnicNationalUniversity/shared-actions/blob/main/.github/workflows/gitops-release.yml):
   `semantic-release` cuts the final `X.Y.Z` — per [SemVer](./versioning.md), PATCH =
   fixes only, MINOR = new backward-compatible functionality, MAJOR = breaking change —
   and, instead of rebuilding, **promotes the already-validated `rc` image digest** to
   the release tag with `docker buildx imagetools create`. What reaches production is
   bit-for-bit what already ran in dev. (A fresh build only happens when the workflow
   is configured `on-missing-candidate: build` — used for hotfixes, which have no prior
   `rc` to promote.)
5. **Prod delivery.** Same Kargo → Argo CD path as step 2, through the release
   `Warehouse` (final tags) and the prod `Stage`.
6. **Back-merge.** `gitops-release.yml` finishes with a back-merge job: a GitHub App
   opens (or reuses) a `dev ← main` PR, **"Back-merge main into dev,"** and auto-merges
   it once checks pass, so `dev` never drifts behind `main`. On a conflict, the PR is
   labeled `merge-conflict` for a human to resolve by hand.

## Hotfixes

Production broken, can't wait for the next release: branch `hotfix/*` **from `main`**,
PR back into `main`. The merge runs `gitops-release.yml` exactly as in step 4, but
since a hotfix commit has no prior `rc` image to promote, the workflow builds fresh
(`on-missing-candidate: build`). Kargo/Argo CD deliver it to prod the same way, and the
back-merge job (step 6) brings the fix into `dev` automatically.

## What deploys when — repo variations

| Repo kind | Dev | Prod |
|---|---|---|
| Services (npp-api, du-notifications, du-ui, du-audit, du-gateway, du-metrics, du-maintenance, …) | merge to `dev` → prerelease + image → Kargo/Argo CD | merge to `main` → release + digest promotion → Kargo/Argo CD |
| `digital-documents-api`, `studcab-api` — **transitional exception** | not yet migrated: still the legacy `deploy.yml` reusable workflow (admin-tagged `v*.*.*` → `helm upgrade` straight against the cluster) | same |
| Docs sites (du-docs) | — | push to `main` (no tags; a docs "release" is the merge itself) |
| `du-platform` (GitOps delivery + cluster config) | applied per change | applied per change — no versioned releases; this repo *is* the delivery layer (Kargo `Warehouse`/`Stage` definitions, `k8s/services/` Helm values) |

Check the repo's `.github/workflows/` when in doubt — the trigger blocks are the
source of truth.

## shared-actions promotion

All repos consume `shared-actions` **`@main`** — the `docker-build-push` composite
action and the reusable `ci-build.yml` / `gitops-prerelease.yml` / `gitops-release.yml`
workflows. Merging to `shared-actions` `main` therefore **is** the release: the change
reaches every consumer's next workflow run immediately, with no version pinning in
between.

The older composite actions (`notify`, `k8s-azure-login`, `collect-commits`) are no
longer part of the release path — CI holds no cluster credentials, and deploy
notifications now come from Argo CD's notifications controller through
`du-notifications`, not from a CI step.

Consequences:

- A `shared-actions` change is effectively an org-wide CI/CD change — review it with
  that blast radius in mind, and keep it backward-compatible (new inputs optional,
  defaults preserved).
- After merging, verify the first downstream workflow run (any repo's CI, prerelease,
  or release) actually passes before walking away.
- If a breaking change is unavoidable, coordinate: land consumer-side workflow updates
  in the same window, or introduce the new behavior behind a new optional input.

## Release checklist

- [ ] `dev` is green (CI passing) and the Kargo-delivered dev environment looks sane.
- [ ] Release PR `dev → main` approved and merged (merge commit).
- [ ] `gitops-release.yml` green end-to-end: `semantic-release` cut `X.Y.Z`, the image
      was promoted (or built fresh, for a hotfix), Kargo promoted it to prod, Argo CD
      synced.
- [ ] Breaking changes are marked in commit subjects (`!`, or a `BREAKING CHANGE:`
      footer) so `semantic-release` cuts a MAJOR — call it out in the PR description
      too, per [SemVer](./versioning.md).
- [ ] Back-merge `dev ← main` PR merged (auto, unless labeled `merge-conflict` — then
      resolve by hand).
