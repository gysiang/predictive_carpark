# Prompt: Build a Singapore Carpark Availability Forecasting PWA (Web App)

Act as a Senior Full-Stack Engineer and ML Engineer. I want you to help me build an end-to-end **Singapore Carpark Availability Forecasting Web App (PWA)** (Mobile-First React/Vite Frontend + Python FastAPI Backend + LightGBM ML Pipeline) using real-time data from `data.gov.sg`.

## Project Overview
Drivers in Singapore can see live carpark availability, but by the time they drive to the carpark, the lots may be gone. This app bridges the **travel-time gap**: based on the user's current GPS location and estimated driving time (ETA) to nearby carparks, the backend predicts how many lots will be available *at the exact moment the user arrives*.

## Core Requirements
1. **Platform:** Mobile-First **Progressive Web App (PWA)** (React + Vite + Tailwind CSS, configured with a `manifest.json` and Service Worker so users on both Android and iOS can tap "Add to Home Screen" and launch it like a native app).
2. **No Login / Zero Friction:** Anyone can open the URL and use the app immediately with no authentication or user accounts.
3. **Monetization:** Include a fixed **Google AdSense** (or responsive `320x50` web ad) banner container pinned to the very bottom of the viewport.
4. **Map & UI (McDonald's Outlet-Finder Style):**
   - Request browser GPS via `navigator.geolocation` and auto-zoom to the user's current location on launch.
   - Render an interactive map (using **Leaflet** with free OpenStreetMap or Singapore OneMap tiles) showing nearby HDB carparks as color-coded pins (Green/Amber/Red based on predicted availability).
   - Display a bottom sheet / floating card highlighting the **#1 Recommended Carpark** (nearest carpark predicted to have sufficient lots), showing:
     - Carpark Name, Distance, and Driving ETA (e.g., `6 mins away`).
     - Live lots vs. Predicted lots on arrival (e.g., `24 now -> ~19 on arrival`).
     - A prominent **"Navigate"** button that opens Google Maps turn-by-turn navigation via universal deep link (`https://www.google.com/maps/dir/?api=1&destination={lat},{lng}&travelmode=driving`).
5. **Backend Server (Python FastAPI):**
   - Exposes `GET /api/v1/carparks/nearby?lat={lat}&lng={lng}&radius_km=2.0` with CORS enabled for the frontend domain.
   - Converts static HDB carpark SVY21 coordinates to WGS84 (`lat`, `lng`).
   - Calculates driving ETA (`eta_mins`) from the user to nearby carparks (use Haversine with urban speed heuristics or OSRM for the MVP).
   - Runs inference using a trained ML model to predict `lots_available` at `current_time + eta_mins`.
   - Returns a ranked JSON list of nearby carparks.
6. **Data & ML Pipeline:**
   - **Data Source:** `data.gov.sg` Carpark Availability API (`https://api.data.gov.sg/v1/transport/carpark-availability`) and HDB Carpark Information CSV.
   - **Ingestion:** A Python script (runnable via cron or GitHub Actions) that polls the API every 1–5 minutes and logs snapshots to SQLite/Parquet.
   - **Model:** A single **Multi-Horizon LightGBM Regressor** where `horizon_mins` (the ETA) is an input feature alongside `lots_now`, lag deltas (`delta_5m`, `delta_15m`, `delta_30m`), `occupancy_rate`, and cyclical time features (`hour`, `day_of_week`, `is_weekend`).
   - **Validation:** Use a strict chronological train/test split and benchmark MAE against a Persistence Baseline (`predicted_lots == lots_now`).

## How We Will Work Together
Build this project modularly in **3 Phases**. Do not dump all the code at once. Start by confirming the folder structure, then build **Phase 1** completely and wait for my confirmation before moving to Phase 2.

- **Phase 1:** Data ingestion script, SVY21-to-WGS84 metadata loader, SQLite schema, and the Multi-Horizon LightGBM training & evaluation script.
- **Phase 2:** FastAPI backend server with spatial filtering, ETA estimation, model inference, CORS config, and Docker setup.
- **Phase 3:** Mobile-first React + Vite PWA with Leaflet map, browser geolocation, bottom recommendation card, Google Maps universal link, PWA manifest/icons, and bottom ad banner slot.

Begin now by proposing the monorepo folder structure and generating the complete code for **Phase 1**.