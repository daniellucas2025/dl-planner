# Supabase setup

Create a separate Supabase project for DL PLANNER. Do not reuse the DL Notes project, keys, database, storage buckets, or Edge Functions.

## Initial setup

1. Create a project named `dl-planner-prod` (use a separate development project too, when practical).
2. Select a region based on user latency and data residency needs.
3. Save the database password in a password manager.
4. Apply migrations from `supabase/migrations` to a development project first.
5. Configure Auth providers and exact redirect URLs.
6. Create private Storage buckets and policies before uploading user files.
7. Configure Edge Functions for privileged operations.
8. Add the Supabase project URL and publishable key to local, untracked build configuration.

## Android configuration

Use the Supabase project URL and publishable key only. Do not commit production credentials or put a secret/service-role key in the APK.

Suggested local Gradle properties (do not commit real values):

```properties
DL_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
DL_SUPABASE_PUBLISHABLE_KEY=sb_publishable_REPLACE_ME
```

The Android app must not assume that a publishable key provides authorization. Enforce Row Level Security and validate all sensitive operations on the server.

## Authentication

Configure Google as an Auth provider in Supabase using the dedicated DL PLANNER Web OAuth client. Copy the exact callback URL displayed by Supabase into Google Cloud's authorized redirect URIs. Configure Android deep links only after choosing the final redirect scheme and host.

## Storage

Use private buckets by default. Generate short-lived signed URLs where needed and validate ownership in Storage policies.
