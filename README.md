# Smart Car Parking System — Technical Documentation

> **Project:** IPR Smart Parking  
> **Stack:** Python · FastAPI · YOLOv8 · Socket.IO · Supabase · HTML/JS

---

## 1. Project Overview

The Smart Car Parking System is a full-stack, computer-vision-powered parking management solution. It automatically detects available parking slots from a live camera feed, guides drivers to the nearest free slot via an overlay path on the video, manages parking sessions in a cloud database, and supports VietQR-based payment with deferred pay-later capability.

The system is composed of three independent services that communicate over HTTP and WebSocket:

| Service | Directory | Language | Port |
|---|---|---|---|
| **AI Detection Service** | `Car-Parking-Detection/` | Python | 8081 (MJPEG stream) |
| **Backend API** | `Backend/` | Python (FastAPI) | 8000 |
| **Frontend (Driver App)** | `Frontend/` | HTML / Vanilla JS | 3000 |

---

## 2. System Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                        DRIVER'S PHONE                         │
│              Frontend  (http://localhost:3000)                 │
│   Screen 0: Register  →  Screen 1: Map  →  Screen 2: Camera  │
└────────────────────────────┬──────────────────────────────────┘
                             │  REST + Socket.IO
                             ▼
┌───────────────────────────────────────────────────────────────┐
│              Backend API  (http://localhost:8000)              │
│   FastAPI + Socket.IO  ·  Supabase ORM (httpx)               │
└──────┬──────────────────────────────────────────┬─────────────┘
       │ REST (polling /session/pending,          │  Supabase REST
       │       /session/claim, /finish, /exit)    │  (PATCH / POST / GET)
       ▼                                          ▼
┌──────────────────────┐               ┌────────────────────────┐
│  AI Detection Service│               │   Supabase (Cloud DB)  │
│  Car-Parking-Detection│              │   parking_slots         │
│  YOLOv8 · OpenCV    │               │   parking_sessions      │
│  MJPEG server :8081  │               │   payment_transactions  │
└──────────────────────┘               └────────────────────────┘
```

---

## 3. Service 1 — AI Detection Service

### 3.1 Directory Structure

```
Car-Parking-Detection/
├── run.py                        # Entry point (CLI)
├── enhanced_parking_detector.py  # Core detection engine (2500+ lines)
├── mjpeg_server.py               # Annotated MJPEG stream server
├── config.py                     # All constants and settings
├── car_detector.py               # YOLOv8 wrapper
├── gui.py                        # Slot-editor GUI (setup mode)
├── CarParkPos                    # Serialised parking slot positions (pickle)
├── data/
│   ├── CarParkBoundary.pkl       # Lot boundary definition
│   ├── parking_events.db         # SQLite reservation store
│   └── parking_status.csv        # Occupancy log
├── models/                       # Downloaded YOLO weights cache
├── yolov8n.pt                    # YOLOv8 nano weights (included)
└── requirements.txt
```

### 3.2 How to Run

```bash
# 1. One-time setup: mark parking spaces on a reference frame
python run.py --camera http://<IP>:<PORT>/video --setup

# 2. Start live detection
python run.py --camera http://<IP>:<PORT>/video
```

### 3.3 Core Components

#### `enhanced_parking_detector.py` — `EnhancedParkingDetector`

The heart of the system. Responsibilities:

| Feature | Description |
|---|---|
| **Slot occupancy** | Applies pixel-count threshold + YOLOv8 bounding-box overlap to classify each slot as occupied/empty |
| **Temporal smoothing** | Rolling majority vote over `TEMPORAL_SMOOTH_FRAMES` (default 3) frames to prevent flickering |
| **Path guidance** | A\* obstacle-avoiding pathfinding from gate slot to nearest free slot; renders dashed cyan arrows on the frame |
| **Car tracking** | Centroid-based tracking of a vehicle from gate entry → parking slot → exit gate |
| **Deviation detection** | If the car deviates to a different slot than recommended, automatically calls `POST /redirect` |
| **SQLite reservation** | Reserves a slot in a local SQLite DB when a car is assigned to it; prevents other cars being sent to the same slot |
| **Supabase sync** | Calls the Supabase REST API directly to keep `parking_slots` status, `roi_coordinates`, and `map_coordinates` up to date |
| **Session lifecycle** | Polls `GET /session/pending`, calls `POST /session/claim` when car parks, `POST /exit` when car reaches exit gate |

#### `mjpeg_server.py` — `MJPEGServer`

A lightweight HTTP server running on port **8081** that streams annotated frames as MJPEG. The backend's `GET /camera/stream` endpoint proxies this stream to the frontend browser.

- `server.push_frame(img)` — thread-safe frame update called from the main detection loop
- Endpoints: `/stream` (MJPEG), `/snapshot` (single JPEG)

#### `config.py` — Key Constants

| Constant | Value | Description |
|---|---|---|
| `BACKEND_URL` | `http://localhost:8000` | Backend API URL |
| `MJPEG_STREAM_PORT` | `8081` | AI stream port |
| `GATE_SLOT_INDEX` | `10` | 0-indexed gate slot |
| `EXIT_GATE_SLOT_INDEX` | `11` | 0-indexed exit slot |
| `TEMPORAL_SMOOTH_FRAMES` | `3` | Smoothing window |
| `CONFIDENCE_THRESHOLD` | `0.5` | YOLO confidence cutoff |
| `OCCUPANCY_THRESHOLD` | `2000` | Pixel count for "occupied" |
| `PARKED_CONFIRM_FRAMES` | `90` | Frames to show "Parked!" banner |

---

## 4. Service 2 — Backend API

### 4.1 Directory Structure

```
Backend/
├── app/
│   ├── main.py           # FastAPI app + Socket.IO setup
│   ├── config.py         # Pydantic settings (reads .env)
│   ├── state.py          # In-memory pending_plates FIFO queue
│   ├── db.py             # SupabaseRepository (all DB calls via httpx)
│   ├── schemas.py        # Pydantic request/response models
│   ├── routers/
│   │   └── parking.py    # All HTTP route handlers
│   ├── services/
│   │   ├── parking_service.py   # Business logic
│   │   └── ai_client.py        # (Stub) AI service HTTP client
│   ├── socket/
│   │   └── events.py    # Socket.IO event handlers
│   └── test/
│       └── test_workflow.py   # End-to-end workflow test
├── .env                  # Environment variables
├── requirements.txt
└── test_client.html      # Debug HTML client (served at GET /)
```

### 4.2 How to Run

```bash
cd Backend
source ../.venv/bin/activate
uvicorn app.main:app_sio --host 0.0.0.0 --port 8000 --reload
```

### 4.3 Configuration — `.env`

```env
SUPABASE_URL=https://<project>.supabase.co
SUPABASE_KEY=<anon-key>
SUPABASE_LOT_ID=<uuid-of-lot>
VIETQR_BANK_ID=BIDV
VIETQR_ACCOUNT_NO=<account>
VIETQR_ACCOUNT_NAME=<name>
```

### 4.4 Full API Reference

| Method | Path | Called By | Description |
|---|---|---|---|
| `GET` | `/health` | — | Health check |
| `GET` | `/client` | Browser | Serves test_client.html |
| `POST` | `/gate/register` | Legacy | Queue a plate (FIFO) |
| `POST` | `/start` | Frontend | Create session; pops plate from queue |
| `POST` | `/start/license` | Frontend | Update license plate on active session |
| `POST` | `/redirect` | Frontend / AI | Redirect session to a new slot UUID |
| `GET` | `/session/pending` | AI | Poll: is there an unassigned session? |
| `POST` | `/session/claim` | AI | Bind the pending session to a detected slot |
| `GET` | `/session/lookup-by-plate` | Frontend | Find active unpaid session by plate (pay-later) |
| `GET` | `/path` | Frontend | Return camera stream URL + guidance info |
| `GET` | `/camera/stream` | Frontend | Proxy MJPEG stream from AI (port 8081) |
| `POST` | `/finish` | Frontend | Confirm driver parked; emits `parking_successful` |
| `POST` | `/exit` | AI | Car at exit gate; sets `end_time` |
| `POST` | `/payment` | Frontend | Generate VietQR URL + fee |
| `POST` | `/payment/finish` | Bank webhook | Confirm real payment; closes session |
| `POST` | `/payment/manual-finish` | Frontend | Confirm manual payment; closes session |
| `GET` | `/realtime/slots` | Frontend | SSE stream of live slot data (1-second poll) |

### 4.5 Socket.IO Events (Server → Client)

| Event | Payload | Triggered By |
|---|---|---|
| `parking_successful` | `{session_id, slot_id, message}` | `POST /finish` |
| `payment_successful` | `{license_plate, message, reference_code}` | `POST /payment/finish` or `POST /payment/manual-finish` |

### 4.6 Key Service Methods — `ParkingService`

| Method | What It Does |
|---|---|
| `start_session()` | Pops a plate from the FIFO queue, creates a Supabase session row |
| `update_manual_license()` | Updates license plate on the most recent session by original plate |
| `redirect_parking()` | Updates `slot_id` and `forced_target_slot` by session_id |
| `claim_session()` | Finds the most recent session with `slot_id=null`, binds it to the AI-detected slot |
| `finish_parking()` | Emits `parking_successful`; optionally updates slot_id; does NOT set end_time |
| `exit_parking()` | Sets `end_time` on the session (called by AI at exit gate) |
| `start_payment()` | Fetches session, computes fee, generates VietQR URL |
| `finish_payment()` | Plate-matching webhook handler: writes `payment_transactions`, closes session |
| `manual_finish_payment()` | Direct session-id handler: writes `payment_transactions` with unique ref code, closes session |

---

## 5. Service 3 — Frontend (Driver App)

### 5.1 Files

```
Frontend/
├── index.html    # Single-file app (1700+ lines, CSS + JS inline)
└── README.md
```

### 5.2 How to Run

```bash
cd Frontend
python3 -m http.server 3000
# Open http://localhost:3000
```

### 5.3 Screen Flow

```
Screen 0: Registration
  Enter license plate → POST /start → POST /start/license
  └─► Screen 1: Slot Map

Screen 1: Slot Map (Real-time via SSE)
  View live slot status from GET /realtime/slots
  Select a slot → POST /redirect (to link chosen slot)
  └─► Screen 2: Camera Navigation

Screen 2: Camera / Navigation
  Displays MJPEG stream from GET /camera/stream
  AI guidance path visible on stream
  Click "Tôi đã đến nơi ✓" → POST /finish → Screen 0 (home)

Screen 0 (Pay Later):
  Enter plate → GET /session/lookup-by-plate
  └─► Screen 6: Pay Later Details
       Displays QR code from POST /payment
       Click "Đã thanh toán" → POST /payment/manual-finish → Screen 5

Screen 5: Payment Success
  Shows reference code, exit timer (15 min)
  Listens for payment_successful socket event
```

### 5.4 Real-time Connections

| Technology | Purpose |
|---|---|
| `EventSource` (SSE) | `GET /realtime/slots` — live slot availability, 1-second refresh |
| `Socket.IO` (WebSocket) | Listens for `parking_successful` and `payment_successful` events |

---

## 6. Database Schema (Supabase)

### `parking_slots`

| Column | Type | Description |
|---|---|---|
| `id` | UUID PK | Slot unique ID |
| `lot_id` | UUID | Foreign key to lot |
| `slot_number` | integer | Human-readable slot number (1-based) |
| `status` | boolean | `true` = occupied, `false` = available |
| `last_updated` | timestamptz | Last status change |
| `roi_coordinates` | jsonb | `{x, y, w, h}` in camera frame |
| `map_coordinates` | jsonb | `{center: {x,y}, lot_boundary: {x,y,w,h}}` |

### `parking_sessions`

| Column | Type | Description |
|---|---|---|
| `id` | UUID PK | Session unique ID |
| `slot_id` | UUID FK → parking_slots | Assigned slot (null until claimed) |
| `license_plate` | text | Vehicle plate |
| `start_time` | timestamptz | Session creation time |
| `end_time` | timestamptz | Set by AI `POST /exit` |
| `is_completed` | boolean | Set to `true` after payment |
| `is_paid` | boolean | Set to `true` after payment |
| `forced_target_slot` | UUID | Slot explicitly chosen by driver |

### `payment_transactions`

| Column | Type | Description |
|---|---|---|
| `id` | UUID PK | Transaction ID |
| `session_id` | UUID FK | Linked session |
| `amount` | integer | Amount in VND |
| `reference_code` | text UNIQUE | Bank reference or `MANUAL-XXXXXXXX` |

---

## 7. End-to-End Workflow

```
1. Driver arrives at gate
   → Frontend: enters plate on Screen 0
   → POST /start         — creates session (plate = "UNKNOWN")
   → POST /start/license — corrects plate to real value

2. Driver selects slot
   → SSE feeds live slot map on Screen 1
   → Driver taps a free slot
   → POST /redirect      — links chosen slot UUID to session

3. AI guides the driver
   → AI detects frontend session (GET /session/pending → has_pending=true)
   → AI detects car entering the lot
   → AI draws path on MJPEG stream to guide car
   → If car deviates → AI calls POST /redirect automatically

4. Car parks
   → AI detects car stationary in slot for ≥5 frames
   → AI calls POST /session/claim (links slot to session)
   → Driver clicks "Tôi đã đến nơi ✓"
   → POST /finish → emits parking_successful socket event
   → Frontend resets to Screen 0

5. Car exits lot
   → AI tracks car moving to exit gate slot
   → AI calls POST /exit → sets end_time on session

6. Driver pays (later)
   → Driver returns to app → Screen 0 → enters plate
   → GET /session/lookup-by-plate → finds unpaid session
   → POST /payment → generates VietQR code
   → Driver scans QR and pays via banking app

7. Payment confirmed
   → Bank webhook: POST /payment/finish (real bank)
     OR
   → Driver clicks "Đã thanh toán": POST /payment/manual-finish
   → Both paths write payment_transactions, set is_paid=true, is_completed=true
   → payment_successful socket event emitted
   → Frontend goes to Screen 5 (success + 15 min exit timer)
```

---

## 8. How to Start the Full System

Open **three separate terminal windows**:

```bash
# Terminal 1 — Backend API
cd /Users/vihuy/Downloads/IPR/Backend
source ../.venv/bin/activate
uvicorn app.main:app_sio --host 0.0.0.0 --port 8000 --reload

# Terminal 2 — AI Detection Service
cd /Users/vihuy/Downloads/IPR/Car-Parking-Detection
source ../.venv/bin/activate
python run.py --camera http://<camera-ip>:<port>/video

# Terminal 3 — Frontend
cd /Users/vihuy/Downloads/IPR/Frontend
python3 -m http.server 3000
```

> [!TIP]
> First-time setup: run the AI service with `--setup` flag before detection to mark parking slots:
> ```bash
> python run.py --camera http://<ip>/video --setup
> ```

---

## 9. Running the Workflow Test

A Python test script validates the complete backend API flow without needing a real camera or driver:

```bash
cd /Users/vihuy/Downloads/IPR/Backend
source ../.venv/bin/activate
python app/test/test_workflow.py
```

The test performs all 6 steps:
1. `POST /start` — create session
2. `POST /start/license` — set plate
3. `POST /finish` — confirm parking (checks `parking_successful` socket event)
4. `POST /payment` — generate QR
5. `POST /payment/finish` — confirm payment (checks `payment_successful` socket event)
6. `POST /exit` — mark car as exited

---

## 10. Key Design Decisions

| Decision | Rationale |
|---|---|
| **Deferred payment** | Driver is returned to home screen after parking; payment is done separately on return, reducing friction at the slot |
| **`/finish` ≠ session close** | `POST /finish` only confirms the driver arrived and emits the socket event. `end_time` is set separately by the AI via `POST /exit` when the car physically leaves |
| **`manual_finish_payment` vs `finish_payment`** | `finish_payment` uses plate-matching (for real bank webhooks); `manual_finish_payment` uses direct `session_id` with a unique generated reference code to avoid duplicate-key errors |
| **AI ↔ Backend coupling** | The AI service communicates with the backend over HTTP only (no shared memory). This keeps both services independently deployable |
| **MJPEG proxy** | The backend proxies `/camera/stream` → AI port 8081, so the frontend only needs to know the backend URL (no CORS issues) |
| **SQLite + Supabase dual store** | Local SQLite tracks slot reservations (fast, no network latency), while Supabase is the source of truth for the driver-facing app |
