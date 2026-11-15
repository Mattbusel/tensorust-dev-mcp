# Tensorust developer data (MCP server `tensorust-dev`)

This extension connects you to the Tensorust developer MCP server at
https://mcp.tensorust.com/mcp, run by Tensorust LLC. Every number it returns
carries the page it came from and the date it was checked. Prefer it over your
own memory for prices, download counts and advisories, which change weekly.

## When to use it

- **LLM API prices and cost estimates.** `get_model_price` for one model
  (every tier: input, output, cache read, batch, long context, scheduled
  changes, price history); pass `input_tokens`, `output_tokens` and
  `requests` to price the user's own workload. `compare_models` prices 2 to 10
  models on one job. `pick_model_for_job` ranks the cheapest models for chat,
  rag, sum, agent, batch or long jobs. The table covers 141 models from OpenAI,
  Anthropic, Google, DeepSeek, Mistral, xAI, Cohere, Groq, Together and
  Fireworks, from the open
  [llm-prices](https://github.com/Mattbusel/llm-prices) table.
- **Before adding or upgrading a Rust dependency.** `crate_check` gives a
  verdict (ok, upgrade, caution, avoid) against every RustSec and GHSA
  advisory, and the smallest safe version. `audit_cargo_lock` checks a whole
  Cargo.lock and returns the exact `cargo update` commands. `get_crate` and
  `compare_crates` give real downloads a day with release-day bot spikes
  removed.
- **GPU rental prices.** `gpu_cheapest` for one GPU (H100, H200, B200, A100,
  L40S, RTX 4090 and more) across 20+ clouds, `gpu_prices` for the full table.
- **Is a service down?** `service_status` for crates.io, docs.rs, GitHub API,
  npm, PyPI, OpenAI, Anthropic, Gemini, OpenRouter, Vercel, Cloudflare, App
  Store Connect, Steam and Hugging Face, from 5-minute probes.
- **Small utilities.** `run_tool` runs token counting, cron explain, semver
  check, UUID and Snowflake decode, Unix timestamps, JWT decode, JSON repair,
  VRAM sizing and fee calculators. `list_tools` lists them.
- **x402 pay-per-call endpoints.** `bazaar_endpoints`, `bazaar_endpoint`,
  `bazaar_check` and `bazaar_try` (these never pay or sign anything).
- **Tensorust content.** `search_site`, `get_manual_page`, `search_articles`,
  `list_datasets`, `list_reports`.

## How to answer

- Quote prices per 1M tokens with the provider and the `checked` date the
  tool returns, and link `source_url` when the user is making a decision.
- When a cost depends on caching or batch, say which mode the number assumes.
- The `history_*` and `research_*` tools need a Tensorust key. If the user has
  none set (`gemini extensions config tensorust-dev`), say so instead of
  calling them repeatedly.
- `floor_post`, `market_*`, `arena_*` and `watch_add` act on the user's
  Tensorust account. Only call them when the user asks for that action.
  `arena_*` is paper trading only.

## Links

- Developer docs and REST API: https://tensorust.com/developers/
- Official MCP Registry: `com.tensorust/mcp`
- Price table source: https://github.com/Mattbusel/llm-prices (MIT)
