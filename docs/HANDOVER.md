# Developer handover: Code-Ox Vision

For developers taking over this repository. Read this first, then `CLAUDE.md` (the rules) and
`docs/runbooks/local-setup.md` (the full setup guide). Written 7 December 2026.

## 1. What this is

Code-Ox Vision turns CCTV cameras a customer already owns into real-time alerts. An AI box on the
customer's network (the "edge") watches the camera streams, applies rules (zones, lines, schedules)
and sends events, a snapshot and a short clip to our cloud. The cloud stores them, sends alerts
(Telegram now, WhatsApp next) with escalation when nobody acknowledges, and serves a web dashboard.

| Part | Folder | Stack |
| --- | --- | --- |
| Shared schemas (the contract between all parts) | `shared/` | Python, pydantic |
| Edge pipeline and `vision-edge` CLI | `edge/` | Python 3.10-compatible, RF-DETR, own tracker |
| Cloud API, worker, alerts | `cloud/` | FastAPI, PostgreSQL (row-level security), Redis jobs, S3 storage |
| Dashboard | `web/` | React, Vite, TypeScript, Arabic/RTL |
| Evaluation harness, synthetic clips | `ml/` | `vision-eval` |
| Docker and the local dev stack | `deploy/` | Docker Compose, 4 fake RTSP cameras |

Plans: `docs/product-plan.md` (why and what), `docs/development-task-plan.md` and
`tasks/tasks.csv` (every task with an ID), `docs/adr/` (decisions already made: read them before
proposing a change of direction).

## 2. Access you need

| What | Where | Ask Shabeeb for |
| --- | --- | --- |
| Source code | https://github.com/shabeebkaip/vision-ai | A collaborator invite (write access) |
| CI | GitHub Actions on the same repository (`.github/workflows/`) | Nothing: comes with repo access. CI uses no secrets. |
| Telegram test bot | Telegram @BotFather | Nothing: create your own bot (`docs/runbooks/telegram-alerts.md`) |
| Staging or production servers | Not set up yet (tasks SET-09, CLD-20, LCH-02) | — |

> **Warning:** the repository is currently **public**. Anyone can read the code. Ask Shabeeb whether
> to make it private before more work goes in. Never commit secrets, `.env`, customer footage or
> camera passwords, whatever the visibility.

## 3. Clone and run

```bash
git clone https://github.com/shabeebkaip/vision-ai.git
cd vision-ai
./scripts/dev.sh setup     # checks tools, installs Python packages, writes .env with fresh keys
./scripts/dev.sh up        # starts everything and prints the addresses and the demo sign-in
./scripts/dev.sh edge      # optional: an edge box that watches a fake camera and raises an alert
```

You need Docker, git, curl and `uv`; Windows developers work inside WSL2. Details, memory needs and
troubleshooting: `docs/runbooks/local-setup.md`.

| Address | What |
| --- | --- |
| http://localhost:5173 | Dashboard (sign in with what `up` prints) |
| http://localhost:8000/docs | API documentation |
| rtsp://localhost:8554/cam1 … cam4 | Fake cameras |

## 4. Environment files

There are two templates in Git. The real files are created on your machine and are **never
committed** (`.env` is in `.gitignore`).

| File | Created by | Used by |
| --- | --- | --- |
| `.env` (repo root) | `./scripts/dev.sh setup` copies `.env.example` and fills in the secrets | cloud API, worker, edge, docker compose |
| `web/.env` (optional) | You, from `web/.env.example`, only when running the dashboard outside Docker | dashboard (`VITE_API_BASE_URL`) |
| `var/state/device.json` | `vision-edge enrol <token> --cloud-url ...` | edge box: its cloud address and device token |

What `setup` fills in for you, and what you fill in yourself:

| Variable | Filled by | Notes |
| --- | --- | --- |
| `VISION_CLOUD_JWT_SECRET`, `VISION_CLOUD_FIELD_ENCRYPTION_KEY` | `setup` (or `uv run vision-cloud gen-keys`) | Unique per machine and per environment. Never share or reuse. The encryption key protects camera passwords in the database: losing it makes them unreadable. |
| `VISION_DEV_DEMO_EMAIL`, `VISION_CLOUD_SEED_PASSWORD` | `setup` | The local demo sign-in |
| `VISION_CLOUD_DATABASE_URL`, `VISION_CLOUD_STORAGE_*` | Defaults in `.env.example` | Already match the dev compose stack |
| `VISION_CLOUD_ALERT_DRY_RUN` | Default `true` | Alerts are only logged. Set `false` to really send. |
| `VISION_CLOUD_TELEGRAM_BOT_TOKEN`, `..._BOT_USERNAME`, `..._WEBHOOK_SECRET` | **You** | From your own test bot |
| `CLIPS_DIR`, `CAM1_CLIP` … `CAM4_CLIP` | **You**, optional | Make the fake cameras play real videos (section 7) |
| `EDGE_EXTRAS=rfdetr` | **You**, optional | Builds the real RF-DETR model into the edge image |
| `VISION_CLOUD_TEST_POSTGRES_URL` | **You**, optional | A throwaway database for the PostgreSQL test run |

Every variable is described in `.env.example`. Settings code: `edge/src/vision_edge/settings.py`
and `cloud/src/vision_cloud/settings.py`. All variables use the `VISION_` prefix.

## 5. Where the project stands

Merged into `main` (pull requests #1 to #16):

| Area | Done |
| --- | --- |
| Edge | Frame source with reconnects, RF-DETR detector (lazy import), own ByteTrack-style tracker, zones and lines, rules engine (6 rule types), clips and snapshots, SQLite outbox and uploader (EDG-12), edge agent: enrolment, heartbeat, live config (EDG-13), camera survey (DET-07), edge Docker image |
| Cloud | Data model, own auth (Argon2 + JWT), multi-tenancy with row-level security, device and event APIs (CLD-01..05), dashboard API (CLD-07), Redis job worker with retries (CLD-17), alert dispatcher: grouping, recipients, quiet hours, caps (CLD-08a/b), **acknowledgement and escalation** (CLD-08c), Telegram channel (CLD-10) |
| Web | Event feed, event detail, zone editor, rule builder, Arabic/RTL, connected to the real API (WEB-01) |
| Tooling | Evaluation harness, synthetic clips, licence check, CI (green on `main`), one-command local stack (SET-04) |

Open: **PR #17** (`SET-04-docker-fixes`): file permissions in the Docker images and the Postgres
healthcheck on a fresh database. Review and merge it first.

Not built yet: WhatsApp channel (CLD-09), go2rtc and ONVIF discovery (EDG-03, EDG-04), AI
second-opinion check, staging and production deployment, mobile app.

## 6. What to build next

**First customer: villa compound (through our partner WeCareTech).** 13 cameras over 4 villa
networks, one AI box. WeCareTech supplies all hardware and networking; we supply the software. The
pricing sent is in Shabeeb's WeCareTech folder. The work below needs task IDs in
`docs/development-task-plan.md` before it starts (proposed IDs in brackets):

1. **Tamper, obstruction and defocus detection** (DET-20): a new rule type. Follow "Adding a new rule type" in `CLAUDE.md`.
2. **Camera-offline and box-offline alerts to the customer** (CLD-21): heartbeats already arrive; turn them into customer alerts.
3. **Villa rule template:** perimeter intrusion at night, gate person and vehicle, door loitering.
4. **Residential roles:** owner, family, house manager, driver; each limited to certain cameras and alert levels.
5. **Privacy mode:** indoor cameras' analytics switched off by schedule or by hand, perimeter cameras always on.
6. **Commissioning test report:** detection rate and nuisance alerts per camera, from the harness.
7. **Optional:** a fixed camera triggers a PTZ preset over ONVIF (EDG-20); siren or gate actions from an alert (EDG-21).

After that, the product plan order: WhatsApp (CLD-09), go2rtc (EDG-03), staging server (SET-09).

## 7. Test with real video, properly

The synthetic clips only prove the plumbing. Before any customer demo, the system must be tested
on real footage, and the results recorded.

### Where to get footage (in order of preference)

1. **Record your own** on office cameras (task VID-04): act out each scenario on purpose. This is
   the best material: you know exactly what happened and when, and there is no licence question.
2. **Customer footage with written consent** (VID-07): for the villa, ask WeCareTech for day and
   night clips from the actual cameras once installed.
3. **Free stock footage with a commercial-use licence** (VID-08): Pexels (pexels.com/videos) and
   Pixabay (pixabay.com/videos). Search "cctv", "security camera", "surveillance night",
   "driveway", "parking lot", "person walking at night", "car gate".
4. **YouTube, carefully.** Use only videos marked **Creative Commons**. In YouTube search choose
   *Filters > Features > Creative Commons*. Search for things like "CCTV night intrusion", "security
   camera footage villa", "IR camera night", "home security camera compilation", "dashcam gate".
   YouTube's terms restrict downloading, and most videos there are copyrighted, so:

    - only Creative Commons videos, and record the URL and licence in `test-videos/manifest.yaml`
    - for internal testing only: never redistribute them, never use them to train a model (ML-11)
    - stock sites (option 3) are the safer choice whenever they have a similar scene

Never commit any video to Git. Clips live in object storage (`test-videos/` only holds the manifest).

### What to test for the villa

At least three positive and three negative clips per rule (the rule in `CLAUDE.md`):

| Positive (should alert) | Negative (must stay quiet) |
| --- | --- |
| Person walking along the boundary wall at night (IR) | Palm trees and bushes moving in wind |
| Person crouching or running towards the wall | Cats, dogs and birds |
| Person climbing over a wall or gate | Car headlights sweeping across the scene |
| Car stopping at the gate, person at the pedestrian gate | Insects on the lens at night, rain or dust |
| Person loitering at a door | Shadows moving with the sun, lights switching on and off |
| Camera covered, sprayed or turned away (tamper) | Family members in normal daytime use (with schedules) |

Include people in thobes and abayas (VID-09) and harsh midday sun.

### How to run them

```bash
# quick look: one video through the detector (needs the model: uv sync --all-packages --extra rfdetr)
uv run vision-edge detect-file /path/to/clip.mp4 --out var/clip.detections.jsonl --detector rfdetr-nano

# full system: play your video on a fake camera and watch alerts arrive in the dashboard
#   in .env:  CLIPS_DIR=/path/to/folder   CAM2_CLIP=clip.mp4   EDGE_EXTRAS=rfdetr
./scripts/dev.sh down && ./scripts/dev.sh up && ./scripts/dev.sh edge

# scorecard: add each clip with its expected events to test-videos/manifest.yaml, then
uv run vision-eval run --strict
```

Record for each clip: alerts expected, alerts raised, false alerts, and time to alert. That table
is the evidence the villa tender asks for (detection rate and nuisance alerts per camera).

## 8. How we work

- Every change belongs to a task ID. Branch `<TASK-ID>-short-name`, PR title `[TASK-ID] ...`, under
  about 400 changed lines.
- Every change ships with tests. Rule, zone and tracking changes also need clips in the manifest.
- The rules that are never broken are in `CLAUDE.md`. The short version: no Ultralytics/YOLO or
  any GPL/AGPL library; no face recognition or re-identification, ever; schemas in `shared/` change
  first; UTC everywhere; no secrets in code; edge code stays Python 3.10-compatible.
- Ask Shabeeb before adding a dependency, changing the tech stack, spending money or deploying.

Before every push:

```bash
uv run pytest
uv run ruff check . && uv run ruff format --check .
uv run mypy shared/src edge/src ml/src
uv run python scripts/licence_check.py
cd web && npm ci && npm test
```

## 9. First-week checklist

- [ ] Get repository access; get the public/private question answered
- [ ] Clone, `setup`, `up`, `edge`; see the demo alert in the dashboard
- [ ] Read `CLAUDE.md`, `docs/adr/`, and section 6 of this document
- [ ] Review and merge PR #17
- [ ] Run the full test suite and the harness locally
- [ ] Collect 20 real clips (section 7) and run them; write down the results
- [ ] Add the villa tasks (section 6) to `docs/development-task-plan.md` and `tasks/tasks.csv`
- [ ] Create your own Telegram test bot and receive one real alert on your phone
