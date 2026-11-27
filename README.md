### Şakir Çimen

Team Lead and hands-on architect seasoned in AI-assisted development, with 9+ years shipping backend systems across Turkey, UAE, and Germany. Mentored teams in every role, drove product decisions alongside stakeholders, and delivered under government deadlines and startup pressure alike. Currently modernizing a mission-critical tax platform serving millions, while directing, reviewing, and working on multi-agent AI systems in personal projects.

Available worldwide for both full-time employment and B2B contract opportunities, remote-first.

---

#### [KutAI](https://github.com/msakirc/kutai) · open-source agent system and 23 packages · *Feb 2026 – Present*

- Telegram-driven agentic system running multi-step missions on local GPU and cloud LLMs, built while directing and reviewing Claude Code over 3,200+ commits.
- ReAct agent runtime over 38 tool modules and MCP servers, embedding and BM25 RAG for memory, task queue with admission control, retries, and a dead-letter queue.
- Model router sizing up each task against benchmarked model intelligence, balancing quotas, cost, time, and GPU load via a 15-signal matrix with multipliers mirroring the resources in play.
- Layered open-source packages that work together — a llama.cpp minder for safe model swaps, a rate-limit bookkeeper for cloud LLMs, a matchmaker picking MCP servers and APIs per task, an audit that makes every layer justify itself, and a web fetcher that outmaneuvers anti-bot systems.
- Evals and guardrails that trust no single layer: LLM-graded step outcomes, a fail-closed critic gate before irreversible actions, a tripwire for loops or runaway output, a bouncer for risky shell commands, a black-box flight recorder, and a supervisor that restarts processes on missed heartbeats.

#### Pinned

- **[kutai](https://github.com/msakirc/kutai)** · the agent system this profile is built around
- **[fatih-hoca](https://github.com/msakirc/fatih-hoca)** · the model router
- **[coulson](https://github.com/msakirc/coulson)** · the agent runtime — ReAct loop, tool execution, context building, guards
- **[vecihi](https://github.com/msakirc/vecihi)** · async web fetcher that escalates HTTP → TLS fingerprint → stealth → headless browser when a site blocks it
- **[yasar-usta](https://github.com/msakirc/yasar-usta)** · Telegram-controlled process supervisor — heartbeat hang detection, escalating restart backoff, multi-project hub
- **[gizli-kalsin](https://github.com/msakirc/gizli-kalsin)** · keeps secrets out of Claude Code traffic

#### Skills

**AI & ML:** AI Agents & Multi-Agent Systems, AI-Assisted Development, Model Context Protocol (MCP), Generative AI & Large Language Models, Retrieval-Augmented Generation (RAG), Tool Calling, LLM Evaluation, AI Guardrails, LLM Inference, llama.cpp, NLP
**Languages:** Kotlin, Java, Python, SQL, C, JavaScript
**Backend:** Spring Boot, Spring Security, Spring Data, Hibernate, Vaadin
**Infrastructure:** Terraform, Docker, Kubernetes, Maven, Gradle
**Cloud (AWS):** Lambda, EC2, S3, RDS, SES, Cognito, CloudFront
**Data:** PostgreSQL, MySQL, SQLite, Redshift, DynamoDB, MongoDB, Redis, Elasticsearch
**API & Integration:** REST, SOAP/WSDL, gRPC, OpenAPI/Swagger, OAuth2, SCIM, Keycloak
**Messaging:** RabbitMQ, SQS, SNS, Kinesis, Firehose, EventBridge

#### Full resume

[Source (LaTeX)](https://github.com/msakirc/cv) · [PDF](https://github.com/msakirc/cv/blob/main/Sakir_Cimen_Resume.pdf)

---

[LinkedIn](https://linkedin.com/in/sakircimen) · [Credly](https://www.credly.com/users/sakir-cimen) · Ankara, Turkey
