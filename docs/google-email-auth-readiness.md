# Arc Africa authentication readiness

- Existing email/password signup and login are retained.
- Public auth modal now has a Google OAuth handler using Supabase signInWithOAuth.
- Google OAuth is guarded by ARC_CONFIG.googleOAuthConfigured, which remains false until provider credentials and redirect settings are configured in the Arc Africa Supabase project.
- Google registration requires the same Terms of Use and Privacy Policy consent as email signup. Consent metadata is applied to the authenticated user after the OAuth callback and recorded through the existing legal_acceptances workflow.
- Private admin login now offers Google as an additional sign-in method. The existing database gate remains unchanged: only a profile with role admin and the designated admin email is allowed into the control room. OAuth does not grant admin access.
- Arc Africa's Supabase project URL in config.js resolves to project ref fgtkttnhhhvgonrwhakj.

## Provider setup still required

1. Obtain authorized project-admin access to the Supabase project fgtkttnhhhvgonrwhakj.
2. In Google Cloud Console, create a Web OAuth client and add the Supabase callback URI https://fgtkttnhhhvgonrwhakj.supabase.co/auth/v1/callback as an authorized redirect URI.
3. Configure the Google client ID and client secret in that Arc Africa Supabase project's Google provider settings.
4. Set the Supabase Site URL to the verified production Arc Africa origin and add the production origin plus exact local development origins to the Auth redirect allowlist.
5. Verify email/password signups, confirmation email delivery, password reset, Google login, legal consent recording, membership approval and admin denial for non-admin Google accounts.
6. Only then set googleOAuthConfigured: true in config.js.

No OAuth secrets belong in config.js, source control, or browser code.
