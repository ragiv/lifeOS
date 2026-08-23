# LifeOS — Data Architecture & Polyglot Persistence

## 1. Polyglot Persistence Strategy

LifeOS adopts a deliberate **polyglot persistence** model to leverage the distinct strengths of relational and document databases:

```
+-------------------------------------------------------------------------------+
|                            LifeOS Data Architecture                           |
+-------------------------------------------------------------------------------+
|                                                                               |
|   +------------------------------------+  +-------------------------------+   |
|   |         PostgreSQL Database        |  |        MongoDB Database       |   |
|   |       (System of Record / ACID)    |  |     (Semi-Structured / Docs)  |   |
|   +------------------------------------+  +-------------------------------+   |
|   |                                    |  |                               |   |
|   | * Users & Auth Credentials         |  | * Document Metadata & Files   |   |
|   | * User Profiles & Preferences      |  | * AI Extraction / OCR Payloads|   |
|   | * Bills (due dates, amounts)       |  | * Dynamic Document Attributes |   |
|   | * Expenses (date, amount, cat)     |  | * AI Chat & Interaction Logs  |   |
|   | * Reminders & Task Status          |  | * Flexible Third-Party Data   |   |
|   | * Categories & Subscriptions       |  |                               |   |
|   | * Warranties (Core records)        |  |                               |   |
|   | * Audit Log Entries                |  |                               |   |
|   |                                    |  |                               |   |
|   +------------------------------------+  +-------------------------------+   |
|                                                                               |
+-------------------------------------------------------------------------------+
```

---

## 2. PostgreSQL: Structured Relational Domain

PostgreSQL is the **primary system of record** for all business data where strict referential integrity, schema enforcement, transactional consistency, and financial calculations are mandatory.

### Domain Entities (Logical Model):
- **`users`**: Unique identifier, email, hashed password, status, timestamps.
- **`user_profiles`**: User ID (FK), display name, currency code (e.g. USD, EUR), timezone.
- **`categories`**: User ID (FK), name, type (Expense/Bill), color, icon.
- **`bills`**: User ID (FK), category ID (FK), title, amount, due date, status (UNPAID/PAID), recurrence (NONE/MONTHLY/QUARTERLY/ANNUALLY), notes, timestamps.
- **`expenses`**: User ID (FK), category ID (FK), title, amount, expense date, payment method, timestamps.
- **`reminders`**: User ID (FK), title, due_date, priority (LOW/MEDIUM/HIGH), status (ACTIVE/COMPLETED), timestamps.
- **`subscriptions`**: User ID (FK), service name, billing cycle, renewal date, cost, status.
- **`warranties`**: User ID (FK), item name, purchase date, expiry date, provider.

---

## 3. MongoDB: Flexible Document Domain

MongoDB handles polymorphic, nested, and evolving payloads that do not fit a rigid relational schema.

### Collections & Use Cases:
- **`document_metadata`**: User ID reference, original file name, MIME type, storage URI/key, file size, checksum, upload timestamp.
- **`extracted_document_data`**: Dynamic key-value pairs extracted by OCR or LLM parsers (e.g., extracted line items, vendor tax IDs, unstandardized invoice fields).
- **`ai_conversations`**: Multi-turn user dialogues with the LifeOS AI assistant, message history, token usage, and referenced document IDs.
- **`processing_results`**: Asynchronous batch job status, background OCR results, error logs, and validation scores.

---

## 4. Cross-Database Linkage & Integrity Rules

1. **User ID as the Primary Pivot**: The PostgreSQL `users.id` (UUIDv4) is the universal identifier attached to all MongoDB documents as a string/UUID field `user_id`.
2. **PostgreSQL as Authority**: Relational foreign keys and user existence are verified in PostgreSQL before inserting or querying related MongoDB documents.
3. **Soft-Link Integrity**: When a user or bill is deleted, an application-level service or event cascade removes or archives the associated documents in MongoDB.
