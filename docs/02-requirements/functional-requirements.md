# LifeOS — Functional Requirements

This document defines the formal functional requirements for LifeOS. Each requirement is assigned a unique identifier (`FR-xxx`) and categorized by system domain.

---

## 1. Identity & Access Management (FR-001 - FR-010)

| ID | Title | Description | Phase |
| :--- | :--- | :--- | :--- |
| **FR-001** | User Registration | The system shall allow new users to register using a valid email address and secure password. | MVP |
| **FR-002** | User Authentication | The system shall authenticate users via email/password and issue secure JWT access/refresh tokens. | MVP |
| **FR-003** | User Logout | The system shall invalidate current user session tokens upon logout. | MVP |
| **FR-004** | User Profile Management | The system shall allow users to view and update their profile details (display name, preferred currency, timezone). | MVP |
| **FR-005** | Password Reset | The system shall allow users to securely reset their password via email token verification. | Phase 2 |

---

## 2. Executive Dashboard (FR-011 - FR-020)

| ID | Title | Description | Phase |
| :--- | :--- | :--- | :--- |
| **FR-011** | Dashboard Overview | The system shall provide an aggregated summary dashboard displaying key personal metrics upon login. | MVP |
| **FR-012** | Upcoming Bills Widget | The system shall display all unpaid bills due within the next 30 days, sorted chronologically. | MVP |
| **FR-013** | Expense Summary Widget | The system shall display total expenses logged in the current calendar month along with top spending categories. | MVP |
| **FR-014** | Active Reminders Widget | The system shall display urgent and pending reminders scheduled for the current week. | MVP |

---

## 3. Bill Management (FR-021 - FR-035)

| ID | Title | Description | Phase |
| :--- | :--- | :--- | :--- |
| **FR-021** | Create Bill | The system shall allow users to create a bill with name, amount, due date, category, recurrence rule, and notes. | MVP |
| **FR-022** | List / Filter Bills | The system shall allow users to list bills with filtering by status (Paid, Unpaid, Overdue) and category. | MVP |
| **FR-023** | Update Bill | The system shall allow users to edit any existing bill's details. | MVP |
| **FR-024** | Delete Bill | The system shall allow users to delete a bill record with soft-delete or permanent confirmation. | MVP |
| **FR-025** | Mark Bill as Paid | The system shall allow users to mark a bill as paid and record the paid date and optional paid amount. | MVP |
| **FR-026** | Recurring Bills | The system shall support recurring schedules (Monthly, Quarterly, Annually) and generate future bill instances. | MVP |

---

## 4. Expense Tracking (FR-036 - FR-050)

| ID | Title | Description | Phase |
| :--- | :--- | :--- | :--- |
| **FR-036** | Log Expense | The system shall allow users to record an expense with title, amount, date, category, and payment method. | MVP |
| **FR-037** | List & Filter Expenses | The system shall allow users to list expenses filtered by date range, category, and amount range. | MVP |
| **FR-038** | Edit Expense | The system shall allow users to update existing expense entries. | MVP |
| **FR-039** | Delete Expense | The system shall allow users to remove an expense entry. | MVP |
| **FR-040** | Monthly Expense Aggregation | The system shall compute total expenditures grouped by category and calendar month. | MVP |

---

## 5. Reminder System (FR-051 - FR-065)

| ID | Title | Description | Phase |
| :--- | :--- | :--- | :--- |
| **FR-051** | Create Reminder | The system shall allow users to create reminders with a title, due date/time, priority (Low, Medium, High), and notes. | MVP |
| **FR-052** | List Reminders | The system shall display active and completed reminders sorted by due date and priority. | MVP |
| **FR-053** | Update Reminder | The system shall allow users to edit existing reminder details. | MVP |
| **FR-054** | Complete Reminder | The system shall allow users to toggle reminders between active and completed states. | MVP |
| **FR-055** | Delete Reminder | The system shall allow users to delete reminders. | MVP |

---

## 6. Document Management & Future Features (FR-066 - FR-090)

| ID | Title | Description | Phase |
| :--- | :--- | :--- | :--- |
| **FR-066** | Upload Document | The system shall allow users to upload digital documents (PDF, PNG, JPG) with file metadata. | Phase 2 |
| **FR-067** | Document Search | The system shall provide search over document titles, tags, and extracted text. | Phase 2 |
| **FR-068** | Warranty Tracking | The system shall link purchase documents to warranty expiration alerts. | Phase 2 |
| **FR-075** | Spending Analytics | The system shall generate visual trend charts and category breakdowns. | Phase 3 |
| **FR-080** | AI Document OCR | The system shall automatically parse uploaded invoices and pre-fill bill forms. | Phase 4 |
| **FR-085** | AI Conversational Query | The system shall answer natural language queries based on stored user records. | Phase 4 |
