# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## 0.5.9 - 2026-12-19

### Added

- Reused Claude clients can opt into `wait_for_background_agents=True` with
  SDK `0.2.194` or later. Background follow-ups stay separate from the
  submitted prompt's output and usage.

### Changed

- The Claude extra now requires SDK `0.2.190` or later for its CLI argument
  handling. The tested SDK is `0.2.200` with Claude Code `2.1.353`. Some
  read-only Bash commands now require explicit permission, and a custom
  `CLAUDE_CONFIG_DIR` no longer loads `~/.claude` instructions automatically.
- Updated the tested Codex SDK and its required CLI to `0.179.0` and widened
  the SDK range to `>=0.157.1,<0.180`. The existing error metadata also
  carries `gatewaySpendLimitExceeded`.

### Fixed

- A one-shot Claude task that reports a terminal error before exiting now
  returns its failed result with the provider's error, usage, and session ID.

## 0.5.8 - 2026-12-01

### Changed

- Updated the tested Claude Agent SDK to `0.2.189` with bundled Claude Code
  `2.1.332`, and the Codex SDK and its bundled CLI to `0.172.0`. The supported
  Codex SDK range is now `>=0.157.1,<0.173`.

### Fixed

- Codex preserves the provider message and structured error code on failed
  turns. The code is available in `AgentResult.metadata["codex_error_info"]`
  and distinguishes API-key, project, and organization spend limits.

## 0.5.7 - 2026-11-20

### Added

- Antigravity accepts `AgentTask.reasoning_effort` on Gemini and Vertex text
  models, including `xhigh`. An effort-only request preserves the SDK's model
  selection, authentication settings, and image configuration.

### Changed

- Updated the tested Claude Agent SDK to `0.2.186` (bundled Claude Code
  `2.1.329`), the Codex SDK and its bundled CLI to `0.171.0`, and Antigravity
  to `0.1.24`. The supported Codex range is now `>=0.157.1,<0.172`.

### Fixed

- Reused Claude clients match results to the submitted prompt when a
  background turn finishes first. Aborts and turn limits retain their finish
  reasons, and debug streams work with process reuse.
- Codex applies the provider's moderation decision before emitting final text
  or parsing structured output. The result exposes the provider's moderation
  metadata.
- Antigravity recognizes successful turns with an unspecified stop reason and
  reports token-limit truncation. Process reuse works with native policy enums.
- The SDK evolution example checks that a turn succeeded before accepting its
  structured decision.

### Security

- Updated the locked versions of AnyIO, certifi, cryptography, MCP, pyasn1,
  PyJWT, and urllib3 to address advisories affecting optional-provider installs.

## 0.5.6 - 2026-11-08

### Changed

- Updated the tested Claude Agent SDK to `0.2.179`, Antigravity to `0.1.23`,
  and the exactly coupled Codex SDK and CLI to `0.167.0`. Raised the Codex
  upper bound to `<0.168` after inspecting the exact candidate versions.

### Fixed

- SDK evolution now collects official release notes for Claude's bundled CLI,
  verifies its version against the inspected SDK distribution, and blocks on
  incomplete or contradictory runtime evidence.
- Implementation snapshots distinguish a public class replaced by an alias
  from a removed name, including in isolated candidate environments.

## 0.5.5 - 2026-10-22

### Changed

- Updated tested Claude Agent SDK from `0.2.168` to `0.2.172`, including bundled
  Claude CLI `2.1.308`, after exact-version API and behavior checks. Codex SDK
  and its exactly coupled CLI remain `0.163.0`; Antigravity remains `0.1.22`.

## 0.5.4 - 2026-10-18

### Changed

- Updated tested Claude Agent SDK to `0.2.168`, Google Antigravity SDK to
  `0.1.22`, and the exactly coupled Codex SDK and CLI to `0.163.0`.
- Raised the Codex SDK upper bound to `<0.164` after exact candidate inspection.
- SDK evolution analysis defaults to `gpt-6.1-sol` at maximum reasoning effort
  across AI stages, with the selected model and effort recorded in run artifacts.

### Fixed

- Antigravity permission lists preserve the deprecated `start_subagent` alias
  after its rename to `invoke_subagent`.
- Explicit Antigravity workflow tools enable the SDK's delegation gate,
  including when an independent invocation tool is denied. Strict and read-only
  tasks continue to refuse delegation tools.

## 0.5.3 - 2026-10-02

### Added

- Codex tasks can request provider-native named permission profiles through
  `PermissionProfile(native_profile="...")`, with conflicting settings rejected
  and the effective policy preserved across reused sessions.
- Claude runtime exposes opt-in `verbatim_prompts=True` for literal composed
  goals, with a typed refusal if the installed SDK cannot honor the option.

### Changed

- Updated tested Claude Agent SDK to `0.2.163`, Google Antigravity SDK to
  `0.1.20`, and the exactly coupled Codex SDK and CLI to `0.160.0`.
- Raised the Codex SDK minimum to `0.157.1` for native named-profile support.
- Quickstart and examples now provide runnable offline, structured-output,
  event-streaming, diagnostics, and provider-task flows.

### Fixed

- Codex named permission profiles no longer receive a legacy sandbox override
  that could bypass the requested profile.
- Antigravity explicit read-only allowlists retain directory/search tools after
  the SDK removes them from default tool collections, without re-enabling them
  by default or admitting deprecated write tools.

## 0.5.2 - 2026-09-19

### Changed

- Updated tested Claude Agent SDK to `0.2.157`, Google Antigravity SDK to
  `0.1.17`, and the Codex SDK and its exactly coupled CLI to `0.154.0`.
- SDK evolution supports explicit model, reasoning effort and analysis executable
  options, preserves older locked baselines in implementation history, and
  constructs real Claude options and Codex wire parameters in candidate probes.
- Upgrade skill invocations now include necessary runtime adaptations,
  verification, and a regular pull request. Explicit report-only and local-only
  requests retain their narrower scope.

### Fixed

- Antigravity permissive deny-lists preserve all unrelated tools when the SDK's
  default tool set changes, including the `ask_question` change in 0.1.17.
- Codex release evidence uses the current official documentation endpoints.
- Antigravity preserves explicit `vertex=True` with an API key for Vertex
  Express authentication, rejects mixed regional credentials, and refuses older
  SDKs or configurations that would silently drop the requested endpoint.
- Release-note collection recognizes versions present only in a GitHub
  discussion title and rejects unrelated or longer version-prefix matches.
- PyPI publication validates and uploads Core Metadata 2.5 distributions with
  matching Twine support.

## 0.5.1 - 2026-08-29

### Added

- SDK evolution reports now include recent-release implementation evidence:
  shipped-file fingerprints, Python-definition diffs, opaque-runtime limits,
  and implementation trends grounded in observed upstream artifacts.
- Exact baseline/candidate behavior probes now exercise adapter-owned semantic
  contracts in reusable, credential-scrubbed disposable environments.
- Evolution artifacts now preserve independent upstream discovery, current and
  prospective resolver results, exact candidate classifications, implementation
  diffs, and stronger current-state provenance.

### Changed

- Updated tested vendor runtimes from Claude Agent SDK `0.2.106` to `0.2.148`,
  OpenAI Codex SDK `0.1.0b3` to `0.147.0`, its coupled CLI binary `0.137.0a4`
  to `0.147.0`, and Google Antigravity SDK `0.1.4` to `0.1.15`.
- Raised the validated Codex SDK range to `<0.148`; the standalone Codex CLI
  `0.149.0` remains an inspected artifact rather than an install candidate
  because Codex SDK `0.147.0` requires CLI `0.147.0` exactly.
- SDK freshness checks now bypass repository and ambient UV release cooloffs so
  upstream discovery, prospective resolution, and applied locks describe the
  same current package state.
- Direction-of-travel analysis now reports trends in actual upstream
  implementations instead of emitting dependency upgrade or hold advice.
- The repository-owned upgrade skill is the canonical operator workflow for
  report-first discovery, gated implementation, and separately authorized PR
  publication.

### Fixed

- Candidate discovery no longer treats the current dependency bounds as proof
  that no newer upstream release exists; excluded releases receive an
  independent prospective resolver check.
- Missing optional SDKs, failed imports, skipped probes, malformed evidence, and
  mismatched baseline/candidate versions can no longer produce a false-green
  compatibility result or bypass implementation gates.
- Dependency application now updates project constraints, `uv.lock`, and the
  compatibility manifest atomically, verifies exact inspected versions, and
  restores all three artifacts if resolution or validation fails.
- Antigravity now maps short public session IDs deterministically to
  provider-safe UUID conversation IDs while preserving the caller-visible
  session identifier.
- Codex CLI binary snapshots use the correct import surface, and publication is
  skipped for empty, unapplied, rolled-back, or unverified changes.
- Candidate installation and release-note collection now retry bounded transient
  failures and report progress instead of appearing stalled.

## 0.5.0 - 2026-07-11

### Added

- Core JSON Schema validation via `jsonschema`, including construction-time
  schema checks and `OutputSchemaError` for malformed definitions.
- `AgentResult.parsed_output_available` distinguishes a valid JSON `null` from
  absent or rejected structured output.
- All built-in adapters and public fake runtimes now validate returned values
  against `output_schema` locally, including textual JSON fallbacks.
- `AgentResult.is_success` provides one canonical success predicate.
- `TaskSupportReport`, `TaskSupportProvider`, and `validate_task()` provide
  side-effect-free task preflight without adding a requirement to the
  `AgentRuntime` protocol. Registry and `AgentKit` helpers preserve custom
  runtime validation and capability-based fallback for older runtimes.
- `COMPATIBILITY_MANIFEST` records each built-in adapter's install extra,
  import module, accepted SDK range, tested lockfile version, and runtime binary
  versions such as `openai-codex-cli-bin`.
- `RuntimeReadiness`, `ReadinessStatus`, the optional
  `RuntimeReadinessProvider`, and bounded async `check_readiness()` probes
  distinguish `READY_TO_ATTEMPT`, `NOT_READY`, and `INDETERMINATE` without
  running an agent task. Registry, `AgentKit`, and provider-diagnostics helpers
  expose the same async checks.
- Absolute `AgentTask.deadline` values, `AgentKit.run(timeout=...)`, typed
  `AgentTaskTimeoutError`, and `FinishReason.TIMED_OUT` provide bounded task
  execution across provider startup and reused-process queueing.
- Built-in runtimes and `AgentKit.cancel()` now return immutable
  `CancellationReceipt` values with explicit request dispositions; legacy
  third-party `cancel()` methods returning `None` remain supported.

### Changed

- BREAKING: built-in adapters no longer pin library-owned default model names.
  Model selection now follows task field > legacy metadata > `default_model=`
  constructor override > provider-native configuration. Provider-native calls
  omit the model kwarg; results expose `model_source` and only report a model
  value when known. Existing constructor overrides remain supported.
- Pydantic structured-output parsing now requests strict validation, so values
  such as `"42"` no longer coerce into integer fields.
- BREAKING: task and value-object constructors now reject blank identities,
  non-positive execution hints, invalid budgets, ambiguous session inputs,
  duplicate MCP names, and conflicting tool filters.
- BREAKING: unknown `Usage` values, including cost, are `None` rather than zero;
  an explicit provider-reported zero remains `0`/`0.0`.
- Capability declarations now distinguish budget, reasoning-effort, network,
  tool-filter, and per-MCP-server environment support. Built-in `run()` methods
  consume the same support report used by preflight, eliminating divergent
  rejection paths.
- `availability()` is now strictly package-only and side-effect-free. Credential
  and setup checks moved to async readiness probes: Codex uses the supported
  account API with guaranteed cleanup, and Antigravity runs Google ADC discovery
  off the event loop. Probe failures/timeouts are secret-safe and indeterminate.

### Fixed

- `AgentKit.run(task=...)` now rejects every explicitly supplied per-field task
  argument, including default-valued `sdk_executions=1` and empty tool lists,
  instead of silently ignoring it.
- `ParsedResult[T]` clears an adapter's raw `parsed_output` when the adapter
  reports failure, so the typed result surface never exposes unvalidated data.
- `AgentKit.aclose()` attempts to close every cached runtime before reraising
  the first close error, preventing later resources from leaking.
- Permission- and budget-critical vendor options must now be explicit,
  introspectable SDK parameters; opaque `**kwargs`, positional-only options,
  and uninspectable callables fail closed.
- Configured model allow-lists, Antigravity MCP name syntax, disjoint
  allow/deny lists, and Antigravity's legacy reasoning-effort alias are rejected
  during static preflight instead of surfacing later or being silently ignored.
- A configured model allow-list now fails closed when model selection is
  provider-native and therefore cannot be verified locally.
- Cancellation now binds to one active task generation, unregisters without a
  cancellable lock window, emits at most one timeout/cancellation terminal, and
  gives reusable provider-process teardown a bounded grace period under repeated
  cancellation. Runtime instances stay quarantined from new work while detached
  teardown remains pending.

## 0.4.0 - 2026-07-02

### Added

- `AgentKit`, a FastAPI-flavored hub over the registry: keyword-native
  `await kit.run("claude", goal=..., permissions="strict", ...)` assembling
  the frozen `AgentTask` internally (a prebuilt `task=` still passes through),
  short aliases for the built-in kinds via the documented `KIND_ALIASES`
  mapping, per-kind runtime caching closed by `aclose()`/`async with`,
  `@kit.on(...)` sync/async event handlers that tee alongside a task's own
  sink and can never break a run, and `@kit.runtime(...)` decorator
  registration for third-party kinds.
- Typed structured output: `kit.run(..., output_type=SomeType)` derives the
  wire schema from a dataclass/`TypedDict` (dependency-free, bounded subset,
  fail-closed via the new `OutputTypeError`) or from a Pydantic-style model's
  own `model_json_schema`, and validates `parsed_output` back into the type.
  The result is `ParsedResult[T]` — a runtime-identical `AgentResult`
  subclass with a typed `parsed` accessor; `AgentResult` itself stays
  non-generic. Non-conforming payloads yield `finish_reason="failed"`, the
  adapters' own structured-output convention.
- `PermissionProfile` accepts string literals for `mode`/`filesystem`
  ("strict", "read-only", ...) and coerces them to real enum members at
  construction; unknown values raise `ValueError` listing the vocabulary.
  Previously a bare string silently matched none of the adapters' identity
  checks and ran at the default posture.

## 0.3.0 - 2026-07-02

### Added

- Codex runtimes can now opt into reusable SDK process lifecycle with
  `CodexAgentRuntime(reuse_process=True)`, `await runtime.aclose()`, or
  `async with CodexAgentRuntime(..., reuse_process=True)`. Reuse keeps the Codex
  app-server process alive across compatible tasks without implicitly reusing
  Codex threads or sessions.
- Claude and Antigravity runtimes can now opt into adapter-owned SDK process
  lifecycle with the same `reuse_process=True`, `aclose()`, and async context
  manager shape. Claude reuses `ClaudeSDKClient` while preserving per-task
  stream session IDs; Antigravity only reuses for explicit conversation IDs
  because its SDK process is conversation-scoped.
- The SDK evolution agent now enables vendor process reuse for multi-stage
  SDK-backed runs and closes internally owned runtimes when the run exits.
- `FinishReason` enum of the canonical `finish_reason` values, plus first-class
  `AgentTask.model` and `AgentTask.reasoning_effort` fields (keyword-only, so
  the positional layout that predates them is unchanged; the
  `metadata["model"]`/`metadata["reasoning_effort"]` aliases keep working).
  `model` is honored by all three adapters. `reasoning_effort` maps to the
  Claude and Codex `effort` options; Antigravity has no reasoning-effort
  control and rejects the field with a typed error instead of silently
  ignoring it.
- Third-party runtime kinds: `AgentRuntimeKind.coerce` and the registry accept
  namespaced strings (e.g. `"x-myorg-agent"`), and `runtime_kind_value()`
  returns the wire form of either shape.
- Tool observability parity: the Codex adapter emits `agent.tool.requested` /
  `agent.tool.completed` events, Claude tool audits carry `result_preview`, and
  Antigravity audits are recorded per call rather than collapsed by tool name.
- Claude reports the effective vendor permission mode in
  `AgentResult.metadata["permission_mode"]`, and the Codex/Antigravity adapters
  record SDK kwargs dropped for compatibility in
  `AgentResult.metadata["dropped_options"]`.
- `docs/api-stability.md` documents the public surface, the 0.x compatibility
  policy, and the vendor SDK pinning policy.

### Changed

- BREAKING: the `AgentRuntime` protocol now requires `aclose()` and async
  context-manager support, and `kind` is typed `AgentRuntimeKind | str` so
  third-party runtimes can conform without forking the enum.
- BREAKING: mapping fields on `AgentTask`, `AgentResult`, and related models are
  copied at construction and read-only at the top level afterwards (in-place
  mutation of the mapping itself raises `TypeError`; the freeze is shallow, so
  nested containers are not copied or frozen); `dataclasses.asdict`,
  `copy.deepcopy`, `pickle`, and JSON serialization keep working.
- Claude: `CAUTIOUS` now maps to the vendor `default` permission mode instead of
  `acceptEdits` (it was looser than `DEFAULT`), and a `READ_ONLY` filesystem
  forces `plan` mode.
- Claude: an unsatisfied `output_schema` or an empty completion now returns
  `finish_reason="failed"` instead of silent success.
- Codex: `Usage` reports the executed turn rather than cumulative
  across-the-thread totals when resuming sessions.
- All adapters: `AgentResult.session_id` falls back to the task-supplied session
  handle when the SDK response omits one.
- Antigravity: explicit `vertex=True` takes precedence over ambient API keys,
  combining a `READ_ONLY` filesystem or `STRICT` mode with non-read-only
  `allowed_tools` is rejected instead of silently granted, and vendor stop
  reasons map to `max_tokens`/`failed` finish reasons.
- BREAKING: Antigravity deny-lists are now subtractive in every mode.
  `disabled_tools` means "enable everything else", which re-enabled write and
  destructive tools past the mode's baseline; now only `PERMISSIVE` (whose
  baseline is every tool) still takes that route, while `READ_ONLY`/`STRICT`
  get the read-only toolset minus the denied tools and `DEFAULT`/`CAUTIOUS`
  the nondestructive toolset minus the denied tools.
- Vendor SDK dependencies now carry pre-1.0 upper bounds (`claude-agent-sdk<0.3`,
  `openai-codex<0.2`, `google-antigravity<0.2`) so a breaking upstream minor
  cannot reach fresh installs before adapters are revalidated.
- BREAKING: permission-critical SDK options fail closed under vendor drift. If
  the installed SDK cannot accept Claude's `permission_mode` (or a requested
  tool allow/deny list), Codex's `sandbox`/`approval_mode`, or Antigravity's
  `capabilities`/`policies`/workspace scoping, `run()` raises
  `UnsupportedTaskInputError` instead of silently running under the SDK's
  default (more permissive) posture. A requested `budget_usd` fails closed the
  same way if the installed Claude SDK stops accepting `max_budget_usd`, so a
  spend cap can never silently vanish. Non-security drift is still tolerated
  and recorded in `AgentResult.metadata["dropped_options"]`.

- Installation docs now lead with `agent-runtime-kit[all]` for the easiest
  full-provider setup and explain provider extras as dependency isolation, not a
  separate API.
- README and package metadata now include clearer About copy and searchable
  tags for agent runtime, coding-agent, Claude Code, Codex, Antigravity, MCP,
  typed Python, and async Python use cases.
- The source distribution now allowlists individual public docs instead of the
  whole `docs/` directory.

### Removed

- Removed the stale internal publish checklist from public documentation.
- BREAKING: removed the dead `AgentCapabilities.sdk_turn_limit` field (no
  adapter ever read it).

### Fixed

- Reused vendor SDK clients are evicted when a run is interrupted or cancelled
  mid-flight, and `aclose()` no longer races an in-flight run on the same
  runtime instance.
- Codex: a turn ending in the SDK's non-terminal `inProgress` status — or any
  future unknown status — now fails closed as `finish_reason="failed"` instead
  of reading as success with partial output.
- Codex: `Usage.input_tokens` now excludes cached input tokens, which are
  reported separately in `cache_read_tokens` (matching the documented `Usage`
  contract and the Antigravity adapter) instead of being double-counted across
  both fields.
- Event redaction now covers camelCase secret keys (e.g. `accessToken`) and
  separator-less ones (e.g. `accesstoken`, `SESSIONTOKEN`) while keeping plural
  usage counters (`inputTokens`, `totaltokens`) visible, and the event
  sanitizer bounds recursion depth and detects reference cycles so pathological
  metadata cannot abort a run.
- SDK evolution example: inspecting candidate SDK versions (which pip-installs
  and imports freshly downloaded upstream code) is now opt-in via
  `--inspect-candidates` and runs in a credential-scrubbed environment — and
  the behavior probes now honor the same gate and scrub instead of installing
  candidates unconditionally with the caller's full environment (skipped
  candidates are recorded explicitly). `--draft-pr` no longer fails when the
  report directory is gitignored.
- SDK evolution example: release-note links extracted from fetched pages are
  only followed when they resolve to `https://github.com` (a protocol-relative
  href in user-generated discussion markup could otherwise trigger an off-site
  request), and a configured-but-failing GitHub GraphQL token now surfaces on
  the source instead of silently downgrading to the unauthenticated scrape.

## 0.2.0 - 2026-06-23

### Added

- Added the local SDK evolution agent example, including runtime-backed
  direction analysis, architecture decision, reviewer stages, report generation,
  and optional draft PR creation.
- Added release-note collection, candidate API snapshots/diffs, behavior probes,
  current-state promotion manifests, and deterministic implementation gates for
  SDK update runs.
- Added documentation for running the SDK evolution agent locally with supported
  vendor credentials and reviewing generated evidence.

### Changed

- Updated the lockfile to the resolver-selected current Claude and Antigravity
  SDK versions after the evolution agent validated adapter-contract behavior:
  `claude-agent-sdk` 0.2.106 and `google-antigravity` 0.1.4.
- SDK evolution current-state manifests now record repo-relative checked-in
  artifact paths rather than machine-local absolute paths.

## 0.1.1 - 2026-06-11

### Fixed

- **Codex approval-mode mapping was inverted** and is now corrected. `STRICT` and
  `CAUTIOUS` map to `deny_all` (never escalate beyond the sandbox); `DEFAULT` and
  `PERMISSIVE` map to `auto_review` (escalations are auto-adjudicated). Previously a
  `STRICT` caller could have escalations auto-approved and a `PERMISSIVE` caller had
  them hard-denied — exactly backwards.
- Antigravity MCP stdio server configuration no longer crashes: the required `name`
  field is now passed to the SDK model.
- The `mypy` strict gate now passes identically in core-only and all-extras
  environments (per-module import overrides replace inline ignores).
- Claude reports `finish_reason="max_turns"` when a turn is truncated by the
  max-turns limit instead of a generic failure.
- Codex honors `TurnResult.status`: a `failed` or `interrupted` turn maps to the
  matching `finish_reason` and surfaces the structured error message instead of being
  reported as success.

### Changed

- **Antigravity DEFAULT permission posture is now safer.** With no `allowed_tools`,
  `DEFAULT` (and `CAUTIOUS`) now use the nondestructive toolset (no `run_command`)
  instead of granting all tools plus an allow-all policy. `STRICT` (or any read-only
  filesystem) uses the read-only toolset with no `allow_all` policy; `PERMISSIVE`
  keeps all tools.
- **Unsupported task fields now raise `UnsupportedTaskInputError` instead of being
  silently ignored.** Codex rejects `allowed_tools`, `disallowed_tools`, `budget_usd`,
  and `permissions.network` (MCP was already rejected); Antigravity rejects
  `budget_usd` and `permissions.network`, and rejects combining an allow-list with a
  deny-list (the SDK requires them to be mutually exclusive); Claude rejects
  `permissions.network`. Only Claude maps `budget_usd`.
- Missing-SDK and missing-credential paths now raise the typed
  `AgentRuntimeUnavailableError` instead of a bare `RuntimeError`.
- Antigravity session and app-data storage moved from a world-shared
  `/tmp/agent-runtime-kit` path to `$XDG_CACHE_HOME/agent-runtime-kit` (default
  `~/.cache/agent-runtime-kit`, created `0o700`), overridable via
  `AntigravityAgentRuntime(data_dir=...)`. Sessions now survive reboots and are not
  exposed to other users on multi-user machines.
- Antigravity maps `disallowed_tools` to `CapabilitiesConfig.disabled_tools` and
  validates tool names against the `BuiltinTools` enum, raising a typed error for an
  unknown name instead of leaking a raw validation error.
- Build now requires `hatchling>=1.26` (for the PEP 639 `license = "MIT"` string),
  and the deprecated `License :: OSI Approved :: MIT License` classifier was removed.

### Added

- Claude streaming is now real: incremental output deltas and
  `tool_requested`/`tool_completed` events are emitted while the SDK runs.
- Codex tool audits are now produced, parsed from `TurnResult.items` (command
  executions, MCP tool calls, dynamic tool calls, and web searches).
- Claude records vendor-option kwargs it had to drop due to SDK drift in
  `AgentResult.metadata["dropped_options"]`, keeping silent omissions observable.
- A continuous-integration workflow runs `ruff`, `mypy`, and `pytest` across
  Python 3.10–3.13 in both the core-only and all-extras dependency lanes, and the
  PyPI publish workflow now gates on a test job before building.
- `tests/test_sdk_contract.py` introspects the real vendor SDK surfaces and
  auto-skips when the SDKs are not installed.
- An sdist allowlist ensures only `src`, `tests`, `docs`, `examples`, `README.md`,
  `LICENSE`, and `pyproject.toml` are packaged for PyPI (internal planning
  artifacts, `uv.lock`, and caches are no longer shipped).

## 0.1.0

- Initial release: one typed async runtime API for the Claude, Codex, and
  Antigravity agent SDKs, with capability diagnostics, event sinks, and adapters.
