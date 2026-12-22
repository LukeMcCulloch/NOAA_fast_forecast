# Project Handoff: Trailhead NOAA (`detailedN-OAAforecastsEasily`)

## Goal
Build a zero-backend, single-file (or static multi-file) web app that gives climbing and snow sports friends fast, fine-grained NOAA forecasts for exact GPS coordinates—defaulting to **Berthoud Pass, CO** (popular uphill splitboarding spot and key driving crux to Winter Park & Steamboat)—with easy coordinate shortcuts and GitHub Pages hosting readiness.

## Target Directory
`C:\tlm\projects\detailedN-OAAforecastsEasily\src`
- Primary entry point: `index.html` (must work locally via `file://` or `http://localhost` and deploy cleanly on GitHub Pages `github.io`).

## Core Features to Implement / Maintain

### 1. Coordinate Input & Crew Shortcuts
- **Default location:** Berthoud Pass, CO (`39.7983, -105.7777`).
- **Quick coordinate parser:** Accept pasted `lat, lon` strings (and optional custom name) to immediately load a forecast.
- **GPS button:** Use `navigator.geolocation` (gracefully note that `file://` may block GPS while `localhost` / `https://` allows it).
- **Persistent crew shortcuts (`localStorage`):**
  - Users can add, rename, edit, and delete coordinate shortcuts.
  - Pre-seed with Colorado/Boulder climbing & snow sports defaults (e.g., Berthoud Pass, Winter Park base/summit, Loveland Pass, etc.).
- **Shareable URLs:** Parse and generate `?lat=...&lon=...&name=...` query parameters so friends can open the exact coordinate in one click.
- **Backup / Share Shortcuts:** Export and Import shortcuts as JSON.

### 2. NOAA API Integration (`api.weather.gov`)
No backend or API key required. For any `(lat, lon)`:
1. `GET https://api.weather.gov/points/{lat},{lon}`
   - Extract `properties.forecast`, `properties.forecastHourly`, and `properties.forecastGridData`.
2. Fetch **12-hour forecast summary cards** (`properties.forecast`) for the next 1–4 days.
3. Fetch **Detailed Gridpoint Data** (`properties.forecastGridData` -> `/gridpoints/{wfo}/{x},{y}`) to replicate NOAA's "Hourly Weather Graph" page.
   - Parse ISO 8601 duration time intervals (`validTime`) into hourly buckets.
   - Convert metric API values (`°C`, `km/h`, `mm`) to standard mountain units (`°F`, `mph`, `in`).

### 3. Detailed Graphs & Interactive Toggles (Chart.js or equivalent)
Provide a clean, high-contrast dark/outdoor-friendly presentation with a **Time Window Selector (`24h`, `48h`, `72h`, `96h`)** and toggleable series for:
- **Thermal:** Temperature (°F), Dewpoint (°F), Apparent Temp / Wind Chill / Heat Index (°F)
- **Wind & Gusts:** Sustained Wind Speed (mph) & Peak Wind Gusts (mph)
- **Moisture & Thunder:** Probability of Precipitation (%), **Probability of Thunder / Lightning (%)**, Relative Humidity (%), Sky Cover (%)
- **Accumulation:** Snowfall (in), Quantitative Precipitation / Liquid QPF (in), Ice Accumulation (in)
- **Precip Type Matrix:** Hourly visual strip parsed from NOAA's `weather` gridpoint array showing active:
  - Snow, Rain, Sleet, Freezing Rain, Thunderstorms, Fog/Haze

## Nice-to-Have Additions (Backlog)
- Quick links for **Berthoud Pass** / Colorado mountain travel:
  - CAIC (Colorado Avalanche Information Center) zone link
  - CDOT COtrip / Berthoud Pass webcam link
- Optional `README.md` with GitHub Pages deployment steps (`Settings → Pages → Deploy from branch`).

## Local Testing & Deployment
- Local preview (with GPS enabled):
  ```powershell
  cd C:\tlm\projects\detailedN-OAAforecastsEasily\src
  python -m http.server 8000