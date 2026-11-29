# Security baseline

- Never commit API secrets, signing passwords, private keys, service-role keys, or production database passwords.
- Keep the DL PLANNER signing key separate from DL Notes.
- Keep Supabase projects and credentials separate.
- Enable RLS for every user-owned table and test cross-user access denial.
- Use private Storage buckets and ownership-aware policies.
- Treat client-side feature flags and entitlement checks as UX only; verify Premium access on a trusted backend.
- Minimize OAuth scopes and explain data use to users.
- Provide export and account deletion workflows.
- Encrypt sensitive local data where justified; do not invent custom cryptography.
- Log security events without logging note contents, tokens, passwords, or financial details.
- Review dependencies and Android exported components before release.
