# Platform fork — AskZeno/litestar-mcp

This is the AskZeno platform fork of
[cofin/litestar-mcp](https://github.com/cofin/litestar-mcp), decided by
monorepo ADR-0087 (fork litestar-mcp for durable task backends, apps, and
progress) and executed by
`docs/plans/2026-08-28_fork-litestar-mcp.plan.md`.

## Branch discipline

- `main` mirrors upstream `cofin/litestar-mcp` and carries no fork
  commits. Syncing upstream = fast-forwarding `main`.
- `zeno` (default) is the delta branch and the monorepo pin target. It is
  based on the `v0.13.0` tag — the exact release the monorepo lockfile
  resolved from PyPI — and carries the fork deltas as small, individually
  upstreamable commits.
- Rebasing `zeno` onto a newer upstream release is a deliberate act that
  rides a monorepo pin bump, never an ambient merge.

## Version scheme

Fork versions are local versions on the pinned release
(`0.13.0+zeno.N`), so every existing `>=0.13.0,<0.14` constraint keeps
resolving. `N` increments per delta wave; the git rev recorded in the
monorepo `uv.lock` is the actual pin. `0.13.0` unversioned means zero
delta (bootstrap state).

## Divergence ledger

Every fork delta is listed here with its upstream posture. Any accepted
upstream change rebases this branch smaller.

| Delta | Commits | Upstream posture |
| --- | --- | --- |
| CI triggers include `zeno`; fork docs | `8b45dda`, `d78f2a4`, `55d494d` | not for upstream |
| 7-day release-age checks (`Dependency release age (npm, PyPI)`, `release-age / release-age`): copies of AskZeno/infrastructure's gates on GitHub-hosted runners, because this public repository cannot use that private repository's actions or runners. Keep `.github/scripts/`, `.github/actions/safe-chain/` and the release-age workflows in step with infra; move them to a public shared home if one is created | `ci/release-age-checks` | not for upstream |
| Pluggable task execution backend: `MCPTaskStore` keeps records + `record_status`; `TaskExecutionBackend` (`start`/`cancel`/`deliver_input`) owns execution; `AsyncioTaskBackend` default preserves 0.13.0 behavior | `284e2fc` | PR candidate (`upstream/task-backend-seam`) |
| Protocol-standard unlimited task lifetime: `MCPTaskConfig.default_ttl_ms=None` persists `ttlMs: null` records without store expiry for durable application operations | current `zeno.3` wave | task-seam PR candidate |
| Request-scoped progress: `params._meta.progressToken` threads through `ProgressReporter`; HTTP SSE and stdio deliver notifications on the owning request before its final response, and disconnect cancels dispatch | `c19c21a`, `a80c762` | PR candidate (`upstream/progress-notifications`) |
| Task subscription conformance: `notifications.taskIds` requires the `io.modelcontextprotocol/tasks` client capability and returns the shared `-32021` payload otherwise | `ad8d1bb` | PR candidate (task seam follow-up) |
| MCP Apps server contract: official `io.modelcontextprotocol/ui` identifier + `mimeTypes`, `_meta.ui` tool/resource linkage, profile MIME type, capability degradation, and startup validation | `8ec7dd9`, `bf5b07c` | PR candidate (waits on upstream apps posture) |
| Honest completions: registry-owned prompt/resource completers; capability and method exist only when a provider is registered | `f6db631` | PR candidate |
| Pluggable tool type adapters shared by validation and JSON Schema; msgspec terminal default, guarded Pydantic integration with host auto-detection, UUID format support, and root-valid model definitions | `f7fc013`, `bc3cf4f` | PR candidate |
| Generic product-extension seams: opt-key flat-body schema projection, one request-scoped discovery/invocation policy, and complete request metadata on `MCPRequestContext` | `46303fb` | PR candidate |
| Handled exception responses run through the synthetic ASGI send lifecycle so request cleanup hooks fire | `09f9bba` | PR candidate |
| Specification tool results run the send lifecycle without losing their wire shape; typed decorator/opt behavioral hints share existing annotations; additive block-builder failures warn without payloads or tracebacks | post-`zeno.6` hardening wave | PR candidate |
| MCP 2026-07-28 conformance sweep pins sentinel headers, notification POST posture, 405s, extension errors, and resource-not-found data | `e3aac34` | test-only upstream candidate |
| Client notification POST returns `202`; `MCPConfig.streamable_tools` advertises `mcp_input_partial` tools; `notifications/tools/input_partial` dispatches the tool handler with `MCPRequestContext.is_partial` | current `zeno.6` wave | PR candidate (Streamable HTTP 202 posture) |
| RFC 6570 form-style query expansion in resource templates: a trailing `{?name,…}` is parsed, matched (URI split at `?`, declared names read from the query string, undeclared ignored), expanded, listed verbatim, and forwarded to the handler's query parameters by `resources/read`; templates without it keep matching whole URIs | `zeno.7` wave | PR candidate (FastMCP `match_uri_template` parity) |
| Task ownership: `MCPTaskConfig.owner_resolver` derives the owner from the verified request; an owned record is invisible to anonymous and foreign requesters on `tasks/get`/`update`/`cancel`; `subscriptions/listen` keeps only owned `taskIds`; `MCPTaskStore.load` is the explicit unscoped server-side read | `zeno.8` wave | PR candidate (security) |
| Task authorizer: `MCPTaskConfig.authorizer` decides `get`/`listen`/`update`/`cancel` after the owner check (`allowed`, `not_found`, or `forbidden` → `-32602` with `data.statusCode` 403); `MCPTaskConfig.creator_resolver` stores off-wire `TaskRecord.creator_id` provenance | `zeno.9` wave | PR candidate (security follow-up) |
| Unmapped exceptions answer opaquely: a tool/resource/prompt/task/JSON-RPC exception that no handler maps and that is not a Litestar `HTTPException` is logged at ERROR under a fresh reference and answers only `The tool failed. Reference: <reference>` (the sentence Zeno's `McpToolErrors` answers); `MCPConfig.tool_exception_result` renders a tool's content and receives the reference; resource/prompt `HTTPException` data gains `statusCode` | `zeno.10` wave | PR candidate (security) |
| Handled-exception, cleanup, and specification-result responses render with `to_asgi_response(app=None)` instead of Litestar's deprecated `app` argument | `zeno.10` wave | PR candidate |
| An exception handler may answer with a complete `MCPToolResult` (bare, or as a `Response`'s content carrying its status): it reaches the caller as-is, including `structuredContent` and result-level `_meta`; only status, headers and cookies cross the send lifecycle; a result that declares `dev.litestar/retryable` keeps it; resource/prompt `error.data` carries the result beside `statusCode` | `zeno.11` wave | PR candidate |
| Input gathered before a task starts seeds its first run: with `task_input_before_start`, the synchronous MRTR rounds' `inputResponses` and `requestState` ride `TaskInvocation.input_responses`/`request_state` into the escalated task's first pass instead of being overwritten with `None` (conformance `tasks-mrtr-composition`) | `zeno.12` wave | PR candidate (bugfix) |
| A raised Litestar `HTTPException` keeps its `extra` in resource and prompt `error.data` (beside `detail` and `statusCode`), as its HTTP response would, so a typed refusal's code reaches the client | `zeno.13` wave | PR candidate (bugfix) |

## Conformance

Conformance against MCP 2026-07-28, the tasks extension (SEP-2663), and
the apps extension (SEP-1865) is tracked in the monorepo's
`docs/plans/mcp-conformance-gap-ledger.md` (G1-G8). The `0.13.0+zeno.3`
wave implements every fork-surface row: G1 request-owned progress, G2
taskIds gating, G4 honest completions, and G6 the official Apps server
contract. G3 was retired as an audit error and G8 was already closed;
G7 remains a parked consumer-side task-handle migration.

## Upstream offering (ADR-0087 s8)

Two PR-ready branches are rebased onto ``upstream/main`` and kept green
against the full upstream suite:

- ``upstream/task-backend-seam`` — the execution-backend split
  (record persistence + ``record_status`` vs ``TaskExecutionBackend``,
  ``AsyncioTaskBackend`` default). Behavioral no-op for existing users;
  the pre-existing tasks suite passes unmodified.
- ``upstream/progress-notifications`` — ``progressToken`` threading plus
  request-scoped HTTP SSE/stdio delivery and disconnect cancellation
  (stacked on the seam branch).

Pull requests against ``cofin/litestar-mcp`` open once the deltas have
baked in production (plan s8); any accepted change rebases ``zeno``
smaller. The apps extension waits on upstream's own apps posture.

## Constraints

- The fork stays free of zeno-specific types and never imports a workflow
  engine; every functional delta must remain a candidate upstream pull
  request.
- The dist and import name do not change (`litestar-mcp` /
  `litestar_mcp`).
- Upstream's `publish.yml` / `cd.yml` / `docs.yml` workflows are inert
  here (no releases are cut from this repository); the fork is consumed
  by git rev only.
