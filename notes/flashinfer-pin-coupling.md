# FlashInfer JIT-cache pin coupling (the Ergo 0-day lesson)

Proven on the Amazon Ergo 0-day (RHAI-148814, Dec 7-8 2026), confirmed by
image inspection Dec 15 after Daniele Trifirò spotted the installed
`flashinfer-jit-cache-sm100a` package and asked why runtime JIT needed
`cublasLt.h`. This note is the receipts; the procedures that act on it are
`skills/vllm-midstream-sync` and `skills/vllm-midstream-zero-day`.

## The rule

**The image's `flashinfer-jit-cache` version must equal the image's
`flashinfer-python` version.** Two repos pin them independently and nothing
enforces the match.

## Why two pin sites exist

| Package | Pin site | Path into the image |
|---|---|---|
| `flashinfer-python` | nm-vllm-ent `requirements/cuda.txt` | wheel dependency metadata -> payload `uv pip install <wheel>` |
| `flashinfer-cubin` | nm-vllm-ent `requirements/cuda.txt` (wheel-build env) + nm-cicd vendored file | payload `-r cuda.txt` |
| `flashinfer-jit-cache` (+ arch providers) | **nm-cicd `neuralmagic/requirements/cuda.txt`** (vendored) | payload `-r cuda.txt` |

History: the wheel used to depend on `flashinfer-jit-cache` until nm-vllm-ent
commit [`a119e8c1`](https://github.com/neuralmagic/nm-vllm-ent/commit/a119e8c1aa1587c3f73466de25724421de247b51)
(Oct 14 2026, "setup.py: exclude flashinfer-jit-cache from wheel
dependencies", Deepak Kumar / cherry-pick of Tarun's 780bb20e74) — including
it in wheel metadata broke any install without the flashinfer.ai extra index
(nm-cicd run 38626301089, the cgraph extras smoke test). The exclusion was
correct; nm-cicd then vendored a cache pin in
`neuralmagic/requirements/cuda.txt` "to ship prebuilt kernels", with its own
comment referencing a119e8c1. From that day the two pins could drift.

The vendored pin is re-aligned per nm-cicd "Sync vX.0" merge (e.g.
[`26f1c7f3`](https://github.com/neuralmagic/nm-cicd/commit/26f1c7f3041db5affffaa0d1832293fa4595757b),
Dec 11 2026, moved to GitHub-release URL pins at 0.7.2.post1 "aligned with
nm-vllm-ent v0.33.0"). That alignment is manual and release-line-based —
nightly merges and 0-day branches fall outside it by definition.

## What a mismatch does (the Ergo evidence)

Tagged image `quay.io/vllm/rhaiis-early-access:amazon-ergo`
(`sha256:fafa0f4c...`, build nm-cicd 47946269621, source `doug/ergo-0day`
@ `57d1065d2`) shipped:

```
flashinfer-python        0.7.6.post1   (wheel dep, from nm-vllm-ent requirements)
flashinfer-jit-cache     0.7.3+cu130   (vendored nm-cicd pin)
flashinfer-jit-cache-sm100a / sm103a / sm120f / sm80 / sm89 / sm90a  0.7.3+cu130
```

The build log shows the vendored pin winning the image payload resolution:
`Adding direct dependency: flashinfer-jit-cache>=0.7.3, <0.7.3+` selected
`0.7.3+cu130` while the wheel-build environment (same run) correctly resolved
`0.7.6.post1+cu130` from nm-vllm-ent's pin — two resolvers, two sources.

At serve time flashinfer's strict version check discarded the entire cache:

```
Ignoring incompatible flashinfer-jit-cache package (kernels will be
JIT-compiled instead): flashinfer-jit-cache version (0.7.3+cu130) does not
match flashinfer version (0.7.6.post1).
```

...and compiled every needed module from source at runtime
(`fp4_quantization_100`, `fused_moe_trtllm_sm100`, `trtllm_mnnvl_comm` +
autotuning: ~30 minutes on 8x B200), which requires nvcc plus
`cublasLt.h` / `curand_kernel.h` — headers the runtime image did not expose.
That was the `cublasLt.h: No such file or directory` crash; the durable fix
is Dockerfile.ubi's `CPATH` export of the venv `nvidia/cu13` headers
(nm-vllm-ent `57d1065d2`).

The 0.7.6.post1+cu130 `flashinfer-jit-cache-sm100a` wheel was verified to
contain prebuilt `.so` modules for exactly those three modules — with a
matched pin, the first-use JIT + autotune cold start mostly disappears.

## Verification commands

```bash
# Before an image build: both pins must show the same version.
grep -i flashinfer <nm-cicd>/neuralmagic/requirements/cuda.txt
grep -E "^flashinfer-python" <nm-vllm-ent>/requirements/cuda.txt

# After an image build: the installed pair.
podman run --rm --entrypoint /opt/vllm/bin/pip <image> list \\
  | grep -E "flashinfer-python |flashinfer-jit-cache "

# At serve time: the discard is visible in startup logs.
grep "Ignoring incompatible" <serve logs>
```

## Upstream sharp edges worth knowing (not bugs per se)

1. `flashinfer-python` does not depend on a matching `flashinfer-jit-cache`,
   so pip/uv can install mismatched pairs without complaint.
2. The version check discards the whole cache on mismatch with a single INFO
   line, then the JIT fallback hard-crashes on missing headers instead of
   reporting the version mismatch — the a119e8c1 commit message's "flashinfer
   falls back to fetching the jit cache at runtime" overstates the fallback;
   it compiles, it does not fetch.
3. The runtime JIT path is by design reachable for brand-new ops and any
   cache miss, so runtime images serving bleeding-edge models should carry
   the compiler headers regardless of pin hygiene (the CPATH fix).
