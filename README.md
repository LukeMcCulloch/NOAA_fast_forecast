# Trailhead NOAA (`NOAA_fast_forecast`)

Fast, fine-grained NOAA weather forecasts for exact GPS coordinates—built for climbing, backcountry ski/splitboard, mountain biking, and Colorado travel.  (ai prompt generated convenient data scrapper)  

my starter prompt was something like:  I'd like an app that I can post to my climbing and snow sports (etc.) friends to make it easy to get specific fine grained NOAA forecasts for coordinates, with shortcuts to common destinations for our crew based in the front range around Boulder CO, and the ability to easily make more such coordinate shortcuts.

It added some features on it's own (e.g. the gps based local NOAA scrape).  I added more locations and prompted for some features (e.g. the buttons to go directly to the NOAA data itself, should anyone want to check.

**Live App:** [lukemcculloch.github.io/NOAA_fast_forecast/src/](https://lukemcculloch.github.io/NOAA_fast_forecast/src/)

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
