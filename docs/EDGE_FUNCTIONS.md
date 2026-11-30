# Zenk — Supabase Edge Functions

OpenAI key only on Supabase Secrets — never in Vercel or the browser.

## Functions

| Name | Role |
|------|------|
| `process-meeting` | Audio → Whisper → GPT minutes/tasks → DB |
| `export-tasks` | CSV / Markdown export |

Set `ALLOWED_ORIGIN` in the production Supabase project to the exact frontend origins permitted to call both functions. The current ZANG production domains use this comma-separated value:

```text
https://zenk-zangui.vercel.app,https://zang.phoyenix.com,https://zenk-virid.vercel.app
```

When upgrading from a version that accepts one origin, deploy both functions with JWT verification enabled before updating the setting. Then send `OPTIONS` requests to both functions from each production origin and verify HTTP 200 with a matching `Access-Control-Allow-Origin` header. Check that an unrelated origin returns HTTP 403. Use the test project's own allowed origins in staging.

## Deploy

```bash
npx supabase login
npx supabase link --project-ref YOUR_REF
npx supabase secrets set OPENAI_API_KEY=<your_openai_api_key>
npx supabase functions deploy process-meeting
npx supabase functions deploy export-tasks
```
