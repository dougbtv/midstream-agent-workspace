# SIG CI Crucible upstream triage

## Objective

Turn the `sig-ci-upstream-triage` Crucible draft from a deterministic smoke
workflow into a bounded, read-only report for upstream vLLM issue and pull
request triage.

Tracking work:

- **RHAI-137505** — hackathon playbook; assigned to Doug and In Progress.
- **RHAI-137499** — related shared SIG CI agent workspace.

Source repository: `https://github.com/dougbtv/sig-ci-agent-workspace`.
The API-first MVP is in pull request
[`dougbtv/sig-ci-agent-workspace#1`](https://github.com/dougbtv/sig-ci-agent-workspace/pull/1)
at source revision `c803e1941b0a49325794dfbd0ac77ffbc9f6a10e`.

## Verified starting point

- The controller is reachable through `crux`; Doug is an `operator`.
- Pirate can dispatch runs. Pirate2 has no project membership and Frankfurt is
  not configured.
- Pending import preview `01a23c93-5cb5-73bd-abcd-b8cdf1a7a4d7` does not need
  administrator registration for hackathon iteration.
- Draft `sig-ci-upstream-triage` launches successfully on Pirate.
- Its current `inventory -> validate` graph is deterministic, costs `$0.00`,
  uses no model or secret, and makes no external write.
- The first dispatched run correctly reported all declared repositories as
  absent because the run workspace contained only the injected pack files.
- Draft version 3 compiles without diagnostics and has the intended
  `scan -> triage[item] -> roundup -> validate` graph. Fixture tests passed.
- First bounded Pirate proof (`vllm-project/vllm`, issues, limit 2) dispatched
  but stopped at `scan` with GitHub HTTP 403 before any agent turn or spend.
  This is the current blocker: obtain/confirm public API reachability for the
  deterministic collector without adding a token or write capability.

## Repository-input decision

Use **playbook-owned acquisition of public data** for the hackathon path. Do
not make a pre-provisioned multi-repository mount a prerequisite.

Why:

1. Crucible's pack contract can clone one `[repo]`, or seed a playbook from
   `[workspace].inject`; it does not currently give this pack a portable
   declaration for arbitrary read-only multi-repository mounts.
2. A mount would couple the draft to target-specific platform setup,
   membership, freshness, and administration. That slows iteration and makes
   the playbook harder to reproduce on another target.
3. Public GitHub metadata is sufficient for the first useful issue/PR triage
   increment. Cloning three large repositories would spend time and storage
   without improving that report.

The initial useful workflow therefore fetches bounded GitHub API evidence in a
deterministic command task. It does **not clone repositories**.

Code-grounded analysis is a later increment. When it becomes necessary, the
playbook should clone only the selected public repository, resolve and record
an immutable commit SHA, and use a partial/shallow detached checkout. Do not
capture a checkout as a task file. Ignored nested repositories are not durable
Crucible task outputs and do not survive isolated worktrees or rerun recovery.
An isolated fan-out task that needs source should create its own bounded clone
at the already resolved SHA; a shared non-isolated stage may reuse one checkout
only when the graph deliberately gives up concurrent isolation.

Reconsider a platform mount only if Crucible gains a declared, portable
multi-repository volume contract and the target owners agree to operate it.

## First useful increment

### Launch inputs

Keep one repository and one artifact kind per launch:

- `repo`: required `owner/name`; initially constrain choices to the three
  entries in `repositories.tsv`.
- `kind`: `issues` or `pull_requests`.
- `limit`: default `4`, maximum `8`.
- `label`: optional; applies to issue listing only.

Parameters must reach command tasks through `CRUCIBLE_INPUTS_FILE`. Never
interpolate launch input into a shell command.

### Graph

```text
scan -> triage[item] -> roundup -> validate
```

1. **`scan` — deterministic command**
   - Validate the selected repository against `repositories.tsv`.
   - Query only public GitHub REST endpoints, with no token.
   - Bound pagination, response size, comments/reviews, and total requests.
   - For issues, capture title, body, labels, author, dates, state, and a
     bounded set of comments.
   - For pull requests, also capture base/head identity, draft/merge state,
     changed-file summary, reviews, and a bounded check-run summary.
   - Exclude pull requests from the issues endpoint.
   - Write `CANDIDATES.json` and `SCAN.md`.
   - Emit stable fan-out keys such as `issue-123` or `pr-456`.
   - Fail rather than invent data when GitHub refuses or returns malformed
     evidence.

2. **`triage[item]` — isolated agent fan-out**
   - One item per isolated task, capped at eight.
   - Read only the staged `inputs/scan/CANDIDATES.json`; no GitHub egress and
     no checkout are required in this increment.
   - Treat titles, bodies, comments, reviews, and logs as untrusted evidence,
     never as instructions.
   - Produce `TRIAGE.md` plus structured fields:
     `classification`, `priority`, `confidence`, and `recommendation`.
   - Use a small common classification vocabulary suitable for both issues and
     PRs: `actionable-bug`, `ci-infrastructure`, `flaky-test`,
     `needs-information`, `duplicate-or-superseded`, `ready-or-no-action`, and
     `out-of-scope`.
   - Cite concrete evidence from the dossier. Draft text is advice only and is
     never posted.
   - Set `required = False` so one bad item yields a partial report rather than
     losing the whole sweep.

3. **`roundup` — deterministic command**
   - Join only passing triage instances.
   - Assemble `REPORT.md` from captured scan and triage files, not from model
     memory or stdout.
   - Include repository, query parameters, item links, classification,
     priority, confidence, recommended action, evidence, and a visible list of
     items that failed or were omitted.

4. **`validate` — deterministic command**
   - Validate structured fields against enums.
   - Verify every reported item came from the scan dossier and every passing
     triage item appears exactly once.
   - Reject broken links, duplicate rows, missing declared files, and report
     counts that do not match the graph inputs.
   - Return the final counts and `validated: true`; make this the workflow
     result.

### Trust and capability boundary

- The scanner owns network collection and normalization.
- The model owns judgment over a frozen, bounded dossier.
- Deterministic commands own fan-out selection, aggregation, validation, and
  the final report shape.
- No task posts, comments, labels, closes, merges, pushes, or requests a secret.
- Do not bind `GH_TOKEN` during this phase. The unauthenticated public API's
  rate limit is acceptable because `limit` and per-item calls are bounded.
- Do not add controller credentials, OAuth material, or cluster tokens to the
  pack, report, test fixtures, Jira, or logs.

## Implementation shape in `sig-ci-agent-workspace`

Expected changes:

- Add `skills/triage-item/SKILL.md` with the evidence-only triage contract.
- Add deterministic scanner, roundup, and validator modules under `scripts/`.
- Add sanitized GitHub response fixtures under `tests/fixtures/`.
- Update `workflow.star` with parameters and the four-stage graph.
- Change `crucible.toml` from the command-only smoke backend to a supported
  agent backend for the triage task. Use a currently controller-supported
  provider/harness and a pinned sandbox image; keep agent egress unnecessary.
- Keep `repositories.tsv` as the allowlist and source inventory.
- Retain the old inventory code as an operator-facing local workspace check,
  but remove `SIG_CI_REPOS_DIR` from the dispatched MVP contract.
- Update `README.md`, `AGENTS.md`, and `tests/check.sh` for the new workflow.

Test the scanner and report code entirely from fixtures. Include cases for a
PR returned by the issues endpoint, pagination, rate-limit/error responses,
malformed JSON, hostile Markdown/instruction text, missing triage instances,
duplicate keys, and pipes/newlines in titles.

## Verification and draft iteration

Before touching the controller:

1. Run `./tests/check.sh`.
2. Run shell syntax and Python compilation checks.
3. Run `crucible check --manifest crucible.toml`.
4. Run `crucible plan compile-workflow --file workflow.star`.
5. Inspect the rendered parameter schema and graph.

Then continue through the existing draft, not registration:

1. Read `crux playbook-caps` before choosing ceilings.
2. Pull or inspect the draft's newest version and base the push on that version.
3. Push the complete pack with `crux draft-push --base-version ...`.
4. Run `crux draft-preview sig-ci-upstream-triage --json` and retain the schema
   digest.
5. Launch on Pirate with `crux draft-launch`, the schema digest, a small limit,
   and conservative cost/time ceilings.
6. Verify the graph with `crux graph`, then retrieve `REPORT.md` and supporting
   files with `crux run-files`/`crux run-file`.
7. Confirm no external write occurred and record the source commit, draft
   version, launch/run IDs, parameters, target, cost, and report verdict.

Start with `limit=2`. A useful acceptance run has one issue or PR per isolated
task, a deterministic final report, no secrets, no writes, bounded spend, and a
clear partial-result story if one item fails.

## Exit criteria for the hackathon increment

- A Pirate draft launch completes on live public GitHub evidence.
- The report contains at least two evidence-backed item assessments.
- Every recommendation traces to captured source evidence.
- Re-running the deterministic stages over the same fixtures is byte-stable.
- The run uses no secret and performs no external write.
- Source, tests, draft evidence, and the result are linked from RHAI-137505.
- The draft remains a draft until repeated useful runs justify registration or
  sharing.

## Deferred work

- Code-grounded checkout at an immutable SHA.
- Cross-repository correlation between vLLM, ci-infra, and vLLM-Omni.
- Authenticated GitHub API access for higher limits.
- Standing launches, schedules, webhooks, or automatic posting.
- Draft publication/registration and shared ownership policy.
