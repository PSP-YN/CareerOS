# Database and Data Architecture — CareerOS

## Tables observed
- user_workspaces: one JSONB payload per user, updated_at and user_id FK to auth.users with ON DELETE CASCADE.
- ai_usage_daily: per-user UTC date and request_count with unique user/date key; FK cascade.
- subscriptions: legacy dormant payment metadata table with user_id cascade; browser roles have no direct access.
- interview_questions: shared curated question bank, service-role access only through API; created_by set NULL on user deletion.

## Security controls observed
- RLS enabled on all tables.
- user_workspaces client privileges limited to SELECT/INSERT/UPDATE; policies require auth.uid() = user_id.
- ai_usage_daily and interview_questions are revoked from anon/authenticated.
- Service-role-only reserve/release quota RPCs use SECURITY DEFINER and pinned search_path.
- User deletion cascades workspace and AI usage; subscriptions dormant; admin question rows may remain with created_by NULL.

## Data architecture limitations
- Workspace JSONB makes schema evolution and concurrent updates difficult.
- No optimistic concurrency/revision column observed; updated_at is client-supplied.
- Cloud row is account-scoped, but localStorage workspace is not linked to one account, enabling cross-account merge leakage.
- No explicit workspace payload-size limit was found in the inspected schema.

No database was queried or modified in this audit.