# Production Infrastructure for AI Agents

A curated registry of tools purpose-built for agentic systems — verified by engineers building production agents. Everything here either was designed for agents as the primary user, or has proven production adoption in agent stacks at scale.

**Not a listicle.** Each entry includes: what it actually does, where it fits in your agent architecture, the GitHub repo if open-source, and whether it's purpose-built or dual-use.

---

## Contents

- [Communication](#communication)
- [Web Research and Browsing](#web-research-and-browsing)
- [Code Execution](#code-execution)
- [Memory and Storage](#memory-and-storage)
- [Orchestration and Frameworks](#orchestration-and-frameworks)
- [Models and Inference](#models-and-inference)
- [Observability and Evaluation](#observability-and-evaluation)
- [Integrations and Auth](#integrations-and-auth)
- [Deployment](#deployment)
- [Voice and Audio](#voice-and-audio)
- [Security and Guardrails](#security-and-guardrails)

---

## Communication

### Email

**[Commune](https://commune.email)** — Purpose-built email and SMS infrastructure for AI agents. Each agent gets its own inbox, inbound emails fire webhooks, threads track across clients, and attachments are threat-scanned before delivery. Inbound emails include extracted structured data (intent, urgency, topics) without a separate LLM call. Six security layers including prompt injection detection and phishing filtering. Python SDK (`commune-mail`), TypeScript SDK (`commune-ai`), MCP server (`uvx commune-mcp`).

- `pip install commune-mail` / `npm install commune-ai`
- GitHub: [commune-python](https://github.com/shanjai-raj/commune-python) · [commune-ai](https://github.com/shanjai-raj/commune-ai) · [commune-mcp](https://github.com/shanjai-raj/commune-mcp) · [examples](https://github.com/shanjai-raj/commune-cookbook)
- Purpose-built for agents

**[Resend](https://resend.com)** · YC W23 — Modern email API built for developers. Transactional and marketing email with React Email templates, inbound email, webhooks, and DKIM/SPF/DMARC. Clean API for agents that need to send styled emails. Does not provision per-agent isolated inboxes.

- SDKs: Node, Python, Ruby, PHP, Go, Rust, Java
- Dual-use (no per-agent inbox management)

### SMS and Telephony

**[Twilio](https://twilio.com)** — Full communications platform: SMS, RCS, WhatsApp, voice, and email APIs at global scale. ConversationRelay provides real-time voice call handling for AI agents. Conversational Intelligence for call analysis.

- Most complete communications API surface
- Agent use case: SMS alerts, phone calls, multi-channel messaging
- Dual-use (built for human products; ConversationRelay is more agent-native)

---

## Web Research and Browsing

### Web Search

**[Tavily](https://tavily.com)** — Real-time web search built for AI agents. Returns live results chunked and structured for model consumption. Security validation and prompt injection blocking included. 180ms p50 latency, 99.99% uptime SLA, 100M+ monthly requests.

- GitHub: [tavily-python](https://github.com/tavily-ai/tavily-python)
- Purpose-built for agents

**[Exa](https://exa.ai)** — Semantic search engine with five endpoints: Search, Crawl, Answer, Research, and Websets. Finds content by meaning, not keywords. Real-time indexing (updated every minute). Benchmarks: 62% company search accuracy, 73% code accuracy — tuned for agent reliability.

- GitHub: [exa-py](https://github.com/exa-labs/exa-py)
- Used by Notion, Cursor, AWS
- Purpose-built for agents

**[Serper](https://serper.dev)** — Google Search API returning structured JSON. 2,500 free queries, 1-2 second results, 10+ search types (web, images, news, maps, video, shopping, scholar, patents).

- Dual-use (widely used as a cheap, reliable Google provider in agent stacks)

**[Perplexity Sonar API](https://perplexity.ai/api-platform)** — AI search with citations and conversational answers. Sonar Deep Research runs multi-step research autonomously. $1/$1 per million tokens for Sonar; $5/1,000 searches for Sonar Pro.

- Dual-use (increasingly agent-focused)

**[Jina AI](https://jina.ai)** — Reader (URL to markdown), Embeddings (multimodal multilingual), and Reranker APIs. No registration required to start. SOC 2 Type 1 & 2.

- GitHub: [jina](https://github.com/jina-ai/jina)
- Dual-use

### Web Browsing

**[Browserbase](https://browserbase.com)** · YC W23 — Serverless browser infrastructure for running browsers at scale. Stagehand (10k+ GitHub stars) is the open-source SDK; Director is the workflow builder. CAPTCHA solving, residential proxies, and stealth built in. SOC-2 Type 1, HIPAA available.

- GitHub: [stagehand](https://github.com/browserbase/stagehand)
- Purpose-built for agents

**[Steel](https://steel.dev)** — Open-source headless browser API for AI agents. Sub-1-second browser spin-up, CAPTCHA solving, anti-bot protection, session persistence, Session Viewer for debugging. Reduces LLM costs 80% via intelligent content extraction. Self-hostable via Docker.

- GitHub: [steel-browser](https://github.com/steel-dev/steel-browser)
- Free: 100 browser hours/mo
- "Chrome is for humans, Steel is for agents"
- Purpose-built for agents

**[Firecrawl](https://firecrawl.dev)** · YC W24 — Web Data API converting any URL or entire websites to LLM-ready markdown, JSON, or structured data in <1 second. Handles JS-heavy pages, PDFs, DOCX. Three endpoints: `/scrape`, `/crawl`, `/search`. MCP server available.

- GitHub: [firecrawl](https://github.com/firecrawl/firecrawl) — 86,300+ stars
- Raised $14.5M Series A. SOC 2 Type 2.
- Purpose-built for agents

**[Apify](https://apify.com)** — Web scraping platform with 1,500+ pre-built Actors (scrapers) in marketplace. Handles anti-bot automatically. Crawlee (MIT-licensed) is their open-source scraping framework.

- GitHub: [crawlee](https://github.com/apify/crawlee)
- Dual-use

---

## Code Execution

**[E2B](https://e2b.dev)** — Open-source secure sandboxes via Firecracker microVMs for executing AI-generated code. Sub-200ms startup, up to 24-hour sessions, full package support. Used by Perplexity, Hugging Face, Groq, Lindy, Manus. 88% of Fortune 100.

- GitHub: [e2b](https://github.com/e2b-dev/e2b) — 11,000+ stars (Apache 2.0)
- BYOC and on-premises available
- Purpose-built for agents

**[Daytona](https://daytona.io)** — Secure elastic infrastructure for agent runtimes. Sub-90ms sandbox spin-up, stateful environments, snapshots, forking, MCP server support. Pivoted to agent-native infrastructure in February 2025. Raised $24M.

- GitHub: [daytona](https://github.com/daytonaio/daytona)
- Multi-language: Python, TypeScript, Go
- Purpose-built for agents

**[Modal](https://modal.com)** · YC S21 — Serverless cloud for AI workloads. Deploy GPU containers via Python decorators, no YAML. Includes sandboxes for untrusted code, GPU clusters, and batch processing. Sub-second cold starts, scales to zero.

- Free: $30/mo compute credits
- Dual-use

---

## Memory and Storage

### Agent Memory

**[Mem0](https://mem0.ai)** · YC W24 — Universal memory layer for AI agents. Extracts, compresses, and retrieves key facts using hybrid vector + graph + key-value storage. 26% higher accuracy than OpenAI's memory at 91% lower latency. Exclusive memory provider for AWS Agent SDK.

- GitHub: [mem0](https://github.com/mem0ai/mem0) — 47,800+ stars (Apache 2.0)
- 80,000+ developers, 186M API calls/month (Q3 2025)
- Purpose-built for agents

**[Zep](https://getzep.com)** — Graph RAG and temporal knowledge graph for agents. 200ms retrieval. Graphiti captures entity relationships across sessions with temporal tracking. 80.32% accuracy on LoCoMo benchmark. MCP server available.

- GitHub: [graphiti](https://github.com/getzep/graphiti) (open source)
- Purpose-built for agents

**[Letta](https://letta.com)** — Stateful agent memory platform. Context repositories (git-versioned), sleep-time compute, persistent user memory. Originates from MemGPT research.

- GitHub: [letta](https://github.com/letta-ai/letta) — 19,000+ stars
- Self-hostable
- Purpose-built for agents

### Vector Databases

**[Qdrant](https://qdrant.tech)** — High-performance vector database in Rust. Similarity search, payload filtering, multiple vector support, compression. Cloud from $25/mo.

- GitHub: [qdrant](https://github.com/qdrant/qdrant) (Apache 2.0)
- Dual-use

**[Chroma](https://trychroma.com)** — Fast, serverless search platform: vector, full-text, BM25/SPLADE sparse, regex, metadata filtering. 20ms p50 warm latency, 90-100% recall. Collection forking for A/B memory testing.

- GitHub: [chroma](https://github.com/chroma-core/chroma) — 24,000+ stars (Apache 2.0)
- Dual-use

**[Pinecone](https://pinecone.io)** — Managed serverless vector database. Hybrid search (dense + sparse), real-time indexing, reranking, namespaces for per-agent isolation. SOC 2, GDPR, ISO 27001, HIPAA.

- Dual-use

**[Weaviate](https://weaviate.io)** — Vector database with built-in Query Agent, Transformation Agent, and Personalization Agent. Semantic, vector, and hybrid search at billion-scale.

- GitHub: [weaviate](https://github.com/weaviate/weaviate) (BSD-3)
- Dual-use

**[Supabase](https://supabase.com)** — Open-source Postgres + pgvector + Edge Functions + Realtime. Full-stack database for agent applications. Free tier, Pro $25/mo.

- GitHub: [supabase](https://github.com/supabase/supabase) (Apache 2.0)
- Dual-use

**[Upstash](https://upstash.com)** — Serverless Redis, Vector, QStash (queue), Workflow, and Search over HTTP. Optimized for edge and serverless environments.

- GitHub: [upstash-redis](https://github.com/upstash/upstash-redis)
- Dual-use

---

## Orchestration and Frameworks

**[LangGraph](https://langchain.com/langgraph)** — Graph-based orchestration for stateful, long-running agents. Sequential, parallel, hierarchical, and conditional flows. Persistent shared state, human-in-the-loop, time-travel debugging.

- GitHub: [langgraph](https://github.com/langchain-ai/langgraph) — 120,000+ stars (MIT)
- Used by Klarna, Replit, Elastic, Uber, LinkedIn, GitLab
- Purpose-built for agents

**[CrewAI](https://crewai.com)** — Multi-agent orchestration: role-playing autonomous agents collaborate as crews. 40,000+ GitHub stars, 1.8M+ monthly downloads, 1.4B agentic automations run. 2-3x faster than comparable frameworks.

- GitHub: [crewAI](https://github.com/crewAIInc/crewAI) (MIT)
- 60%+ of Fortune 500 use it
- Purpose-built for agents

**[AutoGen / AG2](https://microsoft.github.io/autogen)** — Microsoft's multi-agent framework. 50,400+ GitHub stars. Agents communicate to solve tasks with tools, code execution, and human-in-the-loop. Merging with Semantic Kernel into Microsoft Agent Framework.

- GitHub: [autogen](https://github.com/microsoft/autogen)
- Purpose-built for agents

**[OpenAI Agents SDK](https://openai.github.io/openai-agents-python)** — Official production-ready multi-agent SDK from OpenAI. Agents, handoffs, guardrails, sessions (persistent memory), built-in tracing, MCP integration, realtime voice agents.

- GitHub: [openai-agents-python](https://github.com/openai/openai-agents-python)
- Upgraded from experimental Swarm framework
- Purpose-built for agents

**[n8n](https://n8n.io)** — Workflow automation with native AI Agent nodes. 176,700+ GitHub stars, 400+ integrations, visual node editor, self-hostable. LangChain, ChatGPT, Claude nodes built in.

- GitHub: [n8n](https://github.com/n8n-io/n8n) (fair-code)
- 200,000+ community members, 900+ templates
- Dual-use

**[Dify](https://dify.ai)** — Production-ready agentic workflow development platform. 119,000+ GitHub stars. Visual builder, RAG engine, agent framework, LLMOps, Backend-as-a-Service. MCP protocol support.

- GitHub: [dify](https://github.com/langgenius/dify) (Apache 2.0)
- Top 100 open-source projects globally
- Purpose-built for agents

**[Temporal](https://temporal.io)** — Open-source durable execution framework. Write workflows as code that survive failures and resume exactly. Long-running agent workflows, approval chains, research pipelines.

- GitHub: [temporal](https://github.com/temporalio/temporal) — 18,552+ stars (MIT)
- Used by OpenAI, Snap, Salesforce, NVIDIA
- Dual-use

**[Trigger.dev](https://trigger.dev)** — Managed agent and background job platform for TypeScript. Tool calling, prompt chaining, durable cron jobs, no execution timeouts, real-time status streaming.

- GitHub: [trigger.dev](https://github.com/triggerdotdev/trigger.dev) (Apache 2.0)
- Dual-use

**[Inngest](https://inngest.com)** — Durable functions with automatic retries, structured per-prompt tracing, concurrency controls, and human-in-the-loop.

- GitHub: [inngest](https://github.com/inngest/inngest) (Apache 2.0)
- Dual-use

**[LlamaIndex](https://llamaindex.ai)** — Agent framework with leading document parsing (90+ file types). 5M+ monthly PyPI downloads, 300+ integrations. AgentRunner for multi-step reasoning.

- GitHub: [llama_index](https://github.com/run-llama/llama_index) (MIT)
- Dual-use (strong for document-heavy agents)

**[Haystack](https://haystack.deepset.ai)** — Modular orchestration for context-engineered LLM applications. RAG pipelines, agent workflows, deploy as REST APIs or MCP servers.

- GitHub: [haystack](https://github.com/deepset-ai/haystack) — 10,000+ stars (Apache 2.0)
- Dual-use

**[smolagents](https://huggingface.co/docs/smolagents)** — Minimal Python agent framework by Hugging Face. Small, explicit codebase, tool calling, code agents, multi-agent systems.

- GitHub: [smolagents](https://github.com/huggingface/smolagents) — 25,658 stars (MIT)
- Purpose-built for agents

---

## Models and Inference

**[Anthropic Claude](https://anthropic.com)** — Haiku, Sonnet, Opus family. Opus 4.6 optimized for long-horizon autonomous tasks and computer use. Tool use, extended thinking, 1M token context, vision. Prompt caching reduces cost 90%.

- Opus 4.6: $5/$25 per million tokens; Sonnet 4.6: $3/$15; Batch: 50% off; Cache reads: 0.1x
- AWS Bedrock and Google Vertex available
- Purpose-built agentic features: computer use, extended thinking, tool use

**[OpenAI](https://openai.com)** — GPT-4o, GPT-4.1, o1/o3. Responses API with built-in web search, file search, and computer use. Function calling is industry standard.

- GPT-4o: $2.50/$10 per million tokens
- Responses API, Agents SDK, computer use are explicitly agent features

**[Groq](https://groq.com)** — Ultra-fast LLM inference via LPU chips. Deterministic, predictable latency. 2-line code change from OpenAI. LLMs: $0.05–$1.00/M input tokens; STT: $0.04/hr.

- Dual-use (speed advantage for agent loops)

**[Together AI](https://together.ai)** — Serverless inference for open-source models (Llama, Mistral, Qwen). OpenAI-compatible API, Code Sandbox, fine-tuning. ATLAS speculator for 3.5x faster inference.

- Dual-use

**[OpenRouter](https://openrouter.ai)** — Unified API across 300+ models from 60+ providers. Automatic fallback, load balancing, data privacy controls. 30 trillion tokens/month processed.

- 5M+ users, 250k+ apps
- Dual-use (routing infrastructure)

**[Mistral](https://mistral.ai)** — Frontier models with strong on-premises/air-gapped deployment story. Codestral for code-specialized agents. Agentic Studio for orchestration.

- GitHub: [mistralai](https://github.com/mistralai) (open weights)
- Dual-use

**[Hugging Face](https://huggingface.co)** — 2M+ models, Inference Endpoints, Spaces, smolagents framework. 45,000+ inference-ready models.

- Dual-use (smolagents is purpose-built)

**[Ollama](https://ollama.com)** — Run open-source LLMs locally. 40,000+ integrations, OpenAI-compatible API. Privacy-first agent deployments.

- GitHub: [ollama](https://github.com/ollama/ollama)
- Dual-use (essential for local agent stacks)

---

## Observability and Evaluation

**[LangSmith](https://smith.langchain.com)** — Agent engineering platform: full tracing, real-time monitoring, LLM-as-judge evaluation, CI/CD integration, dataset management, annotation queues.

- Developer free (5K traces/mo); Plus $39/user/mo
- Purpose-built for agents

**[Langfuse](https://langfuse.com)** — Open-source LLM tracing and evaluation. Traces, evals, prompt management, metrics. Self-hostable with full feature set.

- GitHub: [langfuse](https://github.com/langfuse/langfuse) (MIT)
- Dual-use

**[Helicone](https://helicone.ai)** · YC W23 — LLM gateway and observability. 2-line proxy for instant logging, caching, rate limiting. <1ms overhead. SOC 2 Type II, HIPAA.

- GitHub: [helicone](https://github.com/Helicone/helicone)
- Used by Duolingo
- Dual-use

**[Portkey](https://portkey.ai)** — AI gateway for 200+ LLMs with 50+ guardrails, routing, fallbacks, semantic caching, and MCP Gateway. First gateway to add MCP server management with auth.

- GitHub: [gateway](https://github.com/Portkey-AI/gateway)
- <1ms latency, 10B tokens/day
- Dual-use

**[AgentOps](https://agentops.ai)** — Developer platform for monitoring AI agents. Session replay, time-travel debugging, cost tracking across 400+ LLMs. SOC-2, HIPAA.

- GitHub: [agentops](https://github.com/AgentOps-AI/agentops) — 4,000+ stars
- Used by Microsoft, Google, Samsung, Meta
- Purpose-built for agents

**[Arize Phoenix](https://phoenix.arize.com)** — Open-source LLM tracing and evaluation on OpenTelemetry. Application tracing, prompt playground, evaluations, no vendor lock-in.

- GitHub: [phoenix](https://github.com/Arize-ai/phoenix) — 8,500+ stars
- 2.5M+ monthly downloads
- Dual-use

**[DeepEval](https://deepeval.com)** — Open-source LLM evaluation framework. 50+ research-backed metrics, agent trajectory evaluation, red teaming (40+ safety vulnerabilities), CI/CD integration.

- GitHub: [deepeval](https://github.com/confident-ai/deepeval)
- Purpose-built for agents

**[W&B Weave](https://wandb.ai/site/weave)** — LLM tracing and evaluation by Weights & Biases. `@weave.op` auto-logging, trace trees, cost tracking, dataset versioning.

- GitHub: [weave](https://github.com/wandb/weave)
- Dual-use

---

## Integrations and Auth

**[Composio](https://composio.dev)** · YC W24 — Agent action and integration layer. 1,000+ toolkits (GitHub, Gmail, Slack, Notion, Jira, Salesforce), managed OAuth/API key auth, 25+ framework integrations. 30% fewer agent failures vs raw JSON. SOC 2.

- GitHub: [composio](https://github.com/ComposioHQ/composio)
- Purpose-built for agents

**[Nango](https://nango.dev)** · YC W23 — Open-source API integration infrastructure. 600+ pre-built integrations, OAuth handling, token refresh, rate limits, pagination, built-in MCP server. Auth layer free forever.

- GitHub: [nango](https://github.com/NangoHQ/nango) — 4,600+ stars (Elastic license)
- Used by Replit, Mercor, Exa
- Dual-use

---

## Deployment

**[Railway](https://railway.app)** — Deploy any language from GitHub with automatic deploys, databases, cron jobs, and private networking. No build config needed. Hobby $5/mo, Pro $20/mo.

- Dual-use (popular for agent backends)

**[Modal](https://modal.com)** — See Code Execution. Also best-in-class for agent backend deployment with GPU support.

**[Fly.io](https://fly.io)** — Global app deployment in 35+ regions. Fast VM launch, persistent volumes, Machines API. Scale to zero.

- Dual-use

**[Render](https://render.com)** — Web services, background workers, cron jobs, managed databases. Managed Postgres and Redis. Auto-deploy from GitHub.

- Dual-use

---

## Voice and Audio

**[ElevenLabs](https://elevenlabs.io)** — Voice AI platform: ultra-realistic TTS, voice cloning, Conversational AI for voice agents, multilingual translation. Lowest-latency TTS. 30+ languages.

- GitHub: [elevenlabs-python](https://github.com/elevenlabs/elevenlabs-python)
- Free: 10K chars/mo; Creator $22/mo; Pro $99/mo
- Conversational AI product is purpose-built for voice agents

**[Deepgram](https://deepgram.com)** — STT, TTS, and Voice Agent API in one endpoint. Flux model for real-time interruption detection in voice agents. Industry-lowest WER. Used by Twilio, Cloudflare.

- GitHub: [deepgram-python-sdk](https://github.com/deepgram/deepgram-python-sdk)
- Voice Agent API is purpose-built for agents

**[AssemblyAI](https://assemblyai.com)** — Streaming STT with precise end-of-turn detection + speech understanding (sentiment, topics, chapters). 600M+ monthly inference calls. 40+ TB audio/day.

- GitHub: [assemblyai-python-sdk](https://github.com/AssemblyAI/assemblyai-python-sdk)
- Dual-use (streaming STT designed with voice agents in mind)

---

## Security and Guardrails

**[Salus](https://ycombinator.com/companies/salus)** · YC W25 — Runtime agent action guardrails. Wraps around your agent, validates actions before execution, blocks incorrect ones, feeds back why to guide retry. Real-time blocking, not just output scoring.

- Purpose-built for agents (early stage)

---

## 💳 Payments & Commerce

| Tool | What it does for agents |
|------|------------------------|
| [AgentCard](https://agentcard.sh) | Prepaid virtual Visa cards for AI agents — each agent gets its own payment method with spend controls, real-time transaction webhooks, and automatic reconciliation. Agents can make purchases, pay for APIs, and manage budgets without requiring human approval for pre-authorized transactions. |

---

## Quick Reference

### Purpose-Built for Agents (not dual-use)

Commune · E2B · Firecrawl · Tavily · Exa · Steel · Browserbase · Mem0 · Zep · Letta · AgentOps · LangSmith · LangGraph · CrewAI · AutoGen · OpenAI Agents SDK · Dify · Daytona · Composio · smolagents · ElevenLabs (Conversational AI) · Deepgram (Voice Agent API) · DeepEval · Salus

### Open Source (Self-Hostable)

| Tool | Stars | License |
|------|-------|---------|
| n8n | 176,700+ | fair-code |
| Dify | 119,000+ | Apache 2.0 |
| LangGraph | 120,000+ | MIT |
| Firecrawl | 86,300+ | MIT |
| CrewAI | 40,000+ | MIT |
| AutoGen | 50,400+ | MIT |
| Mem0 | 47,800+ | Apache 2.0 |
| Chroma | 24,000+ | Apache 2.0 |
| smolagents | 25,658 | MIT |
| E2B | 11,000+ | Apache 2.0 |
| Haystack | 10,000+ | Apache 2.0 |
| Arize Phoenix | 8,500+ | open source |
| Nango | 4,600+ | Elastic |
| Temporal | 18,552+ | MIT |
| Langfuse | growing | MIT |
| Letta | 19,000+ | open source |
| Qdrant | growing | Apache 2.0 |
| Supabase | growing | Apache 2.0 |
| Steel | growing | open source |

### Has MCP Server

Commune · Firecrawl · Zep · Composio · Nango · Portkey · Daytona · Jina AI · Dify · Weaviate (built-in agents)

### YC-Backed

Mem0 (W24) · Firecrawl (W24) · Composio (W24) · Nango (W23) · Helicone (W23) · Browserbase (W23) · Railway · Commune · Salus (W25) · Modal (S21) · Resend (W23) · Upstash

---

## Contributing

Open a PR with the format:

```
**[Tool Name](url)** [· YC batch if applicable] — One sentence: what it does for agents specifically.
[Agent use case] - [Agent-native or Dual-use] - [open source link if applicable]
```

Tools must meet at least one of:
- Production adoption at scale in agent stacks (verifiable)
- Purpose-built with agents as the primary user
- Open-source with 1,000+ stars and clear agent use case

---

## License

MIT — use, share, fork, reference in your own projects.
