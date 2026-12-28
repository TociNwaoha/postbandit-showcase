# PostBandit

**PostBandit turns one long video into captioned short clips, then schedules and publishes them to social platforms.** It is live at [postbandit.com](https://postbandit.com).

I'm Toci Nwaoha, the founder and only engineer. I designed it, built it, and run it in production: the web app, the API, the video pipeline, billing, and the server.

> This repo is a showcase. The product's source code is private, so there is no code here. I'm happy to walk through it on a call.

![Publishing calendar and connected accounts](screenshots/dashboard-calendar.png)

## At a glance

| | |
|---|---|
| **Role** | Founder and sole engineer |
| **Timeline** | First commit March 2026, in active development since |
| **Size** | About 40,000 lines of Python and 24,000 lines of TypeScript, including tests and migrations |
| **Publishing** | YouTube, TikTok, Instagram, Facebook Pages, X, and Threads |
| **Frontend** | Next.js 14, TypeScript, Tailwind CSS, NextAuth |
| **Backend** | Python 3.11, FastAPI, SQLAlchemy, Alembic, PostgreSQL 15 |
| **Jobs and media** | Celery, Redis, FFmpeg, faster-whisper |
| **Services** | Stripe, Backblaze B2, DeepSeek, Sentry, PostHog |
| **Operations** | Docker Compose, Nginx, Linux, GitHub Actions |

## What it does

- **Finds clips.** Upload a video and PostBandit transcribes it with word-level timing, scores the segments, and suggests the best moments.
- **Edits and renders.** Adjust the timing, framing, captions, and overlays, then export a finished MP4.
- **Writes the copy.** It drafts titles, captions, and hashtags for each platform.
- **Schedules and publishes.** Posts go out from one calendar, with retries, history, and analytics.
- **Repurposes existing posts.** It watches a connected account for new posts and prepares them for other platforms.
- **Makes carousels.** Templates turn a topic into a set of slides.
- **Opens up to other tools.** A public API with keys and rate limits lets outside software use it.

| Repurposing workflow | Carousel studio |
|---|---|
| ![Workflow builder](screenshots/workflow-builder.png) | ![Carousel studio](screenshots/carousel-studio.png) |
| **Developer API** | **Video import** |
| ![Developer API](screenshots/developer-api.png) | ![Video import](screenshots/video-url-import.png) |

## How it's built

```mermaid
flowchart LR
    U[Browser] --> F[Next.js frontend]
    F --> A[FastAPI backend]
    X[API clients] --> A
    A --> P[(PostgreSQL)]
    A --> R[(Redis)]
    S[Celery Beat<br/>scheduler] --> R
    R --> W[Celery workers<br/>import, transcribe, score, render, publish]
    W --> P
    W --> B[(Media storage)]
    W --> O[Social platform APIs]
```

| Decision | Why |
|---|---|
| Slow work runs in background workers, never in a web request | Rendering and transcription are slow and can fail, and the app has to stay responsive |
| Scheduled posts live in PostgreSQL until they are due | A schedule survives a queue or worker restart |
| Transcription runs on the server's own CPU | There is no per-minute transcription bill |
| One publish job per platform and account | A failure on one platform doesn't affect the others |
| Each platform has its own adapter | Sign-in, token, and media rules differ, and the rest of the app doesn't need to know |

## Problems I solved

**Keeping scheduled posts from going out twice.** Several workers can look for due posts at the same time. Each one claims rows with `SELECT ... FOR UPDATE SKIP LOCKED`, so two workers can't pick up the same scheduled post. Jobs that get stuck in the queue are found and dispatched again.

**A speech model that failed silently.** On a 97-second music video, transcription skipped the first 64 seconds and reported no error. The voice detector didn't recognize singing over a beat as speech. I added a check on how much of the audio the transcript covers, and a retry with voice detection off when it is too low.

**Audio played, but the picture was black.** It looked like a layout bug in the editor. The real cause was HDR color data that Chrome couldn't draw there. The editor now plays a browser-safe preview, while final exports still use the original file.

**Access tokens in my own logs.** Instagram tokens were being passed in URLs, and an HTTP library was logging each URL. I moved them into headers and quieted that logging. Social account tokens are encrypted in the database, and API keys are stored only as hashes.

**An outage I caused.** I shipped a change with a missing import. The background worker couldn't start, and videos sat on "Transcribing." I fixed the import and added a test for it. Then I fixed the bigger problem, which was that the app showed a status it hadn't confirmed. I also wrote a release checklist that requires the code to load in a clean container before it ships.

**Billing events that arrive more than once.** Stripe can send the same webhook again. Each event ID is saved under a unique record, so a repeat is recognized and not applied a second time.

## How I work

I direct AI coding agents that write much of the code. I set the requirements, make the design decisions, and own what reaches production. The agents follow written rules: investigate before editing, make one fix per change, and leave releases to a single deploy process.

The backend has an automated test suite that runs in GitHub Actions on every push and pull request.

## Known limits

- Importing from a YouTube link is unreliable, because YouTube blocks many server addresses. Uploading the file works, and the app explains what to do when an import is blocked.
- Clip scoring uses hand-written rules based on the transcript and audio energy. It is not a trained model.
- Facebook publishing covers Pages, not personal profiles.
- LinkedIn appears in the interface, but publishing to it isn't available yet.

## See more

- **Live product:** [postbandit.com](https://postbandit.com)
- **My GitHub:** [@TociNwaoha](https://github.com/TociNwaoha)

© 2026 BANDAMONT LLC. All rights reserved.
