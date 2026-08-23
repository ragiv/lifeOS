# LifeOS — System Context Architecture

## 1. System Context Diagram (C4 Level 1)

The System Context diagram defines the boundaries of the LifeOS system, its primary human actors, and external system dependencies.

```
+-----------------------------------------------------------------------------------------+
|                                    System Context                                       |
+-----------------------------------------------------------------------------------------+
|                                                                                         |
|       +-------------------+                                                             |
|       |     End User      |                                                             |
|       |  (Non-technical   |                                                             |
|       |   person/family)  |                                                             |
|       +---------+---------+                                                             |
|                 |                                                                       |
|                 | Interacts via Web Browser (Desktop / Mobile)                          |
|                 v                                                                       |
|       +-------------------------------------------------------------+                   |
|       |                                                             |                   |
|       |                    LifeOS Application                       |                   |
|       |                                                             |                   |
|       |  Provides personal administration, bill tracking, expense  |                   |
|       |  logging, reminders, document vault, and intelligence.      |                   |
|       |                                                             |                   |
|       +-------------------+--------------------+--------------------+                   |
|                           |                    |                                        |
|          Sends Email      |                    | Ingests/Parses                         |
|          Notifications    |                    | OCR & Embeddings                       |
|          (Phase 2)        v                    v (Phase 4)                              |
|                  +-----------------+  +-------------------+                             |
|                  |  Email Service  |  |  AI / LLM Cloud   |                             |
|                  |  Provider (SMTP |  |  Inference API    |                             |
|                  |  / SendGrid)    |  |  (Gemini / OpenAI)|                             |
|                  +-----------------+  +-------------------+                             |
|                                                                                         |
+-----------------------------------------------------------------------------------------+
```

---

## 2. Actors & External Boundaries

### 2.1 Primary Actors
- **End User**: Everyday consumer, family manager, or individual using the web application to organize household finances, reminders, and documents.
- **System Administrator (DevOps/SRE)**: Manages infrastructure, database backups, system metrics, and operational health.

### 2.2 External Systems (Phased Integration)
- **Phase 1 (MVP)**: Completely self-contained application with local/cloud PostgreSQL and MongoDB. No external API dependencies required for core functionality.
- **Phase 2 (Communications)**: Transactional Email Gateway (SMTP / SendGrid / AWS SES) for password resets and critical due date notifications.
- **Phase 4 (AI Services)**: Cloud-hosted LLM inference engines (Google Gemini / OpenAI) for document understanding, OCR transcription, and conversational RAG.
