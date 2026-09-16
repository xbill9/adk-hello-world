# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Starter kit for Google ADK 2.x (`google-adk>=2.0.0`) agents on Gemini. Two agents live under `src/agents/`: `adk_hello_world` (Python, `agent.py`) and `Agent1` (declarative `root_agent.yaml`).

## Commands

The `Makefile` is authoritative; `GEMINI.md` and `README.md` describe the same targets and must be kept in sync when targets change.

- `make test` — `python3 -m unittest discover -s tests -v`. Tests stub out `google.adk.agents`, so they need no ADK install or credentials (they do need system tz data).
- `make lint` — `ruff check src/ tests/`, configured by `ruff.toml` (lint only; don't use `ruff format`).
- `make format` — autopep8 with default settings; a PostToolUse hook also runs it on every edited `.py` file.
- `make web` / `make api` point at `src/agents` (all agents); `make run` / `make run-agent1` point at one agent.

## Environment and auth

- `make` targets do **not** source `set_env.sh`; the `*.sh` launchers do. Credentials must already be in the shell when using `make`.
- `set_env.sh` must be **sourced** (it uses `return`), and prompts on a TTY. Set `USE_GEMINI_KEY=y|n` to skip the prompt. It calls gcloud (`projects describe`, `compute project-info`), so it is slow and needs gcloud auth.
- Both auth paths are in real use — never assume one:
  - Vertex AI: `GOOGLE_GENAI_USE_VERTEXAI=TRUE`, credentials from ADC (`set_adc.sh`).
  - Gemini API key: `USE_GEMINI_KEY=y`, key read from `~/gemini.key`.
- `PROJECT_ID` comes from `gcloud config get project`, not from `~/project_id.txt` (that file is only checked for existence).
- Most `.sh` files have no shebang and `set_env.sh` uses bash-only syntax — invoke them with `bash`, not `sh`.
- `src/.env` and `src/agents/.env` are committed; never put secrets in them.

## Agents

- Python agents must expose a module-level `root_agent`, and the package `__init__.py` must `from . import agent`.
- Tools are plain functions with docstrings returning `{"status": ..., ...}` dicts. `get_weather` returns an error on purpose (no weather provider) — do not make it fabricate data.
- `Agent1` uses the built-in `google_search` grounding tool, which ADK does not allow alongside other tools on the same agent; add a sub-agent instead.
- `src/agents/Agent1/tmp/Agent1/` is intentional — leave it in place.
- Cloud Run deploy (`cloudrun.sh`) ships only `adk_hello_world` (`AGENT_PATH`), with `--with_ui`.
