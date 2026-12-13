# Sensai

**Your own AI assistant, running 100% on your machine: streaming chat, tools, documents and agents on top of Ollama, with zero LLM frameworks.**

[![Tests](https://github.com/OmarCodes022/Sensai/actions/workflows/tests.yml/badge.svg)](https://github.com/OmarCodes022/Sensai/actions/workflows/tests.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](pyproject.toml)
[![Docs](https://img.shields.io/badge/docs-online-teal.svg)](https://omarcodes022.github.io/Sensai/)
[![Ollama](https://img.shields.io/badge/runs%20on-Ollama-black.svg)](https://ollama.com)

Sensai talks to a local [Ollama](https://ollama.com) model directly over its HTTP API. No LangChain,
no hosted service, no telemetry leaving your computer: your chats, documents and usage logs live in
plain files and SQLite on your disk. Use it from the **terminal** or from a polished **web UI**
served on `127.0.0.1`.

It is a general assistant at heart, and it ships with a complete content-creator workflow (posts,
DM replies, weekly reports, campaign planning) built around a fictional skincare brand you can
swap for your own.

<!-- Screenshot or GIF of the web UI goes here (no image in the repo yet). Tip: `sensai-web` + `?mock=1` gives a demo without a model. -->

## Features

**Chat that feels responsive**
- Token-by-token streaming; stop any reply with Ctrl+C, Esc or the Stop button.
- **Branching**: `/edit N <text>` rewrites message N and continues as a new session, the original stays intact.
- **Saved sessions and profile** in SQLite: list, resume, rename, keep a personal profile across chats.
- **Personas** you can switch mid-chat (`/persona`), or replace with your own JSON catalogue.
- **Long conversations**: older messages are summarized automatically at 80% of the context window (`/context`, `/compact`).

**Tools, with you in control**
- Built-in `calculate`, a Python sandbox (`run_python`) that you approve before each run and that self-corrects up to 3 attempts, and `web_search` with cited sources (Brave or DuckDuckGo).
- **MCP support**: plug in any stdio MCP server through `mcp.json`, every call approved in terminal and web. Sensai also exposes its own MCP server (`python -m sensai.mcp.server`).
- **File access with permissions**: `read_file`, `write_file`, `create_file` gated by allow/deny rules in `.sensai/settings.json`.
- **Questions and forms**: when a detail is missing the model asks via `ask_user` (numbered choice in the terminal, form card on the web).

**Knowledge and memory**
- **Document search (RAG)**: drop `.md`/`.txt` into `data/docs/`, they are embedded locally and searched on demand, with sources shown under each reply. Advanced mode filters by product, reranks with the model and drops weak passages.
- **Facts memory**: the model saves, corrects and deletes facts (`save_fact`, `delete_fact`, `/facts`).
- **Semantic cache** (opt-in): near-duplicate first questions are answered instantly from a local cache.
- **Picked examples** (opt-in): the two closest example Q&As are shown to the model for each message.

**Agents and workflows**
- **`/think`**: plan, call tools, draft, check against your rules, revise, each step visible.
- **`/team`**: a researcher, a writer and a reviewer collaborate on one piece, with every handoff shown.
- **Campaign document** (`/campaign`): a weekly plan edited through schema-forced JSON edits, approved sections protected.
- **Weekly run**: posts, DM replies, report and calendar prepared in one go from your input files.
- **Scheduled drafts**: recurring requests from `data/schedule.json` run on their own and save dated drafts.
- **Export and share**: `/export` to JSON and Markdown; `/share` publishes one approved section as a page on your local network, `/unshare` removes it.

**Safety and quality**
- **Guardrails** on both directions: emails, phones and @handles redacted; prompt-injection attempts and personal health details refused before the model; unapproved product claims blocked in replies.
- **Usage log and insights**: every model call logged to JSONL; `sensai --stats` or the Insights page show calls, errors, latency, tokens and tools.
- **Prompt versions**: dated prompts compared side by side, with one-click rollback.
- **Answer scoring**: an LLM judge rates relevance, coherence and faithfulness and flags unsupported statements.

**Web UI**
- Chat, sessions, personas, profile, tools and data files, documents, brand facts, campaign, schedule, insights, safety and settings pages.
- English and French interface, keyboard shortcuts and a command palette.
- Listens on loopback only. Add `?mock=1` to the URL for a full demo without a model.

## Quickstart

You need Python 3.10+ and [Ollama](https://ollama.com) running (`ollama serve`). The terminal chat runs on macOS and Linux.

```bash
git clone https://github.com/OmarCodes022/Sensai.git && cd Sensai
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt        # installs sensai in editable mode, with pytest

ollama pull gemma3:1b                  # a small chat model
ollama pull nomic-embed-text           # optional: enables document search

sensai gemma3:1b                       # terminal chat
sensai-web gemma3:1b                   # web UI at http://127.0.0.1:8765/ (--port to change)
```

Tool calling works best with a larger model such as `qwen2.5`. Handy extras:

```bash
sensai --list-personas                 # no Ollama needed
sensai gemma3:1b --persona analyse     # start as a persona
sensai --list-sessions
sensai gemma3:1b --session <id>        # resume a session
sensai --stats                         # usage statistics
sensai qwen2.5 --weekly-run data       # prepare the week's outputs, then exit
sensai-remote                          # same chat, through an SSH tunnel to a remote Ollama
```

In a chat, type `/` commands such as `/persona`, `/tools`, `/mcp`, `/history`, `/edit`, `/think`,
`/team`, `/search`, `/docs`, `/add`, `/facts`, `/campaign`, `/export`, `/context`, `/compact`, or
`exit` to leave. Full guide: [Install and configure](docs/user-guide/install.md).

## Configuration

Copy [`.env.example`](.env.example) to `.env`. Real environment variables override `.env`, and
command-line options override both. The most useful ones:

| Variable | Purpose | Default |
| --- | --- | --- |
| `SENSAI_MODEL` | chat model | none |
| `OLLAMA_HOST` | Ollama base URL | `http://localhost:11434` |
| `SENSAI_PERSONA` | startup persona | none |
| `SENSAI_DB` | session database | `outputs/sensai.sqlite3` |
| `SENSAI_DATA_DIR` | files the Python sandbox can read | `./data` if it exists |
| `SENSAI_DOCS`, `SENSAI_EMBED_MODEL` | documents to search (empty turns search off), embedding model | `./data/docs`, `nomic-embed-text` |
| `SENSAI_RAG` | `advanced` or `basic` document search | `advanced` |
| `SENSAI_SEARCH_PROVIDER`, `SENSAI_SEARCH_API_KEY` | `brave`, `duckduckgo` or `off` | Brave with a key, else DuckDuckGo |
| `SENSAI_CACHE`, `SENSAI_EXAMPLES` | `1` turns on the semantic cache / picked examples | off |
| `SENSAI_CONTEXT_LENGTH` | context window in tokens | chosen by Ollama |
| `SENSAI_OPERATION_TIMEOUT` | seconds per turn | `120` |
| `SENSAI_SSH_HOST` | SSH alias for a remote Ollama | none |
| `SENSAI_MCP_CONFIG` | MCP servers file | `mcp.json` |

**MCP servers**: copy [`mcp.example.json`](mcp.example.json) to `mcp.json`, then `/mcp reload` in
the chat (or **Reload MCP** on the web) and `/tools` to see what was loaded:

```json
{
  "mcpServers": {
    "sensai": {"command": "python", "args": ["-m", "sensai.mcp.server"]},
    "time": {"command": "uvx", "args": ["mcp-server-time==2026.10.28"]}
  }
}
```

Everything Sensai writes goes to `outputs/` (git-ignored). Details: [MCP setup](docs/user-guide/mcp.md),
[Tools and sandbox](docs/user-guide/tools.md), [Remote Ollama over SSH](docs/operations/remote-ollama.md).

## How it works

```text
 terminal (sensai)  ─┐
                     ├─> chat session ──> Ollama HTTP API (/api/chat, /api/embed)
 web UI (sensai-web) ┘        │
                              ├─ guardrails (input and output)
                              ├─ tool registry: built-ins, file tools, MCP clients
                              ├─ RAG: local vector index over data/docs
                              └─ SQLite: sessions, profile, cache · JSONL usage log
```

- `src/sensai/` is the core: `llm/` (a thin `requests`-based Ollama client with streaming,
  structured output and embeddings), `chat/` (sessions, personas, compression, agents, reasoning),
  `tools/`, `mcp/`, `rag/`, `guardrails/`, `memory/`, `quality/`, `campaign/`, `weekly/`, `release/`.
- `web/sensai_web/` is a standard-library HTTP server plus a dependency-free JavaScript front end.
- Runtime dependencies: `pydantic`, `pydantic-settings` and `requests`. That's it.

A tool request in a reply is intercepted, approved if needed, run, and its result fed back to the
model until the answer is complete. Interrupted or failed turns are never saved. More:
[How it works](docs/overview/how-it-works.md) and [Architecture](docs/developer-guide/architecture.md).

## Tests and evals

```bash
python -m pytest -q tests/unit                                   # offline, no Ollama needed
SENSAI_TEST_MODEL=gemma3:1b python -m pytest tests/integration -v -rs   # live, optional
```

CI runs the unit suite on every push and pull request to `main`.

The [`evals/`](evals/) folder holds model-in-the-loop evaluations that need Ollama:

| Eval | What it measures |
| --- | --- |
| [`faithfulness/`](evals/faithfulness/README.md) | an LLM judge scores answers for relevance, coherence and faithfulness, and checks how far to trust the judge with planted errors |
| [`rag/compare.py`](evals/rag/compare.py) | basic vs advanced document search: right sources kept, wrong or outdated ones dropped |
| [`prompt_compare/`](evals/prompt_compare/README.md) | two dated prompt versions on the same questions, with latency and tokens |
| [`adversarial/`](evals/adversarial/README.md) | a manual red-teaming runner and attack catalogue |

See [Testing](docs/developer-guide/testing.md) for the full picture.

## Documentation

Full docs at **<https://omarcodes022.github.io/Sensai/>** (MkDocs Material, sources in [`docs/`](docs/README.md)).
Preview locally:

```bash
pip install -r requirements-docs.txt && mkdocs serve
```

## License

No license file has been added yet, so default copyright applies. Open an issue if you would like to
reuse the code.
