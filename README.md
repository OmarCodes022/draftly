<h1 align="center">Draftly</h1>

<p align="center"><b>Your own AI social media manager, running 100% on your machine.</b><br>
Posts, captions, DM replies, weekly plans and performance reports, written in your voice and kept on-brand.</p>

<p align="center">
  <a href="https://github.com/OmarCodes022/draftly/actions/workflows/tests.yml"><img alt="Tests" src="https://github.com/OmarCodes022/draftly/actions/workflows/tests.yml/badge.svg"></a>
  <a href="pyproject.toml"><img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-blue.svg"></a>
  <a href="https://omarcodes022.github.io/draftly/"><img alt="Docs" src="https://img.shields.io/badge/docs-online-teal.svg"></a>
  <a href="https://ollama.com"><img alt="Runs on Ollama" src="https://img.shields.io/badge/runs%20on-Ollama-black.svg"></a>
  <img alt="Local only" src="https://img.shields.io/badge/data-stays%20local-brightgreen.svg">
</p>

<p align="center">
  <img src="docs/screenshots/chat-captions.png" alt="Draftly web UI: two caption drafts for a serum, using only the approved claim, marked as drafts for review" width="900">
</p>

Draftly is a private AI assistant for content creators. It runs on a local [Ollama](https://ollama.com)
model, so your brand documents, community messages and stats never leave your computer: no hosted
service, no account, no telemetry. Everything it writes is a **draft for you to review**. Draftly never
posts, sends or schedules anything on Instagram or any other platform; you stay the one who publishes.

Use it from the **terminal** or from a **web UI** served on `127.0.0.1`. Add `?mock=1` to the web UI's URL for a full demo without a model.

## What it does for you

- **Writes posts and captions in your voice.** It follows the voice in your profile and brand files, takes last week's valid posts as examples, and only uses product claims you have approved.
- **Drafts DM and comment replies.** Kind, short suggestions for your community questions. They are never sent; you copy the ones you like.
- **Plans your week.** One command prepares the week's posts, DM replies, a content calendar (date, time, theme) and a performance report.
- **Prepares campaign docs.** A weekly campaign document (report, replies, posts, calendar) you edit by asking in plain words, and approve section by section.
- **Reports on performance.** Turns your engagement export (reach, engaged accounts) into a weekly report with the rate computed exactly, never guessed by the model.
- **Keeps replies on-brand and safe.** Unapproved or out-of-date claims, and claim words like "cures" without an approved text, are blocked, emails, phone numbers and @handles are redacted, and prompt-injection attempts are refused.
- **Knows your brand.** It searches your own brand documents (product sheets, FAQ, voice guide) and shows the sources under each answer.
- **Works in roles.** Switch between a writer, a community manager and an analyst, or let a small team of agents (researcher, writer, reviewer) work on one piece together.

## A look around

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/chat-tool-calculate.png" alt="The analyst persona calls the calculate tool to get an exact engagement rate"><br><sub><b>Exact numbers, not guesses.</b> The analyst calls the <code>calculate</code> tool for the engagement rate.</sub></td>
    <td width="50%"><img src="docs/screenshots/chat-run-python.png" alt="An approval card asks before running Python code in the sandbox"><br><sub><b>You approve every code run.</b> Python runs in a limited sandbox only after you click Run.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/brand-approved-claims.png" alt="The approved claims register with approved and unapproved claims"><br><sub><b>Approved claims register.</b> Read from <code>data/brand.json</code>, with sources and validity dates.</sub></td>
    <td width="50%"><img src="docs/screenshots/personas.png" alt="Three persona cards: writer, community manager and analyst"><br><sub><b>Personas.</b> A writer, a community manager and an analyst, editable from the page.</sub></td>
  </tr>
</table>

<sub>Chat screenshots use the built-in demo mode (<code>?mock=1</code>, scripted replies, no model). The claims and personas pages come from the real backend with the sample brand.</sub>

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

Before switching niche or platform, read [Using your own brand](docs/reference.md#using-your-own-brand): a few prompts still describe the sample brand.

## Quickstart

You need Python 3.10+ and [Ollama](https://ollama.com) running (`ollama serve`). The terminal chat runs on macOS and Linux. The code still uses its first name, so the package and commands are `sensai`.

```bash
git clone https://github.com/OmarCodes022/draftly.git && cd draftly
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt        # installs sensai in editable mode, with pytest

ollama pull gemma3:1b                  # a small chat model
ollama pull nomic-embed-text           # optional: enables brand document search

sensai gemma3:1b                       # terminal chat
sensai-web gemma3:1b                   # web UI at http://127.0.0.1:8765/ (--port to change)
```

Tool calling and the weekly run work best with a larger model such as `qwen2.5`. More commands, `/` chat commands and every setting: [Reference](docs/reference.md).

## Learn more

| | |
| --- | --- |
| [Features in detail](docs/reference.md#features-in-detail) | everything Draftly can do, grouped by area |
| [Configuration](docs/reference.md#configuration) | environment variables, MCP servers, where files go |
| [How it works](docs/reference.md#how-it-works) | architecture sketch and the three runtime dependencies |
| [Tests and evals](docs/reference.md#tests-and-evals) | unit suite (offline), live tests, model-in-the-loop evals |
| [Full documentation](https://omarcodes022.github.io/draftly/) | MkDocs site, sources in [`docs/`](docs/README.md) (`pip install -r requirements-docs.txt && mkdocs serve`) |

## License

No license file has been added yet, so default copyright applies. Open an issue if you would like to
reuse the code.
