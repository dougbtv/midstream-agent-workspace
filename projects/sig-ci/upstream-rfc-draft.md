# RFC: Collaborative agentic workflows for vLLM CI

- **Status:** draft — under review at
  [sig-ci-agent-workspace#3](https://github.com/dougbtv/sig-ci-agent-workspace/pull/3)
- **Audience:** vLLM CI SIG
- **Repo:** <https://github.com/dougbtv/sig-ci-agent-workspace>
- **Note:** the canonical, evolving copy lives in the repository at
  `docs/proposals/agentic-ci-collaboration.md` (revisions land on
  [PR #3](https://github.com/dougbtv/sig-ci-agent-workspace/pull/3)); this
  file is a snapshot of the 2026-12-07 workspace draft and is not kept in
  sync.

## Summary

The CI SIG has asked for agentic help with three things: reviewing pull
requests, ranking the issue/PR backlog so the community fixes the right
things first, and correlating CI failures with community reports. This RFC
proposes a way for us to develop and use agent workflows for these together,
and shares a working first step: a read-only upstream triage playbook with
modular, pluggable ranking.

## What Crucible is (short)

Crucible is a way to run agent jobs. A **playbook** declares a versioned
workflow graph — deterministic command stages wrapped around isolated
model-judgment stages — and a controller dispatches it to controlled compute
with broker-managed credentials. Runs are bounded (cost, time, network
egress), reviewable, and reproducible. Agents reason over frozen evidence;
they never hold live credentials.

The controller is currently operated by Red Hat. The playbook format and
workflows live in the public repo above, are reviewable there, and are
designed to be portable.

## The playbook we have

[`sig-ci-agent-workspace`](https://github.com/dougbtv/sig-ci-agent-workspace)
contains `sig-ci-upstream-triage`, a read-only triage workflow for upstream
issues and PRs:

```text
scan -> triage[item] -> roundup -> rank -> validate
```

A deterministic scanner collects bounded public GitHub evidence (no
repository clone) into a frozen dossier. Each item gets an isolated triage
turn that classifies it and cites evidence. Deterministic stages assemble,
rank, and validate the report. The workflow performs no external writes —
nothing is posted, labeled, closed, or merged.

## Modular ranking

Prioritization is a set of small, independent ranking modules over the
frozen dossier, not a hardcoded score. Each module implements a common
adapter contract — per-item score, evidence citation, weight — and is
selected and weighted per launch via configuration, so modules can be added,
tuned, or removed without workflow changes. Reports record module identity,
version, weights, and per-item evidence, so any ranking is explainable and
reproducible.

The first module, **rank-by-maintainer**, scores items by the author's
contribution standing in the repository — commit count among the top
contributors, frozen into the dossier by the scanner. Items from
long-standing maintainers are likely high-signal, and the report says why
each item ranked where it did.

Planned modules: correlating CI failure signatures with issue reports (rank
up issues that match a failing CI signature), model-popularity weighting,
and accelerator weighting.

## Design principles

- **Model-agnostic.** The harness adapts to whatever model and credentials
  an operator brings; the workflow contract has no vendor lock-in.
- **Read-only first.** Collection is GET-only; judgment happens over frozen
  evidence; v1 performs no external writes. Earn trust before touching
  anything.
- **Deterministic where possible.** Collection, ranking, aggregation, and
  validation are command stages; only judgment is delegated to models, in
  isolated turns.
- **Reproducible.** Bounded inputs, recorded module versions and weights,
  stable reports — a rerun over the same evidence is byte-stable.
- **Collaborative by construction.** Ranking modules are small and
  independently reviewable — a natural unit for multi-company contribution.

## The ask

1. **Feedback on ranking signals.** What should rank up? Candidates in
   flight: maintainer-authored, CI-signature matches, model popularity,
   accelerator impact.
2. **A read-only credential path.** A GitHub App installation (or
   equivalent) with Issues / Pull requests / Checks read for the target
   repositories, so the playbook is not starved by anonymous rate limits.
3. **Module contributions.** Pick a ranking signal, implement the adapter,
   send a PR.
4. **A home.** Where should this live — a repository under `vllm-project`,
   or the current repo with SIG participation?

## Next steps

- Demo a live ranked triage report at the 2026-12-08 CI SIG meeting.
- Collect feedback on ranking signals and the credential path.
- Decide this RFC's durable home (this document is a draft).

## Open questions

- Token funding for agent turns — explicitly out of scope for v1, but it
  will come up.
- Which repositories to allowlist beyond `vllm-project/vllm`.
- How much machinery the reviewer-harness ask (the SIG's other request)
  shares with the triage playbook.
