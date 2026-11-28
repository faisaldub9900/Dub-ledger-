# DUB Digital System — Render deployment preparation

Developer / Creator: **Shakeel Faisal**

This repository contains a deployment blueprint, not a live deployment. No Render account, production database, DNS, or production secrets are configured by this commit.

## What the blueprint creates
- Docker-based Node.js 20 API service: `dub-digital-api`
- Managed PostgreSQL database: `dub-digital-postgres`
- API health check at `/health`
- Production host binding on `0.0.0.0`
- Database connection string injected by Render

## Before deploying
1. Sign in to Render and create a new Blueprint using this repository and the `backend-foundation` branch.
2. Review the proposed web service and PostgreSQL plan/pricing before approving creation.
3. Set `CORS_ORIGIN` to the exact HTTPS origin of the trusted frontend. Do not use a wildcard.
4. Generate a private 32-byte random MFA encryption key, base64-encode it, and set it as `MFA_ENCRYPTION_KEY`. Back it up securely; losing it can make encrypted MFA secrets unrecoverable.
5. Keep Owner bootstrap credentials private. Do not commit them to Git or place them in a public issue.
6. After the database is created, run the schema migration once using the private Render shell/one-off command: `npm run db:migrate`.
7. Bootstrap the single Owner once using the private shell and the required `OWNER_EMAIL`, `OWNER_NAME`, and strong `OWNER_PASSWORD` environment values. Remove temporary bootstrap values immediately afterward.
8. Verify `/health` and `/ready`, then enroll Owner MFA before using Owner or financial endpoints.

## Important safety limits
- Do not enter real financial records or connect real payment accounts yet.
- EasyPaisa, JazzCash, IQ Option, Neteller, Skrill and live FX providers are not integrated.
- This blueprint does not configure production backups, restore drills, monitoring, alerting, WAF, independent security review, or a frontend.
- Review Render's current pricing, region, database availability, and backup/retention options before creating paid resources.
- Keep production secrets only in Render's private environment settings; never commit them.
