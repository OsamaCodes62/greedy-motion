# Greedy Motion

**Portfolio project by [Osama Ehsaan](https://github.com/OsamaCodes62), 2026.** An AI video tool that turns a written brief, product screenshots and a brand kit into an editable storyboard, a live browser preview and a finished MP4.

I designed and built the whole system: the web app, the API, the AI pipeline, the render workers and the cloud setup. This repository is a snapshot of the code for portfolio review. The [project website](https://www.greedymotion.com) is still online, but I have shut down the backend, so creating videos there no longer works. The demo and screenshots below show the working app.

## Watch the demo

**[▶ Watch the 2-minute demo](docs/portfolio/greedy-motion-demo.mp4)** to see one video made from start to finish: idea, script, storyboard, scene edits, animation, subtitles and the final film. It also shows the render workers running on AWS. I cut the waiting time and sped up the typing.

[![Finished film playing in Greedy Motion. Click to watch the demo.](docs/portfolio/5-film.jpg)](docs/portfolio/greedy-motion-demo.mp4)

## From idea to film

| 1. Pick a style | 2. Edit the script |
| --- | --- |
| ![Style picker with categories and previews](docs/portfolio/1-styles.jpg) | ![AI-written script with voice, length and format settings](docs/portfolio/2-script.jpg) |
| **3. Review the storyboard** | **4. Preview and comment** |
| ![Storyboard with visuals, on-screen text and voiceover per scene](docs/portfolio/3-storyboard.jpg) | ![Animation preview with timeline, subtitles and comments](docs/portfolio/4-animation.jpg) |

## How it works

```mermaid
flowchart LR
    Browser["Browser<br/>Next.js on Vercel"] -->|brief and edits| API["API<br/>Fastify on Railway"]
    API -->|script, voice, music| AI["Claude and Gemini"]
    API <-->|projects and job queue| DB[("PostgreSQL")]
    API -->|starts tasks| Worker["Render worker<br/>AWS ECS Fargate"]
    Worker -->|claims jobs over HTTPS| API
    Worker <-->|files in, MP4 out| R2[("Cloudflare R2")]
    R2 -->|signed download link| Browser
```

1. A user writes a brief and picks a style. The API plans the script, scenes, voiceover and music.
2. Scenes are written as code, so the browser can preview them and the user can edit them before rendering.
3. A final render goes into a PostgreSQL-backed queue. A worker draws each frame in Chromium, encodes the video with FFmpeg and uploads it.

## Engineering highlights

**Workers run only when there is work.** The API starts Fargate tasks when jobs are queued. It tries Spot capacity first and falls back to on-demand. Workers exit after ten idle minutes. See [`worker-launcher.ts`](backend/src/jobs/worker-launcher.ts).

**A crashed worker does not corrupt a result.** Each attempt has a number, and writes from an older attempt are rejected. In a local Docker test, a worker was killed during a paid render. The second attempt finished the video, and the ledger recorded one charge. See [the test results](docs/JOB_CONTROL.md).

**Adding workers does not use up database connections.** Workers claim jobs and report results through the API instead of connecting to PostgreSQL. This removed a limit where the 15-client connection pooler had no room for a second worker. See [the design](docs/JOB_CONTROL.md) and [`control.ts`](backend/src/jobs/control.ts).

**Cloud permissions are narrow.** Workers have no database, AI or billing credentials. The API's AWS policy lets it start and count only its own environment's worker tasks. See [`infra/aws/`](infra/aws/).

### Measured results

| Measurement | Result | Where |
| --- | --- | --- |
| Cold start from zero workers | 42 s | Staging |
| Rendering one scene | 23–55 s | Staging |
| Assembling a 19-second film from finished scenes | 21 s | Staging |
| Failure and recovery checks | 28 of 28 passed | Local Docker |
| 50 simulated workers with 200 requests a second | 95% of responses under 31 ms, no server errors | Local Docker |

The load test ran on a laptop, so it does not show AWS capacity. Details are in the [staging report](docs/PLATES_STAGING_REPORT.md) and [job control document](docs/JOB_CONTROL.md).

## My role

I built this alone, from the first design to production. The parts I would most like to discuss are the job control system, the scale-to-zero render workers, and the checks that test AI-written scene code before it is rendered.

## Technology

| Area | Tools |
| --- | --- |
| Web app | Next.js, React, TypeScript, Zustand |
| API and data | Fastify, PostgreSQL, pg-boss, Supabase Auth |
| Rendering | HyperFrames, GSAP, Chromium, FFmpeg, Docker |
| Cloud | AWS ECS Fargate, ECR, IAM, Secrets Manager, CloudWatch, Cloudflare R2, Railway, Vercel |
| AI | Claude, Gemini |

## Run it locally

You need Node.js 24 or newer and Docker.

```sh
npm install
cp frontend/.env.example frontend/.env.local
cp backend/.env.example backend/.env
cp worker/.env.example worker/.env
docker compose up -d --build
```

Set `ANTHROPIC_API_KEY` in `backend/.env`, or set `PLANNER=deterministic` to plan without it. Voiceover and music also need `GEMINI_API_KEY`.

Start the API and the web app in separate terminals:

```sh
npm run dev:backend
```

```sh
npm run dev:frontend
```

Then open [localhost:3000](http://localhost:3000). The API runs on port 4000 and PostgreSQL on port 55432.

### Checks

```sh
npm run typecheck
npm run skills:check
npm run test:scene-rendering
```

[GitHub Actions](.github/workflows/ci.yml) type-checks the code, builds the web app, and starts the API container against PostgreSQL to confirm it becomes ready. Tests for access control, billing and tokens are in [`backend/test/`](backend/test/) and are run by hand.

## Repository layout

| Path | Contents |
| --- | --- |
| [`frontend/`](frontend/) | Web app, storyboard, preview and editor |
| [`backend/`](backend/) | API, AI planning, job queue, billing and migrations |
| [`worker/`](worker/) | Video rendering container |
| [`packages/`](packages/) | Shared types and the scene drawing engine |
| [`infra/aws/`](infra/aws/) | AWS policies, task definitions and deployment scripts |
| [`docs/`](docs/) | Design notes, decisions and test reports |

Good places to start reading: the [render queue](docs/RENDER_QUEUE.md), [job control](docs/JOB_CONTROL.md) and [system guide](docs/SYSTEM_GUIDE.md). Some documents record earlier plans and may not match the current code.

## Licence and credits

No licence has been granted for the original code in this repository. Third-party components keep their own licences and notices, including those in [`third_party/`](third_party/) and [`packages/plate-engine/`](packages/plate-engine/).
