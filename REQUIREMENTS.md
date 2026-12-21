# Requirements — Invoice and Expense Management System

**Domain:** Full Stack Development | **Difficulty:** Intermediate

> See [README.md](./README.md) to get started, and [SUBMISSION.md](./SUBMISSION.md) for the deliverables checklist, student documentation, and reflection questions.

---

## Project Overview
Small businesses and independent professionals often struggle to manage invoices, track expenses, and keep financial records organised across different transactions. Build a full-stack **Invoice and Expense Management System** that allows registered users to create accounts, securely log in, manage their own invoices, and record expenses, with all records stored separately for each user.

---

## Recommended Tech Stack & Allowed Alternatives
- **Core Stack:** React, Node.js + Express, SQLite, REST API, password hashing, token-based authentication
- **Allowed Alternatives:**
  - **Frontend:** Vue or Angular
  - **Backend:** Python + FastAPI or Python + Django
  - **Database:** PostgreSQL or MySQL
  - **Authentication:** Password hashing and token-based authentication are required (no alternative listed)

---

## Mandatory Requirements
1. **Registration & Login UI:** Provide registration and login interfaces with email and password fields, displaying authentication errors for invalid credentials and registration attempts using an existing email.
2. **Password Hashing & Auth Middleware:** Store passwords as secure hashes and issue a token or session after successful login, with authentication middleware protecting user-specific API routes.
3. **Authentication API Endpoints:** Implement `POST /api/auth/register` (`201`), `POST /api/auth/login` (`200`), and `POST /api/auth/logout` (`200`), with defined request fields, response fields, and error responses for invalid input or credentials.
4. **Authenticated Invoice & Expense Management:** Provide authenticated interfaces to create, view, update, and delete invoices and expenses, displaying only records belonging to the logged-in user.
5. **Database Schema & Ownership:** Store `Users` (`id`, `name`, `email`, `password_hash`), `Invoices` (`id`, `user_id`, `invoice_number`, `client_name`, `amount`, `status`, `created_at`), and `Expenses` (`id`, `user_id`, `description`, `category`, `amount`, `expense_date`) with user ownership enforced.
