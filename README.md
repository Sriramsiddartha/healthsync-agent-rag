# 🏥 HealthSync-AgentRAG

> **Cooperative Multi-Agent Clinical Reconciliation, RAG Knowledge Base & Real-Time EHR Data Integration Engine**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688?logo=fastapi&logoColor=white)
![CrewAI](https://img.shields.io/badge/AI_Agents-CrewAI_/_Ollama-orange?logo=openai&logoColor=white)
![React](https://img.shields.io/badge/Frontend-React_18_%2B_Vite-61DAFB?logo=react&logoColor=white)
![RAG](https://img.shields.io/badge/Architecture-RAG_%2B_SSE-purple)
![License](https://img.shields.io/badge/License-MIT-green)

**HealthSync-AgentRAG** is an AI-powered Clinical Decision Support System (CDSS) and multi-hospital data middleware. It normalizes fragmented Electronic Health Record (EHR) data across heterogeneous hospital networks (JSON, XML, CSV), detects clinical data conflicts using deterministic and AI reasoning, and provides real-time multi-agent auditing for attending physicians.

---

## 🌟 Executive Summary

In modern healthcare networks, patient data is frequently siloed across disparate EHR platforms (e.g., Epic, Cerner, custom legacy systems). When a patient moves between facilities, conflicting records—such as mismatching blood types, conflicting medication lists, or contradictory diagnoses—create severe clinical risks.

Traditional software relies on simplistic string matching, often flagging valid treatment progressions (such as intentional medication dose titrations) as data errors. **HealthSync** solves this by employing a **Cooperative 3-Agent AI Crew** combined with a **Retrieval-Augmented Generation (RAG)** knowledge base to distinguish data entry errors from legitimate clinical progressions.

---

## ✨ Key Features

- 🤖 **Cooperative 3-Agent AI Crew**:
  1. **Ingestion & Normalization Agent**: Standardizes raw hospital feeds (JSON, XML, CSV) into FHIR-compliant schema.
  2. **Context-Aware Conflict Auditor**: Analyzes historical EHR data and RAG knowledge to evaluate discrepancies (e.g., error vs. dose titration).
  3. **Executive Clinical Chief**: Synthesizes actionable summaries and high-confidence recommendations for attending physicians.
- 📚 **RAG-Powered Knowledge Base**: Embeds clinical guidelines, drug interaction rules, and historical records for context-aware querying.
- ⚡ **Real-Time SSE Live Stream**: Broadcasts live patient admissions and reconciliation statuses directly to the dashboard via Server-Sent Events.
- 📊 **Multi-Hospital Ingestion & Export**: Ingests data from Hospital A (JSON), Hospital B (XML), and Hospital C (CSV), with full export capability back to any format.
- 🧪 **90% Conflict Injection Engine**: Built-in simulator that injects realistic clinical data mismatches for stress testing and verification.
- 🔐 **HIPAA-Grade Data Protection**: Automatic PII redaction and audit trails for compliance.
- 🎨 **Glassmorphic Clinical Workstation Dashboard**: Responsive UI with dark mode, real-time analytics, and visual agent reasoning flows.

---

## 🏗️ System Architecture & Data Flow

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    Heterogeneous EHR Data Sources                       │
│    Hospital A (JSON)    │    Hospital B (XML)    │   Hospital C (CSV)   │
└─────────────────────────┴───────────┬────────────┴──────────────────────┘
                                      │
                                      ▼
                        ┌───────────────────────────┐
                        │   FastAPI Ingestion &     │
                        │ FHIR Schema Normalization │
                        └─────────────┬─────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Cooperative 3-Agent AI Crew                          │
│                                                                         │
│  ┌────────────────────┐   ┌─────────────────────┐   ┌─────────────────┐ │
│  │ 1. Data Normalizer │──►│ 2. Conflict Auditor │──►│ 3. Chief Doctor │ │
│  └────────────────────┘   └──────────┬──────────┘   └────────┬────────┘ │
└──────────────────────────────────────│───────────────────────│──────────┘
                                       │                       │
                                       ▼                       ▼
                           ┌──────────────────────┐  ┌──────────────────┐
                           │ RAG Vector Knowledge │  │ Real-Time SSE    │
                           │     & History        │  │ Dashboard Stream │
                           └──────────────────────┘  └──────────────────┘
```

---

## 📁 Repository Structure

```text
healthcare-mark-V/
├── backend/
│   ├── agents/            # Cooperative CrewAI agents (Orchestrator, Auditor, Chief)
│   ├── data/              # Simulated multi-hospital data feeds (JSON, XML, CSV)
│   ├── database/          # SQLite database connection & SQLAlchemy schemas
│   ├── middleware/        # Authentication & security middleware
│   ├── models/            # Pydantic schemas (FHIR-like & unified representations)
│   ├── rag_store/         # RAG vector database storage
│   ├── routes/            # FastAPI API routers (admissions, conflicts, patients, auth)
│   ├── scripts/           # Synthetic mock data generators
│   ├── services/          # Conflict detection, parsing, SSE, audit trails, & PII redaction
│   └── main.py            # FastAPI main application entry point
├── frontend/              # Modern React + Vite clinical workstation app
│   ├── src/               # React components, styles, & hooks
│   └── package.json       # Node.js dependencies
├── docs/                  # In-depth architectural & technical documentation
│   ├── agent_framework.md # Full 3-agent orchestration & SSE specification
│   └── conflict_injection.md # Detailed conflict injection engine design
├── static/                # Static assets for fallback web dashboard
├── templates/             # HTML templates for fallback UI
├── start_healthsync.bat   # One-click Windows launch script
├── .gitignore             # Git exclusion rules
└── README.md              # Project documentation
```

---

## 🚀 Quick Start Guide

### Prerequisites

- **Python**: 3.10 or higher
- **Node.js**: 18+ (for frontend app)
- **Ollama** *(Optional but recommended for local AI agents)*: Installed with `llama3` pulled (`ollama pull llama3`). Fallbacks automatically engage if Ollama is not present.

---

### Option A: One-Click Windows Launcher

Double-click `start_healthsync.bat` or run in PowerShell / Command Prompt:

```cmd
.\start_healthsync.bat
```

This script automatically activates the virtual environment, verifies dependencies, checks for local Ollama, and launches the server at `http://127.0.0.1:8000`.

---

### Option B: Manual Setup

#### 1. Backend Setup

```bash
# Clone the repository
git clone https://github.com/Sriramsiddartha/healthsync-agent-rag.git
cd healthsync-agent-rag

# Create and activate virtual environment
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On Linux/macOS:
source .venv/bin/activate

# Install dependencies
pip install fastapi uvicorn sqlalchemy crewai pydantic requests passlib

# Set PYTHONPATH and start FastAPI server
set PYTHONPATH=%cd%\backend   # Windows CMD
$env:PYTHONPATH="$PWD\backend" # Windows PowerShell
export PYTHONPATH=$(pwd)/backend # Linux/macOS

python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

#### 2. Frontend Setup (Optional for React Dashboard)

```bash
cd frontend
npm install
npm run dev
```

---

## 🔌 API Endpoints Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/v1/admit` | Simulates a patient admission with conflicting hospital report |
| `GET` | `/api/v1/admissions` | Lists pending patient reports in the admissions queue |
| `GET` | `/api/v1/admissions/{id}/audit` | Triggers the 3-Agent Cooperative AI Crew to audit conflicts |
| `POST` | `/api/v1/admissions/{id}/resolve` | Applies resolved clinical record and completes admission |
| `GET` | `/api/v1/export/{id}` | Exports reconciled patient record back to JSON, XML, or CSV |
| `GET` | `/api/v1/admissions/stream` | Server-Sent Events (SSE) stream for real-time dashboard events |

---

## 📖 Deep-Dive Documentation

For detailed technical specs, clinical logic rules, and step-by-step guides, refer to the files in the `docs/` folder:

- 📑 [Agent Framework & System Architecture](docs/agent_framework.md)
- 🧪 [Conflict Injection Engine & Audit Flow](docs/conflict_injection.md)

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
