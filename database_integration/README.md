# Database Integration Assets

This folder contains all database components, schemas, seed data, API routes, and test scripts copied from `provenance-guarded-redteam-main` to seamlessly integrate MongoDB database persistence into the UI and backend without breaking any existing functionality.

## Directory Overview

### 1. Data (`data/`)
- `data/audit.jsonl`: JSONL database file containing tamper-evident audit log records.

### 2. Schemas (`schemas/`)
- `schemas/user.schema.ts`: Mongoose schema and model for `User` authentication (`username`, `passwordHash`, `role`).
- `schemas/settings.schema.ts`: Mongoose schema and model for `AppSettings` (`logRetentionDays`).

### 3. Modules (`modules/`)
- `modules/auth/auth.service.ts`: Database service handling user registration and password authentication.
- `modules/auth/auth.module.ts`: NitroStack dependency injection module exporting `AuthService`.

### 4. API Routes (`api_routes/`)
- `api/auth/login/route.ts`: Next.js API route for authenticating dashboard users against MongoDB and writing auth audit logs.
- `api/auth/register/route.ts`: Next.js API route for registering new database users.
- `api/logs/route.ts`: Next.js API route for querying audit logs directly from MongoDB (with fallback).
- `api/settings/route.ts`: Next.js API route for retrieving and updating `logRetentionDays` in MongoDB.

### 5. UI Pages (`ui_pages/`)
- `ui_pages/logs-dashboard.page.tsx`: React/Next.js dashboard UI component for viewing audit logs, managing log retention settings, and user authentication.

### 6. Database Scripts (`db_scripts/`)
- `test-db.ts` & `test-db-2.ts`: Scripts testing Mongoose MongoDB connection.
- `test-cli-db.ts`: Script testing CLI interaction with MongoDB.
- `create-admin.ts`: Seeding script to create an initial admin user in MongoDB.
- `generate-mock-logs.ts`: Script to generate mock audit log entries for testing log views.
- `check-settings.ts`: Utility script to inspect `AppSettingsModel` values in MongoDB.
