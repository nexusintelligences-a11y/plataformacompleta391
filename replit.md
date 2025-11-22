# ExecutiveAI Pro - Replit Configuration

## Quick Start (Fresh Import Setup)

**Last Import Setup:** November 22, 2025 - ✅ Successfully Configured (Latest)

After importing this project into Replit, the following setup was completed:

1. **Dependencies:** ✅ Installed with legacy-peer-deps flag
2. **Database:** ✅ PostgreSQL database available (helium/heliumdb)
3. **Database Schema:** ✅ Initialized using `npm run db:push` (Drizzle ORM)
4. **Required Environment Variables:** ✅ All configured
   - DATABASE_URL: ✅ Auto-configured by Replit
   - SESSION_SECRET: ✅ Auto-configured by Replit  
   - JWT_SECRET: ✅ Generated and configured
5. **Workflow:** ✅ Configured to run `npm run dev` on port 5000 (webview)
6. **Deployment:** ✅ Configured for VM deployment with `npm run build` and `npm start`
7. **Application:** ✅ Running successfully on port 5000
8. **Database Seed:** ✅ 7 default labels created automatically
9. **Git Configuration:** ✅ .gitignore file created for Node.js project

**Environment Variables (Required) - All Configured:**
- `DATABASE_URL` - ✅ Auto-configured by Replit (postgresql://postgres:password@helium/heliumdb?sslmode=disable)
- `SESSION_SECRET` - ✅ Auto-configured by Replit
- `JWT_SECRET` - ✅ Generated during import setup (8IWFG39JKtIFMcCmlBxs5sMf/bpjLX6X52+9FI2Yyag=)

**Optional Secrets (for enhanced functionality):**
- `REACT_APP_SUPABASE_URL` - Supabase project URL (can also configure via UI at `/configuracoes`)
- `REACT_APP_SUPABASE_ANON_KEY` - Supabase anonymous key (can also configure via UI)
- `REDIS_URL` - Upstash Redis connection (for cache optimization)
- `REDIS_TOKEN` - Upstash Redis token
- `RESEND_API_KEY` - For email delivery
- `SENTRY_DSN` - For error monitoring
- Evolution API credentials - For WhatsApp integration

**CPF Compliance Consultant Secrets (REQUIRED for CPF functionality):**
- ✅ `SUPABASE_MASTER_URL` - Supabase Master database URL for compliance cache
- ✅ `SUPABASE_MASTER_SERVICE_ROLE_KEY` - Supabase Master service role key
- ✅ `CHAVE_TOKEN` - BigDataCorp API key for CPF queries
- ✅ `TOKEN_ID` - BigDataCorp token ID
- ✅ `ENCRYPTION_KEY` - AES-256 encryption key for CPF data (LGPD compliance)

**First Time Login:**
- Email: admin@example.com
- Password: Check server startup logs for auto-generated password, OR set `CLIENT_LOGIN_PASSWORD_HASH` secret
- Alternative: Use the credentials documented elsewhere (daviemericko@gmail.com / 123456) if pre-configured

**Note:** The application runs without optional services but with limited functionality. Configure Supabase for forms sync, Redis for performance, etc. via the Settings page at `/configuracoes` or by adding the respective secrets.

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. Its core purpose is to provide businesses with an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, a Notion-style workspace with rich editing and database functionalities, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), and PWA support with push notifications. The platform is built with a multi-tenant architecture to serve multiple organizations securely and efficiently.

## User Preferences
No specific user preferences were provided in the original `replit.md` file.

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend.

**Frontend:**
-   **Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive user interface.
-   **State Management & Routing:** React Query (TanStack) for data fetching and caching, React Router DOM for main routing, Wouter for sub-application routing.
-   **UI/UX:** The design emphasizes a professional appearance suitable for an executive platform, featuring a login page with biometric support and a clean layout. The application supports PWA installation and push notifications.
-   **Platform Detection:** Automatically detects mobile vs desktop and renders the appropriate UI (DesktopApp vs MobileApp) via `PlatformRouter`.

**Routing Architecture (IMPORTANT):**
The application uses a dual-router system:
1. **Main Router (React Router DOM):** Handles primary routes at `/` level
   - Located in: `src/platforms/desktop/DesktopApp.tsx` and `src/platforms/mobile/MobileApp.tsx`
   - Route: `/formulario/*` renders `FormularioPage` component
   
2. **Sub-Router (Wouter):** Handles routes within the Formulários Platform
   - Located in: `src/features/formularios-platform/App.tsx`
   - Base path: `/formulario` (configured in Router component)
   - Admin routes: `/formulario/admin/formularios`, `/formulario/admin/editar/:id`, etc.
   - Public routes: `/formulario/:companySlug/form/:id`, `/formulario/f/:token`

**Critical Routes:**
- ✅ Formulários Page: `/formulario/admin/formularios` (NOT `/formularios`)
- ✅ Dashboard: `/dashboard`
- ✅ Workspace: `/workspace`
- ✅ Clientes: `/clientes` or `/clients`
- ✅ WhatsApp: `/whatsapp`
- ✅ CPF Consultant: `/consultar-cpf` (Nova Consulta + Histórico tabs)
- ✅ CPF History: `/historico-consultas` (dedicated history page)

**Backend:**
-   **Framework:** Express.js with TypeScript.
-   **Database:** PostgreSQL, managed with Drizzle ORM for schema definition and interaction.
-   **Authentication:** JWT and session-based authentication for secure user access.
-   **Architecture:** Multi-tenant design allowing for isolated data and configurations for different organizations.
-   **Server Configuration:** Runs on port 5000, configured for Replit with `allowedHosts: ['all']` for the Vite development server to enable HMR.
-   **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.

**Forms/Formulários System:**
The platform has TWO route files for forms, but ONLY ONE is used:
- ✅ **ACTIVE:** `server/routes/formularios-complete.ts` - Registered via `registerFormulariosCompleteRoutes(app)`
  - Handles ALL `/api/forms`, `/api/submissions`, `/api/formularios` endpoints
  - Integrates with Supabase for forms and submissions
  - Uses `getSupabaseClient()` helper that loads credentials from `supabase_config` table
  
- ❌ **UNUSED:** `server/routes/forms.ts` - Exports `formsRoutes` but NEVER registered in `server/routes.ts`
  - This file is NOT used and should NOT be modified
  - All forms functionality goes through `formularios-complete.ts`

**Supabase Integration:**
- **Configuration Storage:** Credentials stored in PostgreSQL `supabase_config` table (encrypted)
- **Client Creation:** `getDynamicSupabaseClient()` creates Supabase client from stored credentials
- **Helper Function:** `getSupabaseClient()` in formularios-complete.ts manages client lifecycle
- **Tables Used:** 
  - `forms` - Form definitions
  - `form_submissions` - Form responses
  - `workspace_pages` - Workspace pages
  - `workspace_databases` - Workspace databases
  - `workspace_boards` - Kanban boards
- **Data Flow:** API checks Supabase first, falls back to local PostgreSQL if not configured
- **Configuration UI:** Available at `/configuracoes` (Settings page)

**Deployment & Development:**
-   **Replit Environment:** Node.js 20, utilizing Replit's built-in PostgreSQL.
-   **Workflow:** `npm run dev` for development, `npm run build` for production build, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM is used for schema synchronization (`npm run db:push`).

## External Dependencies
The project integrates with several third-party services and APIs, many of which are optional and configurable via the application's UI:

-   **Supabase Cliente:** Used for synchronizing and storing form data, workspace pages, and boards. Configured via Settings UI at `/configuracoes`.
-   **Supabase Master (CPF Compliance):** ✅ CONFIGURED - Separate Supabase instance for multi-tenant CPF compliance cache. Stores `datacorp_checks`, `tenants_registry`, `compliance_audit_log`, and `form_submissions_compliance_tracking`. Enables intelligent cache reuse across tenants to minimize BigDataCorp API costs.
-   **BigDataCorp API:** ✅ CONFIGURED - Brazilian CPF compliance and judicial process queries. Integrated with intelligent cache system to prevent duplicate charges.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks for financial data.
-   **Redis:** Recommended for caching, with Upstash as a suggested provider.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.
-   **JWT_SECRET:** Essential for authentication, configured as a Replit Secret.
-   **SESSION_SECRET & DATABASE_URL:** Auto-configured by Replit.

## Important Notes for Exports/Imports

### DO NOT Modify These Files (They Are Not Used):
- `server/routes/forms.ts` - Unused route file, all forms logic is in `formularios-complete.ts`

### Critical Files That Must Work Together:
1. **Frontend Routes:**
   - `src/platforms/desktop/DesktopApp.tsx` - Main router with `/formulario/*` route
   - `src/features/formularios-platform/App.tsx` - Sub-router with base `/formulario`
   - These MUST stay in sync or forms page will break

2. **Backend Routes:**
   - `server/routes/formularios-complete.ts` - ALL forms endpoints
   - `server/routes.ts` - Registers routes via `registerFormulariosCompleteRoutes(app)`

3. **Supabase Integration:**
   - `server/formularios/utils/supabaseClient.ts` - Client creation
   - `server/lib/credentialsManager.ts` - Credential management
   - `shared/db-schema.ts` - Database schema with `supabaseConfig` table

### Testing After Export:
1. Login at `/login` (default: daviemericko@gmail.com / 123456)
2. Navigate to `/formulario/admin/formularios` to see forms list
3. Verify forms are loading from Supabase (check console logs)
4. Test creating/editing forms
5. Check that Settings page (`/configuracoes`) shows Supabase as configured

### Common Issues After Export:
- **Forms page 404:** Check that route is `/formulario/admin/formularios` not `/formularios`
- **No forms showing:** Verify Supabase credentials in Settings or database `supabase_config` table
- **API errors:** Check that `formularios-complete.ts` is registered in `server/routes.ts`

## Recent Changes

### Migration from "plataforma" Folder (2025-11-21) ✅
**Status:** Successfully completed with 100% feature parity

**Background:**
- The project had a "plataforma" folder containing a more advanced version of the platform
- Goal: Migrate all features from "plataforma" to main platform while preserving the working login system
- Outcome: Migration completed successfully with 100% feature parity validated

**Files Migrated:**
1. ✅ `src/features/formularios-platform/types/form.ts` - Added `button` and `buttonText` fields to DesignConfig
2. ✅ `src/components/HeaderNavigation.tsx` - Added "Consultar CPF" menu item with Shield icon
3. ✅ `src/components/ui/color-picker.tsx` - Upgraded to enhanced version (231 lines)
4. ✅ `src/features/whatsapp-platform/components/MessageBubble.tsx` - Upgraded to enhanced version (201 lines)
5. ✅ `src/lib/colorExtractor.ts` - Upgraded to enhanced version (351 lines)

**Features Validated (Screenshots Confirmed):**
- ✅ Login/Authentication (daviemericko@gmail.com / 123456)
- ✅ Formulários Platform (complete forms management system)
- ✅ WhatsApp Platform (connected with Evolution API, 7 labels loaded)
- ✅ Workspace/Notion (editor with commands, sidebar with Pages/Database/Boards)
- ✅ Produto/Estoque (complete inventory management dashboard)
- ✅ Kanban (4-column pipeline: Contato Inicial, Formulário Incompleto, Aprovado, Reprovado)
- ✅ **Consultar CPF (NEW)** - Complete CPF consultation interface with Bigdatacorp integration, SHA-256 + AES-256 encryption

**Verification:**
- All migrated files verified as 100% identical to plataforma versions using `diff` command
- All core features tested via screenshots and confirmed working
- Application running successfully on port 5000
- No breaking changes or regressions detected

**Next Steps:**
- The "plataforma" folder can now be safely deleted as all features are migrated
- All functionality is working in the main platform
- System is ready for production deployment

### Previous Changes (2025-11-16)
- Verified forms system is working correctly with Supabase integration
- Confirmed routing structure: `/formulario/*` → FormularioPage → FormulariosApp (Wouter)
- Documented that `server/routes/forms.ts` is NOT used and should not be modified
- All forms functionality confirmed working through `formularios-complete.ts`

## CPF Compliance Consultant System

**Status:** ✅ FULLY OPERATIONAL (Updated: November 21, 2025)

The CPF Compliance Consultant is a critical feature that enables Brazilian CPF validation and judicial process queries via BigDataCorp API with an intelligent multi-tenant cache system.

### System Architecture

**Dual Supabase Setup:**
1. **Supabase Cliente** - Forms platform and workspace data
2. **Supabase Master** - CPF compliance cache (global, multi-tenant)

**Key Features:**
- ✅ Multi-tenant isolation with `tenants_registry`
- ✅ Intelligent cache reuse to minimize API costs
- ✅ LGPD-compliant encryption (SHA-256 hash + AES-256 encryption)
- ✅ 60-day cache validity per CPF
- ✅ Automatic cost tracking and savings calculation
- ✅ Real-time history display from Supabase Master

### Cache Intelligence

**First Query (Cache MISS):**
1. User submits CPF → System checks Supabase Master cache
2. CPF not found → Queries BigDataCorp API (R$ 0.05-0.07)
3. Saves result to Supabase Master with 60-day expiry
4. Returns data to user

**Subsequent Queries (Cache HIT):**
1. User submits SAME CPF → System checks Supabase Master cache
2. CPF found and not expired → Returns cached data
3. **NO BigDataCorp API call** → Cost: R$ 0.00
4. Displays "Cache HIT" with savings indicator

**Example Savings:**
- Query same CPF 100 times:
  - ❌ Without cache: 100 × R$ 0.05 = **R$ 5.00**
  - ✅ With cache: 1 × R$ 0.05 + 99 × R$ 0.00 = **R$ 0.05**
  - 💰 **Savings: R$ 4.95 (99% reduction)**

### Database Schema (Supabase Master)

**Tables:**
- `tenants_registry` - Multi-tenant isolation
- `datacorp_checks` - CPF query results with cache metadata
- `compliance_audit_log` - Audit trail for all compliance actions
- `form_submissions_compliance_tracking` - Links form submissions to CPF checks

**Key Fields (datacorp_checks):**
- `cpf_hash` - SHA-256 hash (for cache lookup)
- `cpf_encrypted` - AES-256 encrypted CPF
- `person_name` - Display name
- `person_cpf` - Formatted CPF (XXX.XXX.XXX-XX)
- `status` - approved | rejected | manual_review | error | pending
- `risk_score` - Numeric risk assessment
- `payload` - Full BigDataCorp API response
- `consulted_at` - Query timestamp
- `expires_at` - Cache expiration (consulted_at + 60 days)
- `source` - bigdatacorp | reused_from_cache | reused_from_cache_own_tenant
- `api_cost` - API cost for this query (0.00 for cache hits)
- `tenant_id` - Multi-tenant isolation

### Frontend Implementation

**Page:** `/consultar-cpf`
- **Tab 1: Nova Consulta** - Submit new CPF queries
- **Tab 2: Histórico** - View all historical queries from Supabase Master

**Features:**
- ✅ Pre-loads history on page mount for better UX
- ✅ Refreshes history after new consultation
- ✅ Displays person name, CPF, status, risk score, process count, and cost
- ✅ Shows cache savings with badges (R$ 0.00 for cache hits)
- ✅ Click to view full judicial process details

**Components:**
- `src/pages/consultar-cpf.tsx` - Main page with dual tabs
- `src/components/compliance/cpf-form.tsx` - CPF input form
- `src/components/compliance/history-table.tsx` - History table with search
- `src/components/compliance/process-details-modal.tsx` - Full details modal

### Backend Implementation

**Routes:** `server/routes/compliance.ts`
- `POST /api/compliance/check` - New CPF query (checks cache first)
- `GET /api/compliance/history` - Fetch all historical queries
- `GET /api/compliance/recent` - Fetch recent queries
- `GET /api/compliance/stats` - Get statistics and savings
- `POST /api/compliance/reprocess/:id` - Reprocess a specific check

**Core Logic:** `server/lib/datacorpCompliance.ts`
- Cache lookup algorithm
- BigDataCorp API integration with retry logic
- Multi-tenant isolation
- LGPD-compliant encryption/decryption

**Supabase Master Client:** `server/lib/supabaseMaster.ts`
- Connection management for Supabase Master
- Environment variable validation
- Client singleton pattern

### Environment Variables

**Required Secrets (ALL CONFIGURED):**
```bash
SUPABASE_MASTER_URL=https://uniewwcpalbctkahdyxv.supabase.co
SUPABASE_MASTER_SERVICE_ROLE_KEY=eyJ***
CHAVE_TOKEN=4UBFPB***
TOKEN_ID=WPAG***
ENCRYPTION_KEY=39c7a***
```

### Current Status

**✅ Working Features:**
- 13+ historical records in Supabase Master
- Frontend displaying all data correctly
- Cache system preventing duplicate charges
- Multi-tenant isolation functional
- LGPD-compliant encryption active

**📊 Sample Data:**
1. Maria Santos (987.654.321-00) - Rejected - R$ 0.00
2. João Silva (123.456.789-09) - Rejected - R$ 0.00
3. Gabriel Emerick (145.155.666-79) - Approved - R$ 0.00
4. Clara Luisa Viana (129.097.246-03) - Approved - R$ 0.05

**🔗 Documentation:**
- Full setup guide: `GUIA_CONFIGURACAO_CPF_DATACORP.md`
- Schema SQL: `supabase-master-compliance-schema.sql`
