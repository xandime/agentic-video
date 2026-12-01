# AGENTS.md

This repository is an agentic workspace for automated short-form video generation.

## Conventions

- Keep each stage modular: `research/`, `pipelines/`, `funnels/`, `analytics/`.
- Place reusable agent skills in `.agents/skills/<skill-name>/SKILL.md`.
- Do not commit rendered media files (`*.mp4`, `*.mov`, `*.mp3`, `*.wav`) or secrets (`.env`).
