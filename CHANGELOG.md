# Changelog

All notable changes to **AgentLang** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] — 2026-12-17

### General Availability (GA)
- **Production Release `v1.0.0`**: Marks the first stable, production-ready General Availability release of **AgentLang**, consolidating all features from `beta.1`–`beta.3` and all stability, security, and error-recovery fixes from `rc.1`–`rc.2`.
- **Core Capabilities**:
  - Statically-checked DSL, Lexer, Parser, Semantic Analyzer, and Stack-Based Bytecode VM (`.agtc`) with compile-time peephole optimization (`BytecodeOptimizer`), disassembler (`agent disasm`), and execution profiler (`agent run --profile`).
  - Deno-style security sandboxing (`--allow-net`, `--allow-fs`, `--allow-env`, `--allow-terminal`, `--strict`, `--dlp` output redaction) enforced uniformly across both AST interpretation and `.agtc` bytecode execution.
  - Full Standard Library (`@stdlib/text`, `json`, `math`, `time`, `collections`, `crypto`, `rag`, `env`, `data`/`db`) with trim-safe `Utf8JsonWriter` serialization.
  - Language Server Protocol (`agent lsp`), VS Code extension scaffolding (`agent lsp --vscode`), canonical formatter (`agent fmt`), HTTP/SSE Microservice Gateway (`agent serve --http`), and OpenAPI 3.0.3 schema CRUD.
- **Verification**: All **276 tests (258 unit + 18 integration, 100% pass rate)** passing on .NET 10.

## [1.0.0-rc.2] — 2026-11-25

### Fixed & Hardened (Zero New Features — Release Candidate 2)
- **CLI `--dlp` Output Redaction & `-o` Output Recovery (`Program.cs`)**: Wired `--dlp` into execution stdout, streaming output, and file output via `DlpSanitizingTextWriter` (buffering split tokens and multi-line private key blocks before redacting secrets). Fixed `-o` / `--output` missing-argument validation, automatic parent directory creation, and `try/finally` output preservation on partial failures. Added missing file and syntax error checks to `agent eval`.
- **AST Interpreter & Bytecode VM Parity (`AgentLangRuntime.cs`, `BytecodeExecutor.cs`)**: Added modulo-by-zero exception parity (`% 0` now raises structured `AGT303` / `VM-DIV-ZERO` instead of returning `double.NaN`). Aligned `AgentLangRuntime.IsTruthy` with Bytecode VM semantics so `long 0L`, `float 0`, `decimal 0`, and empty collections evaluate as falsy.
- **Bytecode Limit Enforcement & Corrupt Binary Safety (`AgentVirtualMachine.cs`, `BytecodeExecutor.cs`, `BytecodeModel.cs`)**: Enforced `VmOptions.MaxInstructions` and `ExecutionTimeout` during `.agtc` bytecode execution and fixed `CancellationTokenSource` disposal leaks in `ExecuteAsync`. Validated `.agtc` binary counts, stream truncation, jump targets, constant/symbol indices, operand counts, and unknown opcodes cleanly (`InvalidDataException` / `AgentLangRuntimeException`).
- **Standard Library & Trimmed-Binary Safety (`StandardLibrary.cs`, `SchemaEntityStore.cs`)**:
  - Replaced reflection-based `JsonSerializer.Serialize` in `json.stringify` with trim-safe `Utf8JsonWriter` via `SchemaEntityStore.WriteJsonValue` (hardened with `NaN`/`Infinity` handling, non-generic `IDictionary` support, and depth `<= 64` cycle guard).
  - Wrapped `json.parse` errors in `AgentLangRuntimeException` (`STD-JSON-ERR`), `text.matches` invalid regex / timeout (1s ReDoS cap) in `STD-REGEX-ERR` / `STD-REGEX-TIMEOUT`, and fixed `text.replace` crashing with `ArgumentException` on empty search strings.
  - Hardened `math.*` and `collections.slice` numeric conversions with `CultureInfo.InvariantCulture` and clamped `math.round` decimals (`0..15`).
- **HTTP Gateway & LSP Server Error Recovery (`AgentHttpServer.cs`, `AgentLspServer.cs`, `LspTransport.cs`)**: Fixed malformed JSON on `/api/v1/run`, `/api/v1/resume`, and entity endpoints returning HTTP `500` instead of `400 Bad Request`; added syntax diagnostic errors to `/api/v1/stream` SSE error stream; wrapped LSP message dispatching so malformed JSON (`-32700`) or invalid params (`-32602`) emit JSON-RPC errors without crashing `RunAsync`; capped `LspTransport` header/payload sizes.
- **Watcher Async-Void Guard (`WatchCommand.cs`)**: Added exception recovery around the `FileSystemWatcher.Changed` async event handler.
- **Test Suite Expansion**: Added `V100RC2Tests.cs` bringing test coverage to **276 passing tests (258 unit + 18 integration, 100% pass rate)**.

## [1.0.0-rc.1] — 2026-11-24

### Fixed & Hardened (Zero New Features — Release Candidate 1)
- **Bytecode Security Sandboxing Parity**: Fixed missing `SecurityEngine.AuthorizeAsync` check for `env.*` and `env_*` inside `BytecodeExecutor`, ensuring pre-compiled `.agtc` bytecode enforces ambient sandbox flags (`--deny-env`, `--strict`) identically to AST interpretation.
- **HTTP Server CORS Methods**: Added `PUT` and `DELETE` to `Access-Control-Allow-Methods` in `AgentHttpServer`, enabling full cross-origin REST CRUD integration for browser web apps.
- **Bytecode Optimizer Control Flow Safety**: Hardened `BytecodeOptimizer` to detect all `Jump*` targets and prevent constant folding across jump boundaries, plus added constant pool index bounds checks.
- **Time Module Resilience**: Hardened `time.format` to accept `double`, `int`, and `long` timestamps with invariant culture formatting and `FormatException` fallback. Clamped `time.sleep_ms` (`0` to `300,000` ms).
- **CLI Sandbox Flag Precedence**: Fixed flag evaluation in `agent run` so that deny flags (`--deny-*`) take precedence over allow flags, and supported `--sandbox=strict` and `--sandbox:strict` syntax.
- **Security Engine Input Validation**: Guarded against null or empty capability strings in `PermissionPolicy.Evaluate` and `SecurityEngine.AuthorizeAsync`.
- **Test Suite Expansion**: Added `V100RC1Tests.cs` bringing test coverage to **268 passing tests (250 unit + 18 integration, 100% pass rate)**.

## [1.0.0-beta.3] — 2026-11-24

### Added & Completed
- **CLI Security Sandbox & Permission Guardrails (`agent run`)**: Added fine-grained capability flags `--allow-net`, `--allow-fs`, `--allow-env`, `--allow-terminal`, `--allow-all`, paired `--deny-*` inverses, and `--strict` / `--sandbox strict` mode. Integrated with `SecurityEngine.CreateSandboxPolicy` and `GlobalPolicy` to provide host-level ambient sandboxing across both source execution and pre-compiled `.agtc` bytecode.
- **Runtime Environment Access Guardrails**: Integrated `SecurityEngine.AuthorizeAsync` for `@stdlib/env` / `env.*` module accesses and `env_get` / `env_has` invocations, enforcing `--deny-env` and strict sandbox boundaries.
- **Standard Library Parity & Micro-Helpers**:
  - `@stdlib/time`: Added `time.format(ts, fmt)` supporting custom date/time formatting, `time.sleep_ms(ms)` for delay/polling intervals, and `time.iso()` (ISO 8601 string alias).
  - `@stdlib/math`: Added `math.pow(base, exp)` and `math.sqrt(val)`.
  - Global function aliases: Added `time_format`, `time_iso`, `sleep_ms`, `pow`, `math_pow`, `sqrt`, and `math_sqrt` to `StandardLibrary.TryInvoke`.
- **Cross-Component Version Alignment**: Synchronized CLI, `AgentHttpServer`, `AgentLspServer`, and `VsCodeExtensionGenerator` to `1.0.0-beta.3`.
- **Final Beta Verification**: Final beta release before Release Candidate 1 (RC1), locking in existing features with zero breaking changes.

## [1.0.0-beta.2] — 2026-11-24

### Added & Completed
- **Standard Library Completion (`@stdlib/env` & Collection Helpers)**: Added `EnvModule` (`env.get`, `env.has`, `env.all` and global `env_get`, `env_has`), completing the built-in modules declared in the compiler. Added `collections.unique(list)`, `collections.slice(list, start, count)`, and `text.index_of(text, sub)`.
- **Bytecode Peephole Optimizer (`BytecodeOptimizer`)**: Added compile-time constant folding for arithmetic (`+`, `-`, `*`, `/`), string concatenation, comparisons, and unary operations (`-`, `!`), plus redundant `Nop` compaction with automatic jump target remapping.
- **Compiler Re-entrancy**: Fixed `BytecodeCompiler` module instance reuse across multiple compilation passes, ensuring clean module state per compile invocation.
- **VS Code Extension Scaffolding & TextMate Grammar (`agent lsp --vscode` / `--grammar`)**: Added `VsCodeExtensionGenerator` producing `package.json`, `language-configuration.json`, and standard TextMate grammar `agentlang.tmLanguage.json` for one-click VS Code syntax highlighting and editor setup.
- **CLI Output Redirection (`agent run -o <file>` / `--output <file>`)**: Implemented `TeeTextWriter` to stream execution output to stdout while simultaneously writing to a designated output file.
- **Test Suite Expansion**: Added `V100Beta2Tests.cs` bringing test coverage to **257 passing tests (239 unit + 18 integration, 100% pass rate)**.

## [1.0.0-beta.1] — 2026-11-16

### Added & Completed
- **Bytecode Disassembler & Inspector (`agent disasm` & `compile --disasm`)**: Added `BytecodeDisassembler` for human-readable disassembly of compiled `.agtc` bytecode binaries, rendering the header, Constant Pool (type tags and values), Symbol Table, and full instruction stream with offsets, line numbers, opcodes, operands, and contextual annotations.
- **Execution Profiling (`agent run --profile`)**: Added `BytecodeExecutionMetrics` to `BytecodeExecutor` and `AgentVirtualMachine` tracking total executed instructions, elapsed runtime milliseconds, peak stack depth, and per-opcode frequency breakdowns.
- **Unified Canonical Code Formatter (`AgentCodeFormatter`)**: Extracted a centralized formatter under `AgentLang.VM.Formatting.AgentCodeFormatter` shared between the Language Server Protocol (`textDocument/formatting`) and the CLI, adding the `agent fmt` command alias alongside `agent format`.
- **LSP Protocol Upgrades & Version Alignment**: Synchronized `AgentLspServer` version, capabilities, and document formatting with the canonical formatter.
- **Test Suite Expansion**: Added `V100Beta1Tests.cs` bringing test coverage to **252 tests (234 unit + 18 integration, 100% pass rate)**.

## [0.9.2] — 2026-11-12

### Added
- **Schema-Backed Persistent Entity Store & Data Module (`data.*` / `db.*`)**: Added `SchemaEntityStore` enforcing schema field types, required constraints, numeric `min`/`max`, and `regex` patterns (`[AL-DATA-001]`) with JSON persistence under `.agent/data/{Schema}.json` and optional RBAC enforcement via `SecurityEngine`.
- **Auto-Generated REST CRUD API & Live OpenAPI 3.0.3 Spec**: `AgentHttpServer` now exposes `GET /openapi.json`, `GET /api/v1/entities`, and full CRUD endpoints (`/api/v1/entities/{schema}` and `/{id}`) for every loaded `schema`. CLI `agent serve --http <port> [script.agt]` accepts an optional startup script to serve schemas immediately.
- **Bytecode VM Parity (`.agtc`)**: Upgraded `BytecodeCompiler`, `AgentOpCode`, and `BytecodeExecutor` with `DefineAgent`, `GetMember`, `CallFunc`, `MakeList`, `MakeMap`, `while`/`for` loops, full comparison/logical/unary operators, and real `AgentReActEngine.SolveAsync` execution (replacing the previous agent placeholder).
- **Zero-Reflection Trim-Safe JSON Across Core Paths**: Converted `AgentHttpServer`, `ProjectConfig`, `ProjectManager`, `RestModelProviders` (OpenAI, Gemini, Anthropic, DeepSeek), and `OllamaModelProvider` to `Utf8JsonWriter`/`JsonDocument`, verified with `PublishTrimmed=true` smoke tests.
- **Test Suite Expansion**: Added `V092Tests.cs` bringing the solution to **246 passing tests (228 unit + 18 integration, 100% pass rate)**.

## [0.9.1] — 2026-11-12

### Added & Improved
- **Trim-Safe JSON Diagnostics (`Utf8JsonWriter`)**: Refactored `SourceText.FormatDiagnosticsJson` and `CheckCommand` to use zero-reflection `Utf8JsonWriter`, enabling `agent check --json` to run reliably in trimmed self-contained single-file binaries (`12.36 MB`).
- **Reproducible Benchmarks (`benchmarks/benchmark.ps1`)**: Added an automated benchmark suite measuring exact self-contained trimmed & ReadyToRun binary sizes, startup latency, 24-file static check timing, and `.agtc` bytecode compilation output.
- **GitHub Actions CI & Binary Release Pipeline (`.github/workflows/ci.yml`)**: Automated unit/integration testing across Ubuntu and Windows plus cross-platform standalone binary builds (`win-x64`, `linux-x64`, `osx-arm64`) attached to tagged releases.
- **Focused Documentation**: Streamlined `README.md` around the 4 verified architectural pillars, fixed quickstart paths (`examples/hello-agent/main.agent`), added subsystem maturity transparency, and moved the full reference guide to `docs/FEATURES.md`.
- **Doctor Output Alignment**: Updated `DoctorCommand` provider diagnostics to accurately reflect fail-fast unconfigured API key behavior.

---

## [0.9.0] — 2026-11-06

### Added
- **AI & Human-Readable Diagnostics Engine**:
  - **Machine-Readable Diagnostics (`--json` / `--format json`)**: `agent check [path] --json` emits structured JSON diagnostics containing `code`, `severity`, `message`, `file`, `line`, `column`, `length`, `snippet`, and `suggestion` designed for automated ingestion and fixes by AI agents and IDE tooling.
  - **Standardized Error Architecture**: Diagnostics and authentication errors include distinct identifiers (`[AL-AUTH-001]` through `[AL-AUTH-004]`, `[AL2006]`, `[AL-IMPORT-201]`) visible in both formatted headers and structured outputs.
  - **Actionable Remediation Guidance**: Detailed "How to fix" hints specify exact environment variables and `agent.config.json` fields.
- **Fail-Fast & Zero-Mock Authentication**:
  - Eliminated silent mock fallback responses in production CLI execution: missing credentials for OpenAI, Gemini, Claude, or DeepSeek trigger immediate, descriptive failure with explicit setup instructions.
  - Preserved deterministic offline mock testing for test suites and CI/CD via explicit `AllowMockFallback`.
- **Real-Time Token Streaming Engine (Word-by-Word Like ChatGPT)**:
  - **`IModelProvider.StreamAsync`**: Progressive asynchronous token streaming across all model providers.
  - **Frontier Provider Streaming**: Native SSE streaming for OpenAI (`stream: true`), DeepSeek, Anthropic Claude (`content_block_delta`), Google Gemini (`streamGenerateContent?alt=sse`), and Ollama NDJSON.
  - **Interactive Terminal Streaming**: `agent chat` and `agent run --stream` output tokens progressively to the console in real-time as they generate.
  - **HTTP Server SSE Endpoint**: `agent serve --http` streams live token events via Server-Sent Events (`text/event-stream`) on `/api/v1/stream`.
- **Multi-File Imports & Package Ecosystem**:
  - **Cross-File Symbol Resolution**: `SemanticAnalyzer` parses imported files and resolves declared agents, teams, swarms, tools, and functions across the module tree.
  - **Module Package Resolution**: `import` supports local relative paths (`./tools.agent`) and package modules (`./agent_modules/<package>/main.agent`).
  - **Package Management CLI (`agent install`)**: Restores and synchronizes dependencies from `agent.config.json` into `./agent_modules/` and updates `agent.lock` with SHA-256 integrity checksums.
  - **Dependency Tracking**: Added `dependencies` dictionary to `ProjectConfig`.
- **Testing**:
  - Added `V090Tests.cs` covering JSON diagnostics, fail-fast authentication, token streaming, SSE formatting, multi-file imports, and dependency management.
  - Test suite expanded to **241 tests** (223 unit tests + 18 integration tests) with a **100% pass rate**.

---

## [0.8.2] — 2026-11-03

### Added
- **Core Standard Library Expansion (`AgentLang.Runtime.Stdlib`)**:
  - **`text` / String Utilities**: `trim()`, `split()`, `join()`, `replace()`, `to_lower()`, `to_upper()`, `starts_with()`, `ends_with()`, `contains()`, `len()`. Available both as module calls (`text.trim(s)`) and concise global primitives (`trim(s)`).
  - **`json` Utilities**: `json.parse(str)`, `json.stringify(obj)`, and non-throwing `json.is_valid(str)` with recursive conversion to native dictionary and list primitives.
  - **`math` Utilities**: `math.min(a, b)`, `math.max(a, b)`, `math.round(num, decimals)`, `math.abs(num)`, `math.clamp(val, min, max)`, `floor()`, `ceil()`.
  - **`time` Utilities**: `time.now()` (ISO 8601 UTC), `time.timestamp()` (epoch ms), and `time.elapsed_ms(startTime)`.
  - **`collections` Utilities**: `collections.len(coll)`, `collections.contains(coll, item)`, `collections.join(coll, delim)`, `collections.append(coll, item)`, `collections.reverse(coll)`.
- **Project Configuration System (`agent.config.json` / `agent.json`)**:
  - `ProjectConfig`: Project metadata, default model configuration (`default_model`), global execution timeouts (`timeout`), budget limits (`budget_limit_usd`), and environment variables (`env`).
  - Added CLI command `agent init [name]` to scaffold a standard project configuration file.
  - Automatic discovery: CLI commands (`run`, `check`, `transpile`, `compile`) discover and apply configuration automatically from current or parent directories.
- **Human-Friendly Compiler Diagnostics ("Did You Mean?")**:
  - Rust-style CLI diagnostic output with source line preview, line number margins, exact column carets (`^^^^`), and contextual suggestions (`= suggestion: did you mean '...'?`).
  - Levenshtein-based typo tolerance for tool names, agent names, permissions, and built-in modules.
  - Linter warnings: `AL1002` for empty agents without tools/tasks.
- **First-Class Native DeepSeek Provider (`DeepSeekModelProvider`)**:
  - Native integration with the DeepSeek API endpoint (`https://api.deepseek.com/chat/completions`) using `DEEPSEEK_API_KEY`.
  - Supports `deepseek-v4`, `deepseek-v4.1-flash`, `deepseek-chat`, and `deepseek-reasoner`.
- **Frontier Catalog Completeness**:
  - Official Google Gemini 4 (`gemini-4-argon`, `gemini-4-carbon`), Gemini 3.8 (`gemini-3.8-flash`, `gemini-3.8-live`).
  - Official OpenAI GPT-6 (`gpt-6-astra`, `gpt-6.1-sol`, `gpt-6-luna`), `o4-mini`, `o3-pro`.
  - Official Anthropic Claude 5.5 (`claude-opus-5.5`, `claude-sonnet-5.5`, `claude-haiku-5.5`), `claude-fable-5.1`.
  - Official Meta Llama 4 (`llama-4-maverick`, `llama-4-scout`).
  - Clean aliases (`argon`, `carbon`, `gemini4`, `astra`, `gpt6`, `sol`, `luna`, `claude5`, `opus5`, `fable`, `deepseek`, `deepseek4`, `llama4`).
- **LSP Server Advanced Tooling (`AgentLang.VM.Lsp`)**:
  - **Rename Symbol (`textDocument/rename`)**: Renames agents, schemas, workflows, or variables across the entire file with exact word-boundary workspace edits.
  - **Find All References (`textDocument/references`)**: Locates all declarations and invocations of any symbol in the document.
- **Testing**:
  - Added `V082Tests.cs` (8 unit tests covering frontier catalog, DeepSeek provider, text/json/math/time standard library, project config, LSP rename, LSP references, and compiler diagnostics).
  - Test suite expanded to **233 tests** (215 unit tests + 18 integration tests) with a **100% pass rate**.

---

## [0.8.1] — 2026-10-28

### Added
- **Official Frontier LLM Lineup & Integration**:
  - Full native support for Google Gemini official production and preview models: `gemini-2.5-pro` (default), `gemini-2.5-flash`, `gemini-2.5-flash-lite`, `gemini-3.8-flash`, `gemini-3.1-pro-preview`, and `gemini-4-argon`.
  - Added official Google Gemini aliases: `gemini`, `gemini-pro`, `gemini-flash`, `gemini-flash-lite`, `gemini3`, `gemini-3-flash`, `gemini4`.
  - OpenAI Official Lineup: `gpt-4o` (default), `gpt-4o-mini`, `gpt-4.5-preview`, `o3-mini`, `o3`, `o1`, and `o1-mini`.
  - Anthropic Claude Official Lineup: `claude-3-7-sonnet` (default hybrid reasoning), `claude-3-5-sonnet`, `claude-3-5-haiku`, and `claude-3-opus`.
  - Official Open-Weights & DeepSeek API: `deepseek-chat` (DeepSeek-V3), `deepseek-reasoner` (DeepSeek-R1), Meta `llama-3.3-70b-instruct`, `llama-3.2-3b-instruct`, `mistral-large-latest`, `codestral-latest`, and `qwen-2.5-coder`.
- **LSP IDE Capabilities Enhancement (`AgentLang.VM.Lsp`)**:
  - **Go To Definition (`textDocument/definition`)**: Jump directly to declarations of agents, schemas, workflows, and pipelines across documents with exact character boundaries.
  - **Document Formatting (`textDocument/formatting`)**: In-process code formatting engine standardizing 4-space indentation, brace placement, and whitespace normalization.
  - **Code Actions & Quick Fixes (`textDocument/codeAction`)**: Emits `quickfix` workspace edits for compiler diagnostics, including automated remediation of duplicate schema field declarations (`AL0038`).
- **Hot-Reload File Watcher CLI Command (`agent watch`)**:
  - Added `agent watch <file.agt> [--run]` powered by `FileSystemWatcher` with 250ms debouncing.
  - Automatically performs semantic linting on file modifications and runs the agent pipeline in real-time when `--run` is passed.
- **Durable Workflow REST API Management & Filtering (`AgentLang.VM.Server`)**:
  - Query filtering for `GET /api/v1/durable?status=Suspended&workflow=ApprovalFlow` enabling fine-grained orchestration monitoring.
  - Single execution lookup: `GET /api/v1/durable/{id}`.
  - Execution cancellation/deletion: `DELETE /api/v1/durable/{id}`.
- **Testing**:
  - Added `V081Tests.cs` (7 unit tests covering Gemini 3.0 model resolution and aliases, LSP Go To Definition, Document Formatting, Code Action quick fixes, WatchCommand file evaluation, and filtered Durable REST endpoints).
  - Total test count expanded to **225 tests** (207 unit tests + 18 integration tests) with a **100% pass rate**.

---

## [0.8.0] — 2026-10-26

### Added
- **Language Server Protocol (LSP) Server (`AgentLang.VM.Lsp`)**:
  - `AgentLspServer`: Standard JSON-RPC 2.0 language server running over `stdio` with standard `Content-Length` framing (`LspTransport`).
  - Real-Time Diagnostics (`textDocument/publishDiagnostics`): Live background parsing and semantic analysis emitting error markers with exact 0-based LSP ranges and diagnostic codes (`AL0038`, `AL2003`, etc.).
  - IntelliSense Auto-Completion (`textDocument/completion`): Context-aware suggestions for keywords (`agent`, `schema`, `workflow`, `pipeline`, `state`, `goal`, `achieve`, `decide`), built-in models (`gpt-4o`, `claude-3-5-sonnet`, `llama3.2`, `mistral:7b`), tools, and declared symbols.
  - Interactive Hover Documentation (`textDocument/hover`): Markdown docstrings and signature details for language primitives and user-defined agents/schemas.
  - Document Outline & Breadcrumbs (`textDocument/documentSymbol`): Hierarchical outline of agents, schemas, fields, pipelines, and workflows.
  - CLI commands: `agent lsp` and `agent serve --lsp`.
- **Official VS Code Extension (`editors/vscode`)**:
  - Language definition for `.agt` and `.agent` files with TextMate grammar syntax highlighting (`syntaxes/agentlang.tmLanguage.json`).
  - Bracket matching, auto-closing pairs, and comment formatting (`language-configuration.json`).
  - Extension manifest (`package.json`) and developer documentation.
- **Testing**:
  - Added `V080Tests.cs` (7 unit tests covering LSP transport framing, initialization capabilities, semantic diagnostics, completions, hover docs, document symbol hierarchy, and shutdown lifecycle).
  - Total test count expanded to **218 tests** (200 unit tests + 18 integration tests) with a **100% pass rate**.

---

## [0.7.0] — 2026-10-26

### Added
- **Durable Agent Execution & Suspension Engine (`AgentLang.VM.Durable`)**:
  - `DurableExecutionEngine`: Long-running agent execution lifecycle with pause/suspension (`Suspend`), state persistence, and deterministic resumption (`ResumeAsync`).
  - `DurableExecutionContext`: Immutable state snapshots capturing execution status (`Pending`, `Running`, `Suspended`, `Completed`, `Faulted`), suspension reason (`WaitForSignal`, `HumanApprovalRequired`, `TimerExpired`, `ExternalWebhook`), waiting signals, step index, variables, agent histories, and received signals.
  - `IDurableStateStore`: Pluggable state stores with `MemoryDurableStateStore` and `FileDurableStateStore` (persisted under `.agent/durable/`).
  - Signal-based wakeups: Resumes suspended workflows upon receiving matching `ExecutionSignal` without losing memory or execution graph progress.
  - Seamlessly exposed on `AgentVirtualMachine.Durable`.
- **HTTP Web Microservice Gateway & Server (`agent serve --http [port]`) (`AgentLang.VM.Server`)**:
  - `AgentHttpServer`: High-performance, zero-dependency async HTTP microservice server built on .NET `HttpListener`.
  - Configurable port support (`agent serve --http [port]` or `--port <number>`, default `8080`).
  - Standard REST & SSE endpoints:
    - `POST /api/v1/run`: Executes code and returns JSON execution status, output, and variables.
    - `POST /api/v1/stream`: Real-time streaming via Server-Sent Events (SSE) emitting token and execution events.
    - `POST /api/v1/resume`: Resumes suspended durable workflows with signal payloads.
    - `GET /api/v1/status`: Health check, active execution telemetry, and durable workflow overview.
    - `GET /api/v1/durable`: Queries active, suspended, and completed durable executions.
  - **Embedded Web Playground (`/` and `/playground`)**: Modern, responsive dark-mode interactive web dashboard for writing `.agt` code, triggering runs, streaming SSE events, and inspecting durable workflows.
- **Testing**:
  - Added `V070Tests.cs` (7 comprehensive unit and integration tests covering start/complete, suspend/resume across steps, file persistence/reloading, HTTP server status/playground, code execution endpoint, and HTTP-driven workflow resumption).
  - Total test count expanded to **211 tests** (193 unit tests + 18 integration tests) with 100% pass rate.

---

## [0.6.9] — 2026-10-26

### Added
- **First-Class Native Schema Declarations (`schema`)**:
  - Added native `schema` keyword, Lexer token (`TokenType.Schema`), AST nodes (`SchemaDeclarationNode`, `SchemaFieldNode`), and Parser support.
  - Declarative typed contract fields (`string`, `int`, `float`, `bool`, objects) with array support (`[type]`).
  - In-line constraints: `min`, `max`, `regex`, and `required`.
  - Semantic analysis validation with duplicate field detection diagnostic (`AL0038`).
  - Automatic AST-to-Runtime compilation via `SchemaAstExtensions.ToStructuredSchema()`.
  - Scoped runtime registration via `AgentLangRuntime.SchemaDefs`, making schemas directly usable for structured agent outputs.
- **Smart Cascading LLM Gateway & Circuit Breaker (`AgentLang.Models.LlmGatewayRouter`)**:
  - `LlmGatewayRouter`: Automatic model failover with ordered priority fallback chains across different providers (OpenAI, Anthropic, Gemini, Ollama, custom).
  - `ProviderHealth` telemetry: Tracks request counts, token metrics, latency averages, and consecutive failure counts.
  - Built-in 3-state Circuit Breaker (`Closed`, `Open`, `HalfOpen`) with configurable failure thresholds and cooldown periods to eliminate rate-limit cascades.
  - Exposed directly on `AgentVirtualMachine.Gateway`.
- **First-Class Native Local LLM Provider (`OllamaModelProvider`)**:
  - Native integration with Ollama for zero-cost, private, offline, air-gapped agent operations.
  - Auto-handling of popular open-weights models (`llama3`, `mistral`, `deepseek`, `qwen`, `phi`, `gemma`, `codellama`, and `ollama/*`).
  - Full parameter mapping (`temperature`, `system`, `prompt`) and token usage tracking.
  - Registered by default in `ModelRegistry`.
- **Testing**:
  - Added `V069Tests.cs` (12 comprehensive unit tests covering Native Schema AST parsing, Semantic checks, StructuredSchema conversions, Ollama local provider, LLM Gateway cascading fallback, Circuit Breaker state transitions, and Runtime integration).
  - Total test count expanded to **204 tests** (186 unit tests + 18 integration tests) with 100% pass rate.

---

## [0.6.8] — 2026-10-24

### Added
- **Hierarchical Task Planning & Decoupled Execution Engine (`AgentLang.VM.Planning`)**:
  - `PlanAndExecuteEngine`: Decouples macro-strategy generation from step execution. Manages directed dependency graphs (`TaskPlan`, `PlanStep`, `DependsOn`) with concurrent resolution of independent steps.
  - Dynamic `Replanner`: Catches runtime tool failures and dynamically synthesizes updated downstream steps without restarting long-horizon workflows.
  - `ReWooEngine` (Reasoning Without Observation): 3-phase execution architecture (Planner -> Worker -> Solver) using variable placeholders (`#E1`, `#E2`) for deterministic tool execution, reducing token consumption by up to 5x.
  - `TreeOfThoughtsEngine`: Multi-branch candidate exploration using Beam Search, heuristic scoring, and path pruning.
  - CLI Command: `agent plan "<goal>" [--tools <t1,t2>] [--execute]` for generating and executing task plan DAGs.
- **Multi-Modal Native Artifact Pipeline (`AgentLang.VM.Artifacts`)**:
  - `Artifact`: First-class immutable data entity with unique ID, MIME type, raw binary/text payloads, SHA-256 content hashes, and version lineages (`ParentArtifactId`).
  - `ArtifactStore`: Thread-safe, content-addressed storage managing text, JSON, and binary artifacts with automatic versioning and persistence under `.agent/artifacts/`.
- **Data Loss Prevention (DLP) & Fine-Grained Resource Access Control (`AgentLang.Security.Policy`)**:
  - `DataLossPrevention`: Automated scanning and redacting of sensitive credentials (OpenAI/Anthropic keys, GitHub tokens, AWS access keys, private keys, credit cards, bearer tokens, passwords, and emails).
  - Actions: `Redact` (`[REDACTED:...]`), `Mask` (`sk-***123`), and `Block` (throws `DlpSecurityViolationException`).
  - `ResourceAccessPolicy`: Path boundary traversal defense (`../` escaping) and domain whitelisting with wildcard support (`*.github.com`).
  - CLI flag: `agent run <file.agt> --dlp` to sanitize console output and execution logs.
- **Deterministic Testing Cassette System (VCR / Tool Replay) (`AgentLang.VM.Testing`)**:
  - `ToolCassette`: Records real tool executions and outputs into versioned JSON cassettes (`.agent/cassettes/`).
  - `CassetteRecorder`: Operates in `Record`, `Replay`, and `Auto` modes. Enables 100% deterministic, zero-cost, offline CI/CD regression testing for AI agents.
- **Testing**:
  - Added `V068Tests.cs` (14 comprehensive unit tests covering Plan-and-Execute, ReWOO, Tree of Thoughts, Artifacts, DLP scanning/redaction/blocking, Resource policies, and Cassette VCR replay).
  - Total test count increased to **192 tests** (174 unit tests + 18 integration tests), with a 100% pass rate.

---

## [0.6.7] — 2026-10-24

### Added
- **Graph-Based Workflow Orchestration (`AgentLang.VM.Graphs`)**:
  - `StateGraph<TState>` & `StateGraph`: Directed state graph execution runtime for building complex multi-step, cyclic, and parallel agent workflows.
  - Node registration with async cancellation-aware handlers (`AddNode`).
  - Conditional edge routing with router functions and explicit branch mappings (`AddConditionalEdge`).
  - Parallel fan-out and fan-in execution with custom join reducers (`AddParallelBranch`).
  - Cyclic refinement loops with `MaxCycles` safety guards and `StateGraphCycleLimitException` against runaway infinite execution.
  - Human-in-the-Loop (HITL) checkpoints with `InterruptBefore` and `InterruptAfter`, allowing execution inspection, state modification, and resumption (`ResumeAsync`).
  - Interactive Mermaid flowchart export (`ToMermaid()`) for direct rendering in documentation and UI.
- **Episodic & Entity Graph Memory (`AgentLang.VM.Memory`)**:
  - `EntityGraphMemory`: Knowledge graph memory engine storing entities, attributes, relations (`Source`, `Relation`, `Target`), confidence scores, and episodic interaction history.
  - Automated natural language relation extraction (`ExtractAndStoreFacts`) identifying concepts and relationships across sentences.
  - Multi-hop BFS subgraph exploration (`QuerySubgraph`) with configurable traversal depth.
  - Contextual knowledge recall (`RecallContext`) dynamically synthesizing relevant entity relationships into agent system prompts.
  - Full JSON persistence with `ExportJson()` and `ImportJson()`.
- **Strict Structured Schema Engine & Parser (`AgentLang.VM.Schemas`)**:
  - `StructuredSchema` & `SchemaBuilder`: Fluent API to declare strictly typed output schemas with types (`String`, `Integer`, `Float`, `Boolean`, `Array`, `Object`), constraints (`min`, `max`, `regex`), and descriptions.
  - Standard JSON Schema compiler (`ToJsonSchema()`) generating Draft 2020-12 specifications for LLM function calling and structured outputs.
  - `StructuredOutputParser`: Validates raw LLM responses against schemas with markdown code-fence extraction (`ExtractJson`) and constraint checking.
  - Autonomous `AutoRepair`: Self-corrects common LLM JSON syntax failures (trailing commas, unquoted object keys, single quotes, and missing closing braces/brackets).
- **Streaming Event Engine & CLI Streaming (`AgentLang.VM.Streaming`)**:
  - `AgentStreamChannel`: High-throughput async event channel producing `IAsyncEnumerable<AgentStreamEvent>` with backpressure.
  - Event types: `Token`, `Thought`, `ToolCallStart`, `ToolCallResult`, `NodeTransition`, `StatusChange`, `Error`, and `Complete`.
  - W3C Server-Sent Events (SSE) compliant formatter (`ToSseString()`).
  - `AgentVirtualMachine.StreamExecuteAsync`: Real-time streaming execution with step-by-step reasoning emission.
  - CLI flag: `agent run <file.agt> --stream` (or `-s`) for real-time streaming execution output in terminal and web consoles.
- **Testing**:
  - Added `V067Tests.cs` (19 comprehensive unit tests covering StateGraph cycles, branch routing, HITL interrupts, fan-out/fan-in reducers, Mermaid generation, entity extraction, graph recall, schema validation/repair, and streaming events).
  - Total tests increased to 178 tests (160 unit tests + 18 integration tests), 100% passing.

---

## [0.6.6] — 2026-10-24

### Added
- **Bytecode Intermediate Representation (IR) Engine (`AgentLang.VM.Bytecode`)**:
  - `AgentOpCode`: Full stack-based instruction set (`PushConst`, `LoadVar`, `StoreVar`, `Add`, `Sub`, `Mul`, `Div`, `CompareEq`, `Jump`, `JumpIfTrue`, `JumpIfFalse`, `CallAgent`, `CallTool`, `Print`, `Return`, `Halt`).
  - `AgentBytecodeModule`: Constant pool, symbol table, instruction stream, and binary `.agtc` serialization (`ToBytes` / `FromBytes`).
  - `BytecodeCompiler`: Compiles AST (`ProgramNode`) directly into optimized bytecode binaries.
  - `BytecodeExecutor`: High-speed virtual machine stack execution loop inside `AgentVirtualMachine`.
  - CLI: `agent compile <file.agt> [-o <out.agtc>]` and direct binary execution `agent run <file.agtc>`.
- **Hybrid Semantic Search & Semantic Prompt Caching (`AgentLang.VM.Memory`)**:
  - `HybridVectorStore`: Combines Dense vector embeddings with Sparse lexical search (BM25) using Reciprocal Rank Fusion (RRF).
  - `SemanticPromptCache`: High-speed fuzzy semantic caching with configurable similarity threshold (default `0.80`), cutting redundant LLM token costs.
- **Auto-Remediation & Self-Healing Loops (`AgentLang.VM.Resilience`)**:
  - `AutoRemediator`: Autonomous tool error recovery engine with `RemediationStrategy` (`InitialAttempt`, `RetryWithBackoff`, `FallbackTool`, `ReflectorRepair`).
  - `SelfHealingPolicy`: Configurable max attempts, tool fallback hierarchies, and argument reflector repair callbacks.
- **OpenAPI Dynamic Tool Generator (`AgentLang.Tools`)**:
  - `OpenApiToolGenerator`: Dynamically synthesizes native `CustomApiTool` instances from OpenAPI 3.0 / Swagger JSON specifications and registers them into `ToolRegistry`.
- **Multi-Agent Evaluation & Benchmark Harness (`AgentLang.VM.Eval`)**:
  - `BenchmarkDataset`: Test datasets loaded from JSON/JSONL with inputs, expected outputs, expected tool calls, and criteria.
  - `AgentBenchmarkRunner`: Runs agent evaluation, measures latency, tool call precision, and semantic similarity, producing markdown scorecard reports.
  - CLI command: `agent eval <file.agt> --dataset <data.json> [--agent <name>]`.
- **Testing**:
  - Added `V066Tests.cs` (8 comprehensive tests covering bytecode compilation/execution, hybrid search, semantic caching, auto-remediation, OpenAPI generation, and evaluation). Total: 141 unit tests + 18 integration tests = 159 tests (100% pass rate).

---

## [0.6.5] — 2026-10-23

### Added
- **Native Model Context Protocol (MCP) Client & Server (`AgentLang.VM.MCP`)**:
  - `McpClient`: Connect to external MCP tool servers via JSON-RPC 2.0 (stdio streams and in-memory test transports).
  - Protocol handshake (`initialize`, `notifications/initialized`, protocol version `2024-11-05`).
  - Tool discovery (`tools/list`), tool invocation (`tools/call`), resource listing and reading (`resources/list`, `resources/read`).
  - `McpToolBridge`: Seamlessly bridges external MCP tools directly into AgentLang's native `ToolRegistry`.
  - `McpServer`: Expose AgentLang agents and tools as a standard MCP server over stdio (`agent serve --mcp`), allowing Claude Desktop, Antigravity, or Cursor to use AgentLang agents directly as MCP tools.
- **Resumable State Checkpointing & Time-Travel Store (`AgentLang.VM.Checkpointing`)**:
  - `ExecutionCheckpoint`: Complete serializable snapshot of runtime variables, step indexes, agent conversation memories, and execution status (`Active`, `PausedWaitingApproval`, `Completed`, `Failed`).
  - `ICheckpointStore`: Storage backends including `MemoryCheckpointStore` and `FileCheckpointStore` persisting `.agtchk` JSON files under `.agent/checkpoints/`.
  - `CheckpointManager`: Checkpoint creation, listing, and state restoration into virtual machine instances (`RestoreCheckpointAsync`).
  - CLI command: `agent checkpoint [list | show <id>]`.
- **Multi-Agent Swarm Protocols & Consensus Engines (`AgentLang.VM.Swarm`)**:
  - `SwarmHandoffRouter`: Contextual task delegation between agents with return-on-completion synthesis (`ReturnOnComplete`).
  - `AgentConsensusEngine`: Multi-agent voting tally with `VotingStrategy` (`Majority`, `Weighted`, `Unanimous`) and threshold validation.
  - `DebateEngine`: Multi-round structured debates between opposing agents with moderator/judge final verdict synthesis.
- **Distributed Tracing & OpenTelemetry Observability (`AgentLang.VM.Observability`)**:
  - `TraceContext`: W3C TraceContext compliant (`00-{traceId}-{spanId}-{flags}`) with automatic parent-child propagation via `AsyncLocal`.
  - `AgentSpan`: Records span lifecycle, duration, prompt/completion token usage, and cost in USD.
  - Exporters: `ConsoleTraceExporter` (colored ASCII execution tree) and `JsonTraceExporter` (OpenTelemetry-compliant JSON files under `.agent/traces/`).
  - CLI flag: `agent run <file.agt> --trace` to visualize real-time span execution trees.
- **Testing**:
  - Added `V065Tests.cs` (8 comprehensive tests covering MCP client/server, checkpointing, swarm handoffs, consensus voting, debate protocol, and distributed tracing). Total: 133 unit tests + 18 integration tests = 151 tests (100% pass rate).

---

## [0.6.4] — 2026-10-22

### Added
- **Actor Model & Concurrency Engine (`AgentLang.VM.Actors`)**:
  - `AgentActor`: Isolated actor instances running asynchronous processing loops with dedicated `ActorMailbox` (lock-free unbounded channels).
  - `AgentActorSystem`: Actor lifecycle management, address lookup, async message passing (`AskAsync`, `TellAsync`, `SendAsync`), and broad broadcast dispatch (`BroadcastAsync`).
  - **Supervision & Fault Tolerance**: Configurable `SupervisionStrategy` (`Resume`, `Restart`, `Stop`) with automatic fault containment and restart counters.
- **Context Compaction & Token Caching (`AgentLang.VM.Optimization`)**:
  - `ContextCompactor`: Automated context compaction (`CompactHistory`) consolidating older conversation turns into unified system memos while preserving recent turns.
  - `EstimateTokens` and `PruneContext` for context window protection.
  - `TokenCache`: High-performance deterministic prompt and tool execution memory cache with TTL, hit/miss metrics, and hit-rate tracking.
- **Tool Scheduler & Rate Limiter (`AgentLang.VM.Scheduling`)**:
  - `RateLimiter`: Sliding-window request limiter preventing provider throttling and HTTP 429 errors.
  - `ToolScheduler`: Managed concurrency semaphore and rate-limited queue for smooth tool and model execution.
- **Micro-Agent Containerization**:
  - `ProjectManager.GenerateDockerFiles`: Automated generation of production-ready multi-stage `Dockerfile` and `.dockerignore`.
  - CLI command `agent docker [dir] [entry]` and `agent build --docker` flag.
- **Testing**:
  - Added `V064Tests.cs` covering actor communication, supervision restarts, context compaction, token caching, tool scheduling, and Docker generation (125/125 total passing tests).

---

## [0.6.3] — 2026-10-21

### Added
- **Agent Virtual Machine & Sandbox Execution Engine (`AgentLang.VM`)**:
  - Memory and execution isolation via `AgentVirtualMachine`.
  - Instruction cycle limit enforcement with `VmCycleLimitExceededException` (`VM101`).
  - Capability gating and sandboxing security violations via `VmSandboxViolationException` (`VM102`).
  - State snapshotting and restoration with `VmSnapshot` and JSON serialization (`ToJson` / `FromJson`).
- **Multi-File Modular Imports**:
  - Full support for `import "./module.agt"` and `import { Sym1, Sym2 } from "./module.agt"`.
  - Circular import detection and prevention (`MOD002`).
  - In-memory module scope caching for optimal performance.
- **Standard Library Packages (`@stdlib/*`)**:
  - `@stdlib/crypto`: `sha256`, `md5`, `uuid`, `random_token`.
  - `@stdlib/text`: `split`, `join`, `trim`, `matches`, `replace`.
  - `@stdlib/rag`: `chunk_text`, `similarity`.
- **Package Management & Bundling**:
  - Project manifest `agent.json` and lockfile `agent.lock` with SHA-256 integrity hashes.
  - CLI command `agent pack` bundling projects into distributable `.agtpkg` archives.

---

## [0.6.2] — 2026-10-21

### Added
- **Code Transpilers**:
  - Python Transpiler (`--target python`): Emits idiomatic Python code compatible with LangGraph and CrewAI.
  - TypeScript Transpiler (`--target ts`): Emits TypeScript code compatible with Vercel AI SDK.
- **Vector Store Memory**:
  - `VectorStoreMemory`: In-memory semantic vector store with cosine similarity retrieval, multi-lingual tokenization, and metadata filtering.
- **Reactive Event Engine**:
  - First-class event-driven agents via `on event(Payload) { ... }`.
  - Semantic decision blocks (`decide (log.content contains_suspicious_activity)`).
  - Safety actions: `block_ip`, `send_slack_alert`, `emit_reply`.
- **Dynamic Heuristic Generator**:
  - Replaced hardcoded response patterns with semantic intent analysis combining role, persona, and query context.

---

## [0.6.1] — 2026-10-21

### Added
- **Guardrails Engine**:
  - `guardrails { forbid: [...], require_format: Schema(...) }` block syntax.
  - Runtime enforcement with `GuardrailViolationException` (`AGT601`).
- **Token & Cost Budgeting**:
  - `budget max_tokens: N max_cost: C { ... }` block scoping.
  - Cumulative tracking and pre-call budget checks throwing `BudgetExceededException` (`AGT602`).
- **Human-in-the-Loop (HITL) Approvals**:
  - `transfer_to_human(reason, customer_id)` runtime escalation.
  - Non-blocking approval provider architecture.

---

## [0.6.0] — 2026-10-21

### Added
- **Agent Scripting DSL Overhaul**:
  - Modern official file extension `.agt` with full backward compatibility for `.agent`.
  - Top-level scripting (executing statements directly without requiring `main { }`).
  - Declarative agent syntax with `model`, `persona`, `strategy`, `tools`, `memory`.
  - First-class goals (`goal task1 = "..."`) and goal-oriented execution (`agent.achieve(goal)`).
  - Multi-agent collaborative pipelines (`pipeline`) with evaluation retry loops (`loop until ... max_retries`).
  - Shared state structures (`state`) and team workflows (`workflow`).
  - Semantic decision-making (`decide`) with reasoning blocks and case statements.

---

## [0.5.0] — 2026-10-02

### Added
- **Autonomous ReAct Reasoning Engine**:
  - Autonomous thought-action-observation cycle (`agent.solve(prompt)`).
- **Conversational Bot System**:
  - Stateful multi-turn conversations (`agent.chat(message)`).
  - Conversation history, session management, and reset capabilities.
- **Interactive Terminal Chat**:
  - CLI command `agent chat <file> [AgentName]` with colored thought visualization.

---

## [0.4.0] — 2026-09-27

### Added
- **Multi-Agent Swarm Primitives**:
  - Hierarchical and mesh swarms (`swarm ResearchSwarm { ... }`).
  - Agent delegation (`delegate task to Agent`).
  - Inter-agent messaging and broadcast channels.
- **MCP (Model Context Protocol) Support**:
  - Native client support for external MCP tool servers.

---

## [0.3.1] — 2026-09-26

### Added
- Model registry enhancements and offline mock model heuristic simulation.
- CLI code formatting (`agent format`) and static syntax checking (`agent check`).

---

## [0.3.0] — 2026-09-26

### Added
- Custom tool definitions directly in AgentLang scripts (`tool name { ... }`).
- Persistent file-based memory store (`LocalFileMemoryStore`).
- Zero-trust capability permissions (`permission { allow, ask, cannot }`).

---

## [0.2.1] — 2026-09-25

### Added
- Search API integration (`Tavily`, `Serper`, `Brave`, generic).
- Strict runtime validation requiring API keys for live search queries.
- Automatic `.env` configuration file loader.

---

## [0.2.0] — 2026-09-25

### Added
- First-class functions, scoped variables, recursion depth limits (`AGT301`).
- Extended type system with 11 runtime types.
- REPL interactive shell (`agent repl`).
- System diagnostics (`agent doctor`).

---

## [0.1.0-alpha] — 2026-09-25

### Added
- Initial language architecture, lexer, parser, AST, and tree-walk interpreter.
- Basic agent declarations, tasks, and tool bindings.
