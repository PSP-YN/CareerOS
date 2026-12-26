# Cybersecurity and Privacy Audit — CareerOS

Scope: targeted source/config/schema/tests/docs review; not a penetration test.

## Positive controls
- Supabase service-role key is server-only; browser receives anon/publishable key.
- Workspace RLS uses auth.uid() = user_id.
- Admin question API independently verifies Supabase user and app_metadata admin role.
- Quota and question tables revoke direct browser-role access; quota RPCs are service-role only with pinned search_path.
- Billing is disabled and payment routes are absent.
- AI requests are authenticated, task/context bounded, timeout-controlled and output-shape checked.
- Hosted AI requires explicit acknowledgement and a two-per-day user quota.
- BYOK keys are kept in sessionStorage, not account DB.
- Vercel headers include HSTS, CSP, frame denial, nosniff and restrictive Permissions-Policy.

## Findings
| ID | Severity | Finding | Remediation |
|---|---|---|---|
| COS-SEC-01 | High | Shared browser workspace is merged into whichever account next signs in. | Account-bind local cache, explicit guest-import prompt and per-user cache. |
| COS-SEC-02 | High | Concurrent devices overwrite full JSON workspace without optimistic concurrency. | Versioned row/ETag, CAS or normalized records. |
| COS-SEC-03 | Medium/High | LocalStorage career/resume/interview data is not encrypted at app level. | Shared-device warning; optional lock/encryption; clear on account switch. |
| COS-SEC-04 | Medium | Free AI sanitizer cannot detect all PII/confidential text in arbitrary prose. | Explicit user review/consent; minimize prompts; never claim anonymization. |
| COS-SEC-05 | Medium | Age gate is a user-provided boolean. | Call it age confirmation; add age assurance only if legally/product required. |
| COS-SEC-06 | Medium | Hosted model identifier is regex-validated but not restricted to approved set. | Allowlist hosted IDs and cap spend. |
| COS-SEC-07 | High pre-launch | Privacy/Terms pages are drafts and omit operator identity/contact/jurisdiction. | Complete legal notices and processor/retention details before broad launch. |
| COS-SEC-08 | Low/Medium | Public question API maps DB errors to HTTP 200 empty list. | Return distinct degraded/error status and monitor source. |

Threat assets: resume/contact, career goals, education/skills, interview answers, applications, OAuth session, AI prompts/BYOK keys, admin question bank and server credentials. No exploit or penetration test was run.