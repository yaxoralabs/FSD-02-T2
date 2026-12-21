# Invoice and Expense Management System

**Domain:** Full Stack Development | **Difficulty:** Intermediate

Build **Invoice and Expense Management System** to allow registered users to securely log in, manage their own invoices, and record expenses with user-isolated storage.

---

## Project Overview

Small businesses and independent professionals often struggle to manage invoices, track expenses, and keep financial records organised across different transactions. Build a full-stack **Invoice and Expense Management System** that allows registered users to create accounts, securely log in, manage their own invoices, and record expenses, with all records stored separately for each user.

For the full specification, requirements, and allowed technology stacks, see **[REQUIREMENTS.md](./REQUIREMENTS.md)**.

---

## Repository Structure

```text
├── frontend/                  # Workspace for frontend deliverables
├── backend/                   # Workspace for backend deliverables
├── .github/workflows/         # Automated pre-flight deliverable & secret checks
├── REQUIREMENTS.md            # Mandatory functional & technical requirements
├── SUBMISSION.md              # Deliverables checklist, documentation & reflection template
├── setup.md                   # Tag @setup.md in your AI coding tool to load project context
├── AGENTS.md / CLAUDE.md      # Guided assistant rules & readiness check instructions
├── .env.example               # Environment variable template (do not commit .env)
└── .gitignore                 # Excludes dependencies, local secrets, and build artifacts
```

---

## Step-by-Step Implementation Guide

### 1. Fork and Clone the Repository
Create your own **public** copy of this repository on GitHub, then clone it to your machine:

```bash
git clone <your-forked-repo-url>
cd <your-repo-folder>
```

### 2. Open in Your Development Environment
Open the cloned project folder in your preferred editor or terminal:
- **VS Code / Antigravity / Cursor:** `code .` (or open the folder via **File > Open Folder**)
- **Claude Code:** Navigate to the project root in your terminal and run `claude`

### 3. Configure Environment Variables
Copy the example environment file before running or building:

```bash
cp .env.example .env
```
> Keep `.env` local—it is listed in `.gitignore` and must never be committed to GitHub.

### 4. Initialize the Guided Engineering Assistant
No manual agent setup is required. Open your AI coding chat (Antigravity, VS Code Copilot, Claude Code, or Cursor), tag **`@setup.md`** (or `#file:setup.md`), and send:

> *"Let's start building this project."*

The assistant will load the project context, ask which frontend, backend, and database stack you want to use from [REQUIREMENTS.md](./REQUIREMENTS.md), and guide you step-by-step without dumping complete solutions.

### 5. Build by Milestones
1. **Project Initialization:** Set up `backend/` and `frontend/` with your chosen frameworks.
2. **Database Schema:** Define `Users`, `Invoices`, and `Expenses` tables with foreign-key user ownership and create a database initialization script.
3. **Authentication & Password Hashing:** Implement `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, secure password hashing, and auth middleware.
4. **Protected Invoice & Expense APIs:** Implement user-scoped CRUD endpoints and input validation for invoices and expenses.
5. **Frontend Auth & Financial Dashboard:** Build login/register screens and authenticated invoice/expense management views.
6. **Documentation & Reflection:** Complete **Part 1 (Student Documentation)** and **Part 2 (Project Reflection)** in [SUBMISSION.md](./SUBMISSION.md). *(Part 2 must be written in your own words.)*

### 6. Run Pre-Submission Checks & Submit
1. Ask your coding assistant to **"check readiness"** or **"run pre-flight check"** to generate `SUBMISSION_CHECKLIST.md` with file-level verification.
2. Verify that `.env`, `node_modules/`, virtual environments, and local database files are not staged for commit.
3. Commit and push your work to your **public** GitHub repository:
   ```bash
   git add .
   git commit -m "Complete Invoice and Expense Management System"
   git push origin main
   ```
4. Submit your public GitHub repository URL on the YAXORA platform.
