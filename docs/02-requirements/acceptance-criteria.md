# LifeOS — Acceptance Criteria

This document defines the formal Given-When-Then acceptance criteria for the core MVP user stories.

---

## 1. Identity & Profile

### US-001: User Registration
```gherkin
Scenario: Successful user registration
  Given a user provides an unregistered email "user@example.com" and valid password "StrongPass123!"
  When the user submits the registration form
  Then a new user record is created in PostgreSQL with hashed password
  And an authentication token is returned
  And the user is redirected to the onboarding/dashboard screen

Scenario: Registration with duplicate email
  Given a user record already exists for "user@example.com"
  When a new user attempts to register with "user@example.com"
  Then the system rejects the registration with a 409 Conflict status
  And an error message "Email is already registered" is displayed
```

### US-002: User Login
```gherkin
Scenario: Successful login
  Given an existing user with email "user@example.com" and password "StrongPass123!"
  When the user enters the correct email and password
  Then the system authenticates the user and issues a signed JWT
  And the user is redirected to the Dashboard

Scenario: Failed login with invalid password
  Given an existing user with email "user@example.com"
  When the user submits an incorrect password
  Then the system returns a 401 Unauthorized status
  And a generic error message "Invalid email or password" is displayed
```

---

## 2. Dashboard

### US-005: Executive Dashboard Overview
```gherkin
Scenario: Loading dashboard widgets
  Given an authenticated user with 2 unpaid bills, 5 monthly expenses, and 3 active reminders
  When the user navigates to the Dashboard
  Then the "Upcoming Bills" widget displays the 2 unpaid bills sorted by closest due date
  And the "Expense Summary" widget displays the calculated sum of the 5 expenses for the current month
  And the "Active Reminders" widget displays the pending reminders
  And all widgets load within the target 2-second threshold
```

---

## 3. Bills Management

### US-006: Create Bill
```gherkin
Scenario: Creating a valid bill
  Given an authenticated user on the Bills page
  When the user submits a new bill with Name "Electricity", Amount 85.50, Due Date "2026-09-15", Category "Utilities"
  Then the bill is persisted in PostgreSQL associated with the user's ID
  And the bill status defaults to "UNPAID"
  And the user receives a success confirmation

Scenario: Creating a bill with negative amount
  Given an authenticated user
  When the user submits a bill with Amount -20.00
  Then the backend input validation rejects the payload with 422 Unprocessable Entity
  And an error indicates "Amount must be greater than 0"
```

### US-010: Mark Bill as Paid
```gherkin
Scenario: Marking an unpaid bill as paid
  Given an existing bill with status "UNPAID"
  When the user clicks "Mark as Paid"
  Then the bill status changes to "PAID"
  And the payment timestamp is recorded as the current timestamp
  And the bill is visually differentiated in the list and excluded from upcoming alert counts
```

---

## 4. Expenses Tracking

### US-012: Log Expense
```gherkin
Scenario: Creating a new expense entry
  Given an authenticated user
  When the user submits an expense with Title "Grocery Run", Amount 142.30, Date "2026-08-23", Category "Groceries"
  Then the expense is saved to PostgreSQL
  And the monthly expense aggregate automatically includes the new 142.30 amount
```

### US-014: Filter Expenses
```gherkin
Scenario: Filtering expenses by category
  Given a user has 10 total expenses across "Groceries", "Entertainment", and "Transport"
  When the user filters by Category "Groceries"
  Then only expenses with Category "Groceries" are displayed
  And the displayed subtotal matches only the filtered records
```

---

## 5. Reminders

### US-016: Create Reminder
```gherkin
Scenario: Creating a reminder
  Given an authenticated user
  When the user creates a reminder with Title "Renew Car Insurance", Due Date "2026-09-30 09:00:00", Priority "HIGH"
  Then the reminder is saved in PostgreSQL with status "ACTIVE"
  And it appears in the active reminder list sorted by urgency
```

### US-017: Complete Reminder
```gherkin
Scenario: Marking reminder as completed
  Given an active reminder "Renew Car Insurance"
  When the user clicks the complete checkbox
  Then the reminder status is updated to "COMPLETED"
  And the completion timestamp is recorded
```
