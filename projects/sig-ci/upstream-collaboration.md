# SIG CI — upstream Crucible collaboration (vLLM CI SIG)

Status: **active — upstream proposal and playbook tuning started 2026-12-07.**

This is the common touchpoint for the upstream-facing Crucible / SIG CI work:
the strategic thread (proposing an agentic-CI collaboration to the vLLM CI
SIG), the tactical thread (tuning the `sig-ci-upstream-triage` playbook to do
a real triage), and the gaps we know about (public visibility, report
publishing, durable credentials).

The playbook's implementation detail stays in [README.md](./README.md); this
note owns the collaboration strategy, the modular-ranking design, and the
tracking picture.

## Objective

Turn the internal Crucible triage work into an upstream collaboration:

1. Propose a way for the vLLM CI SIG to develop and use agent workflows
   together — broad framing, not a single tool pitch.
2. Share what we already built: the public
   [`dougbtv/sig-ci-agent-workspace`](https://github.com/dougbtv/sig-ci-agent-workspace)
   repository and the `sig-ci-upstream-triage` playbook MVP.
3. Improve the playbook enough to "do a real triage" before presenting, with
   a modular prioritization layer as the headline design idea.

## Upstream context (the ask)

From [RHAI-148032](https://redhat.atlassian.net/browse/RHAI-148032) (SIG
request from Kevin Luu, vLLM CI lead, 2026-11-10 CI SIG meeting):

- **Agentic reviewer harness** — model-agnostic ("Claude Code, Codex, or
  whatever"), runnable on whatever model/credentials an operator brings.
- **Issue and PR triage/ranking** — relayed from Robert Shaw: upstream has a
  large backlog that needs importance ranking so the community fixes the
  right things first. Kevin's example signals: popular models that cannot
  start a server outrank regressions on the same model; important
  accelerators (Blackwell, MI355) weighted higher.
- **Correlating CI failures with community reports** — Doug's suggestion,
  which Kevin liked: match CI failures against GitHub issues to surface
  correlates and likely causes.
- **Proposal format:** CI SIG Slack channel or a GitHub RFC. Willie and Doug
  socialize internally first, then bring a plan.
- **Constraints:** provider/credential-neutral design; token funding is a
  later problem, not ours to solve in v1; start from tooling we already run
  internally (autofix, review automation, nm-cicd skills) rather than a new
  stack; do not re-litigate Buildkite-vs-GHA (tracked separately).

Upstream CI SIG meeting: **2026-12-08** — the near-term deadline for having
something demonstrable and a proposal sketch.

## Jira tracking

Epic: [RHAI-148032](https://redhat.atlassian.net/browse/RHAI-148032) —
*Contribute agentic CI workflows to upstream vLLM (SIG request from Kevin
Luu)* — Critical, In Progress, whardy.

| Key | Summary | Status | Assignee |
|-----|---------|--------|----------|
| [RHAI-148058](https://redhat.atlassian.net/browse/RHAI-148058) | Spike on upstream agentic infra | In Progress | whardy |
| [RHAI-137505](https://redhat.atlassian.net/browse/RHAI-137505) | Hackathon: Crucible playbook for upstream issue/PR triage | Closed 2026-12-07 | dosmith |
| [RHAI-137499](https://redhat.atlassian.net/browse/RHAI-137499) | Shared Crucible workspace for upstream CI agentic ops | In Progress | dosmith |
| [RHAI-149691](https://redhat.atlassian.net/browse/RHAI-149691) | Modular triage ranking v1 — rank-by-maintainer | Open (Major) | dosmith |
| [RHAI-149692](https://redhat.atlassian.net/browse/RHAI-149692) | Upstream CI SIG proposal (Slack post or GitHub RFC) | Open | dosmith |
| [RHAI-149693](https://redhat.atlassian.net/browse/RHAI-149693) | Publish triage report outputs at a shareable URL | Open | dosmith |

Related: [RHAI-137492](https://redhat.atlassian.net/browse/RHAI-137492)
(unblock GitHub App secret binding — the durable credential path) is New and
unassigned.

### Tracking gaps (filled 2026-12-07)

All three former gaps now have stories under the epic:

1. **Modular triage ranking** — [RHAI-149691](https://redhat.atlassian.net/browse/RHAI-149691)
   (Major); agent handoff at
   `notes/handoffs/2026-12-07-modular-triage-ranking.md`.
2. **Upstream proposal deliverable** —
   [RHAI-149692](https://redhat.atlassian.net/browse/RHAI-149692); target
   posted by 2026-12-11. The proposal is open for review as
   [PR #3](https://github.com/dougbtv/sig-ci-agent-workspace/pull/3),
   adding `docs/proposals/agentic-ci-collaboration.md` to the workspace
   repository.
3. **Publishing triage outputs** —
   [RHAI-149693](https://redhat.atlassian.net/browse/RHAI-149693).

## Verified starting point

- Run `useful-duck` (draft v9, `limit=1`) completed end-to-end on Pirate:
  collected public issue `vllm-project/vllm#67290`, ran isolated triage,
  produced a validated report. GET-only GitHub access, frozen dossier, no
  credentials in agent sandboxes, no external writes.
- Reader credential is currently a time-limited personal PAT
  (`github-public-reader-pat`, broker-only env projection). It will expire;
  the durable path is the GitHub App install/bind (RHAI-137492) — the App is
  not yet installed for `vllm-project`.
- MVP PR #1 is **merged** (merge commit `edac609b`, 2026-12-07): the
  ranking stage and `rank-by-maintainer` v1 are on `main`, 18 fixture tests
  green, controller draft v12 compiles clean. A bounded live run
  (`limit=2`, `rank-by-maintainer=1.0`) was in flight the evening of
  2026-12-07 (scan collected `vllm-project/vllm#49261` and `#72538`);
  verification lands on RHAI-149691.

## Modular triage ranking (the design idea to pitch)

Make prioritization a **set of small, independent ranking modules** over the
frozen scan dossier, not a hardcoded scoring function. Each module:

- implements a common adapter interface (deterministic input: dossier items;
  deterministic output: per-item score + evidence citation + weight);
- can be added, tuned, weighted, or removed per launch without touching the
  scan/triage/roundup graph;
- records its identity, version, and weights in the report so a ranked result
  is explainable and reproducible.

### Module: rank-by-maintainer (v1, concrete)

Issues/PRs authored by repository maintainers are likely high-value. Score
items by the author's contribution standing in the repository — commit count
from the public contributors endpoint (bounded GET, fits the existing
scanner trust boundary), or a similar public metric. Authors with high
contribution counts get ranked up.

### Module: CI-signature correlation (future)

If a reported failure's signature correlates with a known CI failure, it is
likely a real regression worth addressing soon. This needs CI-failure
signatures as an input source; define it as a module so it can land later
without redesign. Matches Kevin's interest in correlating CI failures with
community reports.

### Future module sketches

- Model-popularity weighting (Kevin's "popular model can't start a server"
  example).
- Accelerator weighting (Blackwell, MI355).

## Gaps and open questions

- **Public visibility:** Crucible jobs are not publicly visible. Short-term
  substitute: publish the report output somewhere shareable (location TBD —
  GitHub repo path, gist, or page under the workspace repo). Long-term this
  is an upstream Crucible feature ask, not ours to solve for the meeting.
- **Durable credentials:** the PAT expires; GitHub App install/bind for
  `vllm-project` (RHAI-137492) is the durable reader path.
- **Proposal format:** resolved to a GitHub-RFC pattern — the proposal is
  [PR #3](https://github.com/dougbtv/sig-ci-agent-workspace/pull/3),
  adding a lightweight `docs/proposals/` process (inspired by the
  k8snetworkplumbingwg/whereabouts `doc/proposals` convention) to the
  workspace repository. Whether the long-term home is that repo or one
  under `vllm-project` stays an explicit ask inside the proposal; the
  workspace draft at [`upstream-rfc-draft.md`](./upstream-rfc-draft.md) is
  now a mirror pointing at the PR.
- **RHAI-137505 disposition (resolved):** closed 2026-12-07 on its verified
  milestone (`useful-duck` end-to-end run); the playbook-tuning work moved
  to [RHAI-149691](https://redhat.atlassian.net/browse/RHAI-149691).
- **Recurring schedule:** deferred; standing launches are explicitly out of
  scope until repeated useful runs justify them.

## Near-term plan (have a thing by the meeting)

1. ~~Merge `sig-ci-agent-workspace` PR #1~~ — done 2026-12-07 (merge commit
   `edac609b`).
2. ~~Implement `rank-by-maintainer`~~ — done 2026-12-07 (deterministic rank
   stage between roundup and validate; `ranking` launch parameter;
   RANKING.json + REPORT.md records; 18 fixture tests; controller draft
   v12).
3. Live launch with `limit >= 2` on `vllm-project/vllm` producing a ranked,
   evidence-cited report — in flight 2026-12-07 evening; verification lands
   on RHAI-149691.
4. Publish/link the report somewhere visible for the meeting.
5. Short pitch at the SIG: what we built (repo + playbook), the modular
   ranking concept, the collaboration ask (GitHub App install or equivalent
   reader credential, feedback on ranking signals, RFC format preference).

## Decision log

| Date | Decision | Context |
|------|----------|---------|
| 2026-12-07 | Prioritization is modular adapters over the frozen dossier, not hardcoded scoring | Doug's design; each module independently addable/tunable/removable; first module rank-by-maintainer. |
| 2026-12-07 | Keep this note as the upstream-collaboration touchpoint; README.md keeps playbook implementation detail | Split requested when starting the note. |
