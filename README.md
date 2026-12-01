# Agentic Video

Automated short-form video generation system covering end-to-end workflows: research, production pipelines, distribution funnels, and performance analytics.

## Scope

- **Research** (`research/`): Topic discovery, hook analysis, competitor breakdowns, and script ideation.
- **Pipelines** (`pipelines/`): Automated video generation, editing, captioning, voiceover, and rendering workflows.
- **Funnels** (`funnels/`): Publishing schedules, cross-platform distribution, CTAs, and conversion tracking.
- **Analytics** (`analytics/`): Retention metrics, view velocity, A/B test results, and feedback loops into research.
- **Skills** (`.agents/skills/`): Reusable agent skills (Matt Pocock-style) for each stage of the workflow.

## Structure

```text
.
├── .agents/
│   └── skills/       # Reusable agent skills
├── analytics/        # Performance tracking & feedback loops
├── funnels/          # Distribution & conversion workflows
├── pipelines/        # Video generation & rendering pipelines
├── research/         # Topic, hook, and trend research
├── AGENTS.md         # Agent instructions and repo conventions
└── README.md
```

## Getting Started

1. Add or install skills in `.agents/skills/`.
2. Define research and pipeline specs in their respective directories.
3. Connect analytics outputs back into research prompts to iterate on what performs.
