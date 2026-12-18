# govengers/aikido

AI KIt DOing things: one Go library for model calls, tool calling, file-backed agent loops, images, video, speech and decision models, plus the `aikido` CLI. Module `github.com/govengers/aikido`, Go 1.26, Apache 2.0.

## Model

Three interfaces carry everything.

- **`llm.Client`** is a model provider: `Stream` (events on a channel) and `Complete` (one `llm.Response`). `llm/openrouter` and `llm/codex` implement it, `llm/llmtest.StubClient` fakes it. Further abilities are optional interfaces a caller type-asserts on: `llm.ImageGenerator`, `llm.SpeechGenerator`, `llm.VideoGenerator`, `llm.Decider`; `llm.Capability[T]` finds one behind decorators that offer `Unwrap`. Helpers that work on any client: `llm.Collect`, `llm.CollectWithRetry`, `llm.CompleteWithRetry`, `llm.Transcribe`.
- **`agent.Session`** runs the model in a loop: it streams one reply, dispatches the tool calls through a `tools.Registry`, feeds the results back and repeats until the model answers without tool calls. The conversation lives in an `agent.History`, runs of one session ID are serialized by an `agent.Locker`. Both are interfaces; `NewLocalSession` fills in the in-process ones.
- **`vfs.Storage`** is the file store the built-in tools work on: four methods (`ListFiles`, `ReadFile`, `WriteFile`, `DeleteFile`). Optional capabilities: `vfs.Searchable` (adds the `search` tool) and `vfs.ScopedStorage` (bind a tenant before handing the store over). Backends: memory, a directory on disk (`osfs`), any `fs.FS` (`embedfs`); composition: copy-on-write `overlay`, `mount` by path prefix.

The agent never touches the operating system on its own: no shell, no network, no host files. A directory is reachable only when you hand the agent a `vfs/osfs` root, best behind a `vfs/overlay` so you review the diff before anything is written ([Files](Files)). The opt-in `tools/shell` adds a `bash` tool that runs over the same `vfs.Storage`, not the host ([Shell](Shell)).

Constructors with settings are `New(options *Options) (*X, error)` or `NewX(options *XOptions) (*X, error)`: they validate at startup, copy the options and never write to your struct. Components without settings take none (`memory.New()`, `tools.NewRegistry()`, `agent.NewLocalLocker()`). Components never log and never read environment variables; the CLI does.

## Packages

| Import `github.com/govengers/aikido/...` | Use it for | Page |
|---|---|---|
| `llm` | `Client`, `Request`, `Message`, `Event`, `Response`, `Usage`, `Collect`, errors, capability interfaces, `Transcribe`, `Vocabulary`, decisions | [Models](Models), [Media](Media) |
| `llm/openrouter` | OpenRouter: chat, images, speech, video, decisions, model catalogue, provider routing, `APIError` | [Models](Models#openrouter) |
| `llm/codex` | the Codex backend of a ChatGPT subscription, device-code login, `TokenSource` | [Models](Models#codex-chatgpt-subscription) |
| `llm/llmtest` | `StubClient`, a scripted client for tests | [Testing](Testing) |
| `llm/prometheusadapter`, `llm/oteladapter`, `llm/wideeventadapter` | metrics, traces and wide-event fields of the model calls, through `llm.NewObservedClient` | [Observability](Observability) |
| `llm/budget`, `llm/budget/ledgertest` | spend caps per user, tenant or overall: `Budget.Wrap`, `Limit`, `Ledger`, `MemoryLedger`, `ErrBudgetExceeded`; conformance suite for your own `Ledger` | [Budget](Budget) |
| `retry` | `Do`, `Policy`, `AfterError` | [Errors-and-Retry](Errors-and-Retry) |
| `tools` | `Registry`, `Handler`, `Environment`, schema helpers | [Tools](Tools) |
| `tools/shell` | a virtual bash over a `vfs.Storage`: `New`, `Run`, `Register`, `Builtins`, `External` for allowed host programs | [Shell](Shell) |
| `agent` | `Session`, events, end reasons, limits, `History`, `Locker`, `Drain`, `RegisterVFSTools`, `RegisterPlanTool` | [Agent](Agent), [Tools](Tools#built-in-file-tools) |
| `agent/history/memory` | in-process `History` | [Agent](Agent#history-and-locker) |
| `agent/history/historytest`, `agent/lockertest` | conformance suites for your own `History` and `Locker` | [Testing](Testing#conformance-suites) |
| `postgresadapter` (module of its own) | PostgreSQL `History` with conversation listing, multi-replica `Locker`, spend `Ledger`, `MigrationV1` | [Postgres](Postgres) |
| `vfs` | `Storage`, `Searchable`, `ScopedStorage`, `ValidatePath`, errors | [Files](Files) |
| `vfs/memory`, `vfs/osfs`, `vfs/embedfs` | backends: in-process, a directory, an `fs.FS` | [Files](Files#backends) |
| `vfs/overlay` | copy-on-write over any `Storage`: `Changes`, `Commit`, `Discard`, `UnifiedDiff` | [Files](Files#overlay) |
| `vfs/mount` | several storages in one tree by path prefix | [Files](Files#mount) |
| `vfs/vfstest` | conformance suite for your own `Storage` | [Files](Files#writing-your-own-backend) |
| `voice` | speech in and out around one agent turn, NDJSON `net/http` handler | [Voice](Voice) |
| `cmd/aikido` | the CLI | [CLI](CLI) |

## Which package for which need

- One answer from a model: `llm/openrouter` + `llm.Collect`. Example: [examples/chat-oneshot](https://github.com/govengers/aikido/blob/v1.3.1/examples/chat-oneshot/main.go).
- An agent that writes notes or documents in your application: `agent` + `vfs/memory` (tests) or your own `vfs.Storage` (production). Example: [examples/agent-vfs](https://github.com/govengers/aikido/blob/v1.3.1/examples/agent-vfs/main.go).
- A chatbot over a fixed corpus: `vfs/embedfs` + `RegisterVFSTools` with `ReadOnly: true`. Example: [examples/chatbot](https://github.com/govengers/aikido/blob/v1.3.1/examples/chatbot/main.go).
- An agent on a real directory, reviewed before writing: `vfs/osfs` under `vfs/overlay`. Example: [examples/agent-overlay](https://github.com/govengers/aikido/blob/v1.3.1/examples/agent-overlay/main.go).
- Reference documents next to a writable workspace: `vfs/mount` with `ReadOnly` mounts.
- Images, video, speech, transcription, decision models: [Media](Media). Example: [examples/image-generation](https://github.com/govengers/aikido/blob/v1.3.1/examples/image-generation/main.go).
- An agent that works with shell commands (grep, sed, find, xargs, loops) on its files, or runs a few allowed host programs: `tools/shell` ([Shell](Shell)).
- Voice in and out of an agent turn over HTTP: `voice`. Example: [examples/voicebot](https://github.com/govengers/aikido/blob/v1.3.1/examples/voicebot/main.go).
- A ChatGPT subscription instead of an API key: `llm/codex` (no tools).
- More than one replica: `postgresadapter.History` and `postgresadapter.Locker` ([Postgres](Postgres)), or your own, checked with `historytest` and `lockertest`.
- A spending cap per user, tenant or overall: `llm/budget` ([Budget](Budget)).
- Tests without network: `llm/llmtest.StubClient` ([Testing](Testing)).
- From the shell: the [CLI](CLI).

## Wiring order (agent)

1. Client: `openrouter.NewClient(&openrouter.Options{APIKey: ...})`, then optionally `llm.NewObservedClient` and `budget.Wrap` around it, in that order.
2. Storage: a backend, wrapped in `overlay.New` if the run must not write directly; `Scope(tenant)` first on a multi-tenant store.
3. Tools: `tools.NewRegistry()`, `agent.RegisterVFSTools(registry, &agent.VFSToolOptions{Storage: ...})`, optionally `agent.RegisterPlanTool(registry)`, `shell.Register(registry, &shell.Options{Storage: ...})` and your own `registry.Register`.
4. Session: `agent.NewSession` with `History` and `Locker` shared by the whole process (or `agent.NewLocalSession` for one replica), one `Session` per conversation ID.
5. `session.Run(ctx, text)` and read the channel until it closes; `EventEnd` carries the `EndReason`.
6. With an overlay: `Changes`, `UnifiedDiff`, then `Commit` or `Discard`.

## Pages

- [Agent](Agent): `Session`, runs, events, end reasons, limits, prompt caching, thinking, `History`, `Locker`, `Drain`.
- [Tools](Tools): `Registry`, schemas, handlers, argument checks, panics, the built-in file tools and `todo_write`.
- [Shell](Shell): the virtual bash tool, its options, built-in commands and flags, `External`, filesystem semantics, security.
- [Files](Files): the `Storage` contract, backends, overlay, mount, search and scoping, your own backend.
- [Models](Models): requests, responses, streaming, OpenRouter (routing, catalogue, `APIError`), Codex.
- [Media](Media): images, video, speech, transcription and vocabulary, decision models.
- [Voice](Voice): `voice.Pipeline`, events, usage, the NDJSON handler.
- [Observability](Observability): `llm.NewObservedClient`, `llm.Observer`, Prometheus metrics, OpenTelemetry spans, wide-event fields.
- [Budget](Budget): spend caps on model calls, `Ledger`, composition with the observed client.
- [Postgres](Postgres): the `postgresadapter` module: History with conversation listing, advisory-lock Locker, Ledger, migration.
- [Errors-and-Retry](Errors-and-Retry): sentinels, `APIError`, retry semantics per call path, `retry.Do`.
- [Testing](Testing): `StubClient`, conformance suites, testing an agent offline.
- [CLI](CLI): every command and flag.
- [Security](Security): guarantees and known limits.
- [Gotchas](Gotchas): the rules that are easy to get wrong.

Reference: [README](https://github.com/govengers/aikido/blob/v1.3.1/README.md) (overview), [decisions](https://github.com/govengers/aikido/blob/v1.3.1/docs/DECISIONS.md) (ADRs), [migration](https://github.com/govengers/aikido/blob/v1.3.1/docs/migration.md) (from `github.com/mxcd/aikido` v0.x), [pkg.go.dev](https://pkg.go.dev/github.com/govengers/aikido).
