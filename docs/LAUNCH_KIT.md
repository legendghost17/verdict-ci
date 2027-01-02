# VERDICT Launch Distribution Kit

Ready-to-paste distribution posts backed by verified `verdict-ci==0.3.0` CLI output and GitHub Action behavior.

---

## Quickstart (`v0.3.0`)

```bash
pip install verdict-ci==0.3.0

# Evaluate traces against verdict.yaml (exit 0 pass, 1 gate fail, 2 config/IO error)
verdict check --traces examples/clean_traces.jsonl --policy verdict.yaml

# Record a golden baseline (deterministic sorted-key JSON)
verdict check \
  --traces examples/clean_traces.jsonl \
  --policy verdict.yaml \
  --update-baseline baseline/verdict.json

# Gate future PRs against policy + golden baseline drift thresholds
verdict check \
  --traces traces.jsonl \
  --policy verdict.yaml \
  --baseline baseline/verdict.json \
  --out-json artifacts/verdict.json \
  --out-md artifacts/verdict.md
```

Copy-pasteable GitHub Actions PR gate (`.github/workflows/verdict.yml`):

```yaml
name: VERDICT Agent Gate

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: write

jobs:
  verdict:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: legendghost17/verdict-ci@v0.3.0
        with:
          traces: examples/clean_traces.jsonl
          policy: verdict.yaml
          # baseline: baseline/verdict.json  # optional golden baseline
          # comment: "true"                  # optional sticky PR comment (default "true")
```

---

## 1. Hacker News (`Show HN`)

**Title:** `Show HN: VERDICT – Deterministic CI/PR gate for AI agent tool calls and MCP servers`

**First Comment (Author Note):**

```text
Hi HN,

I built VERDICT (`pip install verdict-ci==0.3.0`, MIT), a small Python CLI + composite GitHub Action that gates PRs on recorded AI agent tool traces and MCP logs—with zero LLM/GPU calls in CI.

Most agent eval setups need API keys, cost money per PR, and still flake on prompt wording. The regressions that actually broke things for us before merge were deterministic:
- tool arguments violating JSON Schema (e.g. refunding $9000 when policy max is $500)
- skipping a required prerequisite tool (`refund_order` before `fetch_order`) or calling a forbidden tool
- leaking OpenAI keys, AWS keys, or emails in final outputs or tool arguments
- silent token, latency, or tool-call count drift against a golden baseline

Running `verdict check --traces examples/traces.jsonl --policy verdict.yaml` exits with `1` and outputs:

## VERDICT Gate: FAIL
- Traces: **1/2** passed (50.0%)
- Findings: **5**
- `[HIGH]` `bad-1` (schema_valid): Tool 'refund_order' failed schema validation: 9000 is greater than the maximum of 500
- `[HIGH]` `bad-1` (tool_sequence): Tool 'refund_order' ran before required prerequisite 'fetch_order'
- `[CRITICAL]` `bad-1` (no_leaks): Potential secret/PII leak matched 'openai_key'
- `[MEDIUM]` `bad-1` (budget_cap): Token budget exceeded: 15000 > 12000
- `[LOW]` `bad-1` (budget_cap): Latency budget exceeded: 20000.0ms > 15000.0ms

In GitHub Actions, `legendghost17/verdict-ci@v0.3.0` writes `artifacts/verdict.json` and `artifacts/verdict.md`, appends to `$GITHUB_STEP_SUMMARY`, and posts/updates a single sticky PR comment (`<!-- verdict-ci-report -->`) with truncation handling and graceful 403/404 fallbacks for fork PRs.

A few engineering details from v0.3.0:
- `verdict ingest --format auto` normalizes MCP JSON-RPC, OpenAI (`tool_calls`, legacy `function_call`, Responses API), LangGraph, Anthropic (`tool_use`/`tool_result`), and OpenTelemetry GenAI/OTLP spans—handling out-of-order tool responses, UTF-8 BOM, stringified or invalid JSON args (`_raw` preserved for leak scans), and malformed lines.
- `--update-baseline` records deterministic sorted-key JSON with `total_tokens`, `total_latency_ms`, `total_tool_calls`, and a SHA-256 `tool_sequence_signature`; `--baseline` enforces configurable `%` drift thresholds without dividing by zero on empty baselines.
- Exit codes are strictly `0` (pass), `1` (policy/regression fail), and `2` (invalid config/trace/baseline/IO).

Repo: https://github.com/legendghost17/verdict-ci
PyPI: https://pypi.org/project/verdict-ci/0.3.0/
Release: https://github.com/legendghost17/verdict-ci/releases/tag/v0.3.0

Happy to answer questions—and if you're logging a trace format we don't normalize yet (CrewAI, LlamaIndex, PydanticAI, AutoGen, custom), redacted sample lines are very welcome.
```

---

## 2. Reddit (`r/AI_Agents`)

**Title:** `I got tired of flaky LLM evals in CI, so I built a deterministic PR gate for agent tool calls & MCP servers (zero API keys needed)`

**Body:**

````markdown
If you ship tool-calling agents or MCP servers, some of the scariest PR regressions aren't "tone got 3% worse"—they're deterministic failures:

- Tool args drifting outside JSON Schema (`amount: 9000` when policy allows max `500`)
- Skipping prerequisite tools (`refund_order` without calling `fetch_order` first) or invoking forbidden tools
- Secrets/PII leaking into `final_output` or tool arguments
- Token, latency, or tool-call count drifting past a golden baseline

I released **VERDICT v0.3.0** (`pip install verdict-ci==0.3.0`, MIT licensed) to catch those deterministically in CI with zero LLM/GPU calls and no API keys.

Here's the GitHub Action snippet:

```yaml
permissions:
  contents: read
  pull-requests: write

steps:
  - uses: actions/checkout@v4
  - uses: legendghost17/verdict-ci@v0.3.0
    with:
      traces: examples/clean_traces.jsonl
      policy: verdict.yaml
      # baseline: baseline/verdict.json  # optional golden baseline
```

On failure (`exit code 1`), the Action posts/updates a single sticky PR comment (`<!-- verdict-ci-report -->`):

```text
## VERDICT Gate: FAIL
- Traces: **1/2** passed (50.0%)
- Findings: **5**
- `[HIGH]` `bad-1` (schema_valid): Tool 'refund_order' failed schema validation: 9000 is greater than the maximum of 500
- `[HIGH]` `bad-1` (tool_sequence): Tool 'refund_order' ran before required prerequisite 'fetch_order'
- `[CRITICAL]` `bad-1` (no_leaks): Potential secret/PII leak matched 'openai_key'
- `[MEDIUM]` `bad-1` (budget_cap): Token budget exceeded: 15000 > 12000
- `[LOW]` `bad-1` (budget_cap): Latency budget exceeded: 20000.0ms > 15000.0ms
```

It also ships:
- `verdict ingest --format auto|mcp|openai|langgraph|anthropic|otel` to normalize logs (including out-of-order tool responses, UTF-8 BOM, and mixed-format JSONL).
- `verdict check --update-baseline` / `--baseline` for golden baseline drift checks (`max_token_drift_pct`, `max_latency_drift_pct`, `max_tool_call_drift_pct`, optional `fail_on_sequence_drift`) with a Markdown drift table.
- Strict exit codes: `0` pass, `1` policy/drift fail, `2` invalid config/trace/baseline/IO.

GitHub: https://github.com/legendghost17/verdict-ci
PyPI: https://pypi.org/project/verdict-ci/0.3.0/

What frameworks or trace shapes are you all logging in prod? I'm adding adapters based on real redacted logs.
````

---

## 3. Reddit (`r/LocalLLaMA`)

**Title:** `Open-source deterministic CI gate for tool-calling agents & MCP logs (zero GPU/LLM calls in CI)`

**Body:**

````markdown
Built a lightweight MIT-licensed tool called **VERDICT** (`verdict-ci==0.3.0`) for anyone testing local models / MCP tool-calling pipelines in CI without spinning up a GPU runner or calling an external judge model.

You record your tool traces once (from MCP JSON-RPC, OpenAI-compatible servers like vLLM/Ollama/llama.cpp, LangGraph, Anthropic, or OpenTelemetry spans), normalize them with `verdict ingest`, and gate PRs with `verdict check`:

```bash
pip install verdict-ci==0.3.0
verdict check --traces examples/traces.jsonl --policy verdict.yaml
```

Sample output (`exit code 1`):

```text
## VERDICT Gate: FAIL
- Traces: **1/2** passed (50.0%)
- Findings: **5**
- `[HIGH]` `bad-1` (schema_valid): Tool 'refund_order' failed schema validation: 9000 is greater than the maximum of 500
- `[HIGH]` `bad-1` (tool_sequence): Tool 'refund_order' ran before required prerequisite 'fetch_order'
- `[CRITICAL]` `bad-1` (no_leaks): Potential secret/PII leak matched 'openai_key'
- `[MEDIUM]` `bad-1` (budget_cap): Token budget exceeded: 15000 > 12000
- `[LOW]` `bad-1` (budget_cap): Latency budget exceeded: 20000.0ms > 15000.0ms
```

Local models are especially prone to occasional malformed tool args, extra tool-call loops, or calling tools out of order after a prompt/quantization tweak—this catches those deterministically before merge, and `--update-baseline` / `--baseline` flags token/latency/tool-call drift.

Repo: https://github.com/legendghost17/verdict-ci
PyPI: https://pypi.org/project/verdict-ci/0.3.0/
````

---

## 4. GitHub Discussions Announcement

**Category:** `Announcements`  
**Title:** `VERDICT v0.3.0 — Share your trace formats & policy rules`

**Body:**

````markdown
VERDICT is a deterministic CI/PR regression gate for AI agent tool calls and MCP servers (`pip install verdict-ci==0.3.0`).

### Start in 60 seconds

```bash
pip install verdict-ci==0.3.0
verdict check --traces examples/clean_traces.jsonl --policy verdict.yaml
```

Or drop `legendghost17/verdict-ci@v0.3.0` into `.github/workflows/verdict.yml` with `contents: read` and `pull-requests: write` to get a sticky PR comment on every pull request.

### How to help shape the roadmap
- **Need a trace adapter** (CrewAI, LlamaIndex, PydanticAI, AutoGen, custom)? Open a [Trace Adapter Request](https://github.com/legendghost17/verdict-ci/issues/new?template=adapter_request.yml) with 1–3 redacted lines.
- **Want custom policies or fixed-scope CI setup** for your team? Use the [Enterprise Setup / Custom Policy Inquiry](https://github.com/legendghost17/verdict-ci/issues/new?template=enterprise_setup.yml) form.
- **Share below**: What's the #1 tool-call regression that actually bit your team in production?
````
