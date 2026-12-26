# Accessibility and UX Audit — CareerOS

**Scope:** targeted source and release-document review; no browser/device audit was performed.

## UX strengths indicated by current product
- Career plan is divided into clear modules: profile, resume, skills, roadmap, interview practice, applications and decisions.
- Guest mode provides a low-friction start; Google sign-in is an explicit action for cloud sync.
- Readiness and interview indicators carry caveats that they are not hiring probabilities or validated assessments.
- App includes an onboarding flow and workspace export control.

## UX and trust risks
- The distinction between local guest data and synced account data is critical; the current cross-account local merge behavior can create an unexpected privacy leak.
- Readiness scores and interview scorecards may look authoritative despite being self-reported/heuristic. Explanations and caveats must remain adjacent to scores.
- AI consent needs to be specific to the selected provider and whether the request uses the hosted free tier or BYOK.
- The AI privacy acknowledgement is long and dynamically changes with provider/key selection; verify screen-reader announcement and clear consent wording.
- The account deletion flow deletes cloud data but not local browser data; this distinction should be explicit before confirmation and after completion.
- Privacy and Terms pages are draft, which reduces user trust for a live public service.

## Accessibility evidence
Vercel security headers disable camera, microphone and geolocation, use HSTS, CSP, frame denial and nosniff. These are security settings, not accessibility proof. No manual keyboard/screen-reader/contrast audit was run.

## Required UX acceptance
- Keyboard-only navigation and visible focus through all modules and dialogs.
- Screen-reader labels, heading hierarchy, live-region announcements, form error association and progress updates.
- Contrast, text resizing to 200%, reduced motion and touch target size.
- Mobile viewport testing and accessible interactive charts/scorecards.
- Plain-language distinction between user input, system heuristic, AI opinion and verified external evidence.
- Account switch: show which local data will be imported, never merge silently into another account.
- Test empty state, loading, offline, backend unavailable, quota exhausted and provider failure states.