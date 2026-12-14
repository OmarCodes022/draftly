# Reference

Everything in one page: the full feature list, extra commands, configuration, architecture, and tests and evals.

## Using your own brand

Good to know before you switch:

- Some built-in prompts still describe the sample brand (a skincare creator on Instagram). For another niche or
  platform, also adapt the main prompt (`src/sensai/chat/system_prompt.txt`, or point `SENSAI_PROMPT` to your own
  file), the weekly run prompts in `src/sensai/weekly/run.py` and `src/sensai/weekly/outputs.py`, the campaign edit
  prompt in `src/sensai/campaign/edits.py`, the team prompts in `src/sensai/chat/agents.py`, and the page title in
  `src/sensai/release/share.py`.
- The built-in personas are written in French (`redaction`, `communaute`, `analyse`); replace them with your own JSON file.
- Campaign documents and posts are labelled for Instagram.

## Features in detail

**Content workflow**
- **Weekly run** (`sensai <model> --weekly-run data`, or the web UI): report, DM replies, posts and calendar prepared in one go. Each output succeeds or fails on its own, approved sections are never touched, and the only thing written is the campaign document.
- **Campaign document** (`/campaign`): the week's plan edited through schema-forced JSON edits, with approved sections protected.
- **Scheduled drafts**: recurring requests from `data/schedule.json` run on their own and save dated drafts.
- **Personas** you can switch mid-chat (`/persona`), or replace with your own JSON catalogue.
- **`/team`**: a researcher, a writer and a reviewer collaborate on one piece, with every handoff shown.
- **`/think`**: plan, call tools, draft, check against your rules, revise, each step visible.
- **Export and share**: `/export` to JSON and Markdown; `/share` publishes one approved section as a read-only page on your local network (DM replies are never shared), `/unshare` removes it.

**Brand safety and privacy**
- **Guardrails** in both directions: emails, phones and @handles redacted; prompt-injection attempts and personal health details refused before they reach the model; unapproved product claims blocked in replies.
- **Brand facts**: the model saves, corrects and deletes facts you state (`save_fact`, `delete_fact`, `/facts`), and the approved-claims register from `brand.json` is shown read-only.
- **Answer scoring**: an LLM judge rates relevance, coherence and faithfulness and flags unsupported statements.

**Knowledge**
- **Brand document search (RAG)**: `.md`/`.txt` files in `data/docs/` are embedded locally and searched on demand, with sources shown under each reply. Advanced mode filters by product, reranks with the model and drops weak passages.
- **Semantic cache** (opt-in): near-duplicate first questions are answered instantly from a local cache.
- **Picked examples** (opt-in): the two closest example Q&As are shown to the model for each message.

**Chat**
- Token-by-token streaming; stop any reply with Ctrl+C, Esc or the Stop button.
- **Branching**: `/edit N <text>` rewrites message N and continues as a new session, the original stays intact.
- **Saved sessions and profile** in SQLite: list, resume, rename, keep your profile across chats.
- **Long conversations**: older messages are summarized automatically at 80% of the context window (`/context`, `/compact`).
- **Questions and forms**: when a detail is missing the model asks via `ask_user` (numbered choice in the terminal, form card on the web).

**Tools, with you in control**
- Built-in `calculate`, a Python sandbox (`run_python`) that you approve before each run and that self-corrects up to 3 attempts, and `web_search` with cited sources (Brave or DuckDuckGo) for trends and news.
- **File access with permissions**: `read_file`, `write_file`, `create_file` gated by allow/deny rules in `.sensai/settings.json`.
- **MCP support**: plug in any stdio MCP server through `mcp.json`, every call approved in terminal and web. Draftly also exposes its own MCP server (`python -m sensai.mcp.server`).

**Insights and quality**
- **Usage log**: every model call logged to JSONL; `sensai --stats` or the Insights page show calls, errors, latency, tokens and tools.
- **Prompt versions**: dated prompts compared side by side, with one-click rollback.

**Web UI**
- Chat, sessions, personas, profile, tools and data files, documents, brand facts, campaign, schedule, insights, safety and settings pages.
- English and French interface, keyboard shortcuts and a command palette.
- Listens on loopback only. Add `?mock=1` to the URL for a full demo without a model.

## More commands

Tool calling and the weekly run work best with a larger model such as `qwen2.5`. Handy extras:

```bash
sensai qwen2.5 --weekly-run data       # prepare the week's drafts from data/, then exit
sensai gemma3:1b --persona redaction   # start as the writer (communaute, analyse)
sensai --list-personas                 # no Ollama needed
sensai --list-sessions
sensai gemma3:1b --session <id>        # resume a session
sensai --stats                         # usage statistics
sensai-remote                          # same chat, through an SSH tunnel to a remote Ollama
```

In a chat, type `/` commands such as `/persona`, `/campaign`, `/team`, `/think`, `/docs`, `/add`,
`/search`, `/facts`, `/tools`, `/mcp`, `/history`, `/edit`, `/export`, `/context`, `/compact`, or
`exit` to leave. Full guide: [Install and configure](user-guide/install.md).

## Configuration

Copy [`.env.example`](https://github.com/OmarCodes022/draftly/blob/main/.env.example) to `.env`. Real environment variables override `.env`, and
command-line options override both. The most useful ones:

| Variable | Purpose | Default |
| --- | --- | --- |
| `SENSAI_MODEL` | chat model | none |
| `OLLAMA_HOST` | Ollama base URL | `http://localhost:11434` |
| `SENSAI_BRAND_FILE` | brand and approved claims | `data/brand.json` if it exists |
| `SENSAI_DOCS`, `SENSAI_EMBED_MODEL` | brand documents to search (empty turns search off), embedding model | `./data/docs`, `nomic-embed-text` |
| `SENSAI_PROFILE_FILE` | your creator profile (JSON) | none |
| `SENSAI_PERSONA`, `SENSAI_PERSONAS_FILE` | startup persona, persona catalogue | none, `data/personas.json` or the built-ins |
| `SENSAI_PROMPT` | your own main prompt file | packaged prompt |
| `SENSAI_GUARDRAILS_FILE` | extra guardrail rules (JSON) | none |
| `SENSAI_SCHEDULE_FILE` | recurring draft requests | `data/schedule.json` if it exists |
| `SENSAI_CAMPAIGNS_DIR`, `SENSAI_DRAFTS_DIR` | campaign documents, scheduled drafts | `outputs/campaigns`, `outputs/drafts` |
| `SENSAI_DB` | session database | `outputs/sensai.sqlite3` |
| `SENSAI_DATA_DIR` | files the Python sandbox can read | `./data` if it exists |
| `SENSAI_RAG` | `advanced` or `basic` document search | `advanced` |
| `SENSAI_SEARCH_PROVIDER`, `SENSAI_SEARCH_API_KEY` | `brave`, `duckduckgo` or `off` | Brave with a key, else DuckDuckGo |
| `SENSAI_CACHE`, `SENSAI_EXAMPLES` | `1` turns on the semantic cache / picked examples | off |
| `SENSAI_CONTEXT_LENGTH` | context window in tokens | chosen by Ollama |
| `SENSAI_OPERATION_TIMEOUT` | seconds per turn | `120` |
| `SENSAI_SSH_HOST` | SSH alias for a remote Ollama | none |
| `SENSAI_MCP_CONFIG` | MCP servers file | `mcp.json` |

**MCP servers**: copy [`mcp.example.json`](https://github.com/OmarCodes022/draftly/blob/main/mcp.example.json) to `mcp.json`, then `/mcp reload` in
the chat (or **Reload MCP** on the web) and `/tools` to see what was loaded:

```json
{
  "mcpServers": {
    "sensai": {"command": "python", "args": ["-m", "sensai.mcp.server"]},
    "time": {"command": "uvx", "args": ["mcp-server-time==2026.10.28"]}
  }
}
```

Everything Draftly writes goes to `outputs/` (git-ignored). Details: [Brand facts](user-guide/brand-facts.md),
[Campaign](user-guide/campaign.md), [Guardrails](user-guide/guardrails.md),
[MCP setup](user-guide/mcp.md), [Tools and sandbox](user-guide/tools.md),
[Remote Ollama over SSH](https://github.com/OmarCodes022/draftly/blob/main/docs/operations/remote-ollama.md).

## How it works

```text
 terminal (sensai)  ─┐
                     ├─> chat session ──> Ollama HTTP API (/api/chat, /api/embed)
 web UI (sensai-web) ┘        │
                              ├─ guardrails (input and output, approved claims from brand.json)
                              ├─ tool registry: built-ins, file tools, MCP clients
                              ├─ RAG: local vector index over data/docs
                              ├─ weekly run and campaign documents (JSON, one per week)
                              └─ SQLite: sessions, profile, cache · JSONL usage log
```

- `src/sensai/` is the core: `llm/` (a thin `requests`-based Ollama client with streaming,
  structured output and embeddings), `chat/` (sessions, personas, compression, agents, reasoning),
  `tools/`, `mcp/`, `rag/`, `guardrails/`, `memory/`, `quality/`, `campaign/`, `weekly/`, `release/`.
- `web/sensai_web/` is a standard-library HTTP server plus a dependency-free JavaScript front end.
- No LLM framework. Runtime dependencies: `pydantic`, `pydantic-settings` and `requests`. That's it.

A tool request in a reply is intercepted, approved if needed, run, and its result fed back to the
model until the answer is complete. Interrupted or failed turns are never saved. More:
[How it works](overview/how-it-works.md) and [Architecture](developer-guide/architecture.md).

## Tests and evals

```bash
python -m pytest -q tests/unit                                   # offline, no Ollama needed
SENSAI_TEST_MODEL=gemma3:1b python -m pytest tests/integration -v -rs   # live, optional
```

CI runs the unit suite on every push and pull request to `main`.

The [`evals/`](https://github.com/OmarCodes022/draftly/tree/main/evals) folder holds model-in-the-loop evaluations that need Ollama:

| Eval | What it measures |
| --- | --- |
| [`faithfulness/`](https://github.com/OmarCodes022/draftly/blob/main/evals/faithfulness/README.md) | an LLM judge scores answers for relevance, coherence and faithfulness, and checks how far to trust the judge with planted errors |
| [`rag/compare.py`](https://github.com/OmarCodes022/draftly/blob/main/evals/rag/compare.py) | basic vs advanced document search: right sources kept, wrong or outdated ones dropped |
| [`prompt_compare/`](https://github.com/OmarCodes022/draftly/blob/main/evals/prompt_compare/README.md) | two dated prompt versions on the same questions, with latency and tokens |
| [`adversarial/`](https://github.com/OmarCodes022/draftly/blob/main/evals/adversarial/README.md) | a manual red-teaming runner and attack catalogue |

See [Testing](developer-guide/testing.md) for the full picture.
