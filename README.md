# NOVA — Executive AI Business Operations Assistant

**NOVA** is an end-to-end, multi-tenant Executive AI Business Operations Assistant built with **n8n**, **Google Gemini**, **Vector RAG**, and a custom web portal (`nova_portal.html`). It automates CRM lead tracking, executive task management, company handbook Q&A, and outbound client email workflows with **Human-in-the-Loop (HITL)** governance.

---

## Core Architecture & Features

* **Multi-Tenant Operations Workspace (`nova_portal.html`):** Clean dark-mode web chat interface with session isolation and user-scoped data access.
* **Live CRM & Task Management:** Autonomous CRUD operations integrated with Google Sheets (`Get_Leads`, `Add_Lead`, `Update_Lead`, `Get_Tasks`, `Add_Task`, `Update_Task`).
* **Grounded RAG Knowledge Base (`Search_Company_Knowledge_Base`):** Vector-embedded Company Handbook retrieval using Google Gemini Embeddings with strict anti-hallucination guardrails—answering strictly from verified internal documentation.
* **Decoupled Human-in-the-Loop (HITL) Email Governance:**
  1. When an outbound email is requested, the AI Agent structures an `[EMAIL_INTENT]` payload (`TO`, `SUBJECT`, `BODY`) without sending it directly.
  2. A downstream pipeline (`If` $\rightarrow$ `Code in JavaScript` $\rightarrow$ `Gmail Send & Wait`) parses the payload, returns a clean status update to the chat UI, and sends an approval email with native **Approve / Decline** buttons to the owner's inbox.
  3. Execution pauses via webhook until the owner clicks **Approve**, which triggers the final dispatch (`If1` $\rightarrow$ `Gmail Send a message`) to the client.
* **Automated Audit Logging:** Every user interaction, timestamp, and session detail is logged automatically to Google Sheets for full operational traceability.

---

## Workflow Pipeline Overview

```text
[Chat Portal Webhook]
        │
        ▼
   [AI Agent] ──► Tools: CRM (Sheets), Tasks (Sheets), RAG (Vector Store), Drafts (Gmail)
        │
        ▼
[Append Audit Log] ──► [Edit Fields] ──► [If: Contains [EMAIL_INTENT]?]
                                                │ (True)
                                                ▼
                                     [Code in JavaScript] (Parses To/Subject/Body & Clean UI Output)
                                                │
                                                ▼
                                [Gmail: Send & Wait for Response] (Owner Approve / Decline Buttons)
                                                │
                                                ▼
                                    [If1: data.approved == true?]
                                                │ (True)
                                                ▼
                                    [Gmail: Send a Message] (Final Dispatch to Client)
