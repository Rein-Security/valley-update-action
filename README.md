# Valley Update Check

A GitHub Action that answers one question: **which Valley version should my valley run right now?** It answers the same question for the **rein-injector** chart, see [rein-injector](#rein-injector).

It logs in to the Rein registry with the read-only credential you already have, follows the release pointer for your channel, and compares the result with the version you run today. It changes nothing in your cluster. You add one step after it that rolls the version out the way you already deploy: ArgoCD, a chart committed to Git, Pulumi, or plain Helm. See [`examples/`](examples/).

## Usage

```yaml
name: valley-auto-update
on:
  schedule: [{ cron: "0 3 * * *" }]   # nightly
  workflow_dispatch:

# Edit only this block to match your repo
env:
  CHANNEL: stable
  APP_FILE: argo/valley.yaml                  # this example: an ArgoCD Application
  VERSION_PATH: .spec.source.targetRevision   # where the chart version sits in that file

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      # 1. Read the version you run today from your own config
      - id: current
        run: echo "version=$(yq "$VERSION_PATH" "$APP_FILE")" >> "$GITHUB_OUTPUT"

      # 2. Ask Rein which version you should run
      - id: valley
        uses: Rein-Security/valley-update-action@v1
        with:
          channel: ${{ env.CHANNEL }}
          current-version: ${{ steps.current.outputs.version }}
          registry-username: ${{ secrets.REIN_REGISTRY_USER }}
          registry-password: ${{ secrets.REIN_REGISTRY_PASSWORD }}

      # 3. Apply it your way. This example bumps the file and opens a pull request.
      - if: steps.valley.outputs.changed == 'true'
        env:
          TARGET: ${{ steps.valley.outputs.target-version }}
        run: yq -i "$VERSION_PATH = \"$TARGET\"" "$APP_FILE"

      - if: steps.valley.outputs.changed == 'true'
        uses: peter-evans/create-pull-request@v8
        with:
          title: "chore: valley ${{ steps.valley.outputs.target-version }}"
          branch: valley-update
```

Most runs end at step 2 with `changed=false`. Every example in [`examples/`](examples/) follows the same rule: customer-specific paths and names sit in one `env:` block at the top, nothing else needs editing.

Workflows that open a pull request need the repository or organization setting **Allow GitHub Actions to create and approve pull requests** (Settings → Actions → General).

## Inputs

| Input | Required | Default | Meaning |
| --- | --- | --- | --- |
| `chart` | no | `valley` | `valley` or `rein-injector`. Picks the Harbor project and chart, see [rein-injector](#rein-injector). |
| `channel` | no | `stable` | For `valley`: `stable` or `alpha`. `rein-injector` has `stable` only. Picks the chart: `valley` or `valley-alpha`. Any version tag of that chart can be promoted, whatever its prerelease suffix. `alpha` is retired since Valley 1.0.0 and only prints a warning; see [Upgrading to Valley 1.0.0](#upgrading-to-valley-100). |
| `current-version` | yes | | The chart version you run today, e.g. `0.61.0`. Read it from your own config, see the examples. |
| `registry` | no | `hub.reinsec.app` | Rein registry host. |
| `registry-username` | yes | | Your registry username, `robot$<valleyId>`. Pull-only is enough. |
| `registry-password` | yes | | Your registry password. Store it as a repository secret. |
| `pull-chart` | no | `false` | Also download the chart `.tgz` when an update exists. For customers who keep the chart inside their Git repo. |
| `allow-downgrade` | no | `false` | Let a version older than `current-version` through. By default the run **fails** on a downgrade, since a promoted version moving backwards is usually a mistake on Rein's side. |
| `allow-major` | no | `false` | Let a new major version through. By default the run **fails** when the target has a different major version than `current-version`. See below. |

## Outputs

| Output | Example | Use it for |
| --- | --- | --- |
| `changed` | `true` | Gate your apply step: `if: steps.valley.outputs.changed == 'true'`. |
| `downgrade` | `false` | `true` when the target is older than `current-version`. Set even when the run fails on it. |
| `major-change` | `false` | `true` when the target is a new major version. Set even when the run fails on it. |
| `target-version` | `0.61.0` | The number to write into your config. Always a fixed version, never `stable`. |
| `target-digest` | `sha256:…` | Audit trail of exactly which chart was resolved. |
| `chart-ref` | `oci://hub.reinsec.app/valley/valley` | Chart location for Helm and Pulumi. |
| `chart-file` | `/…/valley-0.61.0.tgz` | Only with `pull-chart: true` and `changed: true`. |

## How it decides

The Rein registry holds the published Valley versions. When Rein promotes one of them for customers, it moves the tag `stable` onto that version, in the `valley` chart for the stable channel and in the `valley-alpha` chart for the alpha channel. The action:

1. Reads the pointer and gets the digest it points at.
2. Lists version tags, newest first, and finds the one with the same digest.
3. Compares that fixed version with `current-version`.

The pointer is only read. What lands in your config is always a fixed version like `0.61.0`.

### Downgrades and major versions are not applied automatically

If the promoted version is **older** than the one you run, the action writes its outputs, prints an error, and fails the job. That almost always means a promotion mistake on our side rather than something you should apply. To roll back on purpose, set `allow-downgrade: true` for that run.

A major version bump (for example `0.61.0` to `1.0.0`) can carry breaking changes or manual migration steps. When the target has a different major version than `current-version`, the action writes its outputs, prints an error, and **fails the job**, so your apply step never runs. The failed run is your signal to read the [release notes](https://github.com/Rein-Security/valley-update-action/releases). To let it through, set `allow-major: true` for that run and remove it afterwards.

### Upgrading to Valley 1.0.0

Valley 1.0.0 is the GA release. The stable `valley` chart now ships ClickHouse, the Altinity ClickHouse operator and Redpanda, which used to be in the `valley-alpha` chart. The values layout changed, so the major-version guard stops every pipeline on 0.x. That is intended:

1. Read the 1.0.0 [release notes](https://github.com/Rein-Security/valley-update-action/releases) and update your values file.
2. Run once with `allow-major: true`, then remove it.
3. If you used `channel: alpha`, switch to `channel: stable`. `valley-alpha` gets no new releases. Moving from an alpha version such as `0.25.0-alpha.63` to `1.0.0` also counts as a major change, so step 2 applies to you too.

## rein-injector

The Rein Injector chart is promoted the same way, in its own Harbor project: Rein moves the `stable` tag on `oci://hub.reinsec.app/rein-injector/rein-injector` when a new injector or loader release is ready for customers. Add `chart: rein-injector` and the action follows that pointer instead of Valley's:

```yaml
      - id: injector
        uses: Rein-Security/valley-update-action@v1
        with:
          chart: rein-injector
          current-version: ${{ steps.current.outputs.version }}   # e.g. 1.21.0, read from your config
          registry-username: ${{ secrets.REIN_REGISTRY_USER }}
          registry-password: ${{ secrets.REIN_REGISTRY_PASSWORD }}
```

- **Credential:** use the registry credential behind the injector's pull secret (`image.installer.pullSecret`, `rein-harbor-docker` by default). It already pulls `hub.reinsec.app/rein-injector/installer`, so it can read the chart too. A Valley robot (`robot$<valleyId>`) cannot.
- **Channel:** `stable` only; `channel` can be left out.
- **Outputs and guards** are the same as for Valley: `chart-ref` is `oci://hub.reinsec.app/rein-injector/rein-injector`, and downgrades and major versions fail the run unless allowed.
- **Examples:** [`examples/rein-injector-argocd.yaml`](examples/rein-injector-argocd.yaml) opens a pull request, [`examples/rein-injector-helm.yaml`](examples/rein-injector-helm.yaml) upgrades the release directly. The other examples work too with `chart: rein-injector` added.

Upgrading the chart rolls the injector, and pods created after that get the new loader. Running pods keep the loader they started with until they restart.

## You may not need this

| You deploy with | What to do |
| --- | --- |
| **Flux** | Nothing to run. A `HelmRepository` of type `oci` plus a `HelmRelease` with a version range updates on its own. See [`examples/flux.yaml`](examples/flux.yaml). |
| **Renovate** | Nothing to run. Add a `hostRules` entry for the Rein registry and Renovate bumps the chart like any dependency. See [`examples/renovate.json`](examples/renovate.json). |
| ArgoCD, chart in Git, Pulumi, Helm | Use this action. Examples for each are in [`examples/`](examples/). If you vendor the chart into Git, keep your values **outside** the chart folder; the update replaces that folder. See [`examples/chart-in-git.yaml`](examples/chart-in-git.yaml). |

## Requirements

- Any runner that can run Node 24 actions. All GitHub-hosted runners can; a self-hosted runner needs actions/runner 2.327 or newer. No `helm`, `docker`, or other tools needed.
- Network access from the runner to the Rein registry.
- Your Rein registry credential stored as repository secrets. It is the same read-only credential your cluster uses to pull images.

## Security notes

- The action never writes to your cluster or your repository. Your apply step does, and you control it.
- Pin the action to `@v1` or a commit SHA, as with any third-party action. The examples use `@v1`.
- The password and the bearer token are masked in logs. The action talks to the registry over plain HTTPS with Node's built-in `fetch`; there are no shell commands.

## Support

Issues here are public. For anything about your own valley, registry credentials, or configuration, contact your Rein support contact, and never post your valley ID, credentials, or config in an issue. Report vulnerabilities privately, see [SECURITY.md](SECURITY.md).

## Developing

A Node 24 JavaScript action. Source is in `src/`, the runner executes the bundle in `dist/`, so rebuild and commit `dist/` with every change.

```bash
npm ci
npm test            # unit + entrypoint tests against a mock registry, no credentials needed
npm run build       # bundles src/ into dist/ with ncc; commit the result
ACTION_ENTRY=dist/index.js npm test
```

CI runs the tests on every PR and fails if `dist/` is stale. On `main` it also runs an integration test against `hub.reinsec.app` when a pull-only credential is configured in the `integration` environment. Releases are tags `v1.2.3` with a GitHub Release, cut by the `release` workflow: run it from `main` with the version, a reviewer approves the `release` environment, and it tags the green `main` HEAD and moves the floating `v1` tag onto it. Release tags are protected; only the Rein GitHub App that workflow uses can write them.
