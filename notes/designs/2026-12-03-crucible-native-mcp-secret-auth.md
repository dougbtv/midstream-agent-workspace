# Crucible native MCP secret authentication — quick specification

**Date:** 2026-12-03
**Status:** Proposed
**Goal:** Expose the existing Crucible controller MCP tools to the native agent runtime without persisting or revealing Doug's Crucible API key.

## Problem

The Crucible controller already serves Streamable HTTP MCP at:

`https://crucible-api.apps.int.spoke.prod.us-east-1.aws.paas.redhat.com/mcp`

It authenticates a person's tools with a minted `crk_...` API key sent as an HTTP bearer token. Doug's key already exists in the OpenClaw protected secret store as `CRUCIBLE_API_KEY`, restricted to the controller host.

OpenClaw's native `mcp.servers` HTTP configuration currently accepts literal header strings but does not accept a protected `SecretInput`/`SecretRef` for an Authorization header. A literal header would put the key in readable configuration. A generic stdio-to-HTTP bridge still needs the same token injection and therefore does not solve the secret boundary by itself.

## Desired result

Teach the native remote-MCP client to resolve a protected secret at the outbound HTTP boundary and construct:

`Authorization: Bearer <resolved CRUCIBLE_API_KEY>`

The resolved value must be sent only to the configured Crucible controller host and must never appear in configuration, process arguments, child-process environment, logs, diagnostics, status output, transcripts, or agent-visible tool results.

## Recommended implementation

Extend HTTP MCP header values under `mcp.servers.<name>.headers` to accept the existing OpenClaw `SecretInput` contract in addition to literal strings.

The exact schema should follow existing OpenClaw conventions rather than inventing a Crucible-specific format. Conceptually, the configuration should express:

```json5
{
  mcp: {
    servers: {
      crucible: {
        url: "https://crucible-api.apps.int.spoke.prod.us-east-1.aws.paas.redhat.com/mcp",
        transport: "streamable-http",
        headers: {
          Authorization: /* "Bearer " + protected SecretRef(CRUCIBLE_API_KEY) */
        },
        toolFilter: {
          // Start read-only if the server exposes a useful read-only subset.
          include: ["*"]
        }
      }
    }
  }
}
```

Do not copy the comment syntax above into production configuration; it describes the desired semantics only. Use the repository's established `SecretInput`, secret snapshot, sentinel, and log-redaction mechanisms.

### Resolution and egress rules

1. Resolve the SecretInput through the active Gateway secret snapshot.
2. Materialize the bearer header only at the MCP HTTP request boundary.
3. Bind secret use to the configured server origin. Do not forward it across a cross-origin redirect or to a URL returned by untrusted server content.
4. Register the resolved value with existing redaction facilities before any request or diagnostic can observe it.
5. Fail closed when the secret is missing, unresolved, malformed, or unavailable.
6. Preserve current literal-header compatibility, but keep the existing warning for sensitive-looking literal values.
7. Never return resolved headers from config, status, doctor, probe, or debug APIs.

## Alternatives

### Native plugin connection resolver

A small native plugin using `registerMcpServerConnectionResolver` is an acceptable fallback if it can consume a protected SecretInput through a supported plugin secret surface. It must return ephemeral headers and must not read or persist plaintext credentials itself.

### Local stdio bridge

Use only as a temporary fallback. It is acceptable only when the launcher can inject the protected token without plaintext configuration, process arguments, shell history, or ordinary environment storage. Plain `mcp-remote` configuration does not meet that requirement on its own.

### Reverse proxy daemon

Rejected for the initial implementation. It adds lifecycle, listening-socket, routing, and secret-custody complexity while solving a small client credential-injection gap.

### MCP OAuth

Not applicable to the controller endpoint. Crucible's controller `/mcp` uses the minted personal API key. OAuth support documented for Crucible people/resource servers is a different surface.

## Acceptance criteria

- `CRUCIBLE_API_KEY` remains a protected store entry; its value is never revealed or copied.
- No Crucible key or bearer header appears in `openclaw.json`, plugin configuration, `.env`, shell history, process arguments, logs, diagnostics, or transcripts.
- Static validation accepts a SecretInput-backed HTTP MCP header.
- A missing or revoked secret omits/refuses the Crucible MCP connection with a clear redacted diagnostic.
- A unit/integration test proves the secret is attached to requests for the configured origin.
- A test proves the secret is not forwarded to another origin, including redirects.
- Existing literal and OAuth MCP configurations continue to work.
- `openclaw mcp doctor` reports no plaintext-credential warning for the protected configuration.
- `openclaw mcp probe crucible` connects and lists capabilities without exposing credentials.
- A native agent turn can see and invoke an explicitly read-only Crucible tool.
- No mutating Crucible tool is called during initial verification.

## Verification sequence

1. Confirm controller reachability without a credential. A healthy protected endpoint should reject the request rather than return a network/proxy error. At 2026-12-03 14:52 UTC this runtime received HTTP 502, so resolve that path before treating authentication failures as implementation failures.
2. Run focused unit tests for SecretInput normalization, resolution, redaction, and origin binding.
3. Run the existing MCP config and transport test suites.
4. Configure the `crucible` server using the protected store reference.
5. Run `openclaw mcp doctor` and a live `openclaw mcp probe crucible`.
6. Reload MCP runtimes through the supported OpenClaw mechanism.
7. Verify a native agent receives the Crucible tool inventory and performs one read-only call.
8. Record only generic "MCP setup" progress in Jira; do not include agent-runtime implementation details or credentials.

## Non-goals

- Reimplementing Crucible tools in a second MCP server.
- Changing Crucible authentication or controller authorization.
- Granting access to `crucible-system`.
- Storing the personal API key in a repository, ordinary config, or environment file.
- Calling mutating controller tools as part of connectivity testing.
