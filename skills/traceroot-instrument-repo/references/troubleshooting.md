# Troubleshooting — traces don't appear

Work top to bottom. Each row is symptom → likely cause → fix.

| Symptom | Likely cause | Fix |
|---|---|---|
| Nothing in the UI at all | `TRACEROOT_API_KEY` not loaded at runtime | Load the application's env file before calling `initialize()`. For an existing loader, confirm it runs in the serving process. |
| Script runs but no trace | spans never exported before exit | Call `traceroot.flush()` before exit in Python. In TypeScript, use the [guarded final flush](ts-instrument.md#flush-before-exit) to preserve the application's result. For a tracing smoke test, set a failing exit code if the final flush rejects and look up the trace ID to confirm delivery. |
| Server restart drops the last spans | SIGTERM skips the auto-flush | Use the app’s existing graceful shutdown hook after in-flight requests drain. Await the guarded TypeScript flush or call `traceroot.flush()` in Python, then let the service finish shutting down. |
| LLM calls not auto-captured | SDK initialized after the first model call | Initialize on the serving process's startup path. When using CommonJS automatic patching, register instrumentation before requiring the target module. |
| Self-hosted: nothing arrives | backend URL not pointed at your instance | Set `TRACEROOT_HOST_URL` (Python) / `baseUrl` or `TRACEROOT_HOST_URL` (TS). |
| Trace shows up after a delay | batched export (normal) | Expected — spans batch. For immediate export in scripts/tests, flush (Python) or `disableBatch: true` (TS). |
| Spans look sparse (LLM only, no tools) | tool/agent functions not wrapped (or wrapped in TS as a zero-arg arrow function) | Wrap them with `@observe` / `observe()` so each call shows input/output. In TypeScript, `observe(options, () => work(query))` records the return value but has no argument to capture; for a value safe to record, pass it directly as `observe(options, work, query)`. |
| Python: manual `@observe` spans appear, but LLM calls are missing | `initialize()` was called without `integrations`; Python's default instruments nothing | Pass the integrations used by the project, or `integrations=[]` when only manual spans are intended. |
| TS: LLM spans are missing in an ESM project | Automatic patching uses `require-in-the-middle` and covers CommonJS requires | Pass explicit `instrumentModules` references for the integrations to patch. |
| No spans are emitted after setting `TRACEROOT_ENABLED` | The SDK is disabled by that environment variable | Check the value and runtime parsing: Python treats `false`, `0`, `no`, and `off` case-insensitively as disabled; TypeScript disables only for exact lowercase `false`. |
| A second `initialize()` call does not apply settings like host or integrations | Once the client has initialized (including implicitly on an earlier observed call), those settings are not reapplied | Configure tracing with the complete setup before the first observed call. Note: in Python, a later `initialize(redact=...)` still updates the redactor for spans that end afterward. |

## Localizing a failure

If traces still don't appear, distinguish app-side from server-side before retrying:

- Confirm spans are emitted locally — set `logLevel: 'debug'` (TS) or inspect the OTel exporter logs (Python).
- Spans emitted locally but absent in the UI → credential or connectivity issue (key, host URL, network).
- Report which side is failing rather than silently retrying or rewriting credentials.
