# Cloud redeployment and recovery

This guide records how to recreate the hosted deployment for **CareerOS (Vercel project `careeros`)**. It contains no credentials or secret values.

## Source of truth
- Git repository: https://github.com/PSP-YN/CareerOS
- Keep this repository and its history; cloud cleanup does not require deleting GitHub code.
- Inspect the current README, lockfile, deployment manifests, and `.env.example` before redeploying.

## Redeploy
1. Recreate the provider project/service and connect this GitHub repository.
2. Select the repository's default branch. Use the build, start, and output settings declared by the repository's manifests; do not assume defaults.
3. Recreate required environment variables using documented variable names. Obtain secret values from an authorized password manager or backup; never guess or commit them.
4. Restore databases and apply migrations before enabling traffic. A fresh database is not a copy of the former production data.
5. Deploy to a preview/staging target, run tests and health checks, then promote to production and reattach domains/webhooks.

## Recovery checklist
- [ ] Clean checkout builds successfully.
- [ ] Required environment variable names and secrets are configured.
- [ ] Database migrations and seed steps complete.
- [ ] Health endpoint and critical user flows pass.
- [ ] TLS, CORS, OAuth redirect URLs, and webhook URLs are updated.
- [ ] Logs show no startup or runtime errors.

## Important
Removing the cloud service does not preserve production data, provider secrets, domains, or third-party configuration. Back up any required data and secrets separately before deleting the provider resource.
