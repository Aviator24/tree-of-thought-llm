# Repository Guidelines

## Project Structure & Module Organization
Code lives under `src/tot`, split into `tasks/` (problem definitions), `prompts/` (prompt templates), `methods/` (search strategies), and `data/` (task assets). `run.py` wires Tree-of-Thoughts search with different tasks, while `scripts/{game24,text,crosswords}/` hold reproducible experiment runners. Long-form outputs are stored in `logs/<task>/…json`, and visual assets stay in `pics/`. Keep new modules importable via `src/tot/__init__.py` and document novel arguments in `README.md`.

## Build, Test, and Development Commands
- `pip install -r requirements.txt && pip install -e .` installs all dependencies and exposes the `tot` package for local edits.
- `python run.py --task game24 --backend gpt-4 --method_generate propose --method_evaluate value` runs the canonical BFS ToT pipeline; tweak flags when validating new ideas.
- `sh scripts/game24/bfs.sh` (or the analogous script under `scripts/text/` or `scripts/crosswords/`) executes the paper configurations end-to-end and logs trajectories to `logs/`.

## Coding Style & Naming Conventions
Target Python 3.7+ with 4-space indents, PEP 8 spacing, and descriptive snake_case for modules/functions plus PascalCase for task classes (see `src/tot/tasks/game24.py`). Use f-strings for logging, prefer explicit keyword arguments, and keep prompts as multiline strings under `tot/prompts/`. If you add dependencies, update both `requirements.txt` and the `pyproject.toml` metadata.

## Testing Guidelines
This repo relies on integration-style smoke tests. When modifying search logic, run both a ToT path (`python run.py … --naive_run False`) and a naive baseline (`--naive_run True`) for the affected task. For scripted experiments, re-run the relevant `scripts/<task>/*.sh` file and attach the resulting `logs/<task>/…json` diff in your PR. New tasks should include deterministic unit helpers (e.g., input validators) alongside docstrings that explain expected outputs.

## Commit & Pull Request Guidelines
Follow the existing bracketed subject tags (e.g., `[feature]`, `[fix]`, `[docs]`) plus a concise imperative message, mirroring `git log`. Each PR description should summarize intent, list the exact commands used for testing, and link any tracked issues. Include configuration notes (model, temperature, token limits) and, when UI artifacts are involved, add screenshots or sample log excerpts. Keep branches rebased before requesting review.

## Security & Configuration Tips
Never commit API keys; set `OPENAI_API_KEY` via your shell profile or a secrets manager, and reference it through environment lookups only. Scrub sensitive inputs from `logs/` prior to sharing, and document any rate-limit or cost-related knobs you introduce so others can reproduce safely.
