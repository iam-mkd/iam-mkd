## Hi, I'm Mrinmoy

I build developer tools for running and testing AI agents, plus backend services that keep working when things fail.

## What I'm building

### [WorldTree](https://github.com/iam-mkd/WorldTree)

Go · v0.1.0

Gives every parallel AI coding agent its own local runtime, not just its own git worktree. One binary turns any
docker-compose project into an isolated world: collision-free ports, its own Postgres and Redis, crash-safe cleanup,
and `doctor --prove` to check that no two worlds share data.

```sh
brew install iam-mkd/tap/worldtree
```

### [RunWeave](https://github.com/iam-mkd/RunWeave)

Python · v0.1 on PyPI

A test harness for AI agents: evals with pass-rate gates, load tests, seeded provider faults (rate limits, timeouts,
broken tool calls) and version comparisons. Runs offline, no API key.

```sh
uv tool install runweave
```

### [ScoutFlow](https://github.com/iam-mkd/ScoutFlow)

Python

An agent that turns a shopping request into tool calls, typed product records and an answer grounded in scraped prices,
with a 30-case evaluation suite that shows exactly where a live model falls short.

## Smaller projects

- **[URL Shortener](https://github.com/iam-mkd/URL-Shortener)** (Java, Spring Boot): Snowflake-style IDs, Base62
  codes, Redis-first redirects with MongoDB fallback, rate limiting and click analytics.
- **[Production Issue Analyser](https://github.com/iam-mkd/AI-Powered-Production-Issue-Analyser)** (Python, FastAPI):
  turns an error and its logs into a summary, a severity and the next thing to check, as schema-validated JSON.

## What I build with

- **Languages:** Go, Python, Java, SQL
- **Backend:** Spring Boot, FastAPI, asyncio
- **Data:** PostgreSQL, Redis, MongoDB, ChromaDB
- **AI:** LangChain, LangGraph, Ollama, Pydantic, LLM evaluation
- **Infra and tooling:** Docker Compose, OpenTelemetry, GitHub Actions, GoReleaser

More at [portfolio.mrinmoydas.dev](https://portfolio.mrinmoydas.dev).
