# Implementing-agent handoff — Crucible GitHub reader credential

## Mission

Unblock the live Pirate proof of `sig-ci-upstream-triage` by adding the
least-privilege authenticated GitHub read path, updating the existing source PR
and draft, and proving the full graph without exposing an App private key or
admitting any GitHub write.

Read the current project decision first:

- [`../../projects/sig-ci/README.md`](../../projects/sig-ci/README.md), especially
  **GitHub reader credential phase**.

## Starting state

- Source checkout:
  `/home/dev/.openclaw/workspace/codebase/sig-ci-agent-workspace`
- Branch/commit: `doug/sig-ci-upstream-triage-mvp` at `c803e19`.
- PR: `dougbtv/sig-ci-agent-workspace#1`.
- Draft: `sig-ci-upstream-triage`, currently version 3 and compiling cleanly.
- Failed launch:
  `playbook:sig-ci-upstream-triage:01a23ca4-65de-718f-8903-89019428af10`.
- Failed run:
  `playbook_sig-ci-upstream-triage_01a23ca4-65de-718f-8903-89019428af10-1796313737`.
- Failure: deterministic `scan` received GitHub HTTP 403 before any agent turn
  or spend.

The current graph and deterministic/agent split are correct. Do not redesign
the workflow.

## Non-negotiable security decision

Do not bind the `agentops-github-app` PEM/private-key bundle directly to an
environment variable and do not mint an installation token inside the run.
The App key remains in controller custody.

Use a controller-minted GitHub App installation token behind Pirate's
`crucible-git` sidecar. It may derive from the AgentOps App only if:

1. the installation covers all three allowlisted `vllm-project` repositories;
2. it has Issues read, Pull requests read, and Checks read; and
3. Crucible supplies a minted installation token, not the App bundle.

The reported `Actions: write` permission is not needed. Broader App permission
is acceptable only behind `crucible-git`, where this pack declares zero writes.
If the existing secret is opaque App material rather than a minted token,
request a minted `mint://github-app/vllm-project`-style secret or a dedicated
reader App from the Crucible administrator.

## Phase 1 — diagnose and confirm prerequisites

1. Retrieve the failed scan log and record only safe 403 evidence: response
   message, `x-github-request-id`, rate-limit headers, and endpoint path.
2. Confirm Pirate's dispatch profile enables `[git]`/`crucible-git`.
3. Through `crux secrets` or the maintainer, confirm secret metadata only:
   name/id, owner, visibility, mode, mint source/installation owner, installed
   repositories, and permissions. Never retrieve or paste a value.
4. Stop if the installation does not cover `vllm`, `ci-infra`, and
   `vllm-omni`, or lacks one of Issues/Pull requests/Checks read.

## Phase 2 — source change

Update PR #1's existing branch rather than opening a second PR.

Add to `crucible.toml`:

```toml
[[secret]]
name = "github-reader"
kind = "opaque"
path = "/var/run/crucible-git/token"

[[capabilities.secret]]
name = "/var/run/crucible-git/token"
context = "broker"
system = "github.com"
scope = "read only the selected params.repo through crucible-git; no writes and no token exposure"

[outputs.draft-pr]
count = 0
target = { open = { scope = "vllm-project/*", param = "repo" } }
```

Update `scripts/triage_scan.py`:

- Read optional `GH_TOKEN`, then `GITHUB_TOKEN`.
- Add an Authorization header only when one is present. Under
  `crucible-git`, the value is a runtime placeholder; do not validate it as a
  GitHub token or log it.
- Add `X-GitHub-Api-Version`.
- Keep all requests as `GET` to the fixed `api.github.com` base.
- Convert `HTTPError` into a safe diagnostic containing status, GitHub message,
  endpoint path, request ID, and rate-limit metadata. Never include request
  headers or credentials.

Add tests proving:

- anonymous requests remain supported;
- authenticated requests include the expected header without logging it;
- 401/403 diagnostics are redacted and useful;
- every scanner request remains GET-only;
- the runtime allowlist still rejects repositories before network access.

Update README/AGENTS language: the collector now uses a broker-mediated,
short-lived reader credential; agents still receive no secret and no egress.

## Phase 3 — local verification

Run:

```sh
./tests/check.sh
sh -n bin/bootstrap bin/status tests/check.sh
python3 -m py_compile scripts/*.py
crucible check --manifest crucible.toml
crucible plan compile-workflow --file workflow.star
crucible plan exposure --manifest crucible.toml
git diff --check
```

Inspect exposure output. It must show the GitHub credential as broker-only,
read-scoped, and no admitted draft-PR write. No agent-visible secret may appear.

Commit and push the scoped update to the existing PR branch after all gates
pass.

## Phase 4 — draft save and binding

1. Pull/inspect the newest draft version; do not assume version 3 is still the
   head and do not overwrite a concurrent save.
2. Push the complete pack as the next draft version.
3. Run `crux draft-preview sig-ci-upstream-triage --json`; verify compilation
   succeeds and the missing binding is named `github-reader`.
4. Have Willy or another authorized maintainer bind the actual minted secret:

```sh
crux secret-bind <secret-id> \
  --playbook sig-ci-upstream-triage \
  --declared-name github-reader \
  --file /var/run/crucible-git/token
```

5. Preview again. Verify it is dispatchable and inspect the secret/exposure
   metadata before launching.

Do not create, rotate, print, copy, or locally store the secret value.

## Phase 5 — live proof

Launch on Pirate first with:

- repository `vllm-project/vllm`;
- kind `issues`;
- limit `1`;
- conservative time and cost ceilings;
- the schema digest from the final preview.

After `scan` passes, repeat with `limit=2`. Verify:

- `scan -> triage[item] -> roundup -> validate` completes;
- the captured report contains evidence-backed assessments;
- no GitHub mutation/output event appears;
- draft-PR allowance is zero;
- no token, PEM, Authorization value, or secret bundle appears in logs, task
  outputs, or captured files;
- cost and duration remain inside the selected ceilings.

Retrieve and retain `crux graph --json`, `crux run-files --json`, the final
`REPORT.md`, and the launch/run records.

## Fallback and stop conditions

If Pirate does not support `crucible-git`, request that platform capability.
Only if that cannot land during the hackathon may you propose a short-lived,
read-only installation token projected to the deterministic command, with a
run ceiling below the token lifetime and explicit broker-only disclosure.

Do not fall back to:

- an App private key or bundle in `AGENTOPS_GITHUB_APP`;
- a long-lived classic PAT;
- an agent-visible token;
- disabling TLS verification;
- broadening the repository allowlist;
- giving the scanner Actions or repository write behavior.

## Hand back

Update the project note and RHAI-137505 with:

- root cause details from the safe 403 diagnostic;
- source commit and PR state;
- tests/check/exposure evidence;
- draft version, schema digest, and binding metadata (never value);
- successful launch/run IDs, target, parameters, cost, and duration;
- final report result;
- explicit confirmation of zero GitHub writes and no credential exposure.

Keep the playbook as a draft.
