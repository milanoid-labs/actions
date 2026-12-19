# milanoid-labs/actions

Shared composite GitHub Actions for milanoid-labs workflows. Pin them by commit SHA
with a `# vX` comment; Renovate bumps the pin.

## dependencytrack-sbom

Generates a CycloneDX SBOM with Trivy and uploads it to the homelab
[DependencyTrack](http://dependencytrack.milanoid.net). Every image we build is tracked there:
**run it after building the image locally and before pushing it**. If the upload or DT's
processing of the BOM fails, the step fails and the image is not pushed; re-run the job once DT
is back.

DT project model: one version-less parent per repo (managed in
[dependencytrack-config-terraform](https://github.com/milanoid-labs/dependencytrack-config-terraform)),
and one child project per image release (`<image> <tag>`), created (active) by the upload.

After the push succeeds, **dependencytrack-promote** makes that version the latest and marks
the older versions of the same name under the same parent inactive, so only the latest
counts in the metrics. "Older" is by version prefix (the part before the first `-`,
version-sorted: the date of a `date-sha` tag, the release of a semver one), then by SBOM
upload time, so two builds of the same day are ordered by when they ran, not by commit hash.
Re-running an older day's build is safe: that version stays active but is not promoted, and
the newer one is left alone. A failed
push leaves the previous release as latest.

Requirements: a `homelab-runners*` runner (DT is LAN-only), the org secret
`DEPENDENCYTRACK_API_KEY` shared with the repo (milanoid-labs-terraform `secrets.tf`), and
the parent project in DT.

```yaml
- name: Build image
  uses: docker/build-push-action@<sha> # v7
  with:
    context: .
    load: true
    tags: local/my-image:ci

- name: SBOM to DependencyTrack
  id: sbom
  if: github.event_name != 'pull_request'
  uses: milanoid-labs/actions/dependencytrack-sbom@<sha> # v1
  with:
    target: local/my-image:ci
    project-name: my-image
    project-version: ${{ steps.tag.outputs.tag }}
    parent-name: ${{ github.event.repository.name }}
    api-key: ${{ secrets.DEPENDENCYTRACK_API_KEY }}

- name: Push image
  if: github.event_name != 'pull_request'
  uses: docker/build-push-action@<sha> # v7
  with:
    context: .
    push: true      # same inputs as the first build, so it comes from the build cache
    tags: ghcr.io/milanoid-labs/my-image:${{ steps.tag.outputs.tag }}

- name: Promote in DependencyTrack
  if: github.event_name != 'pull_request'
  uses: milanoid-labs/actions/dependencytrack-promote@<sha> # v1
  with:
    project-uuid: ${{ steps.sbom.outputs.project-uuid }}
    api-key: ${{ secrets.DEPENDENCYTRACK_API_KEY }}
```

The image must be in the local Docker daemon (`load: true`): Trivy never falls back to a
registry, so a missing image fails the step instead of describing some other image.

For something that is not a container image (e.g. a VM disk), copy its root filesystem's
package databases into a directory and use `scan-type: rootfs`, `target: <dir>`.

| Input | Default | |
|---|---|---|
| `scan-type` | `image` | `image` or `rootfs` |
| `target` | | image ref or directory |
| `project-name` | | DT project, the image name |
| `project-version` | | DT version, the image tag |
| `parent-name` | | DT parent, the repo name |
| `api-key` | | `secrets.DEPENDENCYTRACK_API_KEY` |
| `url` | `http://dependencytrack.milanoid.net` | |
| `timeout` | `180` | seconds to wait for DT to process the BOM |

Outputs: `sbom-path`, `project-uuid`.

## dependencytrack-promote

Inputs: `project-uuid` (from dependencytrack-sbom) or `project-name` + `project-version`,
`deployed` (default `false`), `api-key`, `url` (same default).

- After a push (`deployed: false`): run it only after the push has succeeded. It promotes the
  version only if it is the newest (see above).
- Where the image is deployed (`deployed: true`), e.g. in the repo that pins it, on merge of
  the manifest: look the version up by name and tag. It is promoted (and reactivated) even if
  older, a rollback, and every other version is marked inactive, newer undeployed builds
  included, so DT's latest is what runs. A tag DT doesn't know (no SBOM uploaded) is a warning.

```yaml
- uses: milanoid-labs/actions/dependencytrack-promote@<sha> # v1
  with:
    project-name: kubevirt-scaleset
    project-version: ${{ steps.deployed.outputs.scaler-tag }}
    deployed: true
    api-key: ${{ secrets.DEPENDENCYTRACK_API_KEY }}
```

## release-please

Runs release-please in the calling repo, which needs `release-please-config.json` and
`.release-please-manifest.json` in its root. No checkout needed.

```yaml
on:
  push:
    branches:
      - main

permissions: {}

jobs:
  release-please:
    runs-on: homelab-runners
    steps:
      - uses: milanoid-labs/actions/release-please@release-please-v1
        with:
          token: ${{ secrets.MY_REPO_PAT }}
```

`token` is a PAT with contents and pull requests write on the calling repo.

## Releases

[release-please](https://github.com/googleapis/release-please) versions each action on its own,
from conventional commits on `main` that change files in its directory (`feat:` minor, `fix:`
patch, `feat!:` major). Merging the release PR tags `<action>-vX.Y.Z`, publishes a GitHub
release with the changelog, and moves the action's major tag (`<action>-v1`) to it (re-run the
workflow by hand to re-sync the tags).

Callers use the major tag, e.g. `milanoid-labs/actions/release-please@release-please-v1`. A new
action needs an entry in `release-please-config.json`.

The repo-wide tags stop at `v1.1.0`, and `v1` no longer moves. The dependencytrack actions get
their own tags (`dependencytrack-sbom-v1`, `dependencytrack-promote-v1`) with their first release
after that; until then use `@v1`, which is the same code.
