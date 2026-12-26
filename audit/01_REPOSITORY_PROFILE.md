# Repository Profile — CareerOS

Snapshot: 26 December 2026 (Asia/Kolkata). Repository PSP-YN/CareerOS is public, default branch main. Recursive tree observed: 94 paths, not truncated. Portfolio score: 63/100, relative commercial prioritisation. Audit status: PARTIAL.

CareerOS is an India-first career decision and readiness workspace connecting role/offer comparison, skill evidence, a learning roadmap, resume preparation, structured interview practice and job-application tracking.

Stack: static multi-page HTML/CSS/JavaScript frontend; Vercel serverless API routes; Supabase Auth (Google OAuth), Postgres JSONB workspace payload and per-user RLS; optional server-side Gemini and bring-your-own-key for Gemini, OpenAI, OpenRouter, Anthropic, Groq and Mistral; admin question bank via service-role API with app_metadata role check.

README describes a free early-access pilot with payments disabled. The product is not a recruiter or placement agency; readiness scores and interview rubrics are advisory, not validated hiring assessments.

Documentation drift: README/current source describe Google OAuth, per-user cloud sync and account deletion. Older docs/PRODUCT.md and docs/SCORING.md still say there is no authentication, database or cross-device sync. QA_SECURITY_AUDIT_REPORT.md is dated 2 November 2026 and refers to a prior release branch and 10-request quota; current source uses two hosted analyses per day. Treat those older docs as historical until refreshed.