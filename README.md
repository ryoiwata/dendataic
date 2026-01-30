# Dendataic

**A Glass-Box Agentic IDE for Data Engineering**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-green.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18+-61DAFB.svg)](https://reactjs.org/)

Dendataic bridges the gap between low-code visual tools and professional software engineering. Build data pipelines visually while generating production-grade, version-controlled Python code—powered by an autonomous AI agent that understands your schemas and intent.

---

## 🎯 The Problem

Modern data engineering is trapped between three inefficient extremes:

| Problem | Pain Point |
|---------|------------|
| **High-Code Bottleneck** | Data engineers spend 80% of time on boilerplate ETL, not high-value modeling |
| **Black-Box No-Code Trap** | Visual tools create vendor lock-in with proprietary, unauditable formats |
| **GenAI Hallucination Gap** | LLMs generate code snippets but lack schema awareness and stateful reasoning |

## 💡 The Solution

Dendataic provides:

- **Visual Speed** — Drag-and-drop pipeline construction
- **Code Rigor** — Every action generates clean, version-controlled Python
- **AI Intelligence** — LLM-powered intent parsing and smart schema mapping
- **Glass-Box Transparency** — Full visibility into generated code and agent decisions

---

## ✨ Key Features

### 🗣️ Intent-Based Pipeline Construction
Describe what you want in natural language. Our LangGraph-powered agent translates intent into pipeline nodes with clarifying questions when needed.

### 🔗 Smart Connectors
Automatic schema mapping suggestions using semantic similarity. Connect PostgreSQL to Snowflake and watch column mappings appear—with 70%+ accuracy out of the box.

### 🔍 Glass-Box Sync
Bidirectional synchronization between visual canvas and code. Edit in the UI or directly in Python—changes sync both ways via our DPL (Dendataic Pipeline Language).

### 🛡️ Schema Guard
Automatic monitoring for upstream schema changes with intelligent impact assessment and suggested remediations.

### 📊 The Pulse
Real-time data previews showing sample rows flowing through your pipeline at each node.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                           Frontend (React)                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Pipeline     │  │ Code Editor  │  │ Command Bar  │              │
│  │ Canvas       │  │ (Monaco)     │  │ (NL Input)   │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                │ WebSocket / REST
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Backend (FastAPI)                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Agent Brain  │  │ Code Gen     │  │ Connectors   │              │
│  │ (LangGraph)  │  │ (Jinja+DSPy) │  │ (MCP)        │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Embeddings   │  │ Validation   │  │ Task Queue   │              │
│  │ (pgvector)   │  │ (Pydantic)   │  │ (Celery)     │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Data Layer                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ PostgreSQL   │  │ Redis        │  │ LangSmith    │              │
│  │ + pgvector   │  │ (Queue)      │  │ (Tracing)    │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
```

### Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| **API Gateway** | FastAPI | REST API, WebSocket, real-time updates |
| **Agent Orchestration** | LangGraph | Multi-step agentic workflows |
| **Code Generation** | Jinja2 + DSPy | Template-based code gen with prompt optimization |
| **Task Queue** | Celery + Redis | Background jobs, async processing |
| **Database** | PostgreSQL + pgvectorscale | State storage + vector similarity search |
| **External Integrations** | MCP | Schema fetching from external tools |
| **Validation** | Pydantic | Data contracts, config validation |
| **Observability** | LangSmith | LLM tracing, debugging, cost monitoring |
| **Frontend** | React + TypeScript | Visual pipeline builder UI |

---

### Observability

- **LangSmith**: All LLM interactions traced with cost tracking
- **CloudWatch**: API metrics and logs (production)
- **Custom Dashboard**: Agent performance metrics

---

## 🗺️ Roadmap

### MVP (Current)
- [ ] DPL specification and parser
- [ ] Basic code generation (5 templates)
- [ ] LangGraph intent parsing
- [ ] PostgreSQL MCP connector
- [ ] Smart schema mapping
- [ ] Schema Guard monitoring
- [ ] Beta launch with 10 design partners

### Growth Phase (Month 6-9)
- [ ] Additional connectors (Databricks, dbt, Fivetran)
- [ ] Advanced transforms (SCD Type 2)
- [ ] Scheduling & orchestration
- [ ] Team collaboration features

### Enterprise Phase (Month 9-12)
- [ ] SSO/SAML integration
- [ ] Audit logging
- [ ] SOC2 Type I certification
- [ ] Self-hosted deployment option

---

### Code Style

- Python: Follow [PEP 8](https://pep8.org/), enforced by Ruff
- TypeScript: ESLint + Prettier
- Commits: [Conventional Commits](https://www.conventionalcommits.org/)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [LangGraph](https://github.com/langchain-ai/langgraph) for agentic workflows
- [DSPy](https://github.com/stanfordnlp/dspy) for prompt optimization
- [FastAPI](https://fastapi.tiangolo.com/) for the excellent web framework
- [pgvector](https://github.com/pgvector/pgvector) for vector similarity search


---

<p align="center">
  <strong>Build pipelines faster. Ship data with confidence.</strong>
</p>