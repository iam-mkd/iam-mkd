## Hi, I'm Mrinmoy Kumar Das

Senior software engineer with 7+ years at Tata Consultancy Services on Citi's fraud, disputes and payments systems.
I build backend services on AWS, integrations, React frontends and AI features that keep working when things fail.

Based in Chennai, India. **Open to senior software engineering roles in backend, Java and AI**; open to remote.

[Portfolio](https://portfolio.mrinmoydas.dev) ·
[LinkedIn](https://www.linkedin.com/in/mrinmoy-kumar-das-749a32121) ·
[Résumé (PDF)](https://portfolio.mrinmoydas.dev/Mrinmoy-Kumar-Das-Resume.pdf) ·
[mrinmoy03das@gmail.com](mailto:mrinmoy03das@gmail.com)

## What I do

**Senior Engineer (IT Analyst), TCS** · Jun 2019 – present · Client: Citigroup, US Credit Retail Services

- **Backend systems:** secure Spring Boot microservices, REST and SOAP APIs, Kafka event-driven services and React
  frontends. Built and maintain 21 microservices that moved 100% of fraud and dispute cases off manual back-office work.
- **Cloud and reliability:** 7 internet-facing services on AWS (EC2, EKS, Lambda, S3, CloudWatch), plus Kubernetes and
  OpenShift. Integrations with banking systems hardened with retries, timeouts, circuit breakers and fallbacks. 30+
  production releases a year using canary, blue-green, rolling and feature-flag deployments.
- **AI engineering:** production RAG, agent evaluation and LLM tooling, tested like any other code.
- **Team lead:** mentored 13 engineers; I review pull requests, set coding standards and lead estimation.

### Results

| What changed | Result |
|---|---|
| Fixed Metaspace exhaustion in a production Drools rules service (rule restructuring, fact lifecycle, G1GC tuning) | **48.7% less memory**, the monthly forced restarts stopped |
| Moved six rule services from JBoss EAP/WildFly to Spring Boot on Java 17/21 with Kogito | **85% faster startup, 50% lower latency, 42% more throughput** |
| Built the backend of a production RAG reporting service (chunking, Qdrant embeddings, retrieval, model choice) and its React frontend | Dispute calls **28 → 24 minutes** on average |

## Open-source projects

- **[WorldTree](https://github.com/iam-mkd/WorldTree)** (Go): gives every parallel AI coding agent its own local
  runtime, not just its own git worktree. One binary turns any docker-compose project into an isolated world, with
  collision-free ports, its own Postgres and Redis, crash-safe cleanup and `doctor --prove` to check isolation.
  v0.1.0 on Homebrew: `brew install iam-mkd/tap/worldtree`.
- **[RunWeave](https://github.com/iam-mkd/RunWeave)** (Python): a test harness for AI agents. It runs evals with
  pass-rate gates, load tests, seeded provider faults (rate limits, timeouts, broken tool calls) and version
  comparisons, all offline with no API key. v0.1 on PyPI.
- **[ScoutFlow](https://github.com/iam-mkd/ScoutFlow)** (Python): an agent that turns a shopping request into tool
  calls, typed product records and an answer grounded in scraped prices. A 30-case evaluation suite shows exactly where
  a live model falls short.
- **[URL Shortener](https://github.com/iam-mkd/URL-Shortener)** (Java): Snowflake-style IDs, Base62 codes, Redis-first
  redirects with MongoDB fallback, rate limiting and click analytics.
- **[Production Issue Analyser](https://github.com/iam-mkd/AI-Powered-Production-Issue-Analyser)** (Python): a FastAPI
  endpoint that turns an error and its logs into a summary, a severity and the next thing to check, returned as
  schema-validated JSON.

## Tech stack

- **Languages:** Java 11/17/21, Python, Go, SQL, JavaScript
- **Backend:** Spring Boot, Spring Cloud, Spring Security, Spring Data JPA, Hibernate, FastAPI, REST, SOAP
- **Frontend:** React
- **Integration and messaging:** Apache Kafka, Apache Camel, Apache CXF, Apigee
- **Data:** Oracle, PostgreSQL, MongoDB, Redis, Qdrant
- **Cloud and delivery:** AWS (EC2, EKS, Lambda, S3), Kubernetes, OpenShift, Docker, Google Cloud, Jenkins, Tekton,
  Harness, Maven, Git
- **Observability:** CloudWatch, Grafana, Splunk, ELK, OpenTelemetry, ServiceNow
- **Quality and security:** JUnit 5, Mockito, OAuth2, JWT, mTLS, SonarQube, Snyk
- **AI:** LangChain, LangGraph, Ollama, Pydantic, RAG, LLM evaluation, GitHub Copilot, Devin, Claude Code

## Education

- B.Tech, Computer Science and Engineering, SRM University, Chennai (2019)
- [Google Cloud skill badge: Develop Serverless Applications on Cloud Run](https://www.credly.com/badges/9157ea15-c81b-41aa-a7f1-a1b2156e3468/public_url)
