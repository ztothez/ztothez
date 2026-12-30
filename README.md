# Hi, I'm Roosa
I build AI systems and software tools end-to-end: multi-agent pipelines, LLM integrations, Python backends, REST APIs, and automation workflows. I use AI coding tools by default and make their output prove itself with tests, evidence, and clear system boundaries. My background is in cybersecurity, which shapes how I think about reliability, failure modes, and systems that have to work unsupervised.

Finishing MSc (Tech.) in **Information Technology** at the University of Turku (Robotics and Autonomous Systems; Multidisciplinary AI Module, 47 ECTS), expected 2028 (earliest fall 2027, depending on course scheduling). AI-related master's thesis planned, not yet started. Based in Turku, Finland.

## Featured Projects
### [ZtotheZ Design Engineering](https://github.com/ztothez/ztothez-design-engineering)
Open-source MCP server and deterministic quality gate for AI-built UI (npm `@ztothez/design-engineering` v3.1.2). Turns product intent, interface truth, information hierarchy, accessibility, and browser evidence into enforceable, evidence-backed contracts. 31 scoped MCP tools, automated repository audits, browser verification, and 250 automated tests.

### [Reuse Gate](https://github.com/ztothez/Reuse-gate)
Built solo for the Since AI Hackathon 2026 (Bayer challenge). Checks whether an existing report can be reused, repaired, extended, migrated, or retired before building a new dashboard. Uses an LLM with allow-listed output (rule parser fallback) for intent parsing and deterministic Python for evidence scoring, decisions, specs, and release gates, with human approval.

### [SceneStart](https://scenestart.ztothez.com)
Browser-based demoscene builder for beginners, designed and built solo in 20 hours. Onboarding, 21 learning paths, real-time effects, empty and error states, and offline export. TanStack Start, React 19, TypeScript, and Canvas API, no backend. 2nd place (132 points, 13 finalists) at the Assembly Summer 2026 Fix It Competition. Source is private; see the live app.

### [AI Insight Engine](https://github.com/ztothez/AI-Insight-Engine)
Browser demo ([ai-insight-engine.ztothez.com](https://ai-insight-engine.ztothez.com), no hosted backend) of a code quality and security auditor built on RAG, LLM agents, and vector search. FastAPI backend with async Python, PostgreSQL/pgvector semantic search over 20,874 embeddings from 8 security references, LangGraph ReAct agent with custom tools, Redis caching, Pydantic validation, prompt-injection checks, and GitHub Actions CI. Includes an 18-case OWASP and clean-code evaluation dataset.

### [AegisOps AI](https://github.com/ztothez/aegisops-ai)
4-agent LangGraph pipeline built for the AMD Developer Hackathon 2026. Converts MITRE ATT&CK techniques into Sigma detection rules, SOC response guidance, and validation scores. Public Hugging Face Spaces deploy (Docker, nginx); demo mode for reliability with a vLLM/ROCm inference path on AMD Instinct MI300X (Llama 3.3 70B + Qwen2.5-3B verifier).

### [Pipe Production & Inventory System](https://github.com/ztothez/Inventory)
Paying client delivery; client identity remains private, public release published with permission. FastAPI, SQLAlchemy, Jinja2, SQLite, and Alembic system linking work orders to pipe and material inventory. Tracks consumption, scrap, and reusable remnants with a full audit trail. Deployed on Linux with nginx and systemd. Includes authentication, CSRF protection, and a full handover package.

### [Azure Optimizer](https://github.com/ztothez/azure-optimizer)
Multi-agent infrastructure audit system. A configuration agent inspects Terraform IaC for missing guardrails, a metrics agent analyzes operational data, and a supervision agent calls the Anthropic API to synthesize findings into an actionable audit report. Built with Python, TypeScript (Next.js), Streamlit, Terraform, and the Anthropic SDK.

### [RPS League - Python Full-Stack](https://github.com/ztothez/rps-league-app-python-fullstack)
FastAPI backend with SQLAlchemy, cursor-based sync, async httpx with retry/backoff, SSE live feed, input validation, and CI smoke tests on every push.

## Other Work
### [OnlyGod](https://github.com/ztothez/OnlyGod) & [Autonomous Edge Runtime Optimizer](https://github.com/ztothez/Autonomous-Edge-Runtime-Optimizer)
**OnlyGod**: statically typed programming language (`.og`) with its own Python compiler pipeline. **Autonomous Edge Runtime Optimizer**: solo nRF52833 DK / Zephyr RTOS embedded project sensing MPU-6050 motion events and streaming telemetry over BLE to a Python host.

### [Emma Voice Assistant](https://github.com/ztothez/Emma-Voice-Assistant)
Fully local voice assistant built from scratch. faster-Whisper for speech recognition, Ollama for LLM inference, Piper TTS for voice output, FastAPI web interface with browser microphone support. No cloud APIs. Supports custom fine-tuned models via Ollama Modelfiles.

### Browser Extensions (live on Firefox & Chrome)
**ShodanLookup** · **VirusTotal-Lookup** · **AbuseIPDBCheck** · **Windows-Security-Event-Log-lookup**
Lightweight extensions for IOC validation and infrastructure intelligence. Privacy-first, no data collection.

### Security Research
Independent bug bounty researcher on HackerOne, Intigriti, and Bugcrowd (2018 to 2026). **Bug-bounty-pocs** contains sanitized PoCs from web security research: CORS misconfigurations, OS command injection, cryptographic weaknesses.

## Focus Areas
- Agentic AI systems and multi-agent orchestration
- AI-assisted development with verification: MCP tooling, evidence-gated quality, automated tests
- LLM integration and local inference pipelines
- Python backend development and REST APIs
- Security-aware software engineering

## Links
Website: [ztothez.com](https://ztothez.com/)
LinkedIn: [linkedin.com/in/roosayoruusu](https://www.linkedin.com/in/roosayoruusu)

---
Open to AI and software engineering roles.
