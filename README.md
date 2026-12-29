# NeuroTwin AI

Read [PROJECT_AUDIT.md](PROJECT_AUDIT.md) for the 18 October 2026 implementation checklist, actual verification results and migration 004 activation steps. This update adds optional sleep patterns, history editing, persistent twin-processing snapshots and source provenance, voice history, cognitive-only insights and signal-specific guidance. Apply migration 004 before deploying this update to the existing cloud database.

Next.js 15, React 19, Tailwind 4, Supabase Auth/Postgres, and optional Groq AI explanations with a built-in statistical fallback.

The landing page keeps the animated head and clickable brain. The account workspace supports:

- Email/password sign-up, confirmation, sign-in, recovery, and logout.
- Consent-based daily sleep, movement, stress, and mood records.
- Five-trial reaction-time and three-round digit-recall tasks.
- CSV imports of daily wearable summaries.
- Optional microphone duration/recording-level extraction without storing or uploading raw audio.
- Adaptive per-user rolling baselines, robust deviation detection, multimodal fusion, sleep trends, and simple continuation estimates.
- Built-in statistical summaries calculated in the browser, without an API key or external data transfer.
- Optional Groq AI explanations generated on the server, with fresh provider-specific consent and persistent database rate limiting.
- Safe statistical fallback when the provider is unconfigured , rate limited or unavailable.
- Record export, atomic record deletion, and optional permanent account deletion.

## Run

```sh
npm ci
# Copy .env.example to .env.local and configure it.
npm run dev
npm test
npm run build
npm start
```

Without Supabase configuration the landing page works, while the workspace displays setup instructions. No sample health data is presented as real user data. API routes verify the authenticated identity and the database enforces per-user row access. Public project configuration is distinct from privileged keys, which stay on the server.

Read [DEPLOYMENT.md](DEPLOYMENT.md) to configure Supabase and deploy from GitHub to Vercel. GitHub Pages is no longer the application’s deployment target. The database migration and isolation suite are in `supabase/`. Unit tests are in `tests/core.test.mjs`; authenticated endpoint guards can be checked with `tests/http-check.mjs` against a running application.

## Research scope

This application supports non-diagnostic awareness. The baseline algorithm is statistical, not a clinically trained neurological predictor. AI text explains recorded patterns without asserting causation or diagnosis. Cognitive scores depend on device and practice. Direct wearable OAuth and clinical model training are outside this implementation; optional wearable data enters through validated CSV imports.

## Free insight setup

Statistical summaries work immediately without a provider key. For optional language-model explanations, set server-only `GROQ_API_KEY` and `GROQ_MODEL` (default `openai/gpt-oss-20b`) in Vercel, then redeploy. OpenAI API variables are no longer used. Groq account eligibility and free-tier limits apply. No database migration is required: existing `consent_version` records the new provider consent, and provenance is stored in explanation text. Users must explicitly review/save Groq consent; prior OpenAI consent is not reused. See [GROQ_SETUP.md](GROQ_SETUP.md).
# Latest feature-list audit

See [FEATURE_LIST_AUDIT.md](FEATURE_LIST_AUDIT.md) for all four core capabilities, nine pipeline stages, the 18-check acceptance guide, and migration 005 required for optional daily steps.
