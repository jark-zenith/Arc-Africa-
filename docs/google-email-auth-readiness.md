# Arc Africa authentication readiness

- Existing email/password signup and login are retained.
- Public auth modal now has a Google OAuth handler using Supabase signInWithOAuth.
- Google OAuth is guarded by ARC_CONFIG.googleOAuthConfigured, which remains false until the correct Supabase project and provider redirect settings are verified.
- Google registration requires the same Terms of Use and Privacy Policy consent as email signup. Consent metadata is applied to the authenticated user after the OAuth callback and recorded through the existing legal_acceptances workflow.
- Private admin login now offers Google as an additional sign-in method. The existing database gate remains unchanged: only a profile with role admin and the designated admin email is allowed into the control room. OAuth does not grant admin access.

## Project identity must be confirmed

The repository's current `config.js` points to Supabase project ref `fgtkttnhhhvgonrwhakj`. This documents the URL presently in source; it is not independent confirmation that this is the intended Arc Africa production project. Confirm the correct project ref with the project owner before entering provider credentials, changing Auth settings, or enabling Google OAuth. Do not change the existing Supabase URL as part of this PR.

## Provider setup still required

1. Confirm the intended Arc Africa Supabase project and authorized project-admin access.
2. In Google Cloud Console, create a Web OAuth client and add that confirmed project's Supabase callback URI as an authorized redirect URI.
3. Configure the Google client ID and client secret in the confirmed Supabase project's Google provider settings.
4. Set the Supabase Site URL to the verified production Arc Africa origin and add the production origin plus exact local development origins to the Auth redirect allowlist.
5. Verify email/password signups, confirmation email delivery, password reset, Google login, legal consent recording, membership approval and admin denial for non-admin Google accounts.
6. Only then set `googleOAuthConfigured: true` in `config.js`.

No OAuth secrets belong in `config.js`, source control, or browser code.