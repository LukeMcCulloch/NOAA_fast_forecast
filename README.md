# Trailhead NOAA (`detailedN-OAAforecastsEasily`)

Fast, fine-grained NOAA weather forecasts for exact GPS coordinates—built for climbing, backcountry ski/splitboard, and mountain travel crews.

**Live App:** [lukemcculloch.github.io/detailedN-OAAforecastsEasily/src/](https://lukemcculloch.github.io/detailedN-OAAforecastsEasily/src/)

## What You Can Do
- **Pick a Crew Shortcut:** Pre-loaded with Colorado spots (defaulting to **Berthoud Pass**), plus Winter Park, Loveland Pass, Eldorado Canyon, Boulder Canyon, Flatirons, and RMNP / Bear Lake.
- **Jump to Any US Coordinate:** Paste `lat, lon` (e.g., `39.7983, -105.7777`), `39.66N, 105.88W`, or a Google Maps / CalTopo link into the top bar and hit **Go**, or tap **GPS** to use your current location.
- **Inspect Detailed Hourly Graphs (`24h` – `96h`):**
  - **Thermal (°F):** Temperature, dewpoint, feels-like, wind chill, and heat index with a `32°F` freeze line.
  - **Wind & Gusts (mph):** Sustained wind, peak gusts, and wind-direction arrows.
  - **Moisture, Sky & Thunder (%):** Precip chance, lightning/thunder probability, humidity, and sky cover.
  - **Accumulation (in):** Snowfall, liquid QPF, and ice (toggle between **Hourly** and **Cumulative**).
  - **Precip Type Matrix:** Hour-by-hour strip for Snow, Rain, Sleet, Freezing Rain, Thunder, and Fog/Haze—hover or tap any cell for details.
  - **12-Hour Forecast & Alerts:** Active NWS weather alerts and 4–7 day period summaries.
- **Share & Save:**
  - Tap **Share Link** to copy a direct URL (`?lat=...&lon=...&name=...`) for friends.
  - Add, edit, or remove your own shortcuts (saved in your browser), and use **Backup** to export/import JSON with your crew.
  - Colorado coordinates also include quick links to **CAIC Forecasts** and **CDOT COtrip**.

---

### Local Preview
Open `src/index.html` in a browser, or run a local server (required by most browsers for GPS):

```powershell
cd src
python -m http.server 8000
```
