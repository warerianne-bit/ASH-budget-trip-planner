# Deploy the coaching hub to Netlify

## Upload the built site

1. Run `npm run build` in the project root. The existing `.env.local` supplies the Supabase connection for this local build.
2. Sign in at https://app.netlify.com/drop and upload the **dist** folder from this project. Upload the built folder, not the source folder or `SecondsoutBoxingCoachHub` copy.
3. Open the new HTTPS site URL and sign in with an existing approved coach account.

The build includes the single-page-app fallback so refreshing a page works.
For updates, rebuild and upload the new `dist` folder to the same site's deploys page.

## Automatic deployments from Git

Import the repository into Netlify. Use the repository root as the base directory, `npm run build` as the build command, and `dist` as the publish directory. `netlify.toml` supplies these build settings and Node 24.

Add these environment variables in Netlify before the first build, using the matching values from your local `.env.local`:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_PUBLISHABLE_KEY`

Vite embeds these public client settings at build time; rebuild after changing them. Never use a Supabase service-role key or Google client secret in a `VITE_` variable. Keep `.env.local` out of Git.

## Set the deployed authentication URL

In Supabase, open **Authentication → URL Configuration**:

- Set **Site URL** to the final Netlify HTTPS URL.
- Add `https://YOUR-SITE.netlify.app/?reset-password=true` to **Redirect URLs** for this app's password recovery screen.
- Keep the localhost redirect if you still develop locally.

Test signing in, page refresh, saving an event, and password recovery on the deployed site.

## Feedback access

The deployed app still requires an approved coach account. Testers need both a Supabase Auth account and a matching `coaches` record; hosting does not grant access automatically. The build connects to the same Supabase project as your local app, so authorised testers see and edit that project's data. Use a separate Supabase project with sample records if you want an isolated feedback environment.

Google Calendar sync is unfinished backend work and is not enabled by this Netlify deployment. Netlify serves the frontend; Supabase continues to handle the database and authentication.

References: [Netlify SPA deployment](https://docs.netlify.com/build/configure-builds/javascript-spas/) and [Supabase redirect URLs](https://supabase.com/docs/guides/auth/redirect-urls).
