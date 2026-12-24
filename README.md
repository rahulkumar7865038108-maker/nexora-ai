# NEXORA AUTOPILOT — starter

Separate Cloudflare Pages project for US-focused YouTube Shorts research and draft generation.

## Current starter capabilities
- Dashboard UI
- US YouTube most-popular chart lookup (not Shorts-only; topic filtering)
- Niche research hypotheses (not guaranteed RPM estimates)
- Gemini script draft generation
- Approval and publishing endpoints are LOCKED until auth/storage/OAuth are configured

## Deploy
1. Create a new GitHub repository named `nexora-autopilot`.
2. Upload these files to its root.
3. In Cloudflare Pages, create a NEW project connected to that repository.
4. Build output directory: `/` or `.` depending on the Pages UI; no build command is required for this static Pages Functions project.
5. Add environment variables as encrypted secrets: `YOUTUBE_API_KEY`, `GEMINI_API_KEY`, optional `GEMINI_MODEL`.
6. Never put keys in `index.html`, GitHub commits, or screenshots.

## Required before production
- Create a separate Supabase project and run `schema.sql`.
- Implement Supabase Auth verification in every protected endpoint.
- Add OAuth consent and refresh-token storage for the channel owner.
- Implement YouTube upload with `videos.insert`, privacy setting, quota handling, retries and idempotency.
- Persist approval and verify the exact approved draft before upload.
- Add scheduled execution only after explicit schedule approval.
- Add a provider-backed trend feed. YouTube `mostPopular` is not a Shorts-only feed.
- vidIQ is available as a connected ChatGPT research integration; this starter does not pretend that vidIQ has a public REST API key.
- Estimate RPM only from channel analytics or clearly labelled third-party estimates. Public trend data cannot reveal a channel's actual RPM.

## Routes
POST `/api/trends` `{ "topic": "AI technology" }`
POST `/api/niches` `{ "market": "US" }`
POST `/api/generate` `{ "topic": "..." }`
POST `/api/approve` — disabled pending Supabase auth/storage
POST `/api/publish` — deliberately disabled pending OAuth and approval verification
