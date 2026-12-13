# Sensai

**Your own AI social media manager, running 100% on your machine: posts, captions, DM replies, weekly plans and performance reports, written in your voice and kept on-brand.**

[![Tests](https://github.com/OmarCodes022/Sensai/actions/workflows/tests.yml/badge.svg)](https://github.com/OmarCodes022/Sensai/actions/workflows/tests.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](pyproject.toml)
[![Docs](https://img.shields.io/badge/docs-online-teal.svg)](https://omarcodes022.github.io/Sensai/)
[![Ollama](https://img.shields.io/badge/runs%20on-Ollama-black.svg)](https://ollama.com)

Sensai is a private AI assistant for content creators. It runs on a local [Ollama](https://ollama.com)
model, so your brand documents, community messages and stats never leave your computer: no hosted
service, no account, no telemetry. Everything it writes is a **draft for you to review**. Sensai never
posts, sends or schedules anything on Instagram or any other platform; you stay the one who publishes.

Use it from the **terminal** or from a **web UI** served on `127.0.0.1`.

<!-- Screenshot or GIF of the web UI goes here (no image in the repo yet). Tip: `sensai-web` + `?mock=1` gives a demo without a model. -->

## What it does for you

- **Writes posts and captions in your voice.** It follows the voice in your profile and brand files, takes last week's valid posts as examples, and only uses product claims you have approved.
- **Drafts DM and comment replies.** Kind, short suggestions for your community questions. They are never sent; you copy the ones you like.
- **Plans your week.** One command prepares the week's posts, DM replies, a content calendar (date, time, theme) and a performance report.
- **Prepares campaign docs.** A weekly campaign document (report, replies, posts, calendar) you edit by asking in plain words, and approve section by section.
- **Reports on performance.** Turns your engagement export (reach, engaged accounts) into a weekly report with the rate computed exactly, never guessed by the model.
- **Keeps replies on-brand and safe.** Unapproved or out-of-date claims, and claim words like "cures" without an approved text, are blocked, emails, phone numbers and @handles are redacted, and prompt-injection attempts are refused.
- **Knows your brand.** It searches your own brand documents (product sheets, FAQ, voice guide) and shows the sources under each answer.
- **Works in roles.** Switch between a writer, a community manager and an analyst, or let a small team of agents (researcher, writer, reviewer) work on one piece together.

## Sample brand and your own brand

The repository ships with a **fictional** creator, Nadia, and her skincare brand **Serein Studio** on
Instagram, so you can try everything out of the box. None of its products, claims or figures are real.

To use your own brand, replace the sample files in [`data/`](data/):

| File | What to put in it | Used by |
| --- | --- | --- |
| `data/brand.json` | your brand, products and claims (each with `approved`, `source` and validity dates) | guardrails, weekly run, brand facts page (`SENSAI_BRAND_FILE`) |
| `data/docs/*.md`, `*.txt` | product sheets, FAQ, brand voice guide | document search (`SENSAI_DOCS`, see [`data/docs/README.md`](data/docs/README.md)) |
| `data/profile.json` | your name, channel, voice, audience and rules | loaded with `SENSAI_PROFILE_FILE=data/profile.json` |
| `data/personas.json` | your roles (writer, community, analyst) | personas (`SENSAI_PERSONAS_FILE`, found by itself in `data/`) |
| `data/posts.json` | last week's posts, marked `valid` or not | examples of your voice for the weekly run |
| `data/dms.json` | anonymized community questions, marked `eligible` and `privacy_safe` | weekly DM replies |
| `data/engagement.csv` | your stats export, with a weekly row `date` like `2026-09-21/2026-09-27` | weekly report |
| `data/schedule.json` | recurring requests that run on their own | scheduled drafts (`SENSAI_SCHEDULE_FILE`) |

Good to know before you switch:

- Some built-in prompts still describe the sample brand (a skincare creator on Instagram). For another niche or
  platform, also adapt the main prompt (`src/sensai/chat/system_prompt.txt`, or point `SENSAI_PROMPT` to your own
  file), the weekly run prompts in `src/sensai/weekly/run.py` and `src/sensai/weekly/outputs.py`, the campaign edit
  prompt in `src/sensai/campaign/edits.py`, the team prompts in `src/sensai/chat/agents.py`, and the page title in
  `src/sensai/release/share.py`.
- The built-in personas are written in French (`redaction`, `communaute`, `analyse`); replace them with your own JSON file.
- Campaign documents and posts are labelled for Instagram.

## Features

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
- **MCP support**: plug in any stdio MCP server through `mcp.json`, every call approved in terminal and web. Sensai also exposes its own MCP server (`python -m sensai.mcp.server`).

**Insights and quality**
- **Usage log**: every model call logged to JSONL; `sensai --stats` or the Insights page show calls, errors, latency, tokens and tools.
- **Prompt versions**: dated prompts compared side by side, with one-click rollback.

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
ollama pull nomic-embed-text           # optional: enables brand document search

sensai gemma3:1b                       # terminal chat
sensai-web gemma3:1b                   # web UI at http://127.0.0.1:8765/ (--port to change)
```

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
`exit` to leave. Full guide: [Install and configure](docs/user-guide/install.md).

## Configuration

Copy [`.env.example`](.env.example) to `.env`. Real environment variables override `.env`, and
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

Everything Sensai writes goes to `outputs/` (git-ignored). Details: [Brand facts](docs/user-guide/brand-facts.md),
[Campaign](docs/user-guide/campaign.md), [Guardrails](docs/user-guide/guardrails.md),
[MCP setup](docs/user-guide/mcp.md), [Tools and sandbox](docs/user-guide/tools.md),
[Remote Ollama over SSH](docs/operations/remote-ollama.md).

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
