# NOVA AI — Multi-Tenant Executive Business Operations Assistant

**NOVA** is an enterprise-grade, multi-tenant AI Business Operations Assistant built on **n8n**, **Google Gemini**, **Pinecone Vector RAG**, and a custom branded **HTML/CSS/JS Workspace Portal**. It automates CRM lead management, knowledge base retrieval, task tracking, event-driven lead intake, and human-in-the-loop client communications with complete tenant data isolation and audit logging.

---
## System Preview & Architecture

### 1. Executive Multi-Tenant Portal
![NOVA Executive Portal](assets/portal_ui.png)

### 2. n8n AI Agent & Tool Orchestration Architecture
![n8n Workflow Architecture](assets/workflow_architecture.png)

### 3. Real-Time Enterprise Audit Trail (`Google Sheets`)
![Audit Logs](assets/audit_logs.png)
## Core Architecture & Workflows

The system is powered by **4 modular n8n workflows** connected to a custom frontend portal:

1. **`NOVA - Main AI Agent` (Core Conversational & Tool Orchestrator)**
   - **Multi-Tenant CRM & Tasks:** Filters and writes all Google Sheets operations (`Leads`, `Tasks`) strictly by authenticated `Owner_Email` to ensure zero cross-tenant data leakage.
   - **Knowledge Base RAG:** Queries a Pinecone vector store (`nova-knowledge-base`) using Google Gemini Embeddings for grounded answers on company services, pricing, SLAs, and refund policies.
   - **Human-in-the-Loop Email Safety:** Drafts client emails in Gmail and pauses execution (`Send and Wait`) until explicit user approval is granted.
   - **Live Activity Audit Logging:** Records every user query, authenticated email, and execution ID into the `Audit_Logs` tab.

2. **`NOVA - Document Indexer` (Automated RAG Ingestion Pipeline)**
   - Monitors Google Drive for new or updated company policy documents, splits text into overlapping chunks, generates vector embeddings, and upserts them into Pinecone.

3. **`NOVA - Auto Lead Processor` (Event-Driven Intake & AI Scoring)**
   - Automatically detects incoming lead form submissions, evaluates lead quality using Gemini AI (`0–100` score + `Qualified` / `Nurture` / `Unqualified` classification), assigns tenant ownership, and creates follow-up tasks.

4. **`NOVA - Error Logger` (Global Incident & Failure Monitoring)**
   - Triggered automatically on workflow failures (`Error Trigger`), logging the failed node, error message, workflow name, and execution ID into a dedicated `Error_Logs` tab.

---

## Project Structure

```text
NOVA-AI-Assistant/
├── workflows/
│   ├── NOVA - Main AI Agent.json
│   ├── NOVA - Document Indexer.json
│   ├── NOVA - Auto Lead Processor.json
│   └── NOVA - Error Logger.json
├── docs/
│   └── Company_Handbook_Sample.md
├── nova_portal.html
└── README.md
