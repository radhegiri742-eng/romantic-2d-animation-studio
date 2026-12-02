# AI 2D Animation Studio (full-stack)

Browser app plus a small Node/Express backend. The backend keeps API keys server-side,
proxies AI providers, and converts recordings to MP4. Your original app is `public/index.html`
with every existing feature intact; the new features sit in the "AI Cloud" panel.

## What works with NO API keys (free)
| Feature | Notes |
|---|---|
| Story/lyrics analysis | Local keyword analysis (Hindi, Hinglish, English) |
| Aarav and Meera | Consistent drawn characters, colour-editable, SVG sheet |
| Backgrounds, expressions, camera, weather, transitions | Drawn live by code |
| Scene sequencing + MP3/WAV sync | Scenes are stretched to the audio length |
| 9:16, 1080x1920 preview, play/pause/restart/fullscreen | |
| Video export | WebM/MP4 recorded in the browser (real time) |
| **MP4 export** | Free: server converts to H.264 MP4 with bundled ffmpeg (`/api/convert`) |

## What needs API keys (off until configured)
| Feature | Env var | Provider (swappable in `server.js` ADAPTERS) |
|---|---|---|
| Better story analysis | `ANTHROPIC_API_KEY` | Anthropic Messages API |
| AI characters + AI backgrounds | `OPENAI_API_KEY` | OpenAI Images API (`gpt-image-1`, may require org verification) |
| Image-to-video clips | `RUNWAY_API_KEY` | Runway API (`gen4_turbo`) |

Paid endpoints also refuse to run unless `APP_ACCESS_TOKEN` is set, so strangers cannot spend your credits.
The UI asks for confirmation before every paid batch.

**Important honesty notes**
- The provider adapters follow each vendor's documented API but have NOT been run against live keys.
  Check model names, versions and prices in each vendor's docs; fix `server.js` if they changed.
- AI characters are one transparent image per character, reused in every scene (consistent, but
  they only bob/sway, they do not change expression).
- Animated clips are made from a rendered frame of each scene (image-to-video) and replace the drawn scene.
  Clips are about 5 s and loop to fill the scene.

## Architecture
```
Browser (public/index.html)
  Studio provider layer: analyzer / background / character / video
  canvas renderer -> MediaRecorder -> /api/convert -> MP4
        |  same-origin /api/*  (x-access-token header)
Express server (server.js): headers, rate limits, token auth, input validation
  ADAPTERS -> Anthropic | OpenAI Images | Runway     (keys only in env vars)
```
Endpoints: `GET /api/status`, `POST /api/analyze`, `POST /api/image`, `POST /api/video/start`,
`GET /api/video/status`, `GET /api/video/file` (proxied so the canvas is not tainted), `POST /api/convert`.

## Run locally
```
npm install
cp .env.example .env      # then fill in values; export them or use `node --env-file=.env server.js`
npm start                 # http://localhost:3000
```

## Deploy (Render, recommended)
1. Push this folder to a GitHub repo (`.env` is git-ignored).
2. Render dashboard > New > Blueprint (uses `render.yaml`) or New > Web Service: build `npm install`, start `npm start`.
3. Set environment variables from `.env.example`. Render can generate `APP_ACCESS_TOKEN`; copy it from the dashboard.
4. Open your URL, expand "AI Cloud", paste the token. Status shows what is ready.
Railway and Fly.io work the same way (any host that runs a long-lived Node process).

**Why not Netlify?** Netlify Functions time out after about 10-26 seconds, but image and video
generation take longer, and MP4 conversion needs a large upload plus ffmpeg. This backend therefore
targets a normal Node host. Using Netlify for the frontend only would require adding CORS to `server.js`.

## Security checklist
- Keys only in host env vars; never in the frontend or git.
- Keep `APP_ACCESS_TOKEN` secret; rotate it if leaked. Set spend limits in each provider dashboard.
- Rate limits are in-memory (per server instance); add a shared store if you scale out.
