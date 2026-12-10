  2. Backend (PocketBase) Implementation

  Understanding how you use PocketBase will determine how I implement the backend logic for the store check feature.

   * Custom Code: Are you extending PocketBase with custom backend code written in Go or JavaScript (using hooks), or are you
     relying entirely on the standard Admin UI for defining collections and access rules?
   * File Storage: For features that involve file uploads (like the photos in the store check modules), are you using
     PocketBase's built-in file storage, or have you integrated an external service like S3?

  3. Existing Project Structure

  To ensure the new feature integrates seamlessly, I need to understand the current project's conventions.

   * Project Information: What is the name of this third project and where is it located in the file system? This will allow
     me to analyze its existing structure.
   * Model Precedent: Are there any existing data models in the current Flutter or Angular apps that already incorporate the
     multi-tenancy field? Seeing one of these would be the perfect reference.
     
     
1.   This system uses a database-per-tenant multi-tenancy architecture. Here's how it works:

  How the API Determines Which Database to Use

  1. Authentication & Middleware (server/cmd/web/routes.go:13-27)
    - When a request comes in, the apiAuthMiddleware extracts the authenticated user's account_id field
    - This account_id is stored in the request context: e.Set("accountID", authRecord.GetString("account_id"))
  2. Handler Retrieval (e.g., server/cmd/web/handlers/api_retail_chain.go:15, 28, 64)
    - Each handler retrieves the accountID from context: accountID := e.Get("accountID").(string)
    - Calls database.Connect(accountID) to get a database connection
  3. Database Connection Manager (server/internal/database/manager.go:44-78)
    - Maintains a thread-safe map of database connections keyed by accountID
    - Implements connection pooling to reuse existing connections
    - Creates new connections on-demand when an accountID is first accessed
  4. Database Isolation (server/internal/database/manager.go:116-141)
    - Local/Volume Mode: Creates separate SQLite files per tenant at {db_path}/{accountID}/{accountID}-data.db
    - Production Mode: Uses Volumen attached to the instance
    - Each account has its own completely isolated database instance

2. Backend Implementation:
  We use pocketbase mostly for Authentication purposes and to manage the database connections.  After the request is authenticated, the account ID is extracted from the request context and used to connect to the appropriate database instance using GORM.  GORM Automigrations are triggered automatically when a new database connection is established.
    This system uses a dual-database architecture with PocketBase serving multiple roles:

  PocketBase's Roles

  1. Framework & Server
  - PocketBase is the main application framework (server/cmd/web/main.go:38-57)
  - Provides routing, middleware, and request handling infrastructure
  - Hosts the entire API

  2. Authentication System
  - Handles user authentication with built-in auth: apis.RequireAuth("users") (routes.go:58)
  - Manages JWT tokens and session management
  - Provides the authRecord that contains the user's account_id

  3. Master Database for Users & Accounts
  - PocketBase maintains its own database: pb_data/data.db
  - Stores two critical collections:
    - users collection: All users across all tenants
    - accounts collection: All account/tenant records

  Data Flow Architecture

  ┌─────────────────────────────────────────┐
  │     PocketBase Database (Master)        │
  │         pb_data/data.db                 │
  │  ┌─────────────┐    ┌─────────────┐    │
  │  │   users     │    │  accounts   │    │
  │  │ collection  │    │ collection  │    │
  │  └─────────────┘    └─────────────┘    │
  └──────────────┬──────────────────────────┘
                 │ Hooks trigger on
                 │ create/update
                 ▼
       ┌─────────────────────────┐
       │  Sync to Tenant DBs     │
       │  (hooks.go:13-37)       │
       └─────────────────────────┘
                 │
      ┌──────────┴──────────┐
      ▼                     ▼
  ┌─────────────┐     ┌─────────────┐
  │ Tenant DB 1 │     │ Tenant DB 2 │
  │ account1/   │     │ account2/   │
  │ ├─users     │     │ ├─users     │
  │ ├─accounts  │     │ ├─accounts  │
  │ ├─branches  │     │ ├─branches  │
  │ ├─routes    │     │ ├─routes    │
  │ └─visits    │     │ └─visits    │
  └─────────────┘     └─────────────┘

  Where Data is Stored

  PocketBase Database (Master):
  - Users (authoritative source)
  - Accounts (authoritative source)
  - Authentication credentials

  Tenant Databases (per accountID):
  - Synced copies of users/accounts (server/cmd/web/hooks/hooks.go:13-37)
  - Business data:
    - Retail chains
    - Branches
    - Routes
    - Visits
    - Campaigns
    - Devices
    - Notifications

  How Syncing Works

  1. Creating a User (server/cmd/web/handlers/api_promoters.go:100-139):
  1. Create record in PocketBase users collection
     → app.PB.Save(record)
  2. Hook fires: OnRecordAfterCreateSuccess
  3. database.CreateUser() copies to tenant DB

  2. Creating an Account (server/cmd/web/handlers/api_account.go:59-74):
  1. Create record in PocketBase accounts collection
     → app.PB.Save(accountRecord)
  2. Hook fires: OnRecordAfterCreateSuccess
  3. database.CreateAccount() creates tenant DB + account record

  3. Hook Implementation (server/cmd/web/hooks/hooks.go):
  - Listens for create/update events on users and accounts collections
  - Extracts account_id from the record
  - Connects to appropriate tenant database
  - Syncs the data to tenant-specific tables

  Why This Design?

  Benefits:
  1. Single source of truth for auth: All authentication goes through PocketBase
  2. Fast queries: Business data queries don't hit the master database
  3. Data isolation: Tenant databases are completely separate
  4. PocketBase features: Leverage built-in admin UI, real-time subscriptions

  Trade-offs:
  - Data duplication (users/accounts exist in both PocketBase and tenant DBs)
  - Complexity of keeping data in sync via hooks
  - Users/accounts must be queried from tenant DBs for business operations, not PocketBase directly

  Key Code References

  - PocketBase init: server/cmd/web/main.go:38-57
  - Hook registration: server/cmd/web/hooks/hooks.go:13-37
  - Sync functions: server/internal/database/multi.go:12-147
  - User creation in PocketBase: server/cmd/web/handlers/api_promoters.go:100-139
  - Account creation: server/cmd/web/handlers/api_account.go:59-108

3. ATMFresh is a fork of Telopromo, so the Project structure is similar.