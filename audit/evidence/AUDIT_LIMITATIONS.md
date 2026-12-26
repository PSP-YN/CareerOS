# Audit Limitations — CareerOS

1. Remote GitHub APIs cannot inspect local dirty/untracked files, ignored files or unpushed/local-only branches.
2. No Node tests, static verification, build, CI or deployment was executed.
3. No live Supabase project, OAuth login, RLS, cloud sync or account deletion was tested.
4. No live Gemini, OpenAI, Anthropic, OpenRouter, Groq or Mistral request was made.
5. No two-account same-browser leakage reproduction was run; the risk is based on inspected sync source flow.
6. No concurrent-device conflict test was run.
7. No production model/API compatibility test was performed.
8. No penetration test, legal/privacy review, DPDP assessment or age-assurance review was conducted.
9. No accessibility screen-reader, keyboard, contrast, mobile or PWA audit was run.
10. No candidate cohort, college partnership, paid user, placement outcome, revenue or retention was verified.
11. Only selected files from a 94-path tree were inspected.
12. Audit documentation only; no app source, database, deployment, provider key, or Actions configuration was changed.