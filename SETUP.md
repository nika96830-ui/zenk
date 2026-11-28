# Setup Zenk

Zenk is a Vite + React web app (also packaged for mobile with Capacitor) with a Supabase backend.

## 1. Choose the environment and verify the database

**Existing environments are not fresh installations.** Verify the project reference, migration history, current schema, RLS, grants, Storage policies and backup/recovery plan before applying SQL. Do not replay `supabase-schema.sql`, recreate existing tables/policies/functions, or run a database reset against an existing project. Use the SQL Editor only for reviewed SQL targeting the intended environment.

For a new, empty development database only, follow the repository's schema and migration order. Check the migration history before applying further migrations; an equivalent migration may already exist under a different timestamp. The legacy Stripe retirement migration preserves historical billing data and existing plan values; it does not delete legacy billing columns.

Ensure a **private** Storage bucket named `recordings` exists (the schema adds access policies, not the bucket itself). Verify existing bucket privacy and ownership policies before changing them.

Keep test and production databases separate. Before a production schema change, verify a usable backup, rehearse changes in an isolated compatible environment, and establish a rollback procedure.

## 2. Public app configuration

Copy `.env.example` to `.env` and fill:

```
VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=your_anon_key
```

Only public values go here. Never put OpenAI keys, Supabase service role/secret keys, or payment secrets in the client, a VITE_ variable, source control, or chat. Verify the URL and public key belong to the same intended environment.

## 3. Server secrets (Supabase)

Check whether the required secret already exists in the correct project's Edge Function Secrets dashboard before creating or replacing it. Do not display existing values. Set `OPENAI_API_KEY` only in server-side Supabase secrets.

If configuring via CLI, verify the target project first:

```sh
npx supabase login
npx supabase link --project-ref YOUR_PROJECT_REF
```

Use the project's Secrets dashboard to enter the key directly, or the CLI's documented secure input method. Avoid putting literal secrets in shell history.

## 4. Edge Functions

`supabase/config.toml` enables JWT verification for `process-meeting` and `export-tasks`. See `docs/EDGE_FUNCTIONS.md`.

Compare deployed functions with the tested candidate, preserve their previous source/configuration for rollback, and deploy to a compatible test environment first. Verify exact allowed frontend origins, JWT enforcement, ownership, upload and export flows. Only after acceptance, deploy the approved versions to the explicitly selected production project.

```sh
npx supabase functions deploy process-meeting --project-ref YOUR_PROJECT_REF
npx supabase functions deploy export-tasks --project-ref YOUR_PROJECT_REF
```

**Do not delete payment endpoints or secrets based solely on this file.** An endpoint named `create-checkout` is not necessarily Stripe; inspect its deployed implementation and dependencies first. Existing production billing and test-only Stripe integration are separate. Retire endpoints and disable provider webhooks only after confirming the provider, dependencies, outstanding subscription events, backup and rollback plan. Preserve billing history.

## 5. Run locally

Use Node.js 22 or a compatible newer version consistent with CI. Install the committed dependency lockfile:

```sh
npm ci
npm run dev
```

Before deployment, run the repository's CI checks, including TypeScript, build, Edge Function validation, regression tests and isolated database tests. Mocked audio and isolated tests do not replace real device and hosted end-to-end acceptance.

## 6. Deploy web (Vercel)

Framework preset: Vite (see `vercel.json`). Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` for the correct Vercel environment. Preview deployments must use the intended test backend before exercising write or billing scenarios. Keep payment sandbox flags and keys out of production.

Verify preview build, authentication, protected routes, exact CORS origins, recording/upload, transcription, tasks and export before promoting. Record the previous production deployment for rollback.

## 7. Mobile (Capacitor)

App id: `app.zenk.mobile`, app name: `Zenk` (see `capacitor.config.ts`). Capacitor CLI is already in devDependencies. Install platform packages compatible with the existing Capacitor 7 dependencies only if they are absent, and add native platforms only if not already present.

```sh
npm ci
npm run build
npx cap sync
```

For a new native platform, install the matching `@capacitor/android` or `@capacitor/ios` dependency and use `npx cap add android` or `npx cap add ios` before syncing. Android requires its native toolchain; iOS builds require macOS and Xcode. Test physical microphone permissions and recording on real devices before release.
