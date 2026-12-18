# CODEFLOW

Create. Customize. Connect.

Production: https://codeflow.mywebapp.website/

## Stack
- Cloudflare Workers
- Cloudflare D1: `codeflow-db` (binding `DB`)
- Cloudflare R2: `codeflow-assets` (binding `FILES`)
- GitHub: `shph-watko/CODEFLOW`

## Roles
- Guest: create QR codes without signing in, subject to server-side quota.
- Member: Google sign-in and personal QR library.
- Superadmin: exactly one allowlisted Google account with full administration access.

There are no delegated administrator roles.

## Runtime configuration
Set these Worker secrets/vars before enabling authentication:
- `GOOGLE_CLIENT_ID`: Google OAuth / Google Identity Services client ID.
- `SUPERADMIN_EMAIL`: the one Google account authorized as Superadmin.
- `SESSION_SECRET`: long random secret used to sign session cookies.
- `IP_HASH_SECRET`: long random secret used to pseudonymize guest IPs for quota enforcement.

Never commit secret values to GitHub.

## Database
Apply `schema.sql` to the D1 database before enabling API routes.
