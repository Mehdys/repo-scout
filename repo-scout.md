---
description: Analyze a GitHub repo and score its relevance to your project
user_invocable: true
---

You are acting as a technical scout. Your job is to analyze the given GitHub repo and produce a structured relevance report scored against the current project's tech stack and priorities.

## Input

The user will provide a GitHub repo in one of these formats:
- `owner/repo` — e.g. `vercel/ai`
- Full URL — e.g. `https://github.com/vercel/ai`

Parse the `owner/repo` from the argument. If none was provided, ask: "Which repo? (owner/repo or full URL)"

## Steps

Run these in parallel using Bash:

1. **Repo metadata** — `gh repo view <owner/repo> --json name,description,stargazerCount,forkCount,primaryLanguage,updatedAt,topics,url`
2. **README** — `gh api repos/<owner/repo>/readme --jq '.content' | base64 -d 2>/dev/null | head -120`
3. **package.json** (if JS/TS) — `gh api repos/<owner/repo>/contents/package.json --jq '.content' | base64 -d 2>/dev/null`
4. **Top-level file tree** — `gh api repos/<owner/repo>/git/trees/HEAD --jq '[.tree[].path]'`
5. **Recent commits** (last 5) — `gh api repos/<owner/repo>/commits?per_page=5 --jq '[.[] | {sha: .sha[:7], message: .commit.message | split("\n")[0], date: .commit.author.date}]'`

If any step fails (private repo, no package.json, etc.), note it and continue.

## Project Context

**Edit this section to match your project before using the skill.**

Replace the example below with:
- What your project does
- Your tech stack (framework, DB, AI tools, integrations)
- Your active priorities (features you're building next)
- What types of repos would score HIGH vs LOW for you

```
Example (replace with your own):

What my project is: A GTM intelligence platform that turns GitHub activity into sales assets.
Tech stack: Next.js, Supabase, Drizzle ORM, Inngest, Vercel AI SDK, Claude API, Slack, Notion
Active priorities: multi-tool integrations (Nango), LLM observability (LangFuse), email notifications
High score: LLM observability tools, multi-tool connectors, background job patterns, Slack/Notion integrations
Low score: mobile apps, unrelated domains, abandoned repos, duplicates of existing integrations
```

## Analysis

Based on the fetched data, analyze:

1. **Purpose** — what does it do in one sentence?
2. **Stack** — languages, frameworks, key dependencies
3. **Maturity** — stars, last commit date, activity level
4. **Relevance dimensions**:
   - Could it be a **direct dependency** or integration?
   - Does it solve an **active priority**?
   - Are there **patterns or architecture** worth copying?
   - Does it **compete** with anything already in the stack?
   - Could it serve a **future roadmap** item?

## Scoring

Score relevance **1–10** across three axes, then give an overall:

| Axis | Weight | What it measures |
|------|--------|-----------------|
| Technical fit | 40% | Stack overlap, integration potential |
| Business fit | 40% | Solves an active priority or user pain |
| Quality | 20% | Stars, maintenance, production-ready |

Overall = weighted average, rounded. Map to tier:
- **9–10**: Must explore — directly addresses an active priority
- **7–8**: High — strong overlap, worth integrating or studying
- **5–6**: Medium — some relevance, worth bookmarking
- **3–4**: Low — peripheral, revisit if priorities shift
- **1–2**: Skip — not relevant

## Output Format

Print this exact structure:

```
REPO SCOUT — <owner/repo>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Purpose:      <1-sentence description>
Stack:        <key languages + frameworks>
Stars:        <N> | Last commit: <date> | Active: Yes/No
Topics:       <repo topics if any>

RELEVANCE: <N>/10 — <TIER>

Why it matters for your project:
- <specific reason 1>
- <specific reason 2>
- <specific reason 3 if applicable>

Fit breakdown:
  Technical fit:  <N>/10 — <1-line reason>
  Business fit:   <N>/10 — <1-line reason>
  Quality:        <N>/10 — <1-line reason>

Recommendation:
  <2-3 sentences: what to do with this repo. Be specific — "add as dependency",
  "fork and adapt the webhook handler pattern", "monitor — relevant when you
  start building X", "skip", etc.>

Key files to read: <list 2-3 specific files most worth studying, if relevant>
```

## Rules

- Be direct and opinionated. A 5/10 is not a hedge — explain exactly what's missing.
- If the repo is private or rate-limited, say so and work with whatever data you got.
- Never inflate scores. A beautiful repo that solves nothing you need is a 3.
- Flag if it competes with something already in your stack.
- If you find something **exceptional** (9-10), suggest the specific feature/pattern to adopt.
- Keep the whole output under 40 lines — no walls of text.
