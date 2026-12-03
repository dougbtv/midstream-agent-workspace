# Implementing handoff — broker-only AgentOps GitHub App reader

## Completed implementation

Source PR [`dougbtv/sig-ci-agent-workspace#1`](https://github.com/dougbtv/sig-ci-agent-workspace/pull/1)
now contains commit `378d53e`.

- Draft `sig-ci-upstream-triage` version **6** compiles cleanly.
- Its graph remains `scan -> triage[item] -> roundup -> validate`.
- Only workflow command tasks receive the established broker-only
  `AGENTOPS_GITHUB_APP` environment projection; isolated agents receive no
  bundle, PEM, JWT, installation token, GitHub credential, or egress.
- The scanner signs a 10-minute GitHub App JWT with `openssl`, discovers the
  selected owner installation, then performs GitHub's required auth `POST` to
  mint one token narrowed to one repository and `issues`, `pull_requests`, and
  `checks` read. Repository data is collected with GET only.
- No bundle, token, or PEM is persisted, printed, included in error text,
  captured as a task file, or relayed to agents. The declared draft-PR count is
  zero.
- `./tests/check.sh` passed (9 fixture tests), and `git diff --check` passed.

## Live proof outcome (2026-12-03)

The existing secret is now bound as broker-only environment projection
`AGENTOPS_GITHUB_APP` (binding `01a23d1e-8897-72e4-b174-172b5a5ef837`). A
bounded Pirate launch with `repo=vllm-project/vllm`, `kind=issues`, `limit=1`,
and `$1`/`10m` ceilings dispatched correctly and reached GitHub App
installation discovery. It then stopped safely at `scan`:

> GitHub App is not installed for `vllm-project`.

This proves the secret projection and authentication flow without exposing any
credential. The scan ran for 0.38 seconds, created no captured files, spawned
no agent work, and recorded `$0.00` cost. Do **not** launch `limit=2` until the
App installation covers `vllm-project` and grants Issues, Pull requests, and
Checks read permissions. No new Crucible secret is needed.

The draft preflight key
`playbook:sig-ci-upstream-triage:01a23d12-447e-737e-88f6-ddcd6ba65550` is
parked before dispatch, with zero runs and zero spend, because the new declared
secret has no binding. This is expected and verifies the contract.

## Remaining maintainer action

Do not create or rotate a secret. Confirm metadata only—never print the PEM:

1. Confirm the established `AGENTOPS_GITHUB_APP` projection is the expected
   managed App bundle. The scanner parses `app_id` plus `private_key` entirely
   in memory; a legacy PEM-only value needs the optional public
   `github_app_id` launch fallback.
2. Confirm the App is installed for `vllm-project` and covers
   `vllm`, `ci-infra`, and `vllm-omni`.
3. Confirm repository permissions: Issues read, Pull requests read, Checks
   read. Metadata read is implicit. No write permission is requested or used.
4. Confirm the Pirate command image has `openssl` available for RS256 signing.

The secret is already bound. The remaining action is to install/authorize its
GitHub App for `vllm-project` with the required read permissions; do not create
or rotate a secret. The prior binding used controller record
`01a1c21d-6fe4-740c-95c2-7ae531dab060`:

```sh
crux secret-bind 01a1c21d-6fe4-740c-95c2-7ae531dab060 \
  --playbook sig-ci-upstream-triage \
  --declared-name agentops-github-app \
  --env AGENTOPS_GITHUB_APP
```

## Proof sequence after binding

1. Re-run `crux draft-preview sig-ci-upstream-triage --json`; require no
   diagnostics and schema digest
   `sha256:12698b20bdbc8ebf15d369c28d65e44ecb0b306af94f2d0563993fce11156322`.
2. Launch Pirate with `repo=vllm-project/vllm`, `kind=issues`, `limit=1`; use
   `github_app_id` only if the established bundle lacks its public ID. Keep a
   conservative `$1`, `10m` cap.
3. Verify `scan` passes before a `limit=2` repeat.
4. Inspect graph, captured files, run log, cost, and final `REPORT.md`.
   Confirm no GitHub output event, no credential text, and no repository write.

Stop if the App bundle cannot provide (or be paired with) a numeric public App
ID, the App is not installed for the allowlisted repositories, it lacks the
three read permissions, or the command image lacks `openssl`. The preferred
production fallback is controller-side minting behind `crucible-git`, not an
agent-visible credential.
