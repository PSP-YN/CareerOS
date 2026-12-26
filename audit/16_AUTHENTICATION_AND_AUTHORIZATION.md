# Authentication and Authorization — CareerOS

## Identity
Frontend uses Supabase JS Auth with Google OAuth, persistent session, auto-refresh and localStorage-backed session. Browser API helper exposes current access token for authenticated calls. Cloud workspace uses per-user RLS with auth.uid() = user_id.

## Admin
Admin button visibility checks session user app_metadata.role. Server-side admin question API independently verifies bearer token with Supabase and checks app_metadata.role=admin before service-role writes. Direct browser access to interview_questions is revoked.

## Account deletion
Frontend requires confirmation phrase and current access token. API validates token via Supabase /auth/v1/user, parses iat and requires issue time within 15 minutes, then calls Supabase admin delete with service role. Auth deletion cascades workspace, quota and dormant subscription rows. Local browser workspace deliberately remains and user must clear it separately.

## Findings
Cloud account separation is sound at the RLS row boundary, but local browser workspace is not tagged to an account. Signing out preserves it; signing in as a different user merges it into that user's cloud row. This is a cross-account privacy defect.

Age confirmation for AI is a user-provided boolean, not verified age assurance. Live OAuth, admin denial, account deletion and RLS tests remain unverified.

No authentication or database operation was performed in this audit.