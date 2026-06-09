# IndexMesh .github

Organization profile, repository defaults, and community health files for the IndexMesh GitHub organization.

## Purpose

This repository controls the public organization profile shown on GitHub and will hold shared templates for IndexMesh repositories as the platform moves from pre-launch validation into active software buildout.

## Organization Context

IndexMesh is a brand visibility infrastructure platform for AI tools, SaaS startups, micro-SaaS founders, and founder-led brands.

The platform helps brands build a connected public presence across:

- Websites and structured entity data
- Search engines and AI answer engines
- Social platforms and launch communities
- Developer ecosystems and authority surfaces
- Cross-platform content and engagement workflows

## Core Repository Map

| Repository | Purpose |
|---|---|
| `platform` | Umbrella repo, submodules, Docker Compose, Makefile |
| `frontend` | Static marketing site for `indexmesh.ai` |
| `app` | User dashboard for `app.indexmesh.ai` |
| `api` | FastAPI backend and business logic layer |
| `ai-indexmesh` | Content Mesh LangGraph agents |
| `ai-genxeo` | GenXEO SEO/AEO analysis engine |
| `ai-conversation` | Conversation Builder agents |
| `docs` | Source of truth for product, architecture, business, and operations decisions |

## Working Rules

- Follow the docs repo before making product or architecture changes.
- Keep AI services internal-only and stateless.
- Keep business logic in the API.
- Never commit secrets or environment files.
- Use one focused commit per concern.

## Public Profile

The public organization profile lives at:

`profile/README.md`
