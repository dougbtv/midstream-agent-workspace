# Crucible hackathon setup handoff — 2026-12-03

## Implementation follow-up

- Quick specification: [`../designs/2026-12-03-crucible-native-mcp-secret-auth.md`](../designs/2026-12-03-crucible-native-mcp-secret-auth.md)
- Agent execution handoff: [`2026-12-03-crucible-native-mcp-implementation.md`](2026-12-03-crucible-native-mcp-implementation.md)

## Tracking

- **RHAI-137505** — *Hackathon: build a Crucible playbook for upstream issue and PR triage*; assigned to Doug and **In Progress**.
- Related active work: **RHAI-137499** — shared Crucible workspace for upstream CI agentic operations.

## What is verified

### Source and reference material

- Crucible checkout: `codebase/crucible`, clean `main` at `1c60dac5`.
- `nm-alchemy` checkout: `codebase/nm-alchemy`, detached at PR #218 commit `2b72ca7`; use it as the current cluster-login reference.

### OpenShift access

- **Pirate:** authenticated as `dougbtv`; `oc projects` shows 236 projects.
- **Pirate 2:** authenticated as `dougbtv`; currently a member of no projects.
- **Frankfurt:** not yet configured or verified.
- Pirate's stale API and OAuth host mappings were corrected to `10.14.217.8`; the prior `/etc/hosts` is saved as `/etc/hosts.before-nm-alchemy-20261203`.
- Pirate does not grant direct access to `crucible-system`. That is expected for a platform namespace and is not needed merely to use the Crucible controller.

Use the native host shell for `oc` commands. Current login state can be checked without another browser flow:

```bash
export KUBECONFIG="$HOME/.kube/nm-alchemy-local/pirate.config"
SSL_CERT_FILE="$HOME/.config/oc/pirate/oc-ca-bundle.crt" oc whoami

export KUBECONFIG="$HOME/.kube/nm-alchemy-local/pirate2.config"
SSL_CERT_FILE="$HOME/.config/oc/pirate2/oc-ca-bundle.crt" oc whoami
```

If workload access is needed on Pirate 2, request membership in the intended namespace with the least role required; do not create an arbitrary project. Request platform-namespace access only if a controller-maintenance task genuinely requires it.

### Crucible controller

- The primary controller API endpoint is reachable at:
  `https://crucible-api.apps.int.spoke.prod.us-east-1.aws.paas.redhat.com/mcp`
- Unauthenticated MCP requests return `401`, confirming the endpoint is live and requires bearer authentication.
- Doug has confirmed desktop access to the controller UI and created a personal API key. It is available only as the authorized host's `CONTROLLER_API_TOKEN` environment variable; it must not be copied into source, shell history, `.env`, ordinary configuration, logs, or tickets.

### Supported CLI path

- Upstream `crux` v0.9.4 is installed at `~/.local/bin/crux`; its controller URL is configured without a credential in `~/.config/crux/config.toml` (mode 0600).
- Verified from the native host shell: `crux whoami` authenticates as `dosmith` with the `operator` role, and `crux playbooks` lists four available playbooks, including `triage`.
- Use `crux` for direct controller workflows. It is the supported API-key path and needs no MCP wiring for shell-driven work.

## Current blocker: native agent MCP wiring

The current agent runtime can configure a remote HTTP MCP server with static headers, but its native global MCP configuration does **not** support a protected credential reference or environment expansion in those headers. A literal bearer value would work technically, but would place the API key in readable configuration/process state and is not acceptable.

The standard `mcp-remote` stdio-to-HTTP bridge does not remove that blocker: it still needs the bearer token injected as an environment variable. The runtime's secret-aware MCP environment support currently applies only to its optional ACP/external-harness route, not to the native agent tool surface.

## MCP follow-up (only if tool-mediated MCP access is required)

Implement or obtain a supported **secret-aware remote-MCP bridge** for the native agent runtime:

1. Accept a protected credential reference, not a literal token.
2. Send `Authorization: Bearer <token>` only to the Crucible API host.
3. Register the remote Crucible MCP tools on the native agent tool surface.
4. Verify with a read-only tool-list or health call before any controller mutation.

This is an MCP integration gap, not a Crucible or cluster-access problem. Prefer an upstream/runtime-supported feature or plugin over a bespoke proxy. If custom glue is necessary, keep it small, trusted, and free of secret-bearing configuration. It is not a blocker for `crux` CLI workflows.

## Do not do

- Do not commit or paste the API key anywhere.
- Do not place the key in static MCP headers, issue comments, or logs.
- Do not record agent-runtime implementation details in Jira; describe it generically as **MCP setup** if a ticket update is needed.
