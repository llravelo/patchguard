# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This is the PatchGuard road-damage-detection monorepo. Each component is its own git repo, wired in here as a git submodule:

- `patchguard-backend/` — FastAPI + Celery backend (Python)
- `patchguard-web/` — Vite + React + TypeScript dashboard (frontend)
- `patchguard-mobile/` — iOS SwiftUI app for field data capture (camera + GPS)

`road-damage-detection-backend/` is a separate, older checkout of the backend — not part of active work, do not edit it (excluded via root `.gitignore`).

The web and mobile clients talk to the backend only via the REST API under `/api/v1` (web via `VITE_API_BASE`, mobile via `SERVER_BASE_URL`/`MOCK_SERVER_BASE_URL` in `Info.plist`); there is no shared code between them.

---

## Backend (`patchguard-backend/`)

### Running

```bash
cp .env.example .env
docker compose up --build
```

- API: http://localhost:8000 (Swagger UI at `/docs`)
- MinIO console: http://localhost:9001 (`minioadmin` / `minioadmin`)
- `docker compose down -v` to also wipe Postgres/MinIO volumes.

Services: `web` (FastAPI), `worker` (Celery, GPU), `db` (Postgres 15 + PostGIS), `minio` (S3-compatible storage), `redis` (broker/result backend).

Set `USE_DUMMY_CLASSIFIER=true` in `.env` to run the worker without a GPU/trained model — it generates random bounding boxes instead of running YOLOv8.

### Tests

Tests run against an in-memory SQLite DB (see `tests/conftest.py`), no Docker needed:

```bash
cd patchguard-backend
pytest                              # all tests
pytest tests/test_auth.py           # one file
pytest tests/test_auth.py::TestRegister::test_success   # one test
```

Key fixtures from `conftest.py`: `client` (unauthenticated TestClient), `auth_client`/`other_auth_client` (pre-authenticated as two distinct users), `db` (raw SQLAlchemy session), `user`/`other_user`.

### Architecture

Layered request flow: `app/api/v1/*` (FastAPI routers) → `app/service/*` (business logic, commits transactions) → `app/crud/*` (DB queries, no commits — caller commits) → `app/models/*` (SQLAlchemy ORM). `app/schemas/*` holds the Pydantic request/response models. Domain errors are plain exceptions in `app/exceptions.py` (e.g. `NotFoundError`, `DuplicateEmailError`) that routers catch and translate to HTTP status codes.

- `app/api/v1/router.py` mounts `auth`, `users`, `images`, `analysis` under `/api/v1`.
- `app/api/v1/deps.py` defines shared dependencies/type aliases: `CurrentUser`, `DBSession`, `Storage`. Auth is JWT bearer (`app/core/security.py`); access tokens last 30 min, refresh tokens 7 days.
- `app/core/config.py` is the single source of settings (`pydantic-settings`, loads `.env`). All tunables (Minio, Redis, model path/version, confidence threshold, dummy-classifier flag, CORS origins, seed admin) live here.
- `app/db/init_db.py` runs `Base.metadata.create_all` on startup (no Alembic) and seeds an admin user from `SEED_ADMIN_EMAIL`/`SEED_ADMIN_PASSWORD`.

**Image pipeline** (the core domain flow):
1. `POST /api/v1/images/batch` — `app/api/v1/images.py` matches uploaded files to `items_json` metadata by filename, then `service.image.upload_batch` stores raw bytes via `StorageClient` (MinIO/S3, `app/utils/storage.py`) and creates `Image` rows with a PostGIS `POINT(lon lat)` geometry (SRID 4326) and status `pending`.
2. `POST /api/v1/analysis/trigger` — `service.analysis.trigger` enqueues the Celery task `analyze_pending_images` (`app/tasks/analysis.py`).
3. The Celery worker (`app/worker.py`) runs either `_run_yolo` (loads `MODEL_PATH` via ultralytics YOLO, maps RDD2022 class codes D00/D10/D20/D40/D44 → `DamageClass` via `_CLASS_MAP`) or `_run_dummy` (random boxes), depending on `USE_DUMMY_CLASSIFIER`. Both annotate the image with colour-coded boxes per damage class and call `service.image.save_analysis_result`, which stores the annotated image, bulk-inserts `Damage` rows, and sets status to `completed` (or `failed` on exception).
4. `GET /api/v1/images/damage-report` — `crud.image.get_completed_with_damage_in_bbox` uses `ST_MakeEnvelope`/`ST_Within` to filter completed, non-dismissed images with at least one damage inside a lon/lat bounding box; response includes a 1-hour presigned MinIO URL for the annotated image.
5. `PATCH /api/v1/images/{id}/dismiss` — soft-removes an image from the damage report (sets `dismissed=True`, doesn't delete).

Note: `_CLASS_MAP` in `app/tasks/analysis.py` intentionally maps RDD2022 `D40` to `OTHER_CORRUPTION` (not "pothole") to match how the trained model was labeled — don't "fix" this mapping without retraining the model.

---

## Frontend (`patchguard-web/`)

### Commands

```bash
cd patchguard-web
npm install
cp .env.example .env   # set VITE_API_BASE, e.g. http://localhost:8000
npm run dev -- --host
npm run build           # tsc -b && vite build → dist/
npm run lint
npm run preview
```

### Architecture

Single-page dashboard, `HashRouter`-based (required for PWA/static hosting — URLs look like `/#/dashboard`):

- `src/App.tsx` — router shell, currently a single `/dashboard` route redirected from `/`.
- `src/pages/DashboardPage.tsx` — the whole feature: Leaflet map (`react-leaflet` + `leaflet.markercluster`), fetches the damage report on pan/zoom (debounced 300ms) for the current viewport bbox, renders clustered pins, and shows a modal with the annotated image + detected damages on click. Cluster clicks open the same modal paginated across all images in the cluster (`←`/`→` to navigate, `Escape` to close).
- `src/lib/api.ts` — `fetchDamageReport(bbox, signal)` and `dismissImage(imageId)`, both plain `fetch` against `${VITE_API_BASE}/api/v1/...`.
- `src/lib/types.ts` — `DamageReportItem`, `Damage`, `DamageClass`, `BBox` — must stay in sync with the backend's `DamageReportItem`/`DamageResponse` schemas.
- `scripts/gen-icons.mjs` — regenerates placeholder PWA icons (`public/icon-192.png`, `icon-512.png`).

### Networking gotchas

- Vite rejects requests whose `Host` header isn't `localhost`/the LAN IP. When tunneling the dev server (ngrok, cloudflared), add the tunnel hostname to `server.allowedHosts` in `vite.config.ts` — no wildcard support, list each hostname explicitly. `patchguard.ngrok.dev` is already there.
- The frontend sends plain `fetch` with no custom headers, so the backend only needs `Access-Control-Allow-Origin` (no preflight) — configured via `CORS_ORIGINS` in the backend `.env`.

---

## Mobile (`patchguard-mobile/`)

### Running

- iOS app: open `PatchGuard/PatchGuard.xcodeproj` in Xcode (16+, iOS 16+), select a signing team, and run on a **physical device** — camera + GPS are required, so the simulator won't work.
- Mock server (for local dev without hitting the real backend):

```bash
cd patchguard-mobile/server
npm install
npm start   # binds 0.0.0.0:3000
```

- `Info.plist`'s `TEST_MODE` flag switches between the mock server (`MOCK_SERVER_BASE_URL`, default `http://192.168.0.21:3000`, no auth) and the real backend (`SERVER_BASE_URL`, default `http://192.168.0.28:8000`, Bearer token from `/api/v1/auth/login`). Update both IPs to match your LAN. `NSAllowsArbitraryLoads` is enabled so plain HTTP to local IPs is allowed.

### Architecture

SwiftUI app in `PatchGuard/PatchGuard/` for capturing geo-tagged road imagery in the field:

- `RecordingCoordinator` orchestrates `CameraManager` (AVCaptureSession, configurable 1/2/5 FPS sampling, 1024×1024 center-crop, fixed 1/500s shutter during calibration to reduce motion blur) and `LocationManager` (CoreLocation lat/lon/heading/altitude at best-for-navigation accuracy).
- `FrameBuffer` accumulates `(JPEG, ImageMetadata)` pairs and flushes in batches (default 10, or on recording stop) to `IngestService`, which POSTs `multipart/form-data` to `/api/v1/images/batch` (`files[]` + `items_json`, matching the backend's batch-upload contract) and then calls `/api/v1/analysis/trigger`.
- `IngestService` also calls `/api/v1/auth/login` in production mode; `KeychainService` stores the resulting credentials/token securely for reuse across launches.
- `ContentView` is the main capture UI (live preview, frame counter, GPS indicator, FPS selector, calibrate/record buttons); `LoginView` is shown first in production mode (skipped entirely in test mode).

Note: the `/api/v1/analysis/trigger` call from `IngestService` is a stopgap — remove it once the backend schedules analysis itself via Celery Beat instead of relying on the client to trigger it.
