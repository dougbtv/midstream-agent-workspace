# Cluster access — unified entry point

> Status: verified 2026-12-09 on `agent-fedora` unless a row says otherwise.
> This is the **entry point**, not the encyclopedia: it gives the cluster
> table, the login pattern, the kubeconfig location, and a pointer to the
> deep doc. When this file and a deeper doc disagree, trust the one with
> the newer verified date — then fix the other one.

## Quick start

```bash
cd <midstream-agent-workspace>
eval "$(bin/cluster-env pirate)"   # sets KUBECONFIG + runs prereq checks
oc whoami
```

`bin/cluster-env list` shows every cluster it knows. Checks warn on
stderr; the export lines go to stdout, so `eval` works even when a
warning fires (you'll see it).

## 1. The cluster table

**A. OpenShift / Kubernetes clusters we drive via kubeconfig**

| Cluster | Purpose | Auth | Kubeconfig | Prereqs | Last verified |
| --- | --- | --- | --- | --- | --- |
| `pirate` | RDU4 bare-metal OpenShift, B200 + A100 workers, GPUDirect RDMA; personal work in `dougbtv-dev` | GitHub SSO (`oc login --web`) | `~/.kube/nm-alchemy-local/pirate.config` (CA bundle `~/.config/oc/pirate/`) | Red Hat VPN + `/etc/hosts` (**`10.14.217.8`** for api and oauth) | 2026-12-07 |
| `pirate2` | RDU4 compact cluster; B200 validation stages run in `arc-runners` | GitHub SSO | `~/.kube/nm-alchemy-local/pirate2.config` (CA bundle `~/.config/oc/pirate2/`) | VPN + `/etc/hosts` (`10.14.217.202` api / `10.14.217.203` oauth) | 2026-12-03 |
| `modelsibm` (aka **tarun-a100**) | IBM Cloud OpenShift `api.modelsibm.ibmmodel.rh-ods.com:6443`; NM 24×A100 ARC runners **and** RH-internal RHAI namespaces (`takumar-rhaiis`) — one cluster, two identities: Google SSO `dosmith@redhat.com` + `htpasswd-cluster-admin-user` | Google SSO; RBAC grant from @dtrifiro/@takumar on first login | main `~/.kube/config` (contexts: `tarun-a100`, `/api-modelsibm-…` variants) | none special (public endpoint) | 2026-10-14 (config); re-verify on use |
| `upstream-wdc` | IBM WDC OpenShift `api.oc-nm-upstream-wdc.washington.nmopenshift.com:6443`, A100/H100/B300 | SSO + htpasswd user (ask @Yacine/@bwhorton) | main `~/.kube/config` (context `upstream-wdc`) | VPN + **SOCKS5 via bastion** `ssh <github-nick>@169.62.21.215`, `ssh -fND 18080 nm-upstream-wdc-bastion` | per nm-cicd docs 2026-08-12 |
| `mi300x-ibm` | IBM Cloud MI300X `api.sndgpuasw.cat.mvbp-cloud.com:6443` (stratus-managed) — **not** AMD-02 Azure | Google SSO; access = `midstream-team` group via stratus PR + overlay apply | `~/.kube/mi300x-ibm` (current context = MI300X; file also holds modelsibm + Konflux contexts) | none special | 2026-12-09 (`oc whoami` → `dosmith@redhat.com`) |
| Konflux `ai-tenant` | stone-prod-p02 `api.stone-prod-p02.hjvn.p1.openshiftapps.com:6443`, RH-internal release pipeline | token context | main `~/.kube/config` (context `ai-tenant/api-stone-prod-…`) | **RDU VPN up** (internal DNS + routes come through it) | 2026-09-11 |
| GHA-Accel (GKE L4) / GKE-TPU (TPU v6e) | GCP runners, autoscale-from-zero | gcloud (`get-credentials` from terraform outputs) | gcloud-managed | gcloud auth; projects `it-cloud-gcp-nm-automation` (L4) / `neuralmagic` (TPU) | per nm-cicd docs 2026-08-12 |

**B. SSH-only hosts (no kubeconfig from us; `microk8s kubectl` or bare metal)**

| Host | What runs there | Access |
| --- | --- | --- |
| `nma-h100-solo` — 158.176.12.97 (IBM Frankfurt) | single-node microk8s, 8×H100, ARC runners | `ssh runner@…` with `autobot-keys` GCP secret; `microk8s kubectl` |
| `h100-standalone0/1` — 158.176.13.155 / 161.156.86.11 | bare H100 boxes, dev/testing, `dougbtv` user | same `autobot-keys`-family access (see runner procedure) |
| `h100-00` — 10.14.217.22 (RDU4) | microk8s 4×H100 + `k8s-rdu4-ubi98-cpu` runners (arch deprecated, migrating to OpenShift) | `runner` + `autobot-keys`; VPN required |
| `dell-gaudi3-1` — 10.14.202.12 (RDU4) | bare-metal K8s, 8×Gaudi 3 | `runner` + `autobot-keys`; VPN required |
| RDU4 `a6000-01/02/03` | static GHA runners in tmux (`runner` user) | `rdu4-runner-priv` (runner ops) / `rdu4-nmadmin` (sysadmin) GCP secrets; use the `rdu4-runner` helper (`scripts/infra/rdu4-runner.sh` in rhaiis-midstream-snippets) |
| AMD AAC bastion → `mi355-gpu-33/35` | MI355X gfx950, `mi355x-static` runner | two-hop SSH: `ssh amd@207.148.13.85` then `ssh mi355-gpu-33` — see [`amd-accelerator-cloud.md`](./amd-accelerator-cloud.md) |

## 2. Login patterns by auth type

**OpenShift SSO (`oc login --web`)** — pirate/pirate2 (GitHub SSO, restricted
to the `neuralmagic` org), modelsibm/mi300x-ibm (Google SSO). Tokens expire
after roughly 24h by design.

- Context setup, per-cluster files, and the nm-cicd helper:
  `nm-cicd/scripts/setup-kubeconfig.sh setup|login <cluster>`.
- Headless VM (no browser): the callback-tunnel recipe —
  `oc login --web --auto-open-browser=false --callback-port=18080 …` on the
  VM, `ssh -N -L 18080:127.0.0.1:18080 …` from the laptop — is written out
  in [`notes/rdu4-pirate-cluster-access.md`](../../notes/rdu4-pirate-cluster-access.md).
  Keep the listener in a persistent shell (tmux); a reaped listener mimics
  an expired token.
- RBAC after first login: pirate/pirate2 via `nm_infra_rotation` GitHub team
  (nm-arcana PR, GroupSync every 30 min — nm-alchemy `clusters/rdu/README.md`);
  mi300x-ibm via stratus `midstream-team` group PR + cluster-admin overlay
  apply (never `oc adm groups add-users`); modelsibm from @dtrifiro/@takumar.

**SSH-tunnel microk8s / bare-metal K8s** — fetch kubeconfig on the host
(`microk8s config`, port 16443; `cat ~/.kube/config` port 6443 for Gaudi),
port-forward it, and point the copied `server:` at `localhost:<port>`. Full
recipe in nm-cicd `docs/hardware-summary.md` → "Accessing Clusters".

**gcloud GKE** — `gcloud container clusters get-credentials $(terraform
output -raw kubernetes_cluster_name) --region … --project …`; terraform dirs
in `stratus/gcp/infra/{it-cloud-gcp-nm-automation/k8s-accel-autoscaling,
tpu-wonderland/k8s-tpu-autoscaling}`.

## 3. Kubeconfig hygiene

- **One kubeconfig per cluster where it exists** (`nm-alchemy-local/`,
  `mi300x-ibm`); the big main `~/.kube/config` mixes NM and RH-internal
  clusters, so always be explicit: `KUBECONFIG=…` or `bin/cluster-env`.
- **Current-context footgun:** the main config's selected context is
  whatever was last used there — on agent-fedora that is currently the
  Konflux `ai-tenant` context. A bare `oc get pods` against the main
  config talks to the wrong cluster more often than not. `bin/cluster-env`
  exists to kill this class of mistake.
- Reading `oc`'s current identity and context is free; do it first:
  `oc whoami && oc config current-context`.
- Pirate cluster files pin `certificate-authority` to
  `~/.config/oc/{pirate,pirate2}/api-ca.crt`; keep those bundles next to
  the kubeconfigs.
- Retired 2026-12-09: `~/.kube/a100-ibm` and `~/.kube/amd-01-mi300x` —
  both misnamed (actually modelsibm-only copies); trashed.

## 4. Secrets map

Values live in **GCP Secret Manager, project `it-cloud-gcp-nm-automation`**
(the TPU cluster's project is `neuralmagic`). Names only; never paste values
into this workspace.

| Secret | Purpose | Status |
| --- | --- | --- |
| `autobot-keys` | SSH key for `runner` user (nma-h100-solo, h100-00, Gaudi) | live |
| `rdu4-runner-priv` / `rdu4-nmadmin` | RDU4 a6000 runner boxes, runner/nmadmin users | live |
| `k8s-github-app` | ARC GitHub App private key (App ID 888712) | live |
| `ocp_a100_cluster` | A100 OpenShift login (user/password/api_server) | live (legacy path) |
| `runner-gpu9-priv` / `runner-gpu21-priv` / `runner-gpus-pw` | on-prem gpu9/gpu21 boxes | live |
| `upstream-oc-admin` / `frankfurt-oc-admin` | old IBM endpoints `c114-e`/`c113-e` | **DEAD — do not use** |

## 5. Agent notes

These bit us; they're the expensive part.

- **Host shell vs gateway shell:** gateway-mediated `oc` against the pirate
  clusters fails with a "Secret egress proxy" InternalError or x509
  interception. From the gateway host shell it works if the egress-proxy
  env vars are unset:

  ```bash
  env -u HTTPS_PROXY -u HTTP_PROXY -u https_proxy -u http_proxy \
      -u SSL_CERT_FILE -u REQUESTS_CA_BUNDLE -u CURL_CA_BUNDLE \
      -u NODE_EXTRA_CA_CERTS \
      KUBECONFIG=$HOME/.kube/nm-alchemy-local/pirate.config oc get nodes
  ```

  (`openssl` ignores proxy env and "just works" — that asymmetry is the
  tell.) This is the documented `oc` note in both AGENTS.md files.
- **RDU VPN is load-bearing** for internal DNS (`*.paas.redhat.com` and
  friends), the RDU4 clusters, and Konflux stone-prod. When everything
  502s or fails to resolve, check the VPN before the cluster. Router-shard
  VIPs drop ICMP — ping is a red herring; probe TCP 443.
- **Tokens expire (~24h)**, and a reaped headless-SSO listener looks
  exactly like an expired token. `oc whoami` before re-auth.
- **Cluster-state policy** (nm-cicd AGENTS.md): agents propose commands;
  humans apply anything that mutates cluster state.
- **No OAuth callbacks/codes in logs**, manifests, or notes; run headless
  login from a persistent shell.

## 6. EOL & drifted

- **AMD-02 Azure (`os-mi300x`) is EOL (Sept 2025).** Context still lingers
  in the main kubeconfig; treat as dead. It is a *different* cluster from
  the live IBM-cloud MI300X (`mi300x-ibm`).
- **Pirate API/OAuth IPs moved to `10.14.217.8`** (2026-12-03, nm-alchemy
  PR #218; verified live 2026-12-09). The old `.200/.201` entries still
  appear in nm-cicd `docs/kubernetes-access-guide.md` — upstream fix is a
  planned follow-up PR.
- `config.pre-modelsibm-20261014T193918Z` in `~/.kube/` is a backup
  snapshot, not active config.

## 7. Deep pointers

- nm-cicd `docs/`: `kubernetes-access-guide.md` (context helper + SOCKS5),
  `hardware-summary.md` (all 9 clusters + tunnel recipes), `runner-labels.md`,
  `how-to.md` (where everything lives).
- This workspace: [`notes/rdu4-pirate-cluster-access.md`](../../notes/rdu4-pirate-cluster-access.md)
  (pirate deep dive), [`amd-accelerator-cloud.md`](./amd-accelerator-cloud.md)
  (MI355X), [`skills/github-runner-operations/`](../../skills/github-runner-operations/SKILL.md)
  (ARC sysadmin + secrets), [`notes/ergo-0day-pirate-b200-smoke.md`](../../notes/ergo-0day-pirate-b200-smoke.md).
- nm-alchemy: `clusters/rdu/README.md` (pirate access model),
  `clusters/wdc/how-tos/`.
- stratus: `misc/<cluster>/` runner deployments + READMEs;
  `misc/openshift-mi300x/rbac/` (MI300X group).
- OpenClaw-side skills: `rdu4-runner` (workspace skills), `stratus-cluster-access`
  (workshop skills — MI300X group-membership PR procedure).

## 8. Maintenance

Every table row carries its last-verified date. When you touch a cluster,
refresh the row's date and fix anything that drifted (`bin/cluster-env`
checks are a good smoke test). When access details change (IP moves,
secrets rotate, clusters die), update this file first, then the deep docs —
the reverse order is how we got `.201` in three places.

## Setup of `bin/cluster-env`

The helper is versioned here (`bin/cluster-env`). To use it from anywhere:

```bash
alias cluster-env='<workspace>/bin/cluster-env'
eval "$(cluster-env pirate)"    # in any shell where you then run oc/kubectl
```

It needs only bash + `getent`; everything else degrades to a warning. Run
`bin/cluster-env list` to see the cluster set it tracks.
