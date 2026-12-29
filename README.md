# TrafficMind

TrafficMind is an intelligent traffic operations dashboard for computer-vision traffic analysis, congestion classification, incident review, recommendations, analytics, and an interactive 3D intersection digital twin.

The primary application is a React/Vite frontend served by an Express/TypeScript server. The server uses Gemini Vision for image/video analysis and built-in SQLite (`node:sqlite`) for persistent records. A separate Python FastAPI + YOLOv8 backend is included as a companion/local CV option; it is not automatically wired to the React frontend.

## What the application provides

- **Traffic analysis inputs**
  - Upload JPG, PNG, or WebP images.
  - Capture a frame from the browser camera.
  - Choose one of the bundled sample traffic scenes.
  - Upload a browser-supported MP4/WebM video; the browser extracts up to four representative frames.
- **Computer vision results**
  - Vehicle detection for cars, buses, trucks, motorcycles, and bicycles.
  - Normalized detection bounding boxes and confidence values.
  - Vehicle counts, road occupancy/density, congestion percentage, and congestion level.
  - Road-condition observations and an objective traffic summary.
  - Visual incident detection with cautious evidence notes and severity levels.
- **Congestion and recommendations**
  - Passenger-car-equivalent weighting for buses, trucks, motorcycles, and bicycles.
  - Low / Moderate / Heavy / Critical congestion classification.
  - Rule-based recommendations for routing, signal relief, lane obstruction checks, heavy vehicles, and vulnerable road users.
- **Operations dashboard**
  - KPI cards, latest congestion status, incident/recommendation counts, recent history, and vehicle distribution.
  - Interactive Three.js intersection digital twin synchronized to the latest database statistics.
  - Camera presets, signal timing presets, manual signal control, playback controls, and telemetry.
- **Live feeds page**
  - Six simulated camera feeds with highway, urban, bridge/tunnel, and incident scenes.
  - Grid/focus layouts, category filters, pause controls, overlays, and vehicle-class filters.
  - Snapshot capture and Gemini analysis from a simulated feed.
  - The feed URLs are simulated (`rtsp://sim.trafficmind.local/...`) and are not real RTSP connections.
- **Incident workflow**
  - Filter/search incidents by status, road, category, description, and operator notes.
  - Change status between open, acknowledged, and resolved.
  - Add operator notes and inspect the originating analysis.
- **Recommendation workflow**
  - Filter/search recommendations by priority, status, road, title, action, and rationale.
  - Change status between pending, applied, and dismissed.
  - Inspect the originating analysis.
- **Analytics**
  - Recharts-based congestion, vehicle, and history visualizations.
  - Peak-hour heatmap by day/hour or camera/hour.
  - CSV and PDF export.
  - Delete stored analysis records.
- **Alerts and UX**
  - Optional browser audio alerts for critical congestion and newly detected incidents.
  - Responsive desktop/mobile navigation.
  - Analysis detail drawer with detections, incidents, recommendations, and source information.

## Technology

### Primary Node application

- React 19 and TypeScript
- Vite 8 and Tailwind CSS 4
- Express 4
- `tsx` for running TypeScript directly
- `@google/genai` with Gemini Vision
- Built-in Node SQLite (`node:sqlite`)
- Multer for multipart image/frame uploads
- Three.js for the 3D digital twin
- Recharts for analytics
- jsPDF + jspdf-autotable for PDF reports
- Lucide React icons

### Companion Python backend

The `backend/` directory contains:

- FastAPI + Uvicorn
- OpenCV
- Ultralytics YOLOv8
- NumPy
- SQLite

It is a separate local/GPU-oriented CV backend with its own database (`backend/trafficmind_yolo.db`). It is not the database used by the primary Express server, and the React frontend does not switch to it automatically.

See [backend/README.md](backend/README.md) for its local run instructions and endpoint list.

## Project structure

```text
TrafficMind/
├── server.ts                  # Express API, uploads, Gemini analysis orchestration
├── server/
│   ├── db.ts                  # SQLite schema, transactions, queries, updates
│   └── trafficEngine.ts       # Gemini structured vision, congestion, recommendations
├── src/
│   ├── App.tsx                # Main navigation and application state
│   ├── pages/                 # Dashboard, live feeds, analysis, incidents, etc.
│   ├── components/            # 3D twin, overlays, filters, alerts, heatmap
│   ├── scene/                 # Three.js traffic twin engine and vehicles
│   ├── lib/                   # API client, audio, report export
│   ├── types/traffic.ts       # Shared frontend/API data types
│   └── assets/images/         # Bundled sample traffic scenes
├── backend/
│   ├── main.py                # FastAPI companion API
│   ├── cv_engine.py           # YOLO/OpenCV detector
│   ├── database.py            # Companion SQLite schema
│   └── requirements.txt
├── Screenshots/               # Project screenshots
├── vite.config.ts
├── tsconfig.json
├── package.json
└── trafficmind.db             # Created by the Node server on first run
```

## Requirements

### Primary application

- Node.js 22 or newer
- npm (or another package manager capable of reading the package manifest)
- A Gemini API key for traffic analysis

The server uses `node:sqlite`, which requires a modern Node.js release with built-in SQLite support. Node.js 22+ is recommended.

### Python companion

- Python 3.10+
- A Python virtual environment
- Internet access on first YOLO model download unless `YOLO_MODEL_PATH` points to a local model

## Setup and run

### 1. Install Node dependencies

```bash
npm install
```

The repository also contains `bun.lock`; Bun users can use `bun install` instead.

### 2. Configure Gemini

Create `.env` in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
PORT=3000
```

`PORT` is optional and defaults to `3000`.

Without `GEMINI_API_KEY`, the application starts and the database/dashboard endpoints remain available, but image/video analysis returns a service-unavailable response and `/api/health` reports degraded status.

### 3. Start development mode

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

The Express server serves the Vite development middleware, so frontend and API requests use the same origin.

### 4. Build and run production

```bash
npm run build
```

On PowerShell:

```powershell
$env:NODE_ENV = "production"
npm start
```

On macOS/Linux:

```bash
NODE_ENV=production npm start
```

`npm run build` creates `dist/` and bundles `server.ts` to `server.js`. Production mode serves the built frontend from `dist/` and the API from the same Express process.

## Database behavior

The primary server creates `trafficmind.db` in the current working directory on startup. It initializes these tables:

- `TrafficAnalysis`
- `VehicleDetection`
- `TrafficIncidents`
- `TrafficRecommendations`

SQLite WAL mode and foreign keys are enabled. Deleting an analysis cascades to its detections, incidents, and recommendations.

The database path is resolved from `process.cwd()`, so run the server from the project root to use the expected root-level `trafficmind.db`.

The Python companion uses a separate `backend/trafficmind_yolo.db` and does not share records with the primary Node server.

## Primary REST API

All frontend API calls are relative to the same origin (`/api/...`).

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/health` | Database, Gemini configuration, and record health |
| `GET` | `/api/sample-scenes` | Bundled sample scene catalog |
| `POST` | `/api/analyze/image` | Analyze multipart upload, base64 camera frame, or sample scene |
| `POST` | `/api/analyze/video` | Analyze multipart frames or JSON data-URL frames |
| `GET` | `/api/traffic/stats` | Aggregated dashboard statistics |
| `GET` | `/api/traffic/history?limit=50` | Latest analysis records |
| `GET` | `/api/traffic/history/:id` | Full analysis detail |
| `DELETE` | `/api/traffic/history/:id` | Delete an analysis and cascaded records |
| `GET` | `/api/incidents` | Incidents, optionally filtered by status |
| `PATCH` | `/api/incidents/:id` | Update status and/or operator notes |
| `GET` | `/api/recommendations` | Recommendations, optionally filtered by priority/status |
| `PATCH` | `/api/recommendations/:id` | Update recommendation status |

Image analysis accepts:

- `multipart/form-data` with a `file` field.
- JSON with `image_data` as a base64 data URL.
- JSON with `sample_scene_id`.

Video analysis accepts:

- Multipart `frames` files, up to four.
- JSON `frames` containing up to four base64 data URLs.

Uploaded images and frames are limited to 12 MB each. The Express JSON body limit is 24 MB.

## Analysis behavior

The primary server sends image(s) to Gemini with a structured JSON response schema. Gemini returns:

- Individual detections and normalized bounding boxes.
- Additional distant/tiny vehicle counts.
- Scene occupancy percentage.
- Road-condition observation.
- Incident candidates with confidence, evidence, severity, and response guidance.
- A two-sentence traffic summary.

The server then:

1. Normalizes detections and vehicle counts.
2. Calculates weighted load and density.
3. Applies incident boosts for severe/minor incidents.
4. Classifies congestion as Low, Moderate, Heavy, or Critical.
5. Generates rule-based recommendations.
6. Stores the analysis, detections, incidents, and recommendations in one SQLite transaction.

Incident candidates are visual observations, not definitive real-world confirmations. The prompt explicitly asks the model to use cautious language and note uncertainty.

## Python companion backend

Run it independently:

```bash
cd backend
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.\\.venv\\Scripts\\Activate.ps1

# macOS/Linux
source .venv/bin/activate
```

Then:

```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Optional environment variables:

- `YOLO_MODEL_PATH` — model path/name, default `yolov8n.pt`.
- `ALLOWED_ORIGINS` — comma-separated CORS origins, default `http://localhost:3000`.

The Python backend provides YOLO/OpenCV image/video analysis and a subset of the primary REST shape. It has its own database and is not automatically connected to the React frontend. To use it from the UI, the frontend API client/proxy and response compatibility would need to be adapted.

## Validation commands

```bash
npm run lint
npm run build
```

`npm run lint` runs `tsc --noEmit`. There is no automated test suite in the current package scripts.

## Notes and limitations

- Gemini analysis requires a valid `GEMINI_API_KEY`.
- The primary analysis engine is server-side Gemini Vision; the Python YOLO backend is separate.
- The live feeds page uses deterministic simulated feed scenes, not real RTSP streams.
- Browser camera access requires permission and generally a secure context (`localhost` is accepted by browsers).
- Video analysis depends on browser decoding support; MP4/H.264 or WebM is recommended.
- The Python backend's endpoint coverage and response shape are not identical to every primary Express endpoint.
- The primary server's database and companion Python database are independent.
- Audio alerts depend on browser autoplay policy and may require a user gesture.
