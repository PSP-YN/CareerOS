# API and Integration Audit — CareerOS

## Routes inspected
- GET /api/config: public Supabase URL/anon key, billingEnabled=false, optional ad config and Vercel commit SHA; no service secret returned.
- GET /api/questions: public active question list via server-only service role, bounded to 300; returns an empty list on missing config or upstream error.
- POST /api/admin-questions: service-role question CRUD after Supabase token validation and app_metadata.role=admin.
- POST /api/coach: validates bearer token against Supabase; checks task/context size; requires age self-attestation; hosted Gemini requires explicit data-processing acknowledgement; BYOK supported; fixed provider endpoints and 20-second timeout; server-side quota.
- POST /api/delete-account: validates Supabase user token, requires recent iat within 15 minutes and exact confirmation phrase, then deletes Auth user via server-only service key.

## Integration risks
- Google OAuth and real Supabase configuration not live-tested.
- Free hosted AI redaction is selective, not complete anonymization; user must review context.
- Provider/model availability and quotas can change; editable model name is not fully allowlisted for hosted mode.
- Public questions route returns 200 with empty list on upstream failure, hiding backend outage.
- BYOK forwards prompt/context and the key to the selected provider; user responsible for provider cost and terms.

No live API route or provider integration was executed.