<h1 align="left">Hi 👋, I'm John Paul Elias</h1>

<p align="left">
  <b>Software Engineer specializing in scalable backend systems, AI automation workflows, data pipelines, and production AI infrastructure.</b>
</p>

<p align="left">
  <a href="https://opspilot-eight-xi.vercel.app" target="_blank"><img src="https://img.shields.io/badge/OpsPilot-f97316?style=for-the-badge&logo=langchain&logoColor=white" alt="OpsPilot"/></a>
  <a href="https://cre-agent-puce.vercel.app/" target="_blank"><img src="https://img.shields.io/badge/CRE--Agent-0ea5e9?style=for-the-badge&logo=fastapi&logoColor=white" alt="CRE-Agent"/></a>
  <a href="https://fablemotion.me" target="_blank"><img src="https://img.shields.io/badge/FableMotion-6366f1?style=for-the-badge&logo=google&logoColor=white" alt="FableMotion"/></a>
  <a href="https://ecopoints.org" target="_blank"><img src="https://img.shields.io/badge/EcoPoints-10b981?style=for-the-badge&logo=raspberrypi&logoColor=white" alt="EcoPoints"/></a>
</p>

---

## ⭐ Featured Projects

### [OpsPilot — Autonomous Multi-Agent Knowledge, Triage & Workflow Engine](https://github.com/jaypiasco/opspilot) 🤖
*Dec 2026* • [Website](https://opspilot-eight-xi.vercel.app)
> An autonomous multi-agent knowledge, triage, and workflow engine turning untrusted Slack, Telegram, email, and webhook signals into grounded RAG answers and HITL-approved Jira/CMS actions.

- **Ingestion & Security Gate:** Built FastAPI webhook ingestion with HMAC/secret verification, `<3s` `202 Accepted` acknowledgement, idempotency, Presidio + regex PII/secret redaction, and `<untrusted_signal>` prompt-injection hardening.
- **Hybrid RAG Engine:** Implemented PostgreSQL + `pgvector` HNSW + BM25/FTS retrieval with Reciprocal Rank Fusion (RRF), SQL-level tenant/RBAC filtering, and atomic document versioning.
- **Stateful LangGraph & HITL:** Orchestrated a LangGraph Supervisor (`PostgresSaver`) with Generator + Critic loops (`≤3` iterations), shadow model runner, and `interrupt()` gates requiring operator approval in the Next.js Control Plane before executing state-mutating actions.
- **FastMCP, n8n & Evals:** Paired least-privilege RBAC-scoped FastMCP tools with n8n SaaS workflows (Jira, HubSpot, CMS, DLQ), Langfuse tracing, golden RAG evals (`Recall@5 >= 0.85`), and a 20+ red-team injection CI suite (`100%` refusal).

*Stack: Python, FastAPI, LangGraph, PostgreSQL, pgvector, FastMCP, n8n, Next.js, TypeScript, Langfuse, GitHub Actions*

---

### [CRE-Agent — Automated Commercial Real Estate Invoice & GL Coding Pipeline](https://github.com/jaypiasco/cre-agent) 🏢
*Nov 2026* • [Website](https://cre-agent-puce.vercel.app/)
> An end-to-end AI automation workflow for Commercial Real Estate Accounts Payable—extracting vendor PDF invoices, enforcing deterministic arithmetic gates, and gating Yardi batch exports behind Human-in-the-Loop (HITL) approval.

- **Cost-Aware Multimodal Routing:** Built a tiered PDF ingestion pipeline that routes text-based invoices to fast structured extraction and automatically escalates scanned/image-only PDFs to Vision mode via PyMuPDF PNG rendering across Gemini, OpenAI, Anthropic, and offline mock providers.
- **Deterministic Math & Validation Gates:** Enforced `Decimal` arithmetic checks (`quantity * unit_price == line_total` and grand total reconciliation within `±$0.02`), required-field validation, and a `90%` confidence threshold to flag discrepancies before ledger entry.
- **HITL Workbench & Yardi Export:** Engineered a Next.js + shadcn/ui review workbench backed by FastAPI endpoints that strictly block Yardi-compatible CSV and audit JSON exports until explicit human sign-off is toggled.
- **Observability & Golden Evals:** Instrumented Langfuse tracing with `invoice_extraction` and `gl_coding_match` generation spans (with structured local fallback) alongside a golden evaluation harness (`eval_pipeline.py`) and CI checks.

*Stack: Python, FastAPI, Pydantic, PyMuPDF, Next.js, TypeScript, shadcn/ui, Langfuse, Docker, GitHub Actions*

---

### [FableMotion — Autonomous AI Video Generation Platform](https://github.com/jaypiasco/fable-motion-showcase) 🎬
*Aug 2026 – Sep 2026* • [Website](https://fablemotion.me)
> An end-to-end, fault-tolerant pipeline converting a single prompt into fully assembled, cross-platform distributed vertical drama videos.

- **Multimodal Synthesis Pipeline:** Orchestrated Gemini 3.5 Flash-Lite, Imagen 3, and Veo 3.1 into a decoupled 5-phase production engine; locked in character identity across shots using visual reference conditioning.
- **Fault Tolerance & State Machine:** Built an idempotent state engine with atomic disk persistence and exponential backoff, preventing redundant API spend and resuming seamlessly from mid-pipeline crashes.
- **Observability & CI/CD:** Instrumented Prometheus, Grafana, and Langfuse for p95 latency percentiles and real-time USD cost tracking; built automated regression gates in GitHub Actions to validate prompt and character continuity before deployment.
- **Media Processing & Distribution:** Containerized asynchronous FastAPI backend on Google Cloud Run with headless FFmpeg concatenation, faster-whisper word-level subtitle burns, and multi-platform OAuth publishing (YouTube Shorts, Instagram, TikTok).

*Stack: Gemini, Imagen, Veo, faster-whisper, FFmpeg, FastAPI, Pydantic, JSON Schema, Docker, Cloud Run, Supabase, GCS, GitHub Actions, Langfuse, Prometheus, Grafana*

---

### [EcoPoints — IoT-Integrated Smart Recycling Platform](https://github.com/ecopoints-team/eco-points-rpi) ♻️
*Nov 2025 – Jun 2026* • [Website](https://ecopoints.org)
> Edge AI recycling kiosk powered by computer vision and hardware actuator controls.

- **Edge Computer Vision:** Trained YOLOv11 instance segmentation models for real-time edge material classification on a Raspberry Pi.
- **IoT & Hardware Control:** Programmed Python control logic for multi-sensor arrays and motorized sorting actuators connected via WebSockets to a Flask API.
- **Cloud Architecture:** Implemented OAuth2 QR-code session pairing between physical kiosks and Next.js user web portals backed by PostgreSQL and Redis.

*Stack: Next.js, Python (Flask), PostgreSQL, Docker, Redis, YOLOv11, WebSockets, Raspberry Pi, Expo*

---

## 🛠️ Languages & Tools

### AI, Automation & Computer Vision
<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/FastMCP-0EA5E9?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="FastMCP"/>
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n"/>
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic"/>
  <img src="https://img.shields.io/badge/Langfuse_LLMOps-000000?style=for-the-badge&logo=target&logoColor=white" alt="Langfuse"/>
  <img src="https://img.shields.io/badge/YOLOv11-00FFFF?style=for-the-badge&logo=looker&logoColor=black" alt="YOLO"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" alt="FFmpeg"/>
  <img src="https://img.shields.io/badge/faster--whisper-FF6F00?style=for-the-badge&logo=soundcharts&logoColor=white" alt="Whisper"/>
</p>

### Backend, Systems & IoT
<p align="left">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js"/>
  <img src="https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="WebSockets"/>
  <img src="https://img.shields.io/badge/Raspberry_Pi-C51A4A?style=for-the-badge&logo=raspberry-pi&logoColor=white" alt="Raspberry Pi"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx"/>
</p>

### Databases, Cloud & DevOps
<p align="left">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgvector"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"/>
  <img src="https://img.shields.io/badge/Prisma_ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud"/>
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel"/>
  <img src="https://img.shields.io/badge/DigitalOcean-0080FF?style=for-the-badge&logo=digitalocean&logoColor=white" alt="DigitalOcean"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
</p>

### Frontend & Mobile
<p align="left">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="TailwindCSS"/>
  <img src="https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white" alt="shadcn/ui"/>
  <img src="https://img.shields.io/badge/React_Native-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Native"/>
  <img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular"/>
</p>

---

<p align="left">
  📫 <i>Actively open to full-time Backend, AI Automation, and AI Systems engineering roles. Feel free to connect!</i>
</p>
