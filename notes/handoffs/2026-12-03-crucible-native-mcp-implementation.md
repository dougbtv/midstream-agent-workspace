# Handoff: wire Crucible MCP into the native agent runtime

**Date:** 2026-12-03

## Objective

Implement and verify secret-safe native access to the existing Crucible controller MCP endpoint. Do not build a second semantic MCP server.

Read these first:

1. [`../designs/2026-12-03-crucible-native-mcp-secret-auth.md`](../designs/2026-12-03-crucible-native-mcp-secret-auth.md)
2. [`2026-12-03-crucible-hackathon-setup.md`](2026-12-03-crucible-hackathon-setup.md)
3. Crucible `docs/controller-auth.md` and `docs/adr/ADR-0040.md`
4. OpenClaw `docs/cli/mcp.md`, `docs/gateway/secrets.md`, and `docs/plugins/sdk-overview.md`

## Known state

- Crucible checkout: `/home/dev/.openclaw/workspace/codebase/crucible`, clean `main` at `1c60dac5` when last verified.
- Controller MCP URL: `https://crucible-api.apps.int.spoke.prod.us-east-1.aws.paas.redhat.com/mcp`.
- Doug's personal controller key is already stored as protected secret `CRUCIBLE_API_KEY`, restricted to the controller API host.
- Never request, reveal, print, copy, or migrate the key value.
- Native `mcp.servers` currently supports literal HTTP headers but not protected SecretInput values.
- The endpoint returned HTTP 502 from this runtime at 2026-12-03 14:52 UTC; an earlier check reached the endpoint and received the expected unauthenticated rejection. Treat reachability as a separate prerequisite.
- The original setup handoff and this handoff are currently workspace files; inspect Git state before editing or committing anything.

## Implementation status (2026-12-03)

- The installed OpenClaw release still accepts only primitive MCP header values, so a `SecretRef` cannot be placed directly in `mcp.servers.*.headers`.
- A native requester-scoped resolver plugin was implemented at `/home/dev/.openclaw/workspace/plugins/crucible-mcp-connection`. It exposes the static `crucible` Streamable HTTP server and accepts only the protected store reference `{ source: "store", provider: "default", id: "CRUCIBLE_API_KEY" }`.
- The plugin is linked, configured, and enabled. It has focused passing tests and clean plugin diagnostics. The unauthenticated controller endpoint currently returns `401`, proving reachability.
- The Gateway was restarted successfully and loaded the plugin (2026-12-03). MCP runtime caches were then disposed. A fresh trusted requester turn is still needed for the final read-only native tool discovery/call; the active pre-restart turn cannot acquire a new MCP tool catalog mid-turn. Do not expose the secret or perform mutating Crucible calls.

## Preferred path

Add general SecretInput support to native HTTP MCP header values, using OpenClaw's existing secret snapshot, sentinel, redaction, and egress controls. This should be an OpenClaw capability, not Crucible-specific code.

If the current OpenClaw source already has an equivalent supported mechanism that the installed documentation missed, use it and prove it. Otherwise implement the smallest reviewable core change.

A native plugin connection resolver is the fallback only if it can consume a protected SecretInput through a supported plugin secret surface. A plain `mcp-remote` wrapper is not sufficient because it merely moves the unresolved token-injection problem.

## Execution constraints

- Inspect existing source and tests before designing new schema.
- Follow existing `SecretInput` conventions exactly; do not invent an incompatible secret-reference format.
- Do not patch the globally installed OpenClaw package in place.
- Work in a proper source checkout/worktree and keep the change scoped and reviewable.
- Do not run `openclaw update`, replace the global installation, or restart/stop the Gateway. The OpenClaw owner must perform supported update/restart actions.
- Before any config change, inspect the current MCP and secret configuration and preserve unrelated entries.
- Do not put the key in command arguments, environment assignments, files, logs, test fixtures, screenshots, or issue comments.
- Use a fake token and a local test server for automated tests.
- Initial live verification is read-only. Do not launch, publish, mutate, delete, approve, or dispatch anything in Crucible.
- In Jira, describe this only as "MCP setup"; do not mention OpenClaw internals or credential mechanics.

## Work plan

1. **Preflight**
   - Read the linked spec and setup handoff.
   - Inspect current OpenClaw MCP HTTP transport, config schema, SecretInput runtime, redaction, and secret egress code.
   - Run the relevant existing tests before modification.
   - Check controller reachability without credentials; distinguish 401/403 from 502/DNS/proxy/TLS failures.

2. **Implement**
   - Permit HTTP MCP header values to use the established SecretInput type.
   - Resolve protected values only through the active secret runtime.
   - Construct the bearer header at the final outbound boundary.
   - Bind credential use to the configured origin and refuse cross-origin forwarding.
   - Keep resolved material out of serialization, inspection, diagnostics, and logs.
   - Preserve literal-header and OAuth behavior.

3. **Test**
   - SecretInput schema/normalization test.
   - Successful protected-header request against a local fake MCP server.
   - Missing/unresolved secret failure test.
   - Log/status/doctor redaction test.
   - Cross-origin redirect non-forwarding test.
   - Regression tests for literal headers and OAuth configuration.

4. **Configure and verify**
   - Reference existing protected secret `CRUCIBLE_API_KEY`; never retrieve its value.
   - Add a `crucible` Streamable HTTP MCP definition using the supported secret-backed header shape.
   - Run static doctor checks.
   - Run a live capability probe only after controller reachability is healthy.
   - Reload MCP runtimes through the supported command.
   - Prove the native agent tool inventory contains Crucible tools.
   - Invoke one clearly read-only tool and retain redacted evidence.

5. **Close out**
   - Provide the code branch/commit or PR, focused test output, redacted doctor/probe evidence, exact config shape with only the SecretRef, and any owner action still required.
   - Update the setup handoff if implementation reality differs from the current recommendation.
   - Do not claim completion until the native agent performs a read-only Crucible call or report the precise remaining blocker.

## Definition of done

- Protected store reference is configured without exposing the key.
- Focused implementation and regression tests pass.
- Controller endpoint is reachable from the Gateway execution path.
- `openclaw mcp doctor` is clean for the Crucible server.
- `openclaw mcp probe crucible` lists capabilities.
- A native agent sees the Crucible tools and completes one read-only call.
- No credentials or runtime-specific details were added to Jira or repository history.

## Agent-ready task prompt

> Implement the work described in `/home/dev/.openclaw/workspace/codebase/midstream-agent-workspace/notes/handoffs/2026-12-03-crucible-native-mcp-implementation.md`. Read every linked prerequisite first. Prefer a small general OpenClaw change that lets native HTTP MCP headers consume the existing SecretInput/SecretRef contract. Never reveal or copy `CRUCIBLE_API_KEY`, never patch the global installation in place, and perform only read-only Crucible verification. Continue through tests and live proof, or return a precise blocker with evidence.
