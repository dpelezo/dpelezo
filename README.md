### Domingos Pelezo · AI engineer

I build LLM applications that real users depend on, and I check them with tests, not only demos. My work centers on agents, retrieval (RAG), tool use through MCP, and the evaluation that shows whether they work.

**Featured work**

- **[agent-launchpad](https://github.com/dpelezo/agent-launchpad)**: an open-source (MIT) starter that takes an LLM agent from idea to a live demo with a real accuracy number. One command gives you an agent, tuning and held-out evals, an LLM judge chosen by measurement, CI and a daily spending cap. Its example agent passes **17/19 held-out cases (89.5%, 95% CI 68.6%–97.1%)**, against 8/19 for a rule-based baseline. Its `knowledge` recipe turns docs into reviewed, hashed facts; on [collector-rights](https://github.com/dpelezo/collector-rights), a legal-rights agent, the reviewed release passed 48% of case-runs against 34% for raw docs over nine runs. On PyPI as `agent-launchpad`. [Live demo](https://agent-launchpad-production.up.railway.app/)
- **[helpdesk-copilot](https://github.com/dpelezo/helpdesk-copilot)**: an IT helpdesk copilot that checks the company's systems before it answers. **93.0% root-cause accuracy** on 100 held-out tickets, against 29.0% for keyword search. Knowledge comes from a reviewed graph (Neo4j, Temporal), diagnosis runs on LangGraph with read-only MCP checks, and account changes wait for a human's approval. Chat and voice (Telnyx). [Live demo](https://console-chi-swart.vercel.app)
- **[docs2mcp](https://github.com/dpelezo/docs2mcp)**: turns API documentation into task-shaped MCP servers. Agents solved **98.3%** of tasks with its tools, against 95.0% with tools converted from OpenAPI, using 22% fewer tokens (840 runs). On PyPI as `docs2mcp-cli`. [Live demo](https://docs2mcp.vercel.app)
- **[AI Assistant API](https://github.com/dpelezo/AI-Assistant-API)** and **[front end](https://github.com/dpelezo/AI_assistant_frontend)**: a research assistant where a LangGraph agent answers with Claude and searches the web with Exa, with a deep research mode that cites its sources. [Live demo](https://ai-assistant-frontend-beta.vercel.app)
- **Infeeds.ai**: a multi-agent RAG platform I built and launched to early users, using LangGraph, the Claude API and MCP. [Demo video](https://youtu.be/wds9wEQtc5E)

**How I work**

- I write the definition of done before the code: the goal, the constraints, and how it will be checked.
- Quality is measured, not assumed: offline evals with held-out sets, a baseline to beat, every score with its interval, and every miss explained. A paid run's pass condition is written before the run, and a miss is recorded, not re-run away. Unit tests never call a live model, and CI runs on every pull request.
- Safety is in the code, not only the prompt: read-only tools by default, human approval for anything that changes a system, and no secrets or personal data in traces.
- I build with AI coding agents under written rules: one change per pull request, no new dependency or paid run without my approval, and claims taken from test output, never from memory. The rules that matter are enforced in CI. They draft; I make the decisions and verify the output.

**Stack**

Python (FastAPI, Pydantic, LangGraph, pytest) · TypeScript (Next.js, React) · Claude API and OpenAI-compatible models · MCP · Neo4j · PostgreSQL · Temporal · OpenTelemetry and Langfuse · Docker · GitHub Actions · Vercel · Railway

**Contact**

[LinkedIn](https://www.linkedin.com/in/dpelezo) · [dopelezo@gmail.com](mailto:dopelezo@gmail.com)
