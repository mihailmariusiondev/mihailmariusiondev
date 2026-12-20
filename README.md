# Marius Mihail Ion

Full Stack Developer & AI Engineer. I build deterministic tooling, agent runtimes and automated pipelines.

```text
SYSTEM SNAPSHOT
├── Public CLIs ........... 12 repos (Python, Go) · nearly 1,000 tests
├── Agent runtime ......... LangGraph · FastAPI · MCP (Streamable HTTP) · Cloudflare Workers
├── Data pipelines ........ Firecrawl · Apify · Playwright · DuckDB
└── Upstream OSS .......... 4 merged PRs in jackwener/OpenCLI
```

### Agent Orchestration & Protocols

- **[setter-agent](https://github.com/mihailmariusiondev/setter-agent)**: Stateless `POST /chat` LangGraph state machine (`think → update | fallback`) running on Cloudflare Python Workers with Pydantic structured outputs, Gemini/Groq model fallback with per-key cooldown, and offline mocked tests.
- **[node01-mcp](https://github.com/mihailmariusiondev/node01-mcp)**: Open Python MCP server template (Streamable HTTP) exposing a skill catalogue (`list`, `search`, `load`) with optional Telegram, WhatsApp, and guarded shell tools.

### Agent-Ready CLIs (12 Public Repos)

Instead of brittle browser loops, agents call typed CLIs with predictable output:

- **Go:** [msgr](https://github.com/mihailmariusiondev/msgr): terminal client for Facebook Messenger and encrypted chats.
- **Python:** [infojobs-cli](https://github.com/mihailmariusiondev/infojobs-cli), [tecnoempleo-cli](https://github.com/mihailmariusiondev/tecnoempleo-cli), [wallapop-cli](https://github.com/mihailmariusiondev/wallapop-cli), [milanuncios-cli](https://github.com/mihailmariusiondev/milanuncios-cli), [olx-cli](https://github.com/mihailmariusiondev/olx-cli), [publi24-cli](https://github.com/mihailmariusiondev/publi24-cli), [storia-cli](https://github.com/mihailmariusiondev/storia-cli), [imobiliare-cli](https://github.com/mihailmariusiondev/imobiliare-cli), [justro-cli](https://github.com/mihailmariusiondev/justro-cli), [regista-mol-cli](https://github.com/mihailmariusiondev/regista-mol-cli), and [transcribe](https://github.com/mihailmariusiondev/transcribe) (multi-provider media/PDF to Markdown with spend caps and content-hash dedup).

### Capture, Reliability & CI Discipline

- **[grabador](https://github.com/mihailmariusiondev/grabador)**: Android 12+ call/VoIP recorder; transcribes from the phone with Gemini (model fallback, per-key cooldown kept across restarts), with non-blocking optional server sync.
- **[arkantranscripter](https://github.com/mihailmariusiondev/arkantranscripter)**: SQLite-persisted Telegram bot, so short network or process interruptions do not drop pending transcriptions.
- **[ci-workflows](https://github.com/mihailmariusiondev/ci-workflows)**: Shared GitHub Actions pinned by SHA/digest: full-history `gitleaks`/`trufflehog` in offline containers, `pip-audit`, `govulncheck`, and network-isolated install smoke tests.

### Open Source Contributions

- **4 merged PRs** in [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) (Gemini `#2638`/`#2639`, DeepSeek `#2640`, Grok `#2641`, each shipped with tests).
- Reported bugs fixed by maintainers in `steipete/birdclaw`, `openclaw/notcrawl`, `plastic-labs/honcho`, `rohitg00/agentmemory`, and `dyoshikawa/rulesync`.

Stack: Python · TypeScript · Angular · FastAPI · LangGraph · SQLite · DuckDB · Claude Code / Codex / OpenCode / MCP
