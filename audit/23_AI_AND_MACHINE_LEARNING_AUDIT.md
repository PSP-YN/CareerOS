# AI and Model Audit — CareerOS

## AI scope
The product uses a deterministic career state/readiness model and an optional server-side generative coaching endpoint for three tasks: interview feedback, career review and roadmap review. It is not a proprietary foundation model or a validated hiring predictor.

## Hosted AI controls observed
- Supabase access token is validated against the Auth user endpoint.
- Task types are allowlisted and request context is bounded.
- Hosted Gemini requires explicit consent and a separate acknowledgement explaining free-tier data handling.
- Hosted quota is two requests per authenticated user/day with server-side reservation and release RPCs.
- Provider endpoints are fixed by provider map; server-managed credentials remain server-side.
- Prompt directs the model to treat candidate content as untrusted data, avoid invented credentials/outcomes and return structured JSON.
- BYOK keys are stored in browser sessionStorage and forwarded through CareerOS API for the selected request.

## Quality and safety limitations
- No independent career-advice benchmark or interview-feedback rubric study was identified.
- Free-form model output can still be inaccurate, generic or biased.
- Field-name and regex redaction does not guarantee anonymization of free text. A user may include names, employer-confidential material, personal history or proprietary project details in narrative fields.
- Age confirmation is self-attestation, not age verification.
- Readiness score, interview scores and AI feedback are not validated predictors of hiring success.
- No live Gemini or BYOK call was made in this audit.
- Current source includes editable provider model names; hosted Gemini models should be allowlisted to manage compatibility and cost.

## Current provider-model maintenance note
The source lists Gemini 3.8 Flash, GPT-6 Luna, Claude Sonnet 5.5, Groq and Mistral model defaults. The provider catalog is time-sensitive. In particular, Anthropic documents Sonnet 5.5 as an active legacy model and recommends migration to Sonnet 5.6. Maintain a server-side provider/model registry with availability checks rather than relying on stale static strings.

## Required evaluation
- Human-reviewed gold dataset covering interview feedback, career review and roadmap review.
- Score factual grounding, useful specificity, unsupported claims, bias, tone, actionability and consistency.
- Compare advice across role/seniority, language and candidate backgrounds.
- Measure whether users accept/use suggested actions and whether the result is more useful than deterministic feedback.
- Red-team prompt injection in resumes/job descriptions and attempts to make the coach invent experience or credentials.
- Test all providers, model retirement/overload, malformed output and quota refund.
- Never claim model quality or placement prediction without a validated study.