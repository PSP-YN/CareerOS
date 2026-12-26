# Feature Inventory — CareerOS

| Capability | Current evidence | Status / boundary |
|---|---|---|
| Career profile and role templates | app.html, app.js, career-content.js | Implemented; user-provided data |
| Skill baseline/gap analysis | Core JS logic and role templates | Implemented heuristic; self-reported |
| Learning roadmap | App and state model | Editable checklist; not independently validated |
| Resume builder/export | App UI and client JS | Implemented prototype; user verifies content |
| Interview question bank | Local content plus Supabase active questions | Implemented; practice content not employer-verified |
| Structured 14-question interview | interview-engine.js and full-scale-questions.js | Implemented in source; live workflow not run |
| Decision Studio | decision-studio.js and cloud state merge | Weighted comparison; user weights, not objective recommendation |
| Job/application tracker | Workspace JSON | User-entered tracking; no job feed |
| Google OAuth | Supabase Auth in auth.js | Implemented in source; real provider config not tested |
| Cross-device cloud sync | user_workspaces RLS and auth.js upsert | Implemented in source; conflict and account-switch isolation untested |
| Account export/deletion | auth.js and delete-account API | Implemented; live deletion needs acceptance; local browser copy remains |
| Admin question CRUD | admin-questions API and Supabase question table | Implemented; role denial not run |
| Hosted AI coaching | coach.js and daily quota RPC | Two hosted Gemini requests per authenticated user/day; not live-tested |
| BYOK AI | AI settings and coach route | Key in sessionStorage, forwarded on request; user pays provider |
| Billing | billingEnabled false; payment routes absent | Disabled for free pilot; dormant subscription table protected by RLS |
| Ads | Optional config and client UI | No revenue evidence; confirm current deployment settings |

Readiness score is directional. Interview rubric is a practice heuristic; job description analysis uses user-supplied text. No validated hiring prediction or placement outcome is established.