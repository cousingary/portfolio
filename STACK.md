# Engineering stack and operating principles

This page documents the tools and design patterns behind the projects in my [engineering portfolio](README.md). It is intentionally about capabilities and tradeoffs, not transient claims about model pricing or free-tier quotas.

## Core technologies

| Layer | Tools |
| --- | --- |
| Languages | Go, Python, JavaScript, PHP, SQL, Bash |
| AI integration | OpenAI, Anthropic, Google Gemini and other model-provider APIs; structured output validation; CLI-based coding agents |
| Data | SQLite (including WAL), PostgreSQL/Supabase, JSON/JSON-LD, REST interfaces |
| Integration | Marketplace and commerce APIs, web extraction, WordPress/WooCommerce, scheduled publishing |
| Infrastructure | Linux VPS, Cloudflare, Git, GitHub Actions, shell automation |
| Verification | Unit and integration tests, schema checks, deterministic validation, immutable evidence, quarantine |

Actual model providers and quotas vary by workload and over time. Provider switching and hard spend limits are therefore treated as operational requirements, rather than assumptions that any one service will remain cheap or available.

## Engineering priorities

1. **Constrain before execution.** Define file scope, commands, network access, budgets, and success conditions before invoking an autonomous agent. See [Governator](https://github.com/cousingary/governator).
2. **Verify before publishing.** Validate results independently of the model, preserve failure evidence, and quarantine non-passing artifacts. See [Assayer](https://github.com/cousingary/assayer).
3. **Make failures recoverable.** Prefer durable queues, atomic claims, retry ceilings, and auditable state transitions over best-effort background scripts.
4. **Measure cost per accepted result.** A low token price is not meaningful if it produces unusable outputs, repeated retries, or operator cleanup.
5. **Keep the system smaller than the problem.** Choose simple interfaces and observable behavior before adding orchestration layers.

## Examples

- [Governator](https://github.com/cousingary/governator): Go supervisor and policy-bound agent execution.
- [Assayer](https://github.com/cousingary/assayer): Python validation and durable quarantine.
- [Lazada review schema updater](https://github.com/cousingary/lazada-review-schema-updater): commerce API and schema workflow.
- [Tarotsmith horoscope pipeline](https://github.com/cousingary/tarotsmith-horoscopes-demo): structured content generation, editing, and publishing.

The public repositories provide runnable code or architecture documentation at differing levels of completeness. Private business integrations are described as such rather than presented as open-source implementations.
