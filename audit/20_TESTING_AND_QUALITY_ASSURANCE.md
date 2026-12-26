# Testing and Quality Assurance — CareerOS

## Test assets observed
- Seven Node test files are visible under test/: security audit, API, AI quota, provider routing, quota, core logic and workspace state.
- GitHub Actions has a verification workflow and a production-smoke workflow.
- QA_SECURITY_AUDIT_REPORT.md reports a release-specific check set and says the exact PR CI run is authoritative.

## Project-reported coverage
The QA report describes static verification, JavaScript syntax checks and Node tests for seven interview rounds, the 14-question mock, Decision Studio, question bank, payment-disabled state, workspace merge, sanitization and security regression. API tests cover Supabase token verification, input limits, AI provider handling, quota reservation/refund and account deletion. These are project-reported test assets and historical release documentation, not results reproduced in this audit.

## This audit session
- Node test suite: NOT RUN.
- Static verification: NOT RUN.
- Vercel build/deployment: NOT RUN.
- Supabase migration/RLS tests: NOT RUN.
- Google OAuth and cross-device sync: NOT RUN.
- Gemini and BYOK provider calls: NOT RUN.
- Account deletion: NOT RUN.
- Accessibility/mobile browser tests: NOT RUN.

## Required acceptance matrix
1. Google OAuth first sign-in, returning session, token refresh, sign-out, re-authentication and account switch.
2. Guest-to-account import and account A→sign-out→account B on the same browser. Verify no profile/resume/answers/apps cross-contaminate.
3. Two devices edit different fields concurrently; verify conflict resolution without lost update.
4. Skill decrease and milestone un-completion must survive sync without stale higher/true values overwriting them.
5. User RLS: cross-user SELECT/INSERT/UPDATE/DELETE denied.
6. Admin API: non-admin denied even when client toggles UI state; admin question CRUD validates every field.
7. Account deletion with recent session; verify Auth, workspace, quota, dormant subscription and admin question ownership behavior; separately verify local browser data is clearly handled.
8. AI hosted path: consent false, age confirmation false, missing token, invalid task, oversized payload, quota exhausted, provider 429/503, malformed model JSON, refund and exactly-once quota reservation.
9. BYOK: supported endpoint/model validation, invalid key, provider error, no key in logs/DB, tab/session cleanup and provider-specific request body.
10. Privacy sanitizer adversarial text including names, employer identifiers, project secrets, long unstructured identifiers and hidden sensitive details.
11. No external model request occurs without explicit request and consent.
12. Interview bank: all seven categories, 14 questions, saved scorecard/history and stale/role-specific state isolation.
13. Resume export, keyboard-only operation, screen reader, narrow-screen layout, zoom and contrast.
14. Public questions endpoint exposes only active public questions and returns a distinguishable degraded state when backend fails.

A green historical workflow or presence of test files is not a substitute for a fresh run on the exact release SHA.