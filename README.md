# repo-scout

A Claude Code slash command that analyzes any GitHub repository and scores its relevance to your project.

Give it a repo. Get back a structured verdict in seconds.

```
/repo-scout vercel/ai
/repo-scout Nangohq/nango
/repo-scout https://github.com/langfuse/langfuse
```

---

## Install

Copy `repo-scout.md` into your project's `.claude/commands/` directory:

```
your-project/
└── .claude/
    └── commands/
        └── repo-scout.md
```

Claude Code picks it up automatically as `/repo-scout`.

---

## Usage

```
/repo-scout owner/repo
/repo-scout https://github.com/owner/repo
```

If you run it with no argument, it will ask you which repo to analyze.

---

## Output

```
REPO SCOUT — langfuse/langfuse
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Purpose:      Open-source LLM observability — traces, evals, cost tracking
Stack:        Next.js, TypeScript, Postgres, Prisma, OpenTelemetry
Stars:        6.2k | Last commit: 2 days ago | Active: Yes
Topics:       llm-observability, opentelemetry, ai, tracing

RELEVANCE: 9/10 — MUST EXPLORE

Why it matters for your project:
- Directly solves LLM observability for all AI API calls
- Self-hostable on Vercel + Postgres — zero new infra needed
- OpenTelemetry SDK works with Vercel AI SDK out of the box

Fit breakdown:
  Technical fit:  9/10 — Next.js + Postgres, Vercel AI SDK compatible
  Business fit:  10/10 — Active priority, production-ready, OSS
  Quality:        9/10 — 6k stars, daily commits, used in prod by many

Recommendation:
  Add LangFuse SDK as a dependency. Wrap your model calls to emit traces
  automatically. Self-host on existing Postgres or use langfuse.com cloud
  (free tier available). Start with the Next.js quickstart.

Key files to read: packages/shared/src/server/services/TraceService.ts,
  web/src/pages/api/public/traces.ts
```

---

## Scoring

Repos are evaluated across three axes:

| Axis | Weight | Measures |
|------|--------|---------|
| Technical fit | 40% | Stack overlap, integration potential |
| Business fit | 40% | Solves an active priority or user pain |
| Quality | 20% | Stars, maintenance, production-ready |

Tiers:

| Score | Tier |
|-------|------|
| 9–10 | Must explore |
| 7–8 | High |
| 5–6 | Medium |
| 3–4 | Low |
| 1–2 | Skip |

---

## Customize for your project

Open `repo-scout.md` and edit the **Project Context** section:

```markdown
## Project Context

What my project is: ...
Tech stack: ...
Active priorities: ...
High score: ...
Low score: ...
```

The skill uses this to calibrate every score. Without customizing it, scores default to a generic tech relevance assessment.

---

## Requirements

- [Claude Code](https://claude.ai/code) installed
- `gh` CLI authenticated — `gh auth login`
- GitHub token with `repo:read` scope (default `gh` setup covers this)

---

## How it works

Fetches in parallel via `gh` CLI:

- `gh repo view` — metadata (stars, language, topics, last updated)
- GitHub API `/readme` — first 120 lines
- GitHub API `/contents/package.json` — dependencies (JS/TS repos)
- GitHub API `/git/trees/HEAD` — top-level file tree
- GitHub API `/commits` — last 5 commits for activity signal

Falls back gracefully on private repos, missing files, or rate limits.

---

## License

MIT
