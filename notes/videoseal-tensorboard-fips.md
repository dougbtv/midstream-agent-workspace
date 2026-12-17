# VideoSeal → TensorBoard FIPS dependency chain — status report

Date: 2026-12-17
Author: Rand (for Doug)
Scope: vLLM-Omni image FIPS compliance (3.6 GA carried forward into 3.7-fast2)

## TL;DR

vLLM-Omni's image/video watermarking requires `videoseal`, whose published
wheel declares `tensorboard` as a **hard, default dependency**. TensorBoard
drags in `tensorboard-data-server`, which ships a pre-built binary that fails
the DfFIPS scan. The chain is training-only baggage — vLLM-Omni's runtime
uses only videoseal's inference/config surface. Every remediation path has
been explored; the durable fix is an upstream packaging change in
facebookresearch/videoseal that moves training deps (TensorBoard and friends)
behind an extra. That upstream PR does not exist yet and is genuinely small.
It is already tracked as RHAI-147975 (Critical, New, unstarted). Meanwhile the
3.6 GA shipped under a PM-approved, OCP-pending FIPS exception, and the
3.7-fast2 line (release Jan 12) still pins `videoseal==1.0.1` and will carry
the same chain unless the fix lands.

## The dependency chain (verified 2026-12-17)

```
vllm-omni[watermarking]        # containers lock: vllm-omni[watermarking]==0.30.0+rhaiv.4
  └─ videoseal==1.0.1          # pinned; PyPI 1.0/1.0.1 are the only versions
       └─ tensorboard==2.20.0  # REQUIRED default dep in videoseal's pyproject
            └─ tensorboard-data-server==0.7.2   # pre-built binary → DfFIPS FAIL
```

Verified evidence:

- `containers/context/vllm-omni/pyproject.toml` requests
  `vllm-omni[watermarking]==0.30.0+rhaiv.4`
  (branch `doug/INFERENG-11734-omni-production-rc`, latest relock INFERENG-12102).
- `containers/context/vllm-omni/requirements.txt` lock pins
  `videoseal==1.0.1`, `tensorboard==2.20.0` (via videoseal),
  `tensorboard-data-server==0.7.2` (via tensorboard) — all with hashes,
  both arches.
- videoseal 1.0.1 wheel METADATA (PyPI) lists `tensorboard` under
  `Requires-Dist` with no extra. Root cause is upstream packaging, not the
  Omni pin.
- The 0.34 line (`origin/main` of nm-vllm-omni-ent) pins `videoseal==1.0.1`
  in the `watermarking` extra — 3.7-fast2 inherits the same chain.

## Why TensorBoard is dead weight at runtime

vLLM-Omni imports exactly two things from videoseal:

- `videoseal.models.videoseal.Videoseal`
- `videoseal.utils.cfg.VideosealConfig`

(`vllm_omni/watermarking/video_seal.py`; videoseal itself is a guarded
`try: import` behind `PlaceholderModule`.)

In the videoseal source, `tensorboard` is used only by:

- `train.py` → `videoseal/utils/tensorboard.py` (CustomTensorboardWriter)
- `wmforger/` training tooling (separate top-level dir)

No inference path touches it. The FIPS-flagged binary ships in the image
purely as a transitive build artifact.

## Ticket map (post-INFERENG→RHAI re-keying, keys verified live)

| Old key | New key | What | Status |
|---|---|---|---|
| INFERENG-11931 | [RHAI-147914](https://redhat.atlassian.net/browse/RHAI-147914) | Assess and remediate TensorBoard FIPS chain in vLLM-Omni 3.6 GA image | **In Progress**, Doug |
| INFERENG-11994 | [RHAI-147975](https://redhat.atlassian.net/browse/RHAI-147975) | Upstream VideoSeal: split inference deps from TensorBoard training extras | **New**, Critical, Doug — the upstream PR vehicle |
| RHOAIENG-103053 | [RHAI-135841](https://redhat.atlassian.net/browse/RHAI-135841) | [FIPS exception] videoseal transitively pulls non-compliant tensorboard (TP, 3.6 GA) | **New**, Jay Koehler — PM approved, OCP exception pending |
| — | [OCPEXCEPT-84](https://redhat.atlassian.net/browse/OCPEXCEPT-84) | OCP-level FIPS exception for vLLM-Omni watermarking TP | **New** (not yet approved) |
| — | [RHAI-20289](https://redhat.atlassian.net/browse/RHAI-20289) | Org Pulse videoseal package update request (forked metadata rebuild) | **Closed — dead end** |
| — | [RHAI-149687](https://redhat.atlassian.net/browse/RHAI-149687) | [Carry] Restore image & video watermarking (VideoSeal) upstream | New, Alex Brooks |
| — | [AIPCC-32835](https://redhat.atlassian.net/browse/AIPCC-32835) | Original videoseal onboarding (1.0.1 in prod index) | done |

Also relevant: RHAI-59889 successor release epic (3.6-fast2 → renamed
3.7-fast2) carries 147914; decision 2026-11-30 explicitly punted VideoSeal
FIPS remediation off the initial 0.34 tag.

## What has been tried — and where each path died

1. **Remove the watermarking extra** — rejected. Doug confirmed image/video
   watermarking is release-required for 3.6 (RHAI-147914 comment 19359425).
   Not a workaround; deleting only `tensorboard-data-server` would leave the
   declared graph inconsistent.

2. **Containers lock exclusion** ([MR !1637](https://gitlab.com/redhat/rhel-ai/rhaiis/containers/-/merge_requests/1637),
   Draft) — uv's `--require-hashes` re-read videoseal's published metadata and
   failed on the un-hashed tensorboard edge. A `--no-deps` wrapper was
   prototyped (installs the hash-pinned lock without re-resolving metadata)
   but Tarun ruled it a pipeline-level behavior change, out of scope. MR is
   back to manifest+lock delta only and **must not be merged**; it stands as
   experimental evidence that downstream exclusion cannot work without
   installer suppression.

3. **Newer base image / re-resolve** — tested against cuda13.0-torch2.13
   (1793762992): regenerated lock (vllm-omni `0.30.0+rhaiv.3`) still contained
   the full tensorboard chain. A base bump does not fix it.

4. **AIPCC package rebuild via Org Pulse** (RHAI-20289) — **dead end.** The
   onboarding automation (a) stopped on an automated security-audit flag,
   then (b) reported videoseal already exists in the production index and
   closed without rebuilding. The existing wheel (`videoseal-1.0.1-3`, built
   from the git mirror of github.com/facebookresearch/videoseal) cannot be
   metadata-patched through the normal request form as filed. The
   package-request form itself also had a TLS mismatch from the engineering
   host (dashboard.aipcc.redhat.com) at the time.

5. **FIPS exception** (RHAI-135841 → OCPEXCEPT-84) — Jeff DeMoss (PM)
   approved for 3.6 GA with the condition "address by feature GA"; Jay
   Koehler requires the formal OCP exception, which Yuchen filed as
   OCPEXCEPT-84 — still **New**, not approved. Docs must state the TP is
   unsupported in FIPS-enabled environments for 3.6.

## The upstream PR — Doug's "just make it go away" idea, assessed

**Verdict: yes, this is viable, small, and unclaimed.** Nothing upstream
(currently-open PRs/issues as of 2026-12-17) proposes the dependency split.
PR #88 (drop build pins / unused dep) and #85 (lazy cv2/decord imports) are
related in spirit but don't touch `tensorboard`.

Upstream state (github.com/facebookresearch/videoseal, last merge
2026-11-10):

- Packaging is flit_core with a static `dependencies` list in
  `pyproject.toml`. `tensorboard` sits there as a default dep.
- The minimal change: move `tensorboard` into
  `[project.optional-dependencies]` under a `train` extra. No code change is
  strictly required for the inference path — `videoseal/utils/tensorboard.py`
  is only imported by `train.py` and `wmforger`. A well-reviewed PR would
  also guard/move that import and possibly do the same for other
  training-only deps (`calflops`, `lpips`, `pytorch_msssim`,
  `pycocotools` — each shrinks the runtime closure further, but tensorboard
  is the only DfFIPS blocker; keep the PR minimal and defensible).
- vLLM-Omni then consumes `videoseal[train]` never; `>=1.0,<2.0` resolves
  tensorboard-free once a release carries it (or a forked AIPCC build does).

This is exactly the scope already written into RHAI-147975, including
acceptance criteria: upstream issue/PR with rationale, released package
exposing an inference path without tensorboard/tensorboard-data-server,
Omni embed/detect validation, and a normally-regenerated downstream lock.

**Risks / caveats:**

- **Upstream merge latency is the real unknown.** The repo is alive but
  external PRs sit open for months (#71/#70 since May, #77 since June,
  #85 since Sept); merged recent PRs are mostly Meta-internal branches.
  Plan for slow review, not fast.
- **A merged PR ≠ a PyPI release.** PyPI still only has 1.0/1.0.1. Even
  after merge, the fix reaches RHAIIS only via a new videoseal release
  (1.0.2 or main snapshot) rebuilt through fondue/AIPCC into the CUDA
  channel — and RHAI-20289 showed the rebuild request path is currently
  broken. The AIPCC index already carries `videoseal-1.0.1-3` built from the
  git mirror, so a version-bump rebuild is the concrete ask once upstream
  lands.
- **Timing vs 3.7-fast2:** release is Jan 12; the 0.34 line pinned
  `videoseal==1.0.1`. Unless the upstream fix + channel rebuild happens
  inside ~3 weeks, 3.7 ships with the same chain and needs its own
  disposition (exception extension or remediation deferral). The 2026-11-30
  decision already punted it off the initial tag.

## Recommended sequence

1. Open the upstream issue + PR against facebookresearch/videoseal
   (RHAI-147975): move `tensorboard` to a `train` extra; note the FIPS/
   runtime-installation rationale (affects anyone using videoseal for
   inference — ONNX export, on-device, and server-side consumers all care).
   PR #85/#93 reviewers are a warm audience for packaging cleanups.
2. In parallel, re-open the AIPCC rebuild route with a concrete version
   target (post-merge videoseal tag/snapshot) — get clarity from the
   package-index owners on how a metadata-changing rebuild of an existing
   package is requested, since the Org Pulse form route failed.
3. Chase OCPEXCEPT-84 to approval so 3.6 GA documentation and the 3.7
   fallback are formally covered.
4. Once the tensorboard-free wheel is in the CUDA channel: bump/relax the
   Omni pin if needed, regenerate the containers lock normally (no
   `--no-deps`), run watermark embed/detect validation, re-run DfFIPS on the
   candidate image, and close RHAI-147914 with evidence.
5. Keep MR !1637 Draft as evidence; do not merge.

## Provenance

- Jira: RHAI-147914 (and its 16-comment history), RHAI-147975, RHAI-135841 +
  comments, OCPEXCEPT-84, RHAI-20289, RHAI-149687 — all verified live via
  acli/REST on 2026-12-17. Old INFERENG keys redirect but the RHAI keys above
  are the live ones.
- Workspace notes: `projects/vllm-omni/3.6-ga.md` (Nov 12/13/25 sections),
  `projects/vllm-omni/3.7-fast2.md` (Nov 30 decisions, decision log).
- Code/lock evidence: `repos/aipcc/containers` (branch
  `doug/INFERENG-11734-omni-production-rc`),
  `repos/vllm-omni/nm-vllm-omni-ent` (pyproject + video_seal.py),
  videoseal 1.0.1 wheel METADATA from PyPI, upstream
  facebookresearch/videoseal clone at f12875a (2026-11-10).
