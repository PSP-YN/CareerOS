# Gap Analysis — CareerOS

## P1 — Privacy and account isolation
- COS-P1-01: Local workspace can leak across accounts on a shared browser. Sign-out preserves local workspace. On the next sign-in, syncWorkspace merges the current browser workspace into the newly authenticated user's user_workspaces row and upserts it. There is no local workspace owner/account binding. A first user's resume/profile/applications can therefore be copied into a second account on the same browser. Clear or quarantine local state on account change; require explicit guest-import confirmation; bind local cache to account identity.
- COS-P1-02: Concurrent devices can overwrite the full JSONB payload without compare-and-swap versioning. Two active devices can lose updates. Add revision/ETag and conflict resolution or normalized records.
- COS-P1-03: Merge logic uses Math.max for skill levels and logical OR for roadmap completion. An intentional level reduction or milestone reset can be overwritten by a stale higher/completed value. Add per-field timestamps/version or let users choose an authoritative side.
- COS-P1-04: localStorage contains resume/contact details, profile, interview answers and applications. These are accessible to same-origin scripts and anyone with device/browser access. Add clear shared-device warning, optional lock/encryption and clear-on-account-switch.

## P1 — AI privacy and safety
- Hosted free-tier sanitizer redacts selected keys and common email/phone/URL/credential patterns, but cannot fully anonymize arbitrary prose. User evidence, project descriptions or interview answers may include names, employer-confidential information or sensitive details. Keep explicit user review/consent; never claim anonymization.
- Age confirmation is a user self-attestation checkbox, not verified age assurance. Describe it accurately.
- BYOK keys are in sessionStorage and forwarded to selected providers. Document device/session risk and provider data terms; clear on logout/account switch where feasible.
- Hosted Gemini model identifiers are regex-validated but not restricted to an approved list. Use model allowlist and cost controls.

## P1 — Product and legal trust
- Privacy and Terms pages explicitly identify themselves as launch drafts and omit final legal operator identity, business address, support/privacy contact and jurisdiction. Complete before broad public launch.
- Older docs/PRODUCT.md and docs/SCORING.md contradict current auth/cloud behavior; update and mark historical docs.
- Do not present AI or readiness/interview scores as hiring probability or professional assessment.

## P2 — Commercial validation
- Prove repeated weekly usage in a defined student/early-career cohort.
- Measure activation, skills assessment completion, interview practice retention, applications and user-reported outcomes.
- Validate willingness-to-pay from individuals; placement cells/bootcamps may later be B2B payers but require adoption evidence.
- Test current competitors directly; defensibility does not arise from question count or an AI API wrapper.