# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev        # Start dev server on port 8080
npm run build      # Production build
npm run lint       # Run ESLint
npm run preview    # Preview production build
```

No test suite is configured for this project.

## Supabase Local Development

```bash
# Start local Supabase (Studio at http://localhost:54323)
supabase logout && supabase login
supabase db reset   # Re-apply all migrations
supabase start

# Add a new migration
supabase migration new <name>
# Edit the generated SQL file, then:
supabase db reset

# Deploy to remote
supabase link --project-ref $SUPABASE_PROJECT_REF
supabase db push
```

The local API runs at `http://127.0.0.1:54321`. The Supabase client in `src/integrations/supabase/client.ts` points to the remote production URL by default.

## Architecture

**Stack:** React 18 + TypeScript + Vite + Tailwind CSS + Supabase + TanStack Query

**Routing:** React Router v6, defined in `src/App.tsx`. Public routes include home, categories, product detail, and auth. Protected routes (profile, messages, create listing) require authentication checked via `useAuth()`.

**Data Layer:** All database access goes through the Supabase client (`src/integrations/supabase/client.ts`). Types are auto-generated in `src/integrations/supabase/types.ts`. Custom hooks in `src/hooks/` wrap Supabase queries with TanStack Query for caching (e.g., `usePublicProducts`, `useUserProducts`, `useSavedProducts`).

**Auth:** Managed via `useAuth()` hook in `src/hooks/`. Supports email/password and Google OAuth. Sessions persist in localStorage.

**Real-time Features:**
- Messages use Supabase Realtime Postgres change subscriptions (`src/pages/ConversationDetail.tsx`)
- User presence tracked globally via `src/contexts/PresenceProvider.tsx` using Supabase presence channels

**UI Components:** `src/components/ui/` contains shadcn UI components (Radix UI + Tailwind). Do not edit these directly — they follow the shadcn pattern and can be regenerated.

**Forms:** React Hook Form + Zod validation. Image uploads client-side resize to 400×400px max before uploading to Supabase Storage (max 5 images, 5MB each).

## Database Schema

Key tables: `profiles`, `products`, `product_images`, `conversations`, `messages`, `saved_products`. All have RLS enabled. Migrations live in `supabase/migrations/`. The consolidated baseline is `00000000_consolidated_migration.sql`.

Notable RPC functions: `get_user_saved_products()`, `toggle_saved_product()`.
