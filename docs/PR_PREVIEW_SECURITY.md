# PR preview security

1. **Build** ([preview.yml](../.github/workflows/preview.yml)). For same-repository PRs to `main`, the build uses read-only repository access, no Cloudflare secrets and no persisted checkout credentials. It uploads `dist/` as `pr-preview-site`.
2. **Deploy** ([preview-deploy.yml](../.github/workflows/preview-deploy.yml)). A successful build triggers the default-branch workflow. It validates the source run, repository, open PR, head SHA and named artifact. A fresh deployment runner repeats the checks and validates the static files. It uses scripts from the trusted workflow revision, not code, npm settings or Wrangler configuration from the artifact.
3. **Verify and report.** Once the URL is posted, a separate read-only job checks for HTTP 200 without Cloudflare credentials. A trusted job reports this on the PR commit as `PR preview browser tests`. Despite the name, this template only probes the public URL over HTTP. The Playwright tests in [standalone validation](../.github/workflows/build-standalone.yml) run against local files.

[preview-command.cjs](../.github/scripts/preview-command.cjs) generates `preview-control/wrangler.json` under `RUNNER_TEMP` for the shared `bk-previews` Worker. The root `wrangler.preview.jsonc` is an example, not a workflow input. Changes to trusted deployment scripts take effect after merge into the default branch.

## Closing a preview

When a same-repository PR to `main` is merged or closed, [preview-closed.yml](../.github/workflows/preview-closed.yml) sends a `pull_request` signal with no token permissions, checkout, artifacts or secrets. This works with [GitHub's default restrictions for public repositories](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target).

[preview-cleanup.yml](../.github/workflows/preview-cleanup.yml) runs from the default branch on `workflow_run`. It checks out only the immutable workflow revision. [The cleanup helper](../.github/scripts/preview-cleanup.cjs) validates the signal's origin, workflow path and commit. The run title supplies a candidate PR number because GitHub can omit the linked PR array after a merge. GitHub's PR API must confirm that the PR is closed, both repositories match and the base is allowed.

Deletion waits in the same per-PR queue as deployment and checks the PR again after acquiring the lock. Only the last step receives the Cloudflare credentials. It calls [Delete Preview](https://developers.cloudflare.com/api/previews/methods/delete/) for `bk-previews/r<repository ID>-pr-<PR number>`. An explicit Cloudflare response that this preview is already absent is safe to retry. Authentication errors, unexpected responses and network failures fail the run.

For a missed close event, an old failed run or a PR that was in conflict, open **Actions → Cleanup PR preview → Run workflow**, select `main` and supply the closed PR number. This uses the same live PR checks and queue. Reopened PRs are skipped. Deploying this change does not replay previous close events.

When enabling another base branch, keep the `branches` filters in the build and close workflows in sync with `ALLOWED_BASE_BRANCHES` in deployment and cleanup. Keep both secrets scoped to the least privileges required. Review changes to the default-branch workflows and protect the branch.

No Codex Security scan or paid scanning workflow is introduced.

## Public browser checks

The header check verifies the language switch followed by Help, their localized names and tooltips, 44 × 44 px targets, a 20 px Help icon and an 8 px gap on narrow screens or coarse pointers (16 px otherwise). It also verifies that Escape closes Help and restores keyboard focus.

The trusted read-only check compares the served HTML with the SHA-256 of the uploaded document. Chromium, Firefox and WebKit use fresh profiles at 320, 390 and 1360 px to check Japanese and English, opening and closing Help, horizontal overflow, browser errors and unexpected network requests. See **PR preview browser tests** on the PR head commit and the linked Actions run. Failed browser cases save available screenshots for seven days. Trusted workflow changes apply to subsequent PRs after landing on the default branch.
