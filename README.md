# TikTok → YouTube Bot

A Telegram-controlled bridge that watches TikTok accounts, downloads new videos via `yt-dlp`, and uploads them to YouTube — automatically or after manual review.

## Features

- **Many-to-many routing** — map any TikTok account to multiple YouTube channels and vice versa.
- **Two upload modes per pair:**
  - 📝 **Review** — a preview card is sent to your Telegram DM; upload only happens after you tap ✅.
  - ⚡ **Auto** — download → upload with no human step.
- **No third-party TikTok API** — polling is done entirely through `yt-dlp` (`extract_flat`).
- **Per-account cookies** — upload cookies from a logged-in browser session to bypass region locks or login walls. The guide is built into the bot.
- **Resumable YouTube uploads** — uses YouTube Data API v3 resumable upload sessions with automatic retry on 5xx errors and `#Shorts` auto-tagging.
- **Per-channel OAuth & quota isolation** — connect a separate `client_secrets.json` for each YouTube channel so each gets its own 10,000 units/day quota. A shared fallback client is also supported.
- **Idempotent SQLite queue** — backed by WAL mode, deduplicated on `(pair_id, tiktok_video_id)`.
- **Cascade deletes** — removing a TikTok account or YouTube channel automatically cleans up its pairs.
- **Inline admin panel** — paginated lists, per-item retry of failed pipeline steps, all from the bot.
- **Admin-only access** — middleware whitelist based on Telegram user IDs.

## Requirements

- Python **3.11+** (tested on 3.11 and 3.12)
- `ffmpeg` in `PATH` — required by `yt-dlp` for stream muxing (installed automatically in Docker)
- A Telegram Bot Token
- One or more Google OAuth clients (Desktop / installed-app type) with **YouTube Data API v3** enabled

## Project Structure

```
.
├── main.py                       # Entry point — bot + monitor + pipeline in one event loop
├── config.py                     # Settings loaded from .env via python-dotenv
├── keyboards.py                  # Inline keyboard builders
├── middlewares.py                # AdminOnly middleware
├── states.py                     # aiogram FSM state groups
├── handlers/
│   ├── common.py                 # /start, /menu, /cancel
│   ├── tiktok.py                 # TikTok account CRUD + cookies upload flow
│   ├── youtube.py                # YouTube channel CRUD + OAuth flow
│   ├── pairs.py                  # Pair CRUD (TikTok ↔ YouTube)
│   ├── review.py                 # Review card — ✅ approve / ✏️ edit / ❌ reject
│   └── info.py                   # /status, queue view, retry
├── services/
│   ├── storage.py                # JSON-based config storage
│   ├── db.py                     # SQLite queue (WAL)
│   ├── tiktok_monitor.py         # Polling loop
│   ├── downloader.py             # yt-dlp wrapper
│   ├── cookies.py                # Per-account cookie management
│   ├── youtube_auth.py           # OAuth flow + token refresh
│   ├── youtube_upload.py         # Resumable upload to YouTube Data API v3
│   ├── quota.py                  # Per-channel quota tracking
│   └── pipeline.py               # Upload queue orchestrator (DISCOVERED → DONE)
├── pydata/                       # Runtime data: JSON configs, state.sqlite, quota files
├── downloads/                    # Temporary .mp4 files
├── secrets/
│   ├── client_secrets.json       # (optional) shared fallback OAuth client
│   ├── client_secrets/<ch>.json  # Per-channel OAuth clients
│   ├── cookies/<acc>.txt         # Per-account TikTok cookies
│   └── tokens/<keyring_user>.json # Saved refresh tokens
├── pyproject.toml
├── Dockerfile
└── docker-compose.yml            # bot + Redis (FSM storage)
```

## Installation (local)

```bash
git clone https://github.com/<you>/tiktok-to-youtube-bot.git
cd tiktok-to-youtube-bot

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -e .

cp .env.example .env
# Edit .env: set TELEGRAM_BOT_TOKEN and ADMIN_USERS at minimum

python main.py
```

On first run the bot creates `pydata/`, `downloads/`, and `secrets/tokens/` automatically.

## Configuration (`.env`)

```env
# Required
TELEGRAM_BOT_TOKEN=123456789:ABC-DEF...
ADMIN_USERS=123456789              # comma-separated for multiple admins

# TikTok polling interval in seconds (default: 600)
CHECK_INTERVAL=600

# Optional: shared OAuth client for all channels
# Recommended to leave commented and use per-channel secrets instead
# YOUTUBE_CLIENT_SECRETS=secrets/client_secrets.json

# YouTube upload defaults
YT_PRIVACY=public
YT_CATEGORY_ID=22
YT_DEFAULT_LANGUAGE=en
YT_MADE_FOR_KIDS=false

# Optional: Redis for FSM (survives restarts)
# REDIS_URL=redis://localhost:6379/0
```

> Without Redis, FSM state is kept in memory and lost on restart. Docker Compose includes Redis by default.

## Getting Credentials

### Telegram Bot Token

Open [@BotFather](https://t.me/BotFather), run `/newbot`, follow the prompts. The resulting string (`123456789:ABC...`) goes into `TELEGRAM_BOT_TOKEN`.

### Your Telegram user ID (for `ADMIN_USERS`)

Message [@userinfobot](https://t.me/userinfobot) — it replies with your numeric ID. Separate multiple admin IDs with commas.

### `client_secrets.json` for a YouTube channel

Create a **separate** Google Cloud project per YouTube channel so each gets its own 10,000 unit/day quota (~6 uploads/day). Sharing one project across channels splits the quota.

1. Go to [Google Cloud Console](https://console.cloud.google.com/) → **New Project**.
1. **APIs & Services → Library** → search for **YouTube Data API v3** → **Enable**.
1. **APIs & Services → OAuth consent screen**:
- User Type: **External**
- Fill in App name and support email
- Under **Test users**, add the Google account linked to your YouTube channel — without this, Google forces `privacyStatus=private` on all uploads.
1. **APIs & Services → Credentials → Create credentials → OAuth client ID**:
- Application type: **Desktop app**
1. Click **Download JSON** on the newly created entry.
1. Send this file to the bot when connecting a channel.

This same guide is available inside the bot via the **ℹ️ How to get it** button on the channel connection step.

#### Shared client (optional)

If you have a single `client_secrets.json` and don’t need per-channel quota isolation, place it at `secrets/client_secrets.json` and set `YOUTUBE_CLIENT_SECRETS=secrets/client_secrets.json` in `.env`. A **🔁 Use shared** button will appear when connecting a new channel. All channels using this file share one quota pool.

## First Run

1. In Telegram, open your bot → `/start`.
1. **🎵 TikTok Accounts → ➕ Add** — send a `@username` or profile URL. The first monitor cycle only records the latest video ID as a baseline; it does not backfill history.
1. **📺 YouTube Channels → ➕ Connect** — send the channel name, then upload your `client_secrets.json` as a file (📎 → File). The bot will open a browser on the host for Google account authorization.
1. **🔗 Pairs → ➕ Create Pair** — pick a TikTok account, pick a YouTube channel, choose a mode (Review by default).
1. Done. After `CHECK_INTERVAL` seconds the monitor will pick up new posts.

## Bot Commands

|Command  |Description                      |
|---------|---------------------------------|
|`/start` |Open main menu                   |
|`/menu`  |Same as `/start`                 |
|`/status`|Queue summary + per-channel quota|
|`/cancel`|Exit current FSM flow            |

Everything else is driven by inline buttons.

## Cookies (for region locks / login walls)

If `yt-dlp` consistently returns an empty playlist or a captcha for a given TikTok account, attach browser cookies from a session where you’re logged into TikTok.

**🎵 TikTok → 🍪 Cookies → select account → 📤 Upload.** The in-bot guide covers Chrome, Edge, Brave, and Firefox. Cookies are stored per-account at `secrets/cookies/<id>.txt` and picked up automatically by the monitor and downloader.

## Docker

```bash
docker compose up -d --build
docker compose logs -f bot
```

Docker Compose starts **bot + Redis**. The `pydata/`, `downloads/`, and `secrets/` directories are bind-mounted from the host.

> **OAuth caveat:** The `flow.run_local_server()` OAuth flow opens a browser on the container host, which doesn’t work inside Docker. Workaround: complete the channel connection step locally (`python main.py` on the host), then mount the populated `secrets/` directory into the container — refresh tokens will continue working without re-authorization.

## Pipeline States

Videos move through the following states:

```
DISCOVERED → DOWNLOADING → AWAITING_REVIEW ──► (approved) ──► UPLOADING → DONE
                        └─► READY (auto mode) ──────────────────────────► DONE
                                                                       └─► FAILED
```

Failed videos can be retried from the bot via `/status`.

## Known Limitations & Gotchas

|Topic                    |Details                                                                                                                                                                                                                  |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**YouTube quota**        |10,000 units/day per GCP project. One upload costs 1,600 units (~6 uploads/day). With separate `client_secrets` per channel, quotas are independent. On `QuotaExceeded` the pipeline backs off and retries automatically.|
|**TikTok watermark**     |`yt-dlp` usually fetches the clean version, but not always. YouTube demotes Shorts that carry a third-party watermark in its recommendations.                                                                            |
|**Shorts auto-detection**|YouTube treats a video as a Short if it’s 9:16 aspect ratio, ≤3 minutes, and tagged `#Shorts`. The bot appends the hashtag automatically.                                                                                |
|**Telegram 50 MB limit** |The review card falls back from `send_document` to a text message for large files.                                                                                                                                       |
|**Region / captcha**     |Upload per-account cookies (see above).                                                                                                                                                                                  |
|**Copyright**            |This tool is intended for your own content that you’re reposting to your own channel. Uploading other creators’ TikTok videos to YouTube violates the Terms of Service of both platforms and can result in strikes.      |

## License

MIT.