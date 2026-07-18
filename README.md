# OdooFlow AI

> AI-powered business automation platform integrating Odoo ERP with intelligent workflows, WhatsApp messaging, and GPT-based process orchestration.

**OpenAI Build Week — Work & Productivity Category**

---

## Overview

OdooFlow AI is a modular automation platform that connects Odoo Community ERP with AI-driven workflows. It enables small and medium businesses to automate repetitive operations such as order processing, customer communication, task scheduling, and document generation — all orchestrated through natural language and intelligent agents.

The project was designed and built during OpenAI Build Week (July 2026), with Codex and GPT-5.6 as primary co-developers across the entire development lifecycle.

---

## Problem

Small and medium businesses that use Odoo ERP face significant friction when trying to:

- Automate cross-system workflows without a dedicated technical team.
- Handle customer interactions (orders, queries, appointments) at scale via messaging platforms.
- Reduce manual data entry and status tracking across sales, inventory, and service modules.
- Integrate AI capabilities into an ERP without expensive enterprise licenses.

Existing solutions are either too expensive, too complex to configure, or not adapted to the operational realities of SMBs in emerging markets.

---

## Solution

OdooFlow AI bridges Odoo ERP with AI and messaging infrastructure through:

- **AI Workflow Engine**: GPT-5.6-powered agents that interpret business events and trigger Odoo actions automatically.
- **WhatsApp Integration**: Receive and process customer orders, confirmations, and queries via WhatsApp Business API, with Odoo records created in real time.
- **Custom Odoo Addons**: Purpose-built modules for turn management, order intake, and notification automation.
- **Automation Scripts**: Background workers and scheduled jobs that keep data synchronized and workflows moving.
- **Developer-Ready Backend**: Clean Python/FastAPI backend that exposes Odoo business logic through a structured API layer.

---

## Core Features

- Natural language order intake via WhatsApp, processed by GPT-5.6 and stored in Odoo.
- Automated customer notifications triggered by Odoo order status changes.
- AI-assisted turn and appointment scheduling with queue management.
- Modular Odoo addons compatible with Odoo Community 16/17.
- Webhook-based integration layer for real-time event processing.
- Configurable automation flows via n8n or native Odoo automation rules.
- Structured logging and error tracking for production observability.

---

## Tech Stack

| Layer | Technology |
|---|---|
| ERP | Odoo Community 16/17 |
| AI Models | GPT-5.6 (OpenAI), Codex |
| Backend | Python 3.11, FastAPI |
| Messaging | WhatsApp Business API (Meta) |
| Automation | n8n, Odoo Automated Actions |
| Database | PostgreSQL |
| Infrastructure | Docker, Docker Compose |
| Frontend | Odoo Web Client, custom JS widgets |

---

## Repository Structure

```
odooflow-ai/
├── addons/             # Custom Odoo modules
│   └── README.md
├── backend/            # FastAPI backend and webhook handlers
│   └── README.md
├── docs/               # Architecture diagrams and technical documentation
│   └── README.md
├── frontend/           # Custom frontend components and Odoo view extensions
│   └── README.md
├── scripts/            # Automation, deployment, and utility scripts
│   └── README.md
├── .gitignore
├── LICENSE
└── README.md
```

---

## Current Status

This project is currently in active development as part of OpenAI Build Week.

| Component | Status |
|---|---|
| Repository structure | Complete |
| Core architecture design | Complete |
| Odoo addon scaffolding | In progress |
| WhatsApp webhook handler | In progress |
| GPT-5.6 workflow agent | In progress |
| Full integration testing | Planned |
| Production deployment | Planned |

> Note: This is a work-in-progress submission. Core architecture and design decisions are finalized; implementation is ongoing.

---

## Setup Instructions

### Prerequisites

- Python 3.11+
- Docker and Docker Compose
- Odoo Community 16 or 17
- PostgreSQL 14+
- OpenAI API key (GPT-5.6 access)
- Meta/WhatsApp Business API credentials

### Local Development

```bash
# Clone the repository
git clone https://github.com/eperea/odooflow-ai.git
cd odooflow-ai

# Copy environment variables template
cp .env.example .env
# Edit .env with your API keys and database credentials

# Start services with Docker Compose
docker compose up -d

# Install custom Odoo addons
# Copy addons/ content to your Odoo addons path
# Restart Odoo and update module list
```

> Full deployment documentation will be added to `/docs` as the project progresses.

---

## Demo & Deployment

> Deployment instructions and a live demo environment are planned for a future update. A video walkthrough of the core workflows will be linked here once available.

---

## Roadmap

- [ ] Complete WhatsApp order intake flow with GPT-5.6 parsing
- [ ] Finalize Odoo addons for turn management and notification automation
- [ ] Add FastAPI backend with Odoo JSON-RPC integration layer
- [ ] Build n8n workflow templates for common SMB automation scenarios
- [ ] Write comprehensive setup and deployment documentation
- [ ] Record demo video for Devpost submission
- [ ] Add support for multi-company Odoo deployments
- [ ] Explore SaaS packaging for multi-tenant delivery

---

## How Codex & GPT-5.6 were used

Codex and GPT-5.6 were used as primary co-developers throughout the entire lifecycle of this project — from initial architecture design to code generation, debugging, and documentation.

### Architecture Planning

GPT-5.6 was used to design the overall system architecture: defining the boundaries between the Odoo ERP layer, the AI workflow engine, the messaging integration, and the automation scripts. It helped evaluate alternative designs (e.g., direct Odoo RPC vs. FastAPI proxy layer) and converge on an approach that balances simplicity, scalability, and maintainability for SMB deployments.

### Repository Structure

Both Codex and GPT-5.6 were used to plan and generate the initial folder structure, module layout, and placeholder files. The goal was to establish a clean, professional scaffold that reflects real-world Odoo project conventions and is easy for collaborators to navigate.

### Code Generation & Refinement

Codex was the primary tool for code generation tasks:
- Generating Odoo model definitions, computed fields, and ORM logic from natural language descriptions.
- Writing FastAPI route handlers, Pydantic schemas, and webhook processing logic.
- Creating utility scripts for data migration, scheduled jobs, and integration testing.
- Refactoring existing code to improve structure, naming, and separation of concerns.

### Workflow Iteration

GPT-5.6 was used to iterate on automation flow designs: mapping out the sequence of events from a WhatsApp message received → GPT parsing → Odoo record creation → confirmation notification. Multiple variants were explored and refined before implementation.

### Debugging

During development, Codex assisted with debugging by analyzing error tracebacks, identifying root causes in Odoo ORM behavior, and suggesting targeted fixes for integration issues between the Python backend and Odoo's JSON-RPC API.

### Documentation

GPT-5.6 generated the majority of the technical documentation in this repository, including this README, architecture notes in `/docs`, and inline code documentation. All content was reviewed, validated, and refined to accurately reflect the project's current state.

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Author

**Emmanuel Perea** — Software Developer & ERP Consultant  
Yumbo, Valle del Cauca, Colombia  
GitHub: [@eperea](https://github.com/eperea)
