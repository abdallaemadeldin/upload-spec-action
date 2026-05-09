# Outworx Docs — Upload Spec Action

Push an OpenAPI / Swagger / GraphQL spec to your [Outworx Docs](https://docs.outworx.io) project from a GitHub Actions workflow.

This action wraps the [`@outworx/cli`](https://www.npmjs.com/package/@outworx/cli) package — same flags, same exit codes, no Docker image, no extra install graph.

## Quick start

Add a repo secret named `OUTWORX_TOKEN` (Settings → Secrets and variables → Actions → New repository secret), then drop this in `.github/workflows/sync-docs.yml`:

```yaml
name: Sync API docs

on:
  push:
    branches: [main]
    paths: ["openapi.yaml"]

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: outworx/upload-spec-action@v1
        with:
          token: ${{ secrets.OUTWORX_TOKEN }}
          project: payments-api
          spec: ./openapi.yaml
```

That's it. Every push to `main` that touches `openapi.yaml` re-publishes your docs.

## PR preview deploys

Pair the action with `pull_request` to publish a preview-only deploy that lives at `/preview/<pr>` and disappears 14 days after the PR closes:

```yaml
on:
  pull_request:
    paths: ["openapi.yaml"]

jobs:
  preview:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: outworx/upload-spec-action@v1
        with:
          token: ${{ secrets.OUTWORX_TOKEN }}
          project: payments-api
          spec: ./openapi.yaml
          preview: true
          pr: ${{ github.event.pull_request.number }}
          commit: ${{ github.event.pull_request.head.sha }}
          branch: ${{ github.event.pull_request.head.ref }}
```

Preview pushes require a **personal access token** (`otwx_pat_...`) — per-project upload tokens (`otwx_...`) don't support preview semantics. Generate a PAT in [Settings → API tokens](https://docs.outworx.io/settings).

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `token` | yes | — | PAT or upload token. Store as a repo secret and pass via `${{ secrets.OUTWORX_TOKEN }}`. |
| `project` | yes | — | Project slug (e.g. `payments-api`). |
| `spec` | yes | — | Path to the spec file, relative to the workflow checkout. |
| `version` | no | (default version) | Version label to push to. Defaults to the project's current default version. |
| `base-url` | no | `https://docs.outworx.io` | Override the API base URL. Self-hosted only. |
| `preview` | no | `false` | When `true`, push as a PR preview. Requires a PAT. |
| `pr` | no | — | PR number for the preview banner. |
| `commit` | no | — | Commit SHA for the preview banner. |
| `branch` | no | — | Branch name for the preview banner. |
| `cli-version` | no | `^0.1.0` | Pin the `@outworx/cli` version. Bump the major when the wire format changes. |

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success. |
| `1` | User error — bad flag, missing file, validation failure (4xx). Won't retry on its own; fix the input. |
| `2` | Network or transient API error (5xx, ECONNREFUSED). Safe to re-run the workflow. |
| `3` | Internal error. Open an issue with `DEBUG=1` output. |

## Where this fits

- **Local push:** `npx @outworx/cli push openapi.yaml --project payments-api`
- **CI push:** the action above.
- **Manual upload:** [Settings → Spec](https://docs.outworx.io) in the dashboard.
- **URL auto-sync:** point the project at a public spec URL and we re-fetch on a schedule.

Pick whichever matches your team's workflow. The action is just the most convenient way to wire up the CI path.

## Versioning

The action follows semver. We pin `@outworx/cli@^0.1.0` by default — minor + patch versions are rolled forward; major bumps are opt-in via the `cli-version` input.

When we cut `v2`, you'll move from `outworx/upload-spec-action@v1` to `@v2` deliberately. There won't be silent breaking changes.

## Links

- [CLI guide](https://docs.outworx.io/guides/cli)
- [GitHub Actions sync guide](https://docs.outworx.io/guides/auto-sync-github-actions)
- [Audit log guide](https://docs.outworx.io/guides/audit-log) — every push generates a `SPEC_UPLOADED` row.
- [REST API reference](https://docs.outworx.io/api)
