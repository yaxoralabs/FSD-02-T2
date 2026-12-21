# Backend Workspace

Place your REST API, authentication middleware, and database schema/initialization scripts here.

Requirements covered here:
- `Users`, `Invoices`, and `Expenses` tables with `user_id` ownership
- Auth endpoints: `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`
- Protected user-scoped CRUD endpoints for invoices and expenses with secure password hashing
