# Technical Architecture — CareerOS

## Current architecture
Browser PWA → static HTML/JS state engine and localStorage workspace → optional Supabase Auth Google OAuth → user_workspaces JSONB row with per-user RLS. Serverless API routes expose public Supabase config, active interview questions, admin question CRUD, account deletion and AI coaching. AI endpoint validates user access token against Supabase, sanitizes selected context, reserves hosted daily quota through service-role-only RPC, calls fixed provider endpoints and returns bounded structured output.

## Positive design signals
- Supabase anon key is public by design; service-role key remains server-side.
- user_workspaces rows are scoped by auth.uid().
- Admin question operations verify user via Supabase and read app_metadata.role.
- ai_usage_daily is inaccessible to browser roles; quota reserve/release RPC is service-role only and atomic.
- Hosted AI quota is two per user/day; failed/invalid provider response attempts to release reservation.
- BYOK API keys are not persisted to Supabase; they remain in browser tab sessionStorage.
- Billing routes were removed and billingEnabled is false.

## Main risks
- Entire workspace is one JSONB blob, making concurrency and conflict resolution difficult.
- Local browser cache is not account-bound; sign-out retains previous workspace and a later account login merges it into the new account.
- No application-level encryption for localStorage workspace payload.
- Field/regex sanitizer cannot guarantee removal of all sensitive free text.
- Age check is a user-provided boolean.
- Legal pages are drafts; old product/scoring docs are inconsistent.

## Target design
1. Partition local workspace by Supabase user ID; guest data enters account cloud only after explicit confirmation.
2. Add revision/ETag and transactional compare-and-swap or split normalized user entities.
3. Define reset semantics for skill levels and milestones.
4. Add optional local lock/encryption and clear on account switch.
5. Preserve user review/consent for hosted AI; avoid anonymization claims.
6. Allowlist hosted model IDs and add provider-level cost limits.
7. Keep admin roles in app_metadata and server-side checks only.
8. Complete legal operator and data processing documentation.