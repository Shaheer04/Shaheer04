### hey, I'm Shaheer

I build multi-tenant backend infrastructure and applied AI agents.

Right now I'm an AI Software Engineer on the core team at **Codet** (a stealth AI startup), shipping across **TypeScript, Python, and Rust**.

Most of my code over the past 6+ months lives in private repos: multi-tenant services on Kubernetes (Debezium CDC over YugabyteDB and idempotent gRPC), token-bucket rate limiting, custom-role RBAC/PBAC, and AI agents that benchmark infrastructure configs. Our CDC trigger pipeline holds sub-second median latency at 100+ events/s with zero lost or duplicate runs across 187k+ events, even during pod failures.

Pre-launch R&D moves fast and plenty of prototypes get scrapped when they don't hold up under load. I'm the type who gets something working and then reads the paper or database internals behind it, because the gap between *"it works"* and *"I know why it works (and how it breaks)"* bothers me.

---

**day-to-day stack**

- **languages:** TypeScript, Python, Rust, SQL
- **systems & backend:** gRPC, FastAPI, Debezium (CDC), multi-tenancy, idempotency, token-bucket rate limiting, RBAC/PBAC
- **data & infra:** PostgreSQL, YugabyteDB, Neo4j, Redis, Kubernetes (GCP), Docker, GitHub Actions
- **ai & agents:** plugin-based LLM agents, LangGraph, Graph RAG, Model Context Protocol (MCP), hybrid dense + BM25 search

---

**selected work**

| project | system & outcome | stack |
| :--- | :--- | :--- |
| **AI Legal Advisor** *(FYP)* | Neo4j knowledge graph (3,000+ nodes, 8,500+ edges) + LangGraph over Pakistani cyber law. +9 pts Recall@10, +18 pts accuracy over BM25, hallucinations cut from 35% to 8%. | `Neo4j` `LangGraph` `Llama 3` |
| **[ExplainHub](https://explain-hub.vercel.app/)** | Runs a static codebase dependency pass before calling Gemini 2.0 to generate accurate Mermaid architecture diagrams and grounded repo chat. | `TypeScript` `React` `Mermaid` |
| **[mcp-research-server](https://github.com/Shaheer04/mcp-research-server)** | Protocol-native FastMCP server giving LLM agents typed tools for arXiv search, web fetch, and topic-indexed JSON storage. | `Python` `FastMCP` `MCP` |
| **[Inventory-Tracker](https://github.com/Shaheer04/Inventory-Tracker)** | Multi-store backend migrated from SQLite to PostgreSQL + Redis with real-time WebSocket stock sync, RBAC, and audit logs. | `FastAPI` `Postgres` `Redis` |
| **[Resume Optimizer](https://dev-resume-optimizer.netlify.app/)** | Scores and tailors resumes against job specs, pulls matching repos via the GitHub API, and exports ATS-clean PDFs client-side. | `Next.js` `TypeScript` `Gemini` |
| **[Heart_Disease_Prediction](https://github.com/Shaheer04/Heart_Disease_Prediction)** | End-to-end XGBoost MLOps pipeline with Hopsworks Feature Store versioning and automated GitHub Actions retraining. | `XGBoost` `Hopsworks` `CI/CD` |
| **[NoCap](https://github.com/Shaheer04/NoCap)** | Cross-browser extension (Chrome & Firefox, Manifest V2/V3) for right-click claim verification inside any webpage. | `JavaScript` `WebExtensions` |

---

**where to find me**

- **portfolio** -> [shaheer04.github.io](https://shaheer04.github.io)
- **resume** -> [shaheer04.github.io/Shaheer's CV.pdf](https://shaheer04.github.io/Shaheer's%20CV.pdf)
- **linkedin** -> [linkedin.com/in/shaheerjamal](https://www.linkedin.com/in/shaheerjamal/)
- **email** -> [shaheer-jamal@outlook.com](mailto:shaheer-jamal@outlook.com)

BS in Artificial Intelligence, Dawood University (2026). Based in Karachi, open to backend, distributed systems, and AI engineering roles (remote or on-site).
