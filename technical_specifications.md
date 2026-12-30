# Technical Specification: Singapore Carpark Availability Forecaster (PWA)

## 1. Executive Summary

This document outlines the technical architecture, machine learning pipeline, backend API, and mobile-first Progressive Web App (PWA) frontend specifications for a real-time **Carpark Availability Forecasting Web App** for Singapore.

While `data.gov.sg` provides live carpark availability every minute, live counts do not reflect availability when a driver actually arrives. This system forecasts available lots at the user's exact estimated time of arrival (ETA), recommends the optimal nearby carpark, and provides one-tap navigation via Google Maps. Delivering it as a PWA allows users on both Android and iOS to add a shortcut directly to their home screen without app store friction.

## 2. System Architecture

```
+-----------------------+       +-------------------------+
|  data.gov.sg Live API | ----> | Data Ingestion Worker   |
|  (1-min snapshots)    |       | (Cron / GitHub Actions) |
+-----------------------+       +-----------+-------------+
                                            |
                                            v
                                +-------------------------+
                                | Time-Series Store       |
                                | (SQLite / Parquet)      |
                                +-----------+-------------+
                                            |
                                            v
                                +-------------------------+
                                | Offline ML Pipeline     |
                                | (LightGBM Regressor)    |
                                +-----------+-------------+
                                            | (Model Artifact)
                                            v
+-----------------------+       +-------------------------+
| Mobile-First PWA      | <===> | FastAPI Backend Server  |
| (React + Leaflet)     | HTTPS | - Spatial Search        |
| - Maps & Pins         | JSON  | - ETA Estimation        |
| - Recommendation Card |       | - Real-Time Inference   |
| - AdSense Banner      |       +-------------------------+
+-----------+-----------+
            |
            v (Universal Deep Link)
+-----------------------+
| Google Maps App / Web |
| (Turn-by-Turn Nav)    |
+-----------------------+
```

## 3. Data Pipeline & Storage Specifications

### 3.1 Data Sources

1. **Live Availability:** `GET https://api.data.gov.sg/v1/transport/carpark-availability`
   * Polled every 1–5 minutes.
   * Extracts `carpark_number`, `total_lots`, `lots_available`, `lot_type` (filter for `C` = Car), and `update_datetime`.
2. **Static Metadata:** HDB Carpark Information dataset (`data.gov.sg`).
   * Contains `car_park_no`, `address`, `x_coord`, `y_coord` (SVY21), `car_park_type`, `free_parking`.
   * **Preprocessing:** Convert SVY21 (`x_coord`, `y_coord`) to WGS84 (`latitude`, `longitude`) once during setup using `pyproj` (EPSG:3414 to EPSG:4326).

### 3.2 Database Schema (SQLite / PostgreSQL)

* **`carparks_meta`**: `carpark_id (PK)`, `address`, `lat`, `lng`, `car_park_type`, `free_parking`, `total_lots`
* **`availability_snapshots`**: `id (PK)`, `carpark_id (FK)`, `timestamp (DATETIME, Indexed)`, `lots_available (INT)`, `total_lots (INT)`

## 4. Machine Learning Pipeline

### 4.1 Problem Framing

Rather than training separate models for every possible travel time, the problem is framed as a **Single Multi-Horizon Tabular Regression** task.

* **Model:** LightGBM Regressor (`LGBMRegressor`).
* **Target Variable:** `lots_available` at timestamp $t + h$, where $h$ is the forecast horizon in minutes.
* **Training Sampling:** For each historical snapshot at time $t$, generate training rows for multiple horizons $h \in \{5, 10, 15, 20, 30, 45, 60\}$ minutes.

### 4.2 Feature Engineering

| Feature | Type | Description |
| :--- | :--- | :--- |
| `horizon_mins` | Numeric | Forecast horizon $h$ (at inference, this is the user's driving ETA). |
| `lots_now` | Numeric | Current live available lots at time $t$. |
| `occupancy_rate` | Numeric | `lots_now / total_lots`. |
| `delta_5m` | Numeric | `lots_now - lots_5m_ago` (short-term fill/drain velocity). |
| `delta_15m` | Numeric | `lots_now - lots_15m_ago`. |
| `delta_30m` | Numeric | `lots_now - lots_30m_ago`. |
| `hour`, `minute` | Numeric | Time of day (or cyclical $\sin$/$\cos$ encodings). |
| `day_of_week` | Categorical | 0 (Monday) to 6 (Sunday). |
| `is_weekend` | Binary | `1` if Saturday/Sunday, else `0`. |
| `carpark_id` | Categorical | Native LightGBM categorical handling for location-specific patterns. |

### 4.3 Validation Strategy

* **Split:** Strict chronological split (e.g., Days 1–10 for training, Days 11–14 for validation) to prevent temporal data leakage.
* **Metric:** Mean Absolute Error (MAE), evaluated overall and segmented by horizon buckets (`5–10m`, `15–30m`, `30–60m`).
* **Baseline:** Must outperform the **Persistence Baseline** ($\hat{y}_{t+h} = y_t$) during peak hours (11:30–13:30 and 17:30–20:00).

## 5. Backend Server Specifications

* **Framework:** Python **FastAPI** with `uvicorn` and `CORSMiddleware` configured for the PWA origin.
* **In-Memory Cache:** Maintain the latest live snapshot and recent 30-minute rolling history in memory (or Redis) for sub-50ms inference latency.

### 5.1 Core Endpoint

`GET /api/v1/carparks/nearby`

**Query Parameters:**
* `lat` (float, required): User's current latitude.
* `lng` (float, required): User's current longitude.
* `radius_km` (float, optional, default `2.0`): Search radius.

**Processing Logic:**
1. Filter `carparks_meta` to find up to 15 carparks within `radius_km`.
2. Estimate driving time (`eta_mins`) to each carpark:
   * *MVP:* Haversine distance $\times 1.3$ (road-winding factor) divided by urban driving speed (e.g., $30\text{ km/h}$), or self-hosted **OSRM**.
3. Construct feature vector per carpark using `eta_mins` as `horizon_mins` and run LightGBM inference.
4. Rank carparks: prioritize carparks with `predicted_lots >= 5` sorted by ascending `eta_mins`.

**Sample JSON Response:**

```json
{
  "timestamp": "2026-12-30T14:30:00+08:00",
  "recommended_carpark_id": "SK12",
  "carparks": [
    {
      "carpark_id": "SK12",
      "address": "BLK 201 SENGKANG EAST WAY",
      "lat": 1.3912,
      "lng": 103.8951,
      "distance_km": 1.4,
      "eta_mins": 6,
      "live_lots": 24,
      "predicted_lots": 19,
      "total_lots": 180,
      "status": "AVAILABLE"
    }
  ]
}
```

## 6. Mobile-First PWA Frontend Specifications

### 6.1 Tech Stack

* **Framework:** React + Vite + Tailwind CSS (with `vite-plugin-pwa` for automatic manifest & service worker generation).
* **Maps:** **Leaflet** (`react-leaflet`) with free OpenStreetMap or Singapore **OneMap** tiles (no Google Maps API billing required).
* **Location:** Browser Geolocation API (`navigator.geolocation.getCurrentPosition`). Requires HTTPS (provided automatically by Vercel/Netlify/Cloudflare Pages).
* **Ads:** **Google AdSense** (or responsive `320x50` web ad banner).

### 6.2 PWA & Home Screen Shortcut Configuration

* Include a `manifest.json` with `display: "standalone"`, app icons (`192x192` and `512x512`), and theme color so the app opens full-screen without browser chrome when launched from a phone's home screen.
* Optional lightweight "Add to Home Screen" prompt banner for first-time mobile visitors.

### 6.3 User Flow & UI Layout

1. **Launch:** No login or onboarding wall. Browser prompts for location permission; if denied, allow manual map panning/pin drop.
2. **Map View:** Full-viewport interactive map auto-centered on user location. Renders custom color-coded pins:
   * **Green:** `predicted_lots > 20`
   * **Amber:** `5 <= predicted_lots <= 20`
   * **Red:** `predicted_lots < 5`
3. **Recommendation Card (Bottom Sheet):**
   * Displays the #1 recommended carpark by default; tapping any map pin updates the card to that carpark.
   * Shows Address, ETA (`6 mins away`), Live vs. Predicted lots (`24 now -> ~19 on arrival`), and a **"Navigate"** button.
4. **Navigation Action:**
   * Tapping **"Navigate"** opens a universal Google Maps deep link that automatically launches the native Google Maps app on both Android and iOS:

   ```javascript
   const url = `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}&travelmode=driving`;
   window.open(url, "_blank", "noopener,noreferrer");
   ```

5. **Ad Placement:**
   * A fixed `50px` height ad container pinned to the very bottom of the viewport (`fixed bottom-0 w-full z-50`), strictly separated from the recommendation card and "Navigate" button to avoid accidental clicks.

### 6.4 Hosting & Privacy

* **Hosting:** Deploy the PWA frontend for free on **Vercel**, **Netlify**, or **Cloudflare Pages** (automatic HTTPS). Deploy the FastAPI backend on **Render**, **Railway**, or **Fly.io**.
* **Privacy:** Zero PII collected; no user accounts or server-side location logging. GPS coordinates are sent transiently only to compute nearby carparks and ETAs.

## 7. Implementation Roadmap

* **Phase 1 (Weeks 1–2):** Deploy data collector, accumulate 7–14 days of snapshots, train and validate LightGBM model against persistence baseline.
* **Phase 2 (Week 3):** Build and deploy FastAPI server with loaded model artifact and CORS enabled.
* **Phase 3 (Week 4):** Build and deploy React + Leaflet PWA, test "Add to Home Screen" on mobile, integrate AdSense banner, and record demo for LinkedIn.