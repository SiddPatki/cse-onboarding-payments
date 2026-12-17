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

## Validation notes (fill in after the run)
- [ ] Run URL / outcome:
- [ ] Workspace, Spec Hub spec, 3 collections, environments, monitor verified in Postman (job status alone is not proof)
- [ ] Workspace linked to repo?
- [ ] `postman/` and `.postman/resources.yaml` committed?
- [ ] Rerun: duplicates created? (expected: no)
- [ ] Issues hit and how resolved:

## Trade-offs
Preview-status upstream actions (pin + canary upgrades); built-in test step is warning-only upstream (a strict gate needs a separate step);
generated tests are a baseline, not full coverage.

## AI usage
Claude Code drafted the workflow, docs and analysis; I reviewed the upstream action docs, fixed the starter wiring and validated results in Postman.
(Edit this to be exactly true for you.)
