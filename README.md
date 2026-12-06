# Jeremy Lamkin

**Applied AI Engineer | Agent Infrastructure, Automation & Reliability**

Based in Chiang Mai, Thailand · Open to worldwide-remote engineering roles and substantial long-term contracts  
[GitHub](https://github.com/cousingary) · [LinkedIn](https://www.linkedin.com/in/jlamkin/) · [Email](mailto:contact@jeremylamkin.com)

I design, build, and operate AI-assisted systems that must work without constant supervision. My focus is the engineering around model calls: controlled execution, deterministic verification, failure recovery, observability, cost governance, APIs, and business automation.

I have built and operated web systems since 1998, including [Tarotsmith](https://tarotsmith.com), which has been online since 2009. My recent work centers on applied AI infrastructure and automated business workflows.

## Flagship engineering work

### [Governator](https://github.com/cousingary/governator) | Go · AI agent infrastructure · execution governance

A supervisor for coding-agent CLIs including Claude Code, Codex, OpenCode, and Pi. Governator puts a deterministic policy and verification boundary around **supervised agent runs**, rather than relying on a model's statement that an action was safe or successful.

- **Execution contracts:** allowed paths, commands, validators, budgets, and completion conditions.
- **Containment:** Linux Landlock, network namespaces, and cgroups where supported; missing capabilities are surfaced and restricted operations fail closed.
- **Change control:** isolated Git worktrees, protected-path checks, diff inspection, validation, and a merge-or-quarantine decision.
- **Operational reliability:** crash recovery, audit ledger, provider routing, quota awareness, and cost-per-valid-output tracking.
- **Evidence:** repository includes architecture documentation, tests, CI configuration, and containment/acceptance criteria.

**Engineering problem:** How do you let an autonomous coding agent work unattended while maintaining enforceable boundaries and an auditable record of what it actually did?

[Source and documentation](https://github.com/cousingary/governator) · [Containment model](https://github.com/cousingary/governator/blob/main/docs/containment.md)

### [Assayer](https://github.com/cousingary/assayer) | Python · LLM output verification · durable recovery

A reusable verification and trace layer for generated artifacts in unattended AI workflows.

- **Deterministic gates:** schema, empty-output, length, boilerplate, placeholder, language, and deduplication checks.
- **Auditability:** outcome, validation profile, validator implementation, and configuration tracked with separate hashes.
- **Failure containment:** non-passing outputs are quarantined instead of silently reaching downstream systems.
- **Durability:** SQLite WAL-backed outbox with atomic claims, leases, retries, and dead-letter handling if the primary store is unavailable.
- **Testing:** Python test suite, dependency lockfiles, and CI matrix documented in the repository.

**Engineering problem:** The initial JSONL outbox had a replay/enqueue concurrency hazard that could lose a queued item. The design was replaced with atomic SQLite claims and lease-based recovery to preserve evidence across concurrent replay and process failure.

[Source and documentation](https://github.com/cousingary/assayer)

## Applied systems and business operations

| System | Engineering work | Evidence / status |
| --- | --- | --- |
| **[Waking Cup](https://wakingcup.com)** · Thai e-commerce | Marketplace review ingestion, deduplication, product JSON-LD aggregation, scheduled synchronization, and website integrations | [Public pipeline documentation](https://github.com/cousingary/lazada-review-schema-updater); some authenticated ingestion logic remains private |
| **[Sawasdee Realty](https://sawasdeerealty.com)** · Thai real estate | Python-based listing extraction, AI-assisted lead qualification, and workflows for property content and channel distribution | Live business site; internal automation code is private |
| **[Tarotsmith](https://tarotsmith.com)** · Publishing and structured content | Long-running web platform, structured data, and automated multi-stage writing and publishing workflows | Operating since 2009; [public horoscope pipeline architecture](https://github.com/cousingary/tarotsmith-horoscopes-demo) |
| **[Zone31](https://zone31.com)** · Consumer AI applications | Multi-surface oracle and reflection tools, source-managed persona specifications, model-provider failover, and per-request cost controls | Public product surfaces; application code is private |

**Commercial context:** During a six-month period of website, schema, and marketing improvements, Waking Cup reported approximately **110% growth in monthly sales**. This is an observed business outcome across several changes, not a controlled attribution to one automation component.

## Technical capabilities

| Area | Tools and approaches |
| --- | --- |
| **Languages** | Go, Python, JavaScript, PHP, HTML/CSS, SQL, Bash |
| **Agents & applied AI** | LLM API integration, multi-provider routing, structured outputs, agent supervision, evaluation gates, cost controls |
| **Reliability & security** | Fail-closed policies, process isolation, audit logs, retries, idempotency, durable queues, validation and quarantine |
| **Data & integrations** | SQLite, PostgreSQL/Supabase, REST APIs, JSON/JSON-LD, marketplace APIs, scraping and extraction |
| **Infrastructure & delivery** | Linux VPS, Git, GitHub Actions, Cloudflare, scheduled automation, WordPress/WooCommerce |

I use AI-assisted development tools, but treat generated code as a proposal requiring review, tests, and operational evidence. My strongest work is at the boundary between model behavior and deterministic software controls.

[More about my engineering stack](STACK.md)

## Experience and focus

- **Independent software and systems work:** web applications, hosting, commerce, publishing, and data workflows since 1998.
- **Applied AI engineering:** agent execution systems, output verification, automated content pipelines, model integration, and operational controls.
- **Business domains:** e-commerce, real estate, publishing, and consumer software. This experience informs requirements, error handling, deployment, and maintenance rather than just prototypes.
- **Technical education:** HarvardX CS50's Introduction to Artificial Intelligence with Python; continued practical study and implementation.

My immediate focus is **Applied AI Engineer, Agent Infrastructure Engineer, AI Automation Engineer, and Developer Productivity / AI Platform Engineer** roles. I am based in Thailand and am interested in employers who can support genuinely worldwide-remote arrangements.

For technical evaluation, start with [Governator](https://github.com/cousingary/governator) and [Assayer](https://github.com/cousingary/assayer). They show my approach to boundaries, failure modes, validation, and recovery.

**Contact:** [contact@jeremylamkin.com](mailto:contact@jeremylamkin.com) · [LinkedIn](https://www.linkedin.com/in/jlamkin/)
