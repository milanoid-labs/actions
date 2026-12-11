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
and one child project per image release (`<image> <tag>`), created by the upload. After the
upload, the older versions of the same project are marked inactive, so only the latest counts
in the metrics.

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
```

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
