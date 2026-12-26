# Privacy and Compliance — CareerOS

## Data categories
CareerOS may process target role, skills, self-assessment, project evidence, resume/contact/education, experience, interview answers, roadmap progress, job applications and notes. These can include personal and employment-related information.

## Data locations
- Guest workspace: browser localStorage.
- Auth session: Supabase browser storage.
- Signed-in workspace: Supabase user_workspaces JSONB row with per-user RLS.
- AI provider key: browser sessionStorage for BYOK.
- Hosted AI: selected context passes from API to Google Gemini after explicit user action/consent and server quota reservation.
- Other providers: BYOK key/context forwarded to the provider selected by the user.
- AI usage quota and interview question bank: Supabase tables with browser-role access restricted as documented.

## Important disclosures
The privacy notice says hosted Gemini uses Google's unpaid API tier and that Google may use prompts/responses to improve products and services and may involve human review under Google's terms. It also says CareerOS redacts common direct identifiers but this is not complete anonymization. Users are told not to submit personal, sensitive, confidential or proprietary information.

## Findings
- The privacy notice and terms remain clearly marked DRAFT. They lack the legal operator's identity, business address, privacy/support contact, jurisdiction and final processor/retention details.
- Local browser workspace persists on sign-out and is not account-bound. A later user signing in on the same browser can inherit/merge the prior user's local career data.
- Account deletion removes Supabase Auth and cascading cloud rows, but deliberately leaves the guest/local browser copy. The UI must clearly explain this and allow local workspace clear/export.
- LocalStorage is not application-level encryption; shared-device and XSS risks remain.
- Hosted AI sanitization is partial and user review is still required.
- BYOK provider terms, data use and costs are the user's responsibility; key is stored in sessionStorage, not account DB.
- No advertising default is claimed; if any ad/analytics is enabled, the notice and consent requirements must be updated.
- No legal or DPDP compliance certification is established.

## Required pre-launch work
Complete the privacy/terms notice with the legal operator, address, privacy contact, jurisdiction, data controller/processor map, retention, deletion, backup expiry, grievance and incident handling. Add explicit cross-account local-data isolation and a clear local deletion path. Review each AI provider's current data terms and obtain qualified legal review before processing real candidate/resume data.