# IndexMesh

IndexMesh is a unified brand discoverability and engagement platform for AI tools, SaaS startups, micro-SaaS founders, and founder-led brands.

Most brands launch with a website and scattered profiles. IndexMesh helps turn that public footprint into a connected, verifiable visibility system across search, AI answer engines, social platforms, launch communities, developer ecosystems, and authority surfaces.

## What We Build

IndexMesh is brand visibility infrastructure. The platform is built around five pillars:

- Entity Foundation: consistent brand identity, descriptions, schema, and sameAs links across public surfaces
- Platform Footprint: structured platform selection based on product type, audience, market, and content capability
- Content Mesh: platform-native content where each surface carries a different part of the story
- Engagement Layer: context-aware comment generation and community participation through Conversation Builder
- Visibility Measurement: Index Mesh Score, before and after reporting, and technical discoverability checks

IndexMesh is not a generic SEO agency, social media posting service, backlink scheme, or ranking guarantee. It measures and improves visibility infrastructure, not vanity metrics.

## Repositories

| Repository | Purpose | Status |
|---|---|---|
| `platform` | Umbrella repo for submodules, Docker Compose, and local development | Private |
| `frontend` | Static marketing site for `indexmesh.ai` and `indexmesh.in` | Private |
| `app` | Client dashboard for `app.indexmesh.ai` | Private |
| `api` | FastAPI backend for auth, brands, credits, sprints, approvals, reports, and AI orchestration | Private |
| `ai-indexmesh` | LangGraph content mesh agents | Private |
| `ai-genxeo` | GenXEO SEO/AEO analysis engine | Private |
| `ai-conversation` | Conversation Builder comment generation agents | Private |
| `docs` | Product, architecture, business, and operations source of truth | Private |
| `xeo-engine` | Search experience optimization engine workspace | Private |
| `indexmesh-wordpress` | WordPress plugin for AI visibility infrastructure: robots governance, llms.txt, schema readiness, SEO-provider compatibility, and Mesh AI connection points | Private |

## Architecture Principles

- The API is the only public backend entry point.
- AI services are internal-only and stateless.
- Business logic lives in the API.
- Secrets come from environment variables only.
- Product and architecture decisions are documented before implementation.

## Current Phase

IndexMesh is in pre-launch validation. Manual pilots come before automation so the software reflects a proven delivery workflow.

Primary domain: [indexmesh.ai](https://indexmesh.ai)

Founder: Xavier P J, also known as Xavier Emerson
