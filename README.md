# The Hive

The Hive is a digital wellness and productivity tracker that works across several devices. A Chrome extension reports the sites a user visits, an Android app reports the apps they use, and a central server sorts that activity into categories, scores it according to the user's role, and ranks users against each other.

An APK, a demo and the ideathon submission for the project are in this [Google Drive folder](https://drive.google.com/drive/folders/1mY4WEmK71DEOqHUZm5LLhNixnlYKYNPV?usp=sharing).

## Features

- Users register once and link any number of devices to the same account. Activity from all of them adds up to one set of daily totals.
- Sites and apps are categorized automatically as development, competitive programming, design, writing, education, communication, social media or entertainment.
- Each user picks a persona (computer science, design, business or general), which decides how much each category helps or hurts their daily score.
- A nightly job updates every active user's rating, tier and streak.
- The Android app shows the user's rating, today's score, a category breakdown, percentile rankings per category and a leaderboard of the top ten users.
- The Chrome extension's popup handles sign-up and login and shows the site currently being tracked.
- The server publishes live statistics over a WebSocket. No client in this repository uses it yet.

## Architecture

```
┌─────────────────────┐     ┌─────────────────────┐
│   Chrome extension  │     │     Android app     │
│   (Manifest V3)     │     │  (Kotlin, Compose)  │
└──────────┬──────────┘     └──────────┬──────────┘
           │        REST API + JWT     │
           └─────────────┬─────────────┘
                         ▼
           ┌───────────────────────────┐
           │      Central server       │
           │   Node.js, Express, ws    │
           └─────────────┬─────────────┘
                         ▼
           ┌───────────────────────────┐
           │   PostgreSQL + pgvector   │
           └───────────────────────────┘
```

The Chrome extension's service worker listens for tab switches, navigation, tab closes and window focus changes. When the active site changes it tells the server that the old site was closed and the new one is active. It sends only the hostname, never the full URL or page content, and ignores pages that are not HTTP or HTTPS. The server keeps the open session for each device in memory and adds its duration to the daily totals when it ends. Sessions shorter than one minute are discarded.

The Android app reads foreground times from Android's usage statistics. A WorkManager job sends the previous day's totals about once a day, starting at midnight, and a button on the dashboard sends the totals for today so far. The dashboard refreshes itself every 30 seconds.

### Categorization

The server first looks for an exact match among the sites and apps it already knows. If there is none, it computes a 384-dimensional embedding of the name with the `Xenova/bge-small-en-v1.5` model, which runs inside the Node.js process, and uses pgvector to find the closest known entry by cosine similarity. If nothing scores at least 0.5, it compares the name with a short description of each category. Names that still do not match are stored as uncategorized and added to a queue table. The list of known entries starts with 120 sites and apps and grows as new names are matched.

### Scoring and rating

The daily score is the sum over categories of `ln(1 + minutes)` multiplied by the weight for that category and persona. Social media and entertainment have negative weights for every persona. The weights are in `Central Server/src/config/categories.js`.

At midnight, server time, a scheduled job treats the previous day's score as a noisy observation of the user's skill and applies a Bayesian update to a mean and an uncertainty. The displayed rating is the mean minus twice the uncertainty. Tiers run from Bronze to Diamond and depend on the user's percentile among everyone who was active that day. The streak grows by one if the user spent at least 60 minutes in categories with a positive weight for their persona, and otherwise resets to zero. These constants are in `Central Server/src/config/scoring.js`.

## Tech stack

The server uses Node.js, Express 5, `ws`, `node-cron`, `pg`, `jsonwebtoken`, `bcrypt` and `@xenova/transformers`, with PostgreSQL and the pgvector extension for storage. The Android app is written in Kotlin with Jetpack Compose, WorkManager, OkHttp and Gson. It supports Android 7.0 (API 24) and later. The Chrome extension is plain JavaScript with no build step.

## Setup

You need Node.js 18 or later, PostgreSQL with the pgvector extension available, Google Chrome, and Android Studio with the Android 36 SDK if you want to build the app.

### Central server

```bash
git clone https://github.com/schizophrenicmaniac/The-Hive.git
cd "The-Hive/Central Server"
npm ci
```

Create an empty database and load the schema. The schema enables the `vector` and `uuid-ossp` extensions, so the database user needs permission to create them.

```bash
createdb -U postgres the_hive
psql -U postgres -d the_hive -f schema.sql
```

If you do not have pgvector installed, you can run a database that includes it in Docker instead:

```bash
docker run -d --name the-hive-db -e POSTGRES_PASSWORD=change-me -e POSTGRES_DB=the_hive -p 5432:5432 pgvector/pgvector:pg17
docker exec -i the-hive-db psql -U postgres -d the_hive < schema.sql
```

Create a `.env` file in `Central Server/` with the variables described below, then start the server:

```bash
npm run dev
```

The first start downloads the embedding model from Hugging Face and seeds the known sites and apps before the server begins listening. Once it is up, `GET /health` returns `{"status":"ok"}`.

### Chrome extension

1. Open `chrome://extensions/` and turn on Developer mode.
2. Click Load unpacked and select the `extensions/chrome` folder.
3. Open the popup, create an account and log in. Tracking starts after login.

The extension uses the deployed server by default. To use a local one, change `SERVER_URL` to `http://localhost:3000` in both `background.js` and `popup.js`. If your server runs elsewhere, add its address to `host_permissions` in `manifest.json` as well.

### Android app

Open the `Mobile Application` folder in Android Studio, let Gradle sync, and run the app on a device or emulator. After you log in, the app asks for usage access, which you grant in the system settings. It appears there as "Mobile Application".

The app also uses the deployed server by default. To change that, edit `BASE_URL` in `app/src/main/java/com/example/mobileapplication/network/UsageApiClient.kt`. From the Android emulator, a server on your own machine is reachable at `http://10.0.2.2:3000`.

The Gradle wrapper JAR is not in the repository, so `./gradlew` does not work in a fresh clone. To build from the command line, install Gradle 9.1.0 and generate the wrapper first:

```bash
cd "Mobile Application"
gradle wrapper
./gradlew assembleDebug
```

## Environment variables

The server reads these from `Central Server/.env`.

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | Port the server listens on | `3000` |
| `JWT_SECRET` | Key used to sign login tokens | A fixed value in the source |
| `DB_HOST` | PostgreSQL host | `localhost` |
| `DB_PORT` | PostgreSQL port | `5432` |
| `DB_NAME` | Database name | `the_hive` |
| `DB_USER` | Database user | A developer's username |
| `DB_PASSWORD` | Database password | Empty |
| `DB_SSL` | Set to `true` to connect over TLS, without certificate verification | Off |

Always set `JWT_SECRET`. The default is public, so anyone could forge tokens for a server that relies on it.

## Scripts

Run these from `Central Server/`.

| Command | What it does |
| --- | --- |
| `npm start` | Runs the server |
| `npm run dev` | Runs the server with nodemon and restarts it when files change |

## API

Protected endpoints expect an `Authorization: Bearer <token>` header. Tokens come from registering or logging in and last seven days.

| Method | Path | Token | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | No | Create an account and link the first device |
| `POST` | `/api/auth/login` | No | Log in and optionally link a device |
| `POST` | `/api/auth/link-device` | Yes | Link another device to the account |
| `PATCH` | `/api/auth/persona` | Yes | Change the user's persona |
| `POST` | `/api/activity/chrome` | Yes | Report that a site became active or was closed |
| `POST` | `/api/activity/mobile` | Yes | Report app durations for a date |
| `GET` | `/api/score` | Yes | Today's totals and score |
| `GET` | `/api/rating` | Yes | Rating, tier, streak and persona |
| `GET` | `/api/ranking/domain` | Yes | Today's rank and percentile in each category |
| `GET` | `/api/summary/:date` | Yes | Top three categories for a date, with rankings |
| `GET` | `/api/leaderboard` | No | All users' names, ratings, tiers and streaks |
| `GET` | `/health` | No | Health check |

The live feed is at `/ws/live?token=<jwt>`. It sends a `live_stats` message on connection and whenever activity changes, and an `eod_summary` message after the nightly job.

## Testing

The project has no automated tests, and `npm test` is still the npm placeholder that exits with an error. Android lint can be run with `./gradlew lintDebug` once the wrapper has been generated.

## Project structure

```
The-Hive/
├── Central Server/
│   ├── schema.sql             Database schema
│   └── src/
│       ├── index.js           Entry point, nightly job and startup seeding
│       ├── config/            Database pool, category weights, scoring constants
│       ├── controllers/       Auth, activity, embeddings, scoring, rating, live feed
│       ├── middleware/        JWT authentication
│       ├── models/            Database queries and the in-memory session store
│       └── routes/            API routes
├── Mobile Application/
│   └── app/src/main/java/com/example/mobileapplication/
│       ├── model/             Request and response types
│       ├── network/           API clients and token storage
│       ├── ui/                Compose screens and theme
│       ├── usage/             Reads Android usage statistics
│       └── worker/            Daily background report
└── extensions/chrome/         Manifest, service worker and popup
```

## Deployment

Both clients are set up to use a server hosted on Render at `https://the-hive-uqio.onrender.com`. The repository contains no deployment configuration, so any hosting settings live outside it.

## Limitations

- Idle time in Chrome is counted as active time. The extension reports idle states in lowercase, as Chrome provides them, while the server only recognizes uppercase values.
- Mobile reports are added to the day's totals instead of replacing them, so sending today's report more than once, or before the nightly report, counts the same usage again.
- The similarity threshold is loose enough that unfamiliar names are usually placed in some category, even when the match is poor.
- Open Chrome sessions are held in memory, so they are lost when the server restarts and cannot be shared between several server instances.
- The nightly job works out the previous day in UTC but starts at midnight in the server's own time zone, so the server should run in UTC.
- The `extension_events` and `usage_reports` tables exist in the schema, but the server does not write to them.

## License

The server's `package.json` declares the ISC license. The repository does not include a license file.
