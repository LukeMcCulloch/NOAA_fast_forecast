# detailedN-OAAforecastsEasily

A zero-backend web app for climbing and snow sports friends to pull fine-grained NOAA (`api.weather.gov`) forecasts for exact GPS coordinates—defaulting to **Berthoud Pass, CO (`39.7983, -105.7777`)**—with shareable crew shortcuts and hourly gridpoint graphs.

## Files in `src/`
- **`src/index.html`** — New detailed version using `points`, `forecast`, `forecastHourly`, `forecastGridData`, and active `alerts`. Includes synchronized `24h / 48h / 72h / 96h` charts (Thermal, Wind & Gusts with direction arrows, Moisture/Sky/Thunder, and Hourly/Cumulative Snow/QPF/Ice Accumulation), an hourly Precip Type Matrix, panel/series toggles, quick coordinate jump, GPS lookup, JSON backup/merge/download, and Colorado quick links (CAIC & CDOT COtrip).
- **`src/trailhead_noaa.html`** — Original version (kept intact for reference).

## Local Preview
Open `src/index.html` directly in a browser, or run a local server so browser GPS geolocation is enabled:

```powershell
cd src
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying to GitHub Pages
Because everything runs client-side with zero build step, you can deploy cleanly to GitHub Pages:

1. Push the repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch** (e.g., `main`).
   - Either link friends directly to `https://<username>.github.io/<repo>/src/`, **or**
   - Use a simple GitHub Actions workflow (`actions/upload-pages-artifact` with `path: src`) if you want it served at the site root `https://<username>.github.io/<repo>/`.

## Shareable Coordinate Links
Append query parameters to open any US coordinate directly:

```
?lat=39.7983&lon=-105.7777&name=Berthoud%20Pass
```
