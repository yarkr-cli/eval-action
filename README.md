# Yarkr eval Action

Runs a package's Yarkr eval suites on the GitHub runner, candidate (the checked-out code) against a baseline, and
gates the pull request on the result. It wraps `yarkr eval run`, so the numbers match what your laptop produces. With
`report: true` it uploads the run to the registry, as ci-attested. See [the eval docs](https://yarkr.com/docs/evals) for writing suites and reading the results.

Published as [`yarkr-cli/eval-action`](https://github.com/yarkr-cli/eval-action). The source lives in the Yarkr monorepo
under `actions/eval/` and is mirrored here on every release; open issues here, but changes land in the monorepo.

```yaml
on:
  pull_request:
    paths: ["skills/invoice-extraction/**"]
permissions:
  contents: read
  pull-requests: write   # sticky comment
  id-token: write        # ci-attested upload (only with report: true)
jobs:
  evals:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with: { fetch-depth: 0 }
      - uses: yarkr-cli/eval-action@v1
        with:
          path: skills/invoice-extraction
          inference-api-url: ${{ vars.INFERENCE_API_URL }}
          inference-api-token: ${{ secrets.INFERENCE_API_TOKEN }}
          yarkr-token: ${{ secrets.YARKR_TOKEN }}
          report: true
```

## What it does

1. Sets up Node 22 and installs the Yarkr CLI (see `cli-version`).
2. Plans the run (`yarkr eval run --dry-run`) and installs only the harness CLIs the suites need:
   `@anthropic-ai/claude-code`, `@openai/codex`, `opencode-ai`. Their npm downloads are cached.
3. Restores the trial cache (`YARKR_CACHE_DIR`), keyed on the package path and its suite files, so baseline trials are
   computed once and reused by later runs.
4. Runs `yarkr eval run` with `--json`, `--markdown` and `--junit`. On pull requests the default baseline is
   `git:origin/<base_ref>`; the base branch is fetched when the checkout doesn't have it.
5. Appends the markdown to the job summary. On pull requests, creates or updates one comment per package, found by a
   hidden `<!-- yarkr-eval:<path> -->` marker.
6. Uploads `report.json`, `summary.md`, `junit.xml` and the CLI's stderr as the artifact `yarkr-eval-<path>`.
7. Fails the step according to `fail-on`.

## Inputs

| Input | Default | |
| --- | --- | --- |
| `path` | `.` | package folder: skills, agents or MCP configs in their usual layout; no `yarkr.yaml` needed |
| `mode` | `smoke` | `smoke` or `full` |
| `baseline` | `git:origin/<base_ref>` on PRs, otherwise the registry when the package is there | any `--baseline` value: `registry`, `none`, `git:<ref>`, a folder |
| `harnesses`, `models`, `suites` | from the suites | comma-separated filters |
| `asset` | every asset with suites | comma-separated, when `path` holds several assets |
| `budget-usd` | none | a cap for the whole run, on top of each suite's `budget_usd` |
| `concurrency` | `4` | trials in parallel |
| `simulated` | `false` | use the simulated runner: no keys, no model calls, results labelled simulated |
| `inference-api-url`, `inference-api-token` | none | inference gateway for every harness and judge; wins over the vendor keys |
| `anthropic-api-key`, `openai-api-key` | none | vendor keys, when there's no gateway |
| `yarkr-token`, `registry` | none | registry baseline, shared suites and `report` |
| `report` | `false` | upload the result; ci-attested when the job grants `id-token: write` |
| `comment` | `true` | sticky PR comment (pull requests only; needs `pull-requests: write`) |
| `fail-on` | `regression` | `regression` (exit 1 or 2 fails), `error` (only exit 2 fails), `never` |
| `transcripts` | `true` | keep transcripts in the artifact and the upload |
| `cli-version` | `auto` | see below |
| `extra-args` | none | more `yarkr eval run` flags, e.g. `--require-judges` |
| `github-token` | `github.token` | for the comment |

Outputs: `status` (`passed`, `failed`, `error` or `skipped`), `pass-rate`, `regressions`, `report-path`, `run-url`
(with `report`).

## Installing the CLI (`cli-version`)

The CLI is published to npm as [`yarkr-cli`](https://www.npmjs.com/package/yarkr-cli). The Action installs it from there,
or builds it from source:

- `auto` (default): when the Action runs from inside the Yarkr monorepo (`uses: ./actions/eval`), it builds the CLI
  from that checkout with `pnpm install` and `turbo build`. Anywhere else it installs `yarkr-cli@latest` from npm.
- `source`: always build from the monorepo the Action lives in. Only works with `uses: ./actions/eval` inside the
  Yarkr monorepo, not with `yarkr-cli/eval-action`.
- a version such as `0.2.0`: `npm i -g yarkr-cli@0.2.0`.

## Notes

- **Fork pull requests** get no secrets. The Action skips with a notice instead of failing, unless `simulated: true`.
  Don't switch to `pull_request_target` to get secrets: it would run the fork's code with them.
- **Monorepos:** use a matrix over `path`, or point `path` at a folder holding several assets (each one with suites is
  evaluated) and narrow with `asset`.
- **Secrets** are passed to the CLI as environment variables only when set. Each harness process gets only its own
  model access, and every key and token is redacted from transcripts before they're written or uploaded.
- **Other CI systems:** run `yarkr eval run` directly with the same environment variables; see
  [the eval docs](https://yarkr.com/docs/evals).
