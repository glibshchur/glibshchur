# Glib Shchur

**Senior AI Engineer.** I build LLM agents, RAG and the evals that show whether they work, and I run them in production.
PhD candidate in AI Systems at Lviv Polytechnic. Based in Lviv, Ukraine; I work remotely with US and EU product teams.

## What I work on

- **Agents with tool use.** I built Compass, a Claude tool-use agent that searches a scored catalog of 10,000+ companies in plain English, researches them live and writes cited briefs. Strict tool schemas and forced tool choice stopped it from inventing filters, and a 22-scenario eval that runs every night checked the fix.
- **LLM extraction you can trust.** For public court records across 28 jurisdictions in 12 states, a rule-based parser goes first and owns the structure. The model fills only the gaps, through schema-constrained output, and every citation it returns is validated. An empty field beats a wrong one.
- **Running agents in production.** About 300 customer agent instances on 7 Kubernetes clusters, with staged releases, a rollback for every change, and 40% less cost per instance after resizing to measured use.
- **Before LLMs:** computer vision. On-device people counting on NVIDIA Jetson (TensorRT, custom CUDA kernels), +36% detection accuracy.

Client code stays private. The repos below are my own, built on public or synthetic data, with the numbers in their READMEs.

## Featured

| Repo | What it shows |
|---|---|
| [**gatekeeper-rag**](https://github.com/glibshchur/gatekeeper-rag) | Permission-aware enterprise RAG. Authorization is enforced by PostgreSQL row-level security inside the vector scan, not in app code. 0 leaks across 360 adversarial probes, checked against an independent policy implementation; nDCG@10 0.793 on 58 hand-written questions. Ships an MCP server for Claude Code. |
| [**casefile-claims-orchestration**](https://github.com/glibshchur/casefile-claims-orchestration) | Multi-agent claims triage on synthetic insurance claims: a supervisor in plain code and three LangGraph agents with typed handoffs, a hard cost ceiling per claim, replay from snapshots, and a person approving every payout. 29 of 30 test claims right at $0.0039 each, and the README says where a single prompt does nearly as well. You can try it without an API key. |
| [**fieldnote**](https://github.com/glibshchur/fieldnote) | Multimodal RAG for HVAC field technicians: answers from manual text, charts, wiring diagrams and recorded support calls. On a 40-question eval it scores 0.73 answer accuracy against 0.40 for a caption-only baseline, and the README says where captions do as well or better. |
| [**warmstart-llm-cache**](https://github.com/glibshchur/warmstart-llm-cache) | LLM caching for an ecommerce support assistant on synthetic data: prompt caching, then exact-match and semantic caches on Redis, behind a gate that decides whether a reply may be shared. The estimated bill for 400,000 questions a month falls from $648 to $99, with 0 wrong replies among 2,029 reused ones, and the README says which layer does nearly all of the saving. |

## Stack

- **AI:** Claude API (tool use) · MCP · LangGraph · RAG · LLM evaluation · OpenAI · Gemini · Bedrock · PyTorch
- **Backend:** Python · TypeScript · FastAPI · NestJS · .NET · PostgreSQL (pgvector) · Redis · MongoDB
- **Frontend:** React · Next.js
- **Infra:** AWS (ECS) · Kubernetes (Helm, Rancher) · Docker · GitHub Actions · OpenTelemetry

## Contact

[LinkedIn](https://www.linkedin.com/in/glibshchur)
