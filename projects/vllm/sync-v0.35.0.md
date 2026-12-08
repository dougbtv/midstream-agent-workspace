# vLLM v0.35.0 Midstream Sync

Working map for the upstream v0.35.0 → midstream sync. Tracked in
[RHAI-150293](https://redhat.atlassian.net/browse/RHAI-150293) (assigned
dosmith, In Progress).

Procedure: `skills/vllm-midstream-sync` (merge strategies, `.github/`
handling, FlashInfer alignment) and `skills/midstream-build-from-upstream`
(build dispatch, runners, smoke tests). This note records the v0.35.0-specific
facts and decisions on top of that procedure.

## Verified upstream state (2026-12-08)

- Tag `v0.35.0` published 2026-12-08 11:07 UTC → `4cc0dd4cb95e7cbe783e2532778520cfda95b914`
  on `releases/v0.35.0`. 1709 commits, 571 contributors.
- **Amazon Ergo is NOT in v0.35.0.** `vllm/models/ergo/` exists at nightly
  `8e2ee5000d` but 404s at the tag — the release branch diverged from main
  before PR #71117 (2026-12-04) merged. Ergo stays on the `doug/ergo-0day`
  carry line (RHAI-148814) until the next release.
- Nightly `8e2ee5000d` vs tag: **diverged** (tag 23 ahead / 380 behind).
  `doug/ergo-0day` is built on the nightly, so it is *not* a subset of
  v0.35.0 — never use it as the `sync-v0.35.0` base. Reusable from it: the
  100-conflict carry reconciliation and the FlashInfer 0.7.6.post1 re-pin.
- Midstream baseline: `nm-vllm-ent` `origin/sync-v0.34.0` = `5ab4b41c89`
  (v0.33 baseline + upstream v0.34.0 + 27 midstream carries). No
  `sync-v0.35.0` branch exists yet in nm-vllm-ent or nm-cicd.

## v0.35.0 deltas that hit the midstream build

| Delta | Impact |
|---|---|
| Python 3.12 → **3.14** default | Build pipeline currently dispatches `python=3.12`. Either move to 3.14 or pin 3.12 deliberately; verify against the UBI Dockerfile base. |
| CUDA 13.0 → **13.2.1** | Wheel runner labels are CUDA-version-specific (`k8s-a100-build-13-0`). Verify a 13.2-compatible runner exists before dispatch; CUDA/runtime mismatch crashes at import. |
| FlashInfer **0.7.6.post1** | Matches the re-pin validated during the Ergo 0-day. Preserve the `flashinfer-jit-cache` carry + CUDA-specific index; prove uv resolution before dispatch. |
| Removals: Mamba1, DBRX, TeleChat2/3, TeleFLM, OpenPangu-VL, `lm-format-enforcer` backend, TorchAO (deprecated) | Check for interactions with midstream carries; expect modify/delete conflicts in those areas. |
| PyNvVideoCodec ≥ 2.2.4 (CVE fixes) | We already remove it; carry should hold trivially. |

## Current state (2026-12-08)

- **nm-vllm-ent `sync-v0.35.0`** pushed, head `a3ce0bc4ff`: merge `52589788a5`
  (v0.34 line + upstream v0.35.0) + CPATH fix `57d1065d2` cherry-picked from
  the Ergo branch. 16 conflicts resolved (14× `.github/` removed, 2× upstream
  deletions: qwen2.py, check_torch_cuda.py).
- **nm-cicd `sync-v0.35.0`** pushed at `c22deb8f`: cut from
  `origin/sync-v0.34.0`, `flashinfer-jit-cache` pin aligned to 0.7.6.post1.
- **Build V1**: run `48077574827`, dispatched 14:06 UTC (CUDA, python 3.12,
  wheel `k8s-a100-ubi98-130-build`, image `k8s-a100-dind`) — **failed in 56s**:
  the cuda.txt carry fix was edited but never staged before the merge commit,
  so the branch shipped `torchaudio==2.11.1` (not on the cu130 index).
- **Fix + protection event**: fixup `213288a95c`; `sync-v0.35.0` got
  branch-protected (PRs + required pre-commit) ~20 min after creation, so the
  fix goes through [PR #884](https://github.com/neuralmagic/nm-vllm-ent/pull/884)
  (`doug/v0.35.0-carry-fix`, head `a395083bcc` with the fork's minimal
  `.github/` so checks run). verify ✅, dispatch-build ✅ (PR-head build run
  `48080464610` in flight), pre-commit ❌ on **pre-existing upstream v0.35.0
  lint debt** (`--all-files`, ~9 ruff/mypy errors in upstream code). Needs
  admin-merge or a lint-fix follow-up. **Dispatch V2 after merge.**
- Decisions recorded on RHAI-150293: Python 3.12 + CUDA 13.0 (Ergo-validated
  combo); torchaudio/torchvision held at 2.11.0/0.29.0 (cu130 index
  availability); Ergo backport tracked separately in RHAI-150300.

## Plan (mirrors RHAI-150293)

1. Branch `sync-v0.35.0` in nm-vllm-ent from `origin/sync-v0.34.0` (`5ab4b41c89`).
2. Merge upstream `releases/v0.35.0` (`4cc0dd4c`); resolve `.github/`
   modify/delete conflicts by removing `.github/`.
3. Reconcile the midstream carry set (validated during Ergo 0-day):
   PyNvVideoCodec / tokenspeed-mla / amd-quark removals, hydra-core pin,
   cgraph cupy extras, UBI Dockerfile + tiktoken predownload.
4. FlashInfer alignment: 0.7.6.post1 pins, JIT-cache carry, CUDA-specific
   index; `uv pip install --dry-run` proof before dispatch.
5. Decide Python 3.14 vs pinned 3.12 and the CUDA 13.2 runner; create
   matching `sync-v0.35.0` in nm-cicd from `origin/main`.
6. Dispatch `build-whl-image.yml`, monitor, extract image tags.
7. Smoke validation: `ci-check` model set (`/health`, completions, chat) —
   the RHAI-148101 evidence pattern.
8. Record build/image/smoke evidence on RHAI-150293; close out.

## History

- v0.34.0 sync: RHAI-148101 (Review) — wheel run 44125752574, image
  cuda-44229806733, smoke 6/6 green on `ci-check`.
- Ergo 0-day: RHAI-148814 — `doug/ergo-0day` line, image cuda-47946269621,
  tagged `quay.io/vllm/rhaiis-early-access:amazon-ergo`.
- Earlier: INFERENG-11588 (v0.32.0), INFERENG-11935 (v0.33.0), INFERENG-11309
  (v0.31.0), INFERENG-10926 (v0.30.0).

## Lessons for the sync procedure (candidates for `vllm-midstream-sync`)

- **Verify what's actually in the release branch before planning.** A model
  merged to main days before a tag can still miss the release if the branch
  was cut earlier. Check with `gh api repos/vllm-project/vllm/contents/<path>?ref=<tag>`.
- **Never base `sync-v<version>` on a nightly-merged branch.** Release
  branches cut from main weeks before tagging; a branch built on a recent
  nightly carries hundreds of commits that are not in the release and misses
  the release-branch stabilization commits. Reuse the *conflict-resolution
  knowledge*, not the commits.
