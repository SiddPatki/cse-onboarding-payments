# Adaptation analysis: Claims Processing API (second service)

Built and run: **Payment/Refund API** (Lambda + API Gateway, GitHub Actions).
Analysed here: **Claims Processing API** (mixed Lambda/ECS, **GitLab CI**, dual auth).

## Bottom line
The generation logic does not change. What changes is a small set of per-service inputs, one CI template, and
four things only the platform team can provide (network path, runner, credentials, fixtures).

## What stays the same
| Step | Why unchanged |
|---|---|
| Spec -> Spec Hub -> baseline/smoke/contract collections | Generated from OpenAPI; both specs are OpenAPI 3.0.3 |
| Workspace naming, ownership, governance group | Same org conventions, different `domain`/`project-name` |
| Export to repo (`postman/`, `.postman/resources.yaml`) | Same artifact layout |
| Service-account PMAK + token resolution | Org-level, not per service |
| Monitor + scheduled run model | Same concept |
| Reporting (JUnit, summary) | Same |

## What changes
| Area | Payment (built) | Claims (adapt) |
|---|---|---|
| CI | GitHub Actions; generated `ci.yml` works | GitLab CI. The upstream actions are GitHub Actions. I found no documented `.gitlab-ci.yml` generator. Use the Postman CLI in a `.gitlab-ci.yml` include (see `examples/gitlab/`) |
| Spec fetch | Raw GitHub URL | Spec lives in GitLab; needs a project/CI token, or the pipeline passes a local `spec-path` |
| Auth in the spec | OAuth2 authorization-code + JWT | API key header OR OAuth2 client-credentials. Client-credentials / API key are automatable; ask the owner which one CI should use |
| Environments | prod/UAT/QA/dev | prod/staging/dev; different base URLs (`env-runtime-urls-json`) |
| Runtime/network | API Gateway | Mixed Lambda/ECS; likely internal ALB. Cloud monitors may not reach it |
| State rules | refund needs a `captured` txn | claim must be adjudicated before settlement |
| Fixtures | a `txn_...` id | a valid policy + claims in the right states |
| Spec quality | `amount: null` example, dead `/retry` link | example `incidentDate` violates its own 90-day rule; `approvedAmount` required even for denials |

## What the generated checks can infer from the spec alone
Status code defined in spec, content-type, response schema, request schema, credentials present.

## What still needs service knowledge (and why it matters operationally)
- Business rules (90-day filing window, one claim per incident, settlement only after approval)
- State preconditions and test data (green on an empty/invalid dataset proves little)
- Authorization correctness (who may adjudicate)
- Safety: settlement is money-moving. Never smoke-test writes in prod.
- Why it matters: a green run means "matches the contract", not "works". Without this distinction teams either over-trust the checks or distrust them after the first false alarm.

## What I need from the customer platform team
1. GitLab runner with outbound access to Postman (US region API) and network reach to the Claims environments
2. A GitLab CI/CD variable `POSTMAN_API_KEY` (service account), masked and protected
3. A project/group token (or mirrored spec) so the spec can be read
4. Decision: API key or OAuth2 client-credentials for CI, per environment
5. A non-production tenant plus fixtures for state-dependent flows
6. Security sign-off on Postman telemetry (opt-out env var exists) and data residency (us/eu)
7. Owner contact for spec disputes (spec vs service: which one is right?)

## Effort estimate (assumption, to be replaced with measured data)
Payment (first): several hours including debugging. Claims (second): ~half a day, dominated by network/credentials, not by Postman setup.
