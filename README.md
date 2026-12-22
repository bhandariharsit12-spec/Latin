Team Name: Latin
Members Name: Harsit Bhandari, Sagar Tamang, Shiba Shrestha Malla, Shakti Raj Kunwar
App name: Weather Feather


# Weather Feather (Latin)

A single-file weather, air quality, and environmental dashboard I built while balancing +2 (Grade 12) science classes in Nepal. Everything—layout, Obsidian OLED styling, smooth animations, and API calls—lives inside `weather-feather-sky-view-v24-obsidian-v7.html` with no build step or backend.

## What's Inside

* **Home & Quick Search:** Filterable feature cards plus a search bar (`#home-search`) to jump straight to a tool.
* **Air Quality Suite (`#aqi`):** Live US AQI gauge, PM2.5, PM10, O₃, NO₂, SO₂, CO, CO₂, dust, UV, past-date lookup, **10-year AQI history** (`#past`), **smart health advice** (`#health`), **location ranking** (`#ranking`), and a **live pollution heatmap** (`#heatmap`).
* **Weather & Comfort:** Multi-day forecast (`#weather`), **comfort index** (`#comfort`), **astronomy & daylight** (`#astronomy`), and **city compare** (`#compare`).
* **Safety, Trends & Planning:** **Environmental monitoring** (`#env`) with USGS earthquakes, NASA EONET events, and Nepal emergency numbers; **severe weather alerts** (`#alerts`); **UV & outdoor safety** (`#outdoor`); **7-day climate trends** (`#climate`); **marine/river runoff** (`#marine`); and **24-hour commute/workout windows** (`#commute`).
* **UI & Navigation:** Obsidian OLED theme, GPU-friendly animations, a sticky **Home** button at the top of every sub-class, and language switching (`en`, `ne`, `hi`, `es`).

## Building It (Problems & Experience)

Putting this together between classes and gym sessions was honestly a lot of trial and error. Keeping everything in one HTML file meant CSS overrides would randomly clash—like dark-mode rules fighting AQI status borders or layout grids shifting on smaller screens—and free public APIs aren't always fast or consistent, so I had to add caching, timeouts, and fallbacks so a slow request wouldn't freeze the view. Still, watching a rough idea turn into something I can actually check before heading out made the debugging worth it.


## Breakdown:

Air Quality & Health

Air Quality Index (#aqi): Shows the live US AQI gauge and pollutant levels (PM2.5, PM10, CO₂, CO, NO₂, SO₂, O₃, dust, UV, and more). You can also check past-date air quality.

Live Pollution Heatmap (#heatmap): An interactive MapLibre map/globe that blends colors to show regional air pollution estimates.

10-Year AQI History (#past): Shows yearly average AQI bars and caches old results so it loads faster next time.

Smart Health Advice (#health): Gives simple tips based on the current air—both for normal days and for sensitive groups (kids, older adults, asthma/heart conditions).

Location Ranking (#ranking): Ranks major cities around the world from cleanest air to most polluted.

Pollutant Sources (#pollutants): Points out which pollutant is causing the biggest issue right now and explains where it usually comes from.

Weather, Climate & Safety

Weather Forecast (#weather): Current weather plus multi-day highs, lows, and rain chances.

Environmental Monitoring (#env): Pulls live USGS earthquakes (M4.5+ from the past 7 days), NASA EONET natural events, a 3-day hazard outlook, a quick safety checklist, and emergency numbers in Nepal (100, 101, 102, 1234, etc.).

Severe Weather & Alerts (#alerts): Checks the next 3 days for heavy rain/flood risk (≥ 50 mm), strong wind gusts (≥ 60 km/h), extreme heat/cold, and hazardous air (AQI ≥ 151).

UV & Outdoor Safety (#outdoor): Shows peak UV, humidity, wind, and whether it's a good time to be outside.

Climate Trends (#climate): 7-day average temperature range, total rainfall, and wet-day count.

Marine, River & Hydrology (#marine): 3-day rainfall runoff risk, air pressure, and wind gusts.

Daily Planning & Extras

Commute & Activity Windows (#commute): Breaks the next 24 hours into 6-hour blocks to help pick the best time for walking, commuting, or exercising.

Astronomy & Daylight (#astronomy): Sunrise, sunset, daylight length, evening golden hour, and the current moon phase.

City Compare (#compare): Compares 2–3 cities side by side and highlights the one with the cleanest air.

Health & Comfort Index (#comfort): Feels-like temperature, dew point mugginess, and a breathing comfort score.

Quick Find Search: Lets you filter and jump to any feature right from the home page.

Language Switcher: Supports English (en), Nepali (ne), Hindi (hi), and Spanish (es).

Built With & Data Sources

Frontend: Plain HTML, CSS, and JavaScript inside one file (weather-feather-sky-view-v24-obsidian-v7.html). No frameworks or build tools needed.

Maps: MapLibre GL JS with OpenFreeMap tiles.

Free Public APIs (no API keys required):

Open-Meteo Weather & Geocoding API

Open-Meteo Air Quality API

USGS Earthquake Hazards Program

NASA EONET

How to Run It

Download or clone the repo:

git clone https://github.com/bhandariharsit12-spec/Latin.git
cd Latin


Open weather-feather-sky-view-v24-obsidian-v7.html in your browser.

If you want to host it on GitHub Pages, Netlify, or Vercel, just rename the file to index.html. Once GitHub Pages is turned on in your repo settings, it will be live at https://bhandariharsit12-spec.github.io/Latin/.

If geolocation or localStorage acts weird when opening the file directly, run a quick local server:

python3 -m http.server 8000


Design Notes

Dark OLED / Obsidian Theme: True black background with subtle glowing accents so it's easy on the eyes.

Smooth Animations: Lightweight CSS animations for cards, hover states, and alerts—and it respects the system's prefers-reduced-motion setting.

Mobile Friendly: Works on both laptops and phones, with a sticky Home button inside every section.

Disclaimer

The weather, AQI, and hazard numbers are model estimates, not direct street-level sensor readings. This is just a general info project—not medical advice. Always follow official local warnings during real emergencies.

License

This project is open source and available for learning and personal use.


IMAGES(SS):
<img width="1252" height="683" alt="Screenshot 2026-12-22 at 3 40 35 pm" src="https://github.com/user-attachments/assets/242690c0-0fe8-497a-b16e-b3d666c64932" />
<img width="1241" height="650" alt="Screenshot 2026-12-22 at 3 40 49 pm" src="https://github.com/user-attachments/assets/179f7289-7f8b-49b4-bb90-3c6be8bdd05f" />

AI's involved:

1. Claude
2. Gemini
3. Chat GPT

## Run Locally

```bash
git clone [https://github.com/bhandariharsit12-spec/Latin.git](https://github.com/bhandariharsit12-spec/Latin.git)
cd Latin








