# FreightQuote AI
### Agentic AI for Maritime Freight Pricing and Route Optimization

> Infosys Springboard Internship 7.0 · Batch 4  
> Team project · Mentor: **Mohamedsipli M.**

FreightQuote AI is a project focused on supporting maritime freight quotation and operational decision-making. It brings together quote-related workflows, route and risk information, AI agents, and an AI Copilot so users can explore freight information and obtain answers from project data and the knowledge base.

> **Documentation status:** This README is a submission-ready starting point based on the Milestone 4 brief and the project details currently confirmed. Replace every `TODO` item with verified repository, implementation, screenshot, and test information before publishing.

---

## Contents
- [Problem](#problem)
- [Our solution](#our-solution)
- [Features](#features)
- [AI agents and Copilot](#ai-agents-and-copilot)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Installation and running](#installation-and-running)
- [User roles and demo accounts](#user-roles-and-demo-accounts)
- [Knowledge base and Copilot evaluation](#knowledge-base-and-copilot-evaluation)
- [Screenshots](#screenshots)
- [Team](#team)
- [Challenges and future work](#challenges-and-future-work)
- [Security](#security)
- [License](#license)

## Problem
Importers, freight forwarders, and logistics teams need timely freight quotations and reliable operational information. Preparing a quote can involve multiple data points, including route conditions, weather, pricing, customs, carrier details, and supporting documents. Disconnected information and manual coordination can make this process slower and harder to track.

## Our solution
FreightQuote AI is designed to bring quotation workflows and supporting intelligence into one application. Quote-related agents assist with specialized tasks, fleet-watch functions surface operational risk information, and the AI Copilot answers questions using application data, retrieval-augmented generation (RAG), and curated taught answers. Human users remain responsible for reviewing and approving actions.

## Features
Document only features that are present in the current codebase. The Milestone 4 brief identifies the following application areas; confirm each route and feature against the actual project before marking it complete:

- Quote desk and quotation workflow
- Route, weather, customs, carrier, pricing, and live-track information
- Data feeder / knowledge-base ingestion
- AI agents for specialized quote and operational tasks
- Simulators for testing agent workflows
- Actions, approvals, and audit log
- Role-based access control
- Admin dashboard and system check
- AI Copilot with SQL-backed answers, RAG sources, and taught answers

## AI agents and Copilot

### Agent workflows
The Milestone 4 brief describes quote agents for route, weather, pricing, customs, margin, document, and alert tasks, together with fleet watchers. Add a short explanation and a screenshot for each agent that is actually implemented.

### AI Copilot
The target Copilot design combines:
1. **Taught answers** for curated questions and definitions.
2. **Exact SQL** for live application values and KPI questions.
3. **Agent workflows** where a question requires a specialized task.
4. **RAG** using the project knowledge base (FAISS + BM25 as specified in the brief).
5. **Language-model responses** where supported by the selected runtime mode.

The Copilot should use application data for live numerical answers and should clearly say when it does not know. Do not claim a capability is complete until it has been tested.

## Technology stack

| Area | Technology | Purpose |
|---|---|---|
| API / web backend | FastAPI, Uvicorn | Application API and serving |
| Database | SQLite | Local application data |
| Agent orchestration | LangGraph | Agent workflow orchestration |
| Retrieval | FAISS + BM25 | Knowledge retrieval (confirm FAISS usage in the final code) |
| Language model | Qwen 2.5 | Copilot language model (confirm exact model variant) |
| Translation | NLLB-200 | Translation model (if enabled in this build) |
| ML / data | PyTorch, Transformers, Pandas, NumPy, scikit-learn | Model and data workflows |
| Containerization | Docker, Docker Compose | Reproducible deployment |

## Architecture

```mermaid
flowchart TD
    U[Application users] --> UI[FreightQuote application]
    UI --> API[FastAPI backend]
    API --> DB[(SQLite database)]
    API --> AG[Agent workflows]
    API --> CP[AI Copilot]
    AG --> EXT[Route / weather / pricing / customs data]
    CP --> SQL[SQL query layer]
    CP --> RAG[Knowledge base: FAISS + BM25]
    CP --> TA[Taught answers]
    CP --> LLM[Language model, when enabled]
    API --> AUD[Approvals and audit log]
```

*Update this diagram if the final implementation differs.*

## Repository structure

The exact repository layout has not yet been inspected. Use this as a checklist, not as a claim about the current files:

```text
repository/
├── README.md
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── docker-compose.gpu.yml
├── entrypoint.sh
├── .env.example
├── .dockerignore
├── screenshots/
├── Milestone4/
│   ├── README.md
│   ├── taught_questions.csv
│   ├── presentation.pptx
│   ├── presentation.pdf
│   └── screenshots/
└── <application source directories>
```

## Installation and running

### Prerequisites
- Git
- Python version: **TODO — confirm from project**
- Docker Desktop / Docker Engine with Docker Compose
- NVIDIA driver and NVIDIA Container Toolkit only when using a supported GPU configuration

### Run locally
```bash
git clone <GITHUB_REPOSITORY_URL>
cd <REPOSITORY_DIRECTORY>

python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
# TODO: Add the verified application start command.
```

### Run with Docker
```bash
docker compose up -d --build
```
Open `http://localhost:8000` if the application is configured to expose port 8000. Check the actual health endpoint and application instructions in the source before publishing.

For GPU mode, the Milestone 4 brief specifies:
```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build
```

The brief defines three runtime modes:
- **FULL** — both AI models run in 16-bit on a supported NVIDIA GPU with at least 12 GB memory.
- **LITE** — quantized model execution for supported 4–8 GB GPUs or CPU systems with at least 16 GB RAM.
- **OFF** — language and translation models are disabled; SQL, RAG, and taught-answer paths remain available.

Confirm the actual `AI_MODE` configuration and hardware requirements against the implemented Docker files.

## User roles and demo accounts
Describe each implemented role and its permitted actions here.

| Role | Permissions | Demo account |
|---|---|---|
| TODO | TODO | Demo account only |
| TODO | TODO | Demo account only |

Never publish real user credentials, passwords, tokens, or personal account details. Use dedicated demo accounts with non-sensitive credentials and explain how to reset them.

## Knowledge base and Copilot evaluation

| Item | Verified result |
|---|---|
| Knowledge-base documents | TODO |
| Knowledge-base chunks | TODO |
| Taught questions | TODO (target: 200+) |
| Answer rate before tuning | TODO |
| Answer rate after tuning | TODO |
| FULL / LITE / OFF test status | TODO |

The Milestone 4 brief asks the team to teach at least 200 distinct unanswered questions across Incoterms, customs and HS codes, shipping documents, container and cargo types, freight rates and surcharges, demurrage and detention, ports and congestion, weather and route risk, marine insurance, trade finance, and app/KPI definitions. Rephrasings should not be counted as separate questions.

## Screenshots
Store project screenshots in `screenshots/` and embed every required screenshot with a concise caption. Replace the paths below with real, committed image files.

| Screen / evidence | Screenshot |
|---|---|
| Login, registration, profile, and refused (403) action | TODO |
| Home dashboard and each menu page | TODO |
| Each agent run and its Simulator tab | TODO |
| Actions, approvals, and audit log | TODO |
| Admin dashboard, System check, roles and access | TODO |
| Teach Copilot (200/200) and Copilot insights | TODO |
| Copilot SQL answer with chart | TODO |
| Copilot answer with sources | TODO |
| Taught answer and “I do not know” example | TODO |
| Translated question | TODO |
| Knowledge base documents and chunks | TODO |
| Docker status and FULL/LITE/OFF evidence | TODO |

## Team

| Team member | Project responsibility |
|---|---|
| Aparna Pulimoottil Jaykumar | TODO — confirm contribution |
| Venu Kumar P J | Presentation, README documentation, screenshots/assets, contribution and folder-structure review, final GitHub submission |
| Bhavana Gudavalli | TODO — confirm contribution |
| Tirth Tusharkumar Thakkar | TODO — confirm contribution |

**Mentor:** Mohamedsipli M.

## Challenges and future work
Record only challenges actually encountered and the fixes actually implemented.

Potential future directions, subject to project scope:
- Evaluate fine-tuning a model for domain-specific freight questions.
- Integrate live AIS and port information feeds.
- Improve deployment and scaling with orchestration such as Kubernetes.
- Expand automated evaluation and monitoring of agent and Copilot quality.

## Security
- Keep API keys, Hugging Face tokens, ngrok tokens, JWT secrets, passwords, and other credentials in local environment variables or an untracked `.env` file.
- Commit `.env.example` with placeholder values only.
- Never commit database files, private datasets, access tokens, passwords, or personal information.
- Use demo accounts only in screenshots and presentations.

## License
TODO — add the license selected by the project owners. Do not imply that the project is open source until a license is chosen.

---

**Repository:** TODO — add the GitHub URL  
**Presentation:** TODO — link the final PPTX/PDF after committing them
