# Ergo 0-day — manual B200 smoke on the pirate cluster

Pivot path while the GitHub-hosted OCP validation waits for an `os-b200-util`
runner pickup. Same smoke, driven by hand on the **pirate** cluster (RDU4
bare-metal OpenShift — the one with the B200 workers; see
`notes/rdu4-pirate-cluster-access.md`). The validation fleet's b200 stages run
on pirate2, so this is a genuinely separate lane — no conflict with the queued
run 47907051653.

## What we're validating

- Image: `quay.io/vllm/automation-vllm:cuda-47893728125` (build run 47893728125,
  nm-vllm-ent `doug/ergo-0day` @ `53b066d28a`, RHAI-148814)
- Recipe (mirrors `model-validation-configs/doug/ergo-0day` server.yml):
  TP8, EP8, `--moe-backend deep_gemm_mega_moe`, `--attention-backend FLASHINFER`,
  selective FP8 KV (`--kv-cache-dtype fp8
  --kv-cache-dtype-skip-layers sliding_window`),
  `--enable-batch-sharded-sampling`, ergo parsers,
  `--max-model-len 8192` (smoke cap). No speculator on the first pass.

## Preconditions (host shell — gateway shell is blocked)

Gateway-mediated `oc` fails with the documented "Secret egress proxy" error;
run all of this from the native host shell.

1. `/etc/hosts` has the RDU4 mappings (10.14.217.8 per the 2026-12-03
   correction; see `memory/2026-12-03.md`).
2. Kubeconfig: `~/.kube/nm-alchemy-local/pirate.config` (CA pointer to
   `~/.config/oc/pirate/api-ca.crt` was added 2026-12-07).
3. Token may be stale (login was 2026-12-03). If `oc whoami` 401s, re-login
   with the headless procedure from `notes/rdu4-pirate-cluster-access.md`:
   `oc login --web --auto-open-browser=false --callback-port=18080 ...`
4. Target worker: `b200-02` or `dgx-b200-1` (8x B200 each). Verify with
   `oc get nodes -l nvidia.com/gpu.product=NVIDIA-B200`.
5. Weights: `Amazon-FMR/Ergo` is HF-gated — have the HF token available to
   create a secret. ~626 GB MXFP4; prefer node-local NVMe (emptyDir on the
   B200 worker) — the 0-day skill's NFS+rootless gotchas do not apply to a
   plain privileged-ish pod, but local disk is still the fast path.

## Deployment

```bash
export KUBECONFIG=~/.kube/nm-alchemy-local/pirate.config
oc whoami
oc get nodes -l nvidia.com/gpu.product=NVIDIA-B200

# pick/create a namespace you have rights in
oc project <ns> || oc new-project <ns>

# HF token (paste when prompted; never commit this)
oc create secret generic ergo-hf-token --from-literal=HF_TOKEN

oc apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: ergo-smoke
  labels: { app: ergo-smoke }
spec:
  restartPolicy: Never
  nodeSelector:
    nvidia.com/gpu.product: NVIDIA-B200
  containers:
  - name: download
    image: quay.io/vllm/automation-vllm:cuda-47893728125
    command: ["/bin/bash","-c"]
    args: ["hf download Amazon-FMR/Ergo --max-workers 8"]
    envFrom: [{ secretRef: { name: ergo-hf-token } }]
    volumeMounts: [{ name: model, mountPath: /mnt/model }]
  - name: serve
    image: quay.io/vllm/automation-vllm:cuda-47893728125
    command: ["/bin/bash","-c"]
    args:
    - >
      vllm serve /mnt/model --served-model-name ergo
      --tensor-parallel-size 8 --enable-expert-parallel
      --moe-backend deep_gemm_mega_moe
      --attention-backend FLASHINFER
      --kv-cache-dtype fp8 --kv-cache-dtype-skip-layers sliding_window
      --enable-batch-sharded-sampling
      --reasoning-parser ergo --tool-call-parser ergo --enable-auto-tool-choice
      --max-model-len 8192
    resources:
      limits: { nvidia.com/gpu: 8 }
    readinessProbe:
      httpGet: { path: /health, port: 8000 }
      initialDelaySeconds: 60
      periodSeconds: 15
      failureThreshold: 40
    volumeMounts: [{ name: model, mountPath: /mnt/model }]
  volumes:
  - name: model
    emptyDir: {}
EOF

oc apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata: { name: ergo-smoke }
spec:
  selector: { app: ergo-smoke }
  ports: [{ port: 8000, targetPort: 8000 }]
EOF
```

Notes:

- `hf download` writes to `~/.cache/huggingface` by default; for the smoke pod
  set `HF_HOME=/mnt/model` in both containers so the download and the serve
  share the volume (the validation machinery uses `/mnt/model` the same way).
- Watch the download: `oc logs ergo-smoke -c download -f` (626 GB — this is
  the long pole; local NVMe should do 1-2 GB/s).
- Serve startup on 8x B300-class was ~15 min in upstream's day-0 testing;
  expect similar or better. `oc logs ergo-smoke -c serve -f`.
- The upstream recipe exports `VLLM_USE_RUST_FRONTEND=1`; our image defaults
  may differ — if serve fails to start, add it to the serve env.

## Smoke

```bash
oc port-forward svc/ergo-smoke 8000:8000 &
curl -s localhost:8000/health
curl -s localhost:8000/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"ergo","messages":[{"role":"user","content":"Refactor this module."}]}'
```

Pass criteria: `/health` 200, chat completion returns content with ergo
reasoning formatting intact. Tool-call check (optional second pass): a
prompt that triggers a tool call, watching for the open parser-bugfix PRs
(upstream #71909/#71897) — if tool-call args stream oddly, that's why.

## When done

- Record results (pass/fail, timings, flags that needed changing) on
  RHAI-148814 and in `memory/2026-12-07.md`.
- `oc delete pod ergo-smoke` — releases the 8 GPUs. Keep the image; the
  weight cache dies with the emptyDir (acceptable for a one-off smoke; the
  pirate2 modelcache PVC is the durable-cache path used by the queued
  validation).
