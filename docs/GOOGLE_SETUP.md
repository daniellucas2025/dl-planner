# Google Play and Google Cloud setup

This guide is for the separate DL PLANNER Android application.

## Identity

Proposed Android application ID: `com.daniellucas.dlplanner`.

Confirm the identifier is available and freeze it before the first Play release. Do not reuse DL Notes OAuth Android clients or signing certificates.

## Play Console

1. In the existing developer account, create a separate app named DL PLANNER.
2. Select the default language, app type, and distribution model.
3. Complete store listing, content rating, Data safety, privacy policy, and testing requirements.
4. Configure Play App Signing for this app.
5. Upload a signed Android App Bundle after release signing is configured.

A second developer account is not normally required just to publish a second app under the same developer.

## Google Cloud / OAuth

1. Create a dedicated Google Cloud project named DL PLANNER.
2. Configure the OAuth consent screen / Google Auth Platform branding.
3. Configure only the APIs actually used.
4. Create an Android OAuth client for the exact application ID and development signing SHA-1.
5. Add the production app-signing SHA-1 after Play App Signing is configured.
6. If Supabase Google sign-in uses a web OAuth client, create a dedicated Web client and configure the exact authorized redirect URI shown by Supabase.
7. Keep client IDs distinct from DL Notes. Never put client secrets in the APK.

Do not request Google Drive scopes until the feature needs them. Use the narrowest available scopes and complete Google's verification process if required.
