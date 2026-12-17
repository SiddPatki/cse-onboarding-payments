# cse-onboarding-payments

Working implementation of a repeatable "onboard a service into Postman" pattern, built for the CSE exercise.
Service onboarded: **Payment/Refund API**. Second service analysed: **Claims Processing API** (`docs/ADAPTATION_ANALYSIS.md`).

## What it does
`.github/workflows/onboard.yml` (manual trigger) ->
1. mint a Postman access token from a service key (`postman-resolve-service-token-action`)
2. `postman-api-onboarding-action` -> bootstrap (workspace, Spec Hub, baseline/smoke/contract collections) -> repo-sync (export to `postman/`, environments, monitor, workspace-repo link, CI workflow) -> built-in smoke/contract run
3. write a result summary

## Run it
Prereqs: Postman Enterprise trial; repo secret `POSTMAN_API_KEY`; Settings -> Actions -> Workflow permissions = read/write.
Actions tab -> "Onboard service to Postman" -> Run workflow (defaults point at this repo's spec).

## Decisions
- Did not use the starter as-is: its `spec-url` input was wired to `spec-path` (so the workflow's `spec_url` was unused), it floated `@v0`, took a raw session token, had no concurrency control and wasn't reusable.
- Token minted in CI from a PMAK, not copied from a CLI session (session tokens expire; upstream says not to use them in CI).
- `concurrency` group per project: Postman has no create-idempotency keys, parallel runs can race.
- `monitor-cron` set explicitly; otherwise the monitor is created disabled.
- Action pinned (see workflow); upstream is a customer preview, so floating tags are a risk.

## Universal vs per-service
Universal: sequence, naming, credentials, collection set, export layout, monitor model, reporting.
Per service: project name, domain, spec location, environments/base URLs, auth for CI, CI system, network reachability, fixtures, safe-endpoint list.

## What the generated checks prove, and where they stop
Prove (from spec alone): status codes defined, content-type, response/request schema, auth present.
Do not prove: business rules (180-day refund window, max 5 refunds), state preconditions, authorization correctness,
async outcomes, fixtures. Green = "matches the contract", not "correct".

## What the customer platform team must provide
AWS/network paths for non-public services, GitLab runners + CI variables, service-account PMAK in a secret store,
test tenants and fixtures, spec owner contacts, security review (telemetry opt-out, data residency).

## Validation notes
Real runs against a Postman Enterprise team (workspace `54a5b26b-dc70-42e9-861d-2d638ddc4c3e`):

| Run | Result | What happened |
|---|---|---|
| [1](https://github.com/SiddPatki/cse-onboarding-payments/actions/runs/50004866558) | failed | Resolver: personal PMAK cannot mint a service-account token (401) |
| [2](https://github.com/SiddPatki/cse-onboarding-payments/actions/runs/50005698746) | failed | Secret was saved empty (non-interactive `gh secret set`) |
| [3](https://github.com/SiddPatki/cse-onboarding-payments/actions/runs/50005778427) | failed | Bootstrap OK (workspace, spec, 3 collections, mock, monitor created); repo-sync push rejected for `.github/workflows/ci.yml` |
| [4](https://github.com/SiddPatki/cse-onboarding-payments/actions/runs/50006056848) | green, with warnings | Adopted run-3 assets via explicit IDs; committed `postman/` + `.postman/resources.yaml`; bootstrap/repo-sync `success` |
| [5](https://github.com/SiddPatki/cse-onboarding-payments/actions/runs/50006276307) | green, with warnings | Rerun with defaults: IDs resolved from `.postman/resources.yaml`; collections deep-updated in place; existing mock/monitor discovered; no duplicates |

Not green underneath: the built-in Smoke (18/18 assertions) and Contract (6/6) runs fail because the `prod`
environment's `baseUrl` is empty (no real deployment; `env-runtime-urls-json` not set). Upstream treats this
as a warning, so the job stays green. `sync-status` output was empty in both green runs.

Issues and fixes:
1. Remote `main` had an unrelated "first commit": merged with `--allow-unrelated-histories` (no force-push).
2. Personal PMAK rejected by the token resolver: replaced with a service-account PMAK.
3. Secret set to empty via a non-TTY shell: re-set from a real terminal.
4. `GITHUB_TOKEN` cannot push workflow files (`workflows` scope): `generate-ci-workflow: 'false'` (alternative: PAT/App token via `gh-fallback-token`).
5. Run 3 created assets but never committed `.postman/resources.yaml`, so a plain rerun would duplicate: added optional `workspace_id`/`spec_id`/collection/`monitor_id`/`mock_url` dispatch inputs to adopt them.
6. Spec example `full_refund` set `amount: null` on a non-nullable integer: removed (omitting `amount` means full refund).
7. Remaining spec advisories (401s without `WWW-Authenticate`, `/health` secured without a 401) are left as findings for the API owner.

## Trade-offs
Preview-status upstream actions (pin + canary upgrades); built-in test step is warning-only upstream (a strict gate needs a separate step);
generated tests are a baseline, not full coverage.

## AI usage
Claude Code drafted the workflow, docs and analysis. In a supervised session it also ran the workflow, read the logs,
diagnosed the failures above, made the workflow/spec fixes and wrote these notes. I created the service-account
key, set the secret, reviewed each change, and verified the resulting assets in the Postman UI.
